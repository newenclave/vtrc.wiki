HELLO

Простой пример использования библиотечки. Имперсонация клиента в системе Windows.

Тут будет описана только та часть, которая связана непосредственно имперсонацией и отличиями от примера Hello.
[Ссылка](https://github.com/newenclave/vtrc/tree/master/examples/hello-win-impersonate)

В отличие от примера Hello, который является кросс-плтформенныым примером и может работать на любой системе, на которой можно собрать Boost и Protobuf, данный пример предназначен исключительно для систем семейства Windows.

##В чем суть? 

Суть в том, что клиент, приходящий по именованному пайпу может быть идентифицирован системой. Потоку, находящемуся под имперсонацией будут присвоены права данного пользователя и он сможет получать доступ к ресурсам данного пользователя, но при этом система не позволит ему получить доступ к ресурсам чужим. Например каждый клиент сможет получать доступ к своей HKEY_CURRENT_USER реестра, либо к своему домашнему каталогу FS.

Итак. Первое отличие от примера Hello -- наличие сервиса-обертки, которая будет возвращаться вместо дефольной и 2 вызовов, которые будут делаться ДО каждого вызова и ПОСЛЕ.
```cpp
void precall_closure( common::connection_iface &ci,
       const google::protobuf::MethodDescriptor *meth )
{
....
}

void postcall_closure( )
{
....
}
```
Соответственно в первом вызове нам нужно имперсонировать клиента, во втором -- сделать Revert (вернуть как 
было). 

###Полный Код:
```cpp
void precall_closure( common::connection_iface &ci,
       const google::protobuf::MethodDescriptor *meth )
{
    BOOL res = ImpersonateNamedPipeClient( ci.native_handle( ).value.win_handle );

    if( !res ) {
        std::cerr << "ImpersonateNamedPipeClient failed for " 
            <<  meth->full_name( )
            << ": " << GetLastError( ) << "\n"
            ;
    } else {
        std::cout << "ImpersonateNamedPipeClient Ok."
                  << "\n"
                ;    
    }
}

void postcall_closure( )
{
    BOOL res = RevertToSelf( );
    if( !res ) {
        std::cerr << "RevertToSelf failed " 
            << GetLastError( ) << "\n";
            ;
    } else {
        std::cout << "RevertToSelf Ok."
            << "\n"
            ;
    }
}
```
##Использование вызовов.
Для использования нужно дописать обертку для сервиса, которая будет использоваться бибилиотекой вместо той, что по-дефолту:

```cpp

    typedef common::rpc_service_wrapper                   wrapper_type;
    typedef vtrc::shared_ptr<wrapper_type>                wrapper_sptr;
    
    class service_wrapper: public wrapper_type {
        common::connection_iface* c_;
    public:
        service_wrapper( common::connection_iface* c, service_type *svc )
            :wrapper_type(svc)
            ,c_(c)
        { }
        /// метод call_method вируальный и именно он исполняется библиотекой,
        /// когда ей необходимло сделать вызов
        void call_method( const method_type *method,
            google::protobuf::RpcController* controller,
            const google::protobuf::Message* request,
            google::protobuf::Message* response,
            google::protobuf::Closure* done )
        {
            precall_closure( *c_, method ); /// перед вызовом
            ///  call_default делает то, что делает библиотека обычно
            /// вызывает указанный метод сервиса.
            call_default( method, controller, 
                          request, response, done );
            postcall_closure( );  /// перед вызовом
        }
    };
```

И теперь в вызове get_service_by_name приложения вернем указатель на нашу обертку: 
```cpp
    wrapper_sptr get_service_by_name( common::connection_iface* c,
                                      const std::string &service_name )
    {
        if( service_name == hello_service_impl::service_name( ) ) {

             hello_service_impl *new_impl = new hello_service_impl(c);
             return vtrc::make_shared<service_wrapper>( c, new_impl );

        }
        return wrapper_sptr( );
    }
```

Второе отличие состоит в том, что теперь и клиент, и сервер работают по именованным пайпам. Теперь в main вместо создания точки tcp, создается [pipe](https://github.com/newenclave/vtrc/blob/master/examples/hello-win-impersonate/server/main.cpp#L139)

```cpp
 vtrc::shared_ptr<server::listener>
            pipe( server::listeners::local::create( app, address ) );
```

Далее все происходит ровно так же, как и в примере Hello. Криенты приходят, получают свою строку с приветствием и уходят. Но на этот раз в строку вписывается имя системного пользователя, который пришел к сервису. 
```cpp
    // тот самый вызов
    void send_hello(::google::protobuf::RpcController*  /*controller*/,
                    const ::howto::request_message*     request,
                    ::howto::response_message*          response,
                    ::google::protobuf::Closure*        done) /*override*/
    {
        common::closure_holder ch( done ); /// instead of done->Run( );
        std::ostringstream oss;

        char    block[1024];
        DWORD   size = 1024;
        // теперь поток у нас под имперсонацией и GetUserName 
        // вернет имя пользователя, который запустил клиента.
        BOOL res = GetUserName( block, &size ); 
        std::string un = res ? block : "<failed to get user name>";

        oss << "Hello " << request->name( )
            << " from hello_service_impl::send_hello!\n"
            << "Your transport name is '"
            << cl_->name( ) 
            << "'.\nUser name " << un << "\n"
            << "Have a nice day.";

        response->set_hello( oss.str( ) );
        /// done->Run( ); /// ch will call it
    }
```