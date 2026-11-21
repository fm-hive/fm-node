# CREATE_LOCAL_ECHO
Создать локальную ЭГ

Адрес создателя определяется из envelope (`address`) или данных запроса (`user_address`, `address`, `creator_address`). Пользователь должен быть зарегистрирован на узле.

Имена специальных эхогрупп из политики сети (`special_echogroups`: `admin`, `moderators`, `announcements`, `newcomers`, `bad`, `network_news`, `emergency`, `local`) и имя broadcast-эхи узла зарезервированы — создать эху с таким именем нельзя (ответ `409`).

```
=>
{
    type: 'control',
    address: ':0:1',                         # Адрес создателя (в envelope)
    data: {
        request: 'create_local_echo',
        data: {
            name: 'название_эха',
            description: 'описание'           # опционально
        }
    }
}

<=
{
    type: 'control',
    data: {
        request: 'create_local_echo',
        data: {
            name: 'название_эха',
            id: 123
        }
    }
}
```



При создании конференции узел публикует сообщение в `Network news` с названием,
описанием и правилами (если они заданы).
