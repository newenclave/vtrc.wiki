HELLO

Простой пример использования библиотечки. Имперсонация клиента в системе Windows.

Тут будет описана только та часть, которая связана непосредственно имперсонацией и отличиями от примера Hello.
[Ссылка](https://github.com/newenclave/vtrc/tree/master/examples/hello-win-impersonate)

В отличие от примера Hello, который является кросс-плтформенныым примером и может работать на любой системе, на которой можно собрать Boost и Protobuf, данный пример предназначен исключительно для систем семейства Windows.

##В чем суть? 

Суть в том, что клиент, приходящий по именованному пайпу может быть идентифицирован системой. Потоку, находящемуся под имперсонацией будут присвоены права данного пользователя и он сможет получать доступ к ресурсам данного пользователя, но при этом система не позволит ему получить доступ к ресурсам чужим. Например каждый клиент сможет получать доступ к своей HKEY_CURRENT_USER реестра, либо к своему домашнему каталогу FS.

Итак. Первое отличие от примера Hello -- наличие 2 вызовов.
```cpp
void precall_closure( common::connection_iface &ci,
                      const google::protobuf::MethodDescriptor *meth,
                      rpc::lowlevel_unit & )
{
...
}
void postcall_closure( common::connection_iface &, rpc::lowlevel_unit & )
{
...
}
```
Данные вызовы вызываются соответственно ДО любого вызова со стороны клинета и ПОСЛЕ. Библиотека гарантирует, что вызовы будут сделаны в одном и том же потоке.
Соответственно в первом потоке нам нужно имперсонировать клиента, во втором -- сделать Revert (вернуть как 
было). 

###Полный Код:
```cpp
void precall_closure( common::connection_iface &ci,
       const google::protobuf::MethodDescriptor *meth,
       rpc::lowlevel_unit & )
{
    // от интерфейса получим нативный хендл и воспользуемся им для имперсонации
    BOOL res = ImpersonateNamedPipeClient( ci.native_handle( ).value.win_handle ); 
    // проверим на ошибку
    if( !res ) {
        std::cerr << "ImpersonateNamedPipeClient failed for " 
            <<  meth->full_name( )
            << ": " << GetLastError( ) << "\n"
            ;
        // из этого вызова МОЖНО кинуть исключение.
        // клиент получит такое же, что будет обозначать неудачный вызов функции
        // vtrc::common::throw_system_error( GetLastError( ) );  
    }
}

// выполнятеся ПОСЛЕ любого вызова
// У postcall свои правила.
// из нее НЕЛЬЗЯ кидать исключений.
void postcall_closure( common::connection_iface &, rpc::lowlevel_unit & )
{
    // сделаем возврат к своим исходным правам
    BOOL res = RevertToSelf( );
    // если ошибка, то просто скажем об этом на консоль
    if( !res ) {
        std::cerr << "RevertToSelf failed " 
            << GetLastError( ) << "\n";
            ;
        // Кидать исключений тут нельзя
        // vtrc::common::throw_system_error( GetLastError( ) );  
    }
}
```
##Установка вызовов.

Каждому клиенту можно установить данные вызовы в качестве ПРЕ и ПОСТ вызовов. Для этого используется listener, который имеет 2 метода: 
```cpp
    void set_precall( const common::precall_closure_type &func );
    void set_postcall( const common::postcall_closure_type &func );
```

Сам тип common::postcall_closure_type описан в [vtrc-common/vtrc-closure.h](https://github.com/newenclave/vtrc/blob/master/include/vtrc-common/vtrc-closure.h#L30)

Второе отличие состоит в том, что теперь и клиент, и сервер работают по именованным пайпам. Теперь в main вместо создания точки tcp, создается [pipe](https://github.com/newenclave/vtrc/blob/master/examples/hello-win-impersonate/server/main.cpp#L139)

```cpp
 vtrc::shared_ptr<server::listener>
            pipe( server::listeners::local::create( app, address ) );
```
И далее это точке устанавливаются ПРЕ и ПОСТ вызовы
```cpp
    pipe->set_precall( &precall_closure ); // тут можно использовать и лямбды (если сборка с С++11),
    pipe->set_postcall( &postcall_closure); // и vtrc::bind, который опять же либо std::bind, либо boost::bind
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