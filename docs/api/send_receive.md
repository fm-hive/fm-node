# SEND_RECEIVE
Получение и отправка

```
=>
{
    request: 'send_receive',
    messages: [
        {}, {}, {}
    ]
}

<=
[
    {message}, {message}, {message}
]

<=
[
    {packet}, {packet}, {packet}
]


packet: 
{
  packet_nonce: '',
  sender_node: '',   // address of sending node (optional)
  messages: [{}, {}, {}]
}

message: 
{
  type => 'echomail',
  data => {
    echo => 'asdf',
    from => ':1',
    to => ':2',
    timestamp => 1414535735,
    subject => 'text',
    body => 'text',
    sender_name => 'Ivan Petrov',   # optional
    tagline => 'Иван',            # optional, user tagline (#309)
    tearline => 'fm-app v1.2.3 :0:1', # optional, client tearline (#311)
    attachments => []
  }
},

{
  type => 'netmail',
  data => {
    from => ':0', # need to check?
    to => ':2',
    timestamp => 1414535735,
    subject => 'text',
    body => 'text',
    sender_name => 'Ivan Petrov',   # optional
    tagline => 'Иван',            # optional, user tagline (#309)
    tearline => 'fm-app v1.2.3 :0:1', # optional, client tearline (#311)
    attachments => []
  }
}

{
  type: 'pubkey',
  data => {
    from: ':0:1:22',
    to: ':0:2:11',
    address: ':0:1:22',
    requestor_pubkey: '...key',
    requestor_kem_key: '...ML-KEM-768 key (optional)',
    pubkey: '....'
  }
}
```

В ответе также приходит флаг `client_synchronize` (`true`, если на узле включена синхронизация нескольких клиентов одного адреса — см. [client_synchronize](client_synchronize.md)).

При включённой синхронизации клиент может встроить чтение своих контейнеров в этот же запрос, чтобы не слать отдельные запросы:

```
=>
{
    request: 'send_receive',
    data: {
        client_sync_read: [
            'client_synchronize',
            'outbound_client_<clientID>',
            { name: 'refill_client_<clientID>', limit: 10 }
        ]
    }
}

<=
{
    request: 'send_receive',
    data: {
        client_synchronize: true,
        client_container_entries: [
            { name: 'client_synchronize', entries: [{ id: 1, payload: '<строка>', created_at: '...' }] },
            { name: 'outbound_client_<clientID>', entries: [] }
        ]
    }
}
```

Подтверждение прочитанных записей (ACK) тоже можно встроить в следующий `send_receive`:

```
{
    request: 'send_receive',
    data: {
        client_container_ack: [
            { name: 'outbound_client_<clientID>', ids: [1, 2] }
        ]
    }
}
```

Запись операций в контейнеры других устройств также можно встроить в
`send_receive` — тогда один цикл опроса не делает отдельных запросов
`client_synchronize`:

```
=>
{
    request: 'send_receive',
    data: {
        client_sync_read: [
            'client_synchronize',
            'outbound_client_<clientID>',
            { name: 'refill_client_<clientID>', limit: 10 }
        ],
        client_container_ack: [
            { name: 'outbound_client_<clientID>', ids: [1, 2] }
        ],
        client_sync_append: [
            { name: 'outbound_client_<otherID>', payload: '<строка>' }
        ]
    }
}

<=
{
    request: 'send_receive',
    data: {
        client_synchronize: true,
        client_sync_append_supported: true,
        client_sync_appended: [
            { name: 'outbound_client_<otherID>', id: 42 }
        ]
    }
}
```

`client_sync_append_supported: true` means the node can store embedded appends;
клиент должен проверить этот флаг и при его отсутствии использовать отдельный
`client_synchronize` (совместимость со старыми узлами). Записи обрабатываются
после чтения контейнеров, поэтому клиент не получит в том же ответе операции,
которые только что отправил сам. За один запрос принимается не более 200
записей; лимит размера payload тот же, что у обычного append.

Элемент `client_sync_read` может быть строкой (лимит 100) или объектом
`{name, limit}` — лимит 1..100 нужен для больших `refill_client_*` контейнеров.
Читаются только контейнеры синхронизации (`client_synchronize`,
`outbound_client_*` и `refill_client_*`); удаление ограничено адресом из подписи.

```plantuml
@startuml
title Процесс с подтверждением пакетов (ACK)

participant "Узел 1" as node1
participant "Узел 2" as node2

== Первое взаимодействие ==

node2 -> node1: Сообщение 1
note right of node2: Хранит "жду ACK" #1

node2 -> node1: Сообщение 2
note right of node2: Хранит "жду ACK" #2

node2 -> node1: Сообщение 3
note right of node2: Хранит "жду ACK" #3

... Пауза ...

== Второе взаимодействие ==

node1 -> node2: Запрос с ACK [1,2]
note left of node1: Подтверждает получение 1,2

node2 -> node2: Удаляет сообщения 1,2
note right of node2: Остается только #3 "жду ACK"

node2 --> node1: Ответ на запрос

... Третье взаимодействие ...

node1 -> node2: Новый запрос с ACK [3]
note left of node1: Подтверждает получение 3

node2 -> node2: Удаляет сообщение 3
note right of node2: Все сообщения подтверждены

node2 --> node1: Ответ на запрос

@enduml
```
