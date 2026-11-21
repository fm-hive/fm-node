# CLIENT_SYNCHRONIZE — синхронизация клиентов одного адреса

Один адрес сети могут использовать несколько устройств (браузеров) с одними и теми же ключами.
Входящие сообщения узел отдаёт через очередь `outbound_local`, которая одноразовая: сообщения получает тот клиент, который запросил их первым (и подтверждает их получение), — остальные устройства их уже не увидят.

`client_synchronize` — хранилище именованных, append-only, зашифрованных контейнеров на каждый адрес.

Имена контейнеров: `client_synchronize` (список клиентов),
`outbound_client_<clientID>` (очереди на каждого клиента) и
`refill_client_<clientID>` (одноразовый контейнер для полного refill между
своими клиентами, #387).
Клиенты через него сами обмениваются тем, что получили: узел только хранит записи, отдаёт их по имени и удаляет подтверждённые.
Содержимое записей узел прочитать не может — payload шифруется публичным ключом пользователя.

## Настройка узла

```yaml
node:
  client_synchronize: true               # включить API (env FM_CLIENT_SYNCHRONIZE)
  client_synchronize_cut_tail_days: 7    # сколько дней хранить записи (env FM_CLIENT_SYNCHRONIZE_CUT_TAIL_DAYS)
```

- При выключенной настройке API отвечает `404` (как будто запроса не существует).
- Фоновый процесс раз в 30 секунд удаляет записи контейнеров старше `client_synchronize_cut_tail_days`. Контейнер `client_synchronize` (список клиентов) не чистится никогда.
- В ответе [send_receive](send_receive.md) появляется флаг `client_synchronize: true` — по нему клиент понимает, что фича включена и можно синхронизироваться.

## Доступ и шифрование

- Запрос подписывается ключом пользователя (JWS) и должен содержать подпись текущей политики сети. Адрес берётся из проверенной подписи; поле `address` в конверте игнорируется.
- API доступен только клиентам этого узла: адрес должен принадлежать узлу (быть его точкой), иначе `403`.
- При `append` узел шифрует payload публичным ключом пользователя (`crypto.EncryptForUser`) — прочитать запись может только владелец приватного ключа адреса. Ответ узла также шифруется ключом клиента.
- Размер payload ограничен параметром политики `max_message_size`.
- Клиент может шифровать payload своим ключом до отправки (в веб-клиенте — настройка «Шифровать контейнеры синхронизации на клиенте», включена по умолчанию). Тогда получается двойное шифрование: клиентский слой и слой узла; клиенты читают оба варианта.

## Изоляция

Контейнеры строго привязаны к адресу: адрес берётся только из проверенной JWS-подписи (`kid`), поле `address` в теле запроса игнорируется, и все операции (чтение, добавление, удаление) ограничены этим адресом. Клиент одного адреса не может прочитать или удалить записи другого адреса. Внутри одного адреса контейнеры общие для всех его устройств — это и есть назначение синхронизации; при этом удаление/ACK привязано к имени контейнера, поэтому клиент не может удалить записи чужого контейнера (например, список клиентов) по угаданным id. Допускаются только имена `client_synchronize` и `outbound_client_*`.

## API

Общий вид запроса:

```
=>
{
    request: 'client_synchronize',
    data: {
        action: 'append',                  # append | read | delete
        name: 'outbound_client_<clientID>', # для одиночного append/read/delete
        payload: '<строка>',               # только для одиночного append
        entries: [                         # только для батч-append
            { name: 'outbound_client_<id>', payload: '<строка>' }
        ],
        ids: [42, 43]                      # только для delete
    }
}
```

### append

```
=>
{
    request: 'client_synchronize',
    data: {
        action: 'append',
        name: 'outbound_client_abc',
        payload: '<строка>'
    }
}

<=
{
    request: 'client_synchronize',
    data: {
        id: 42,
        name: 'outbound_client_abc'
    }
}
```

### append (батч)

Батч-форма позволяет разослать операции всем устройствам адреса одним
запросом — клиенту не нужно слать `append` на каждое сообщение и каждого
получателя.

```
=>
{
    request: 'client_synchronize',
    data: {
        action: 'append',
        entries: [
            { name: 'outbound_client_abc', payload: '<строка>' },
            { name: 'outbound_client_def', payload: '<строка>' }
        ]
    }
}

<=
{
    request: 'client_synchronize',
    data: {
        entries: [
            { name: 'outbound_client_abc', id: 42 },
            { name: 'outbound_client_def', id: 43 }
        ]
    }
}
```

За один запрос принимается не более 200 записей; имя каждого контейнера
проверяется так же, как в одиночном append. Пустой `entries` означает, что
клиент прислал одиночную форму (`name` + `payload`).

### read

```
=>
{
    request: 'client_synchronize',
    data: {
        action: 'read',
        name: 'outbound_client_abc'
    }
}

<=
{
    request: 'client_synchronize',
    data: {
        name: 'outbound_client_abc',
        entries: [
            { id: 42, payload: '<строка>', created_at: '2026-09-16T19:31:17Z' }
        ]
    }
}
```

За один запрос узел отдаёт не более 100 записей (в порядке добавления).
Чтение не удаляет записи: клиент подтверждает их через `client_container_ack`
в следующем [send_receive](send_receive.md) (предпочтительно) или отдельным
запросом `delete`.

### Встроенное чтение в send_receive

Чтобы не слать отдельный запрос на чтение каждый цикл опроса, клиент может попросить свои контейнеры прямо в [send_receive](send_receive.md): `client_sync_read: [name | {name, limit}, ...]` в запросе и `client_container_entries` в ответе. `limit` (1..100) позволяет читать bulk-контейнеры (`refill_client_*`) небольшими порциями. Подтверждение прочитанных записей передаётся полем `client_container_ack: [{name, ids}]` в следующем запросе, а запись — полем `client_sync_append: [{name, payload}]` (узел отвечает `client_sync_appended`). Наличие встроенной записи обозначается флагом `client_sync_append_supported: true`; старые узлы его не присылают, и клиент откатывается на отдельный `client_synchronize`. Ограничения те же: только контейнеры синхронизации, не более 100 записей на чтение и 200 на запись, удаление — по адресу из подписи.

### delete (ACK)

```
=>
{
    request: 'client_synchronize',
    data: {
        action: 'delete',
        name: 'outbound_client_abc',
        ids: [42, 43]
    }
}

<=
{
    request: 'client_synchronize',
    data: {
        deleted: 2
    }
}
```

### Ошибки

| Код | Когда |
| --- | --- |
| `404` | `client_synchronize` выключен на узле |
| `400` | нет `data`/`name`/`payload`/`ids`; неизвестный `action`; payload больше `max_message_size`; не прошла проверка JWS или подписи политики |
| `403` | адрес не является точкой этого узла |

## Контейнеры и операции

Узел не интерпретирует содержимое записей: имена контейнеров и формат payload — соглашение клиентов.

- `client_synchronize` — список клиентов адреса. Клиент добавляет себя записью `{op: 'add', client: '<clientID>'}`, при выходе — `{op: 'remove', client: '<clientID>'}`. Текущий список — результат применения записей в порядке добавления (`add` добавляет, `remove` удаляет). Контейнер не чистится по возрасту.
- `outbound_client_<clientID>` — очередь сообщений конкретного клиента.

Операции (payload записи):

| op | Поля | Смысл |
| --- | --- | --- |
| `message` | `message` | сообщение, полученное этим клиентом |
| `sent` | `message` | копия отправленного netmail (папка «Отправленные») |
| `blog`, `blogPost` | `blog` / `post` | блог или запись блога |
| `blogDelete`, `blogPostDelete` | `id` | удаление блога или записи блога |

Правила:

1. `clientID` — случайный UUID, который клиент хранит локально (в веб-клиенте — `fm_client_id` в localStorage). Новое устройство или чистый браузер получает новый ID и регистрируется в списке как отдельный клиент.
2. Клиент читает только свой контейнер `outbound_client_<свой clientID>`; записи для остальных клиентов он только добавляет.
3. Прочитанные записи удаляются (ACK) после обработки — контейнеры не растут.
4. Регистрация идемпотентна: клиент добавляет себя один раз за сессию и только если его ID ещё нет в списке.
5. Когда в списке появляется новый клиент, остальные отправляют ему свою историю — сохранённые netmail и блоги, — чтобы новое устройство не осталось без переписки.
6. Экспорт/импорт резервной копии не переносит `clientID`: восстановленный на другом устройстве клиент регистрируется как новый и получает историю от остальных.

## Администрирование

Посмотреть контейнеры и удалить устаревшие (например, после переустановки
клиента остался старый `outbound_client_<id>`):

```bash
fmadmin show containers :0:1

# dry-run: показать, что будет удалено
fmadmin containers delete :0:1 outbound_client_<id>
fmadmin containers delete :0:1 -all

# удалить
fmadmin containers delete :0:1 outbound_client_<id> -apply
fmadmin containers delete :0:1 -all -apply
```

Удаление затрагивает только указанный адрес. `-all` удаляет только
`outbound_client_*` (устаревшие очереди устройств); контейнер
`client_synchronize` (список клиентов) сохраняется. Его можно удалить
явно:

```bash
fmadmin containers delete :0:1 client_synchronize -apply
```

После этого работающие клиенты добавят себя снова только после перезапуска
приложения/браузера (флаг регистрации хранится в памяти сессии).

## Пример потока

```plantuml
@startuml
title client_synchronize - Синхронизация клиентов одного адреса

participant "Клиент A" as a
participant "Узел" as node
participant "Клиент B" as b

== Регистрация ==
a -> node: send_receive
node --> a: ответ с флагом client_synchronize
a -> node: append {name: "client_synchronize", payload: "{op: add, client: A}"}
b -> node: append {name: "client_synchronize", payload: "{op: add, client: B}"}

== Передача входящего сообщения ==
node -> a: входящее сообщение (outbound_local)
a -> node: append {name: "outbound_client_B", payload: "{op: message, ...}"}
b -> node: read {name: "outbound_client_B"}
node --> b: entries [{id, payload, created_at}]
b -> b: расшифровать и обработать (дубликаты отбрасываются по message_id)
b -> node: delete {name: "outbound_client_B", ids: [id]}

== Новый клиент получает историю ==
b -> node: append {name: "client_synchronize", payload: "{op: add, client: C}"}
a -> node: read {name: "client_synchronize"}
node --> a: entries (в списке появился client: C)
a -> node: append {name: "outbound_client_C", payload: "{op: sent | message | blogPost, ...}"}
@enduml
```

1. Клиенты A и B одного адреса при первом `send_receive` видят флаг `client_synchronize`, регистрируются в списке и читают свои контейнеры (встроенно, флагом `client_sync_read`).
2. Узел доставляет входящее сообщение в очередь `outbound_local`; его забирает, например, клиент A (вместе с ACK).
3. A добавляет запись `{op: 'message', message}` в контейнер `outbound_client_<B>`.
4. B в следующем цикле опроса читает свой контейнер, обрабатывает сообщение (дубликаты отбрасываются по `message_id`) и подтверждает записи запросом `delete`.
5. Так же синхронизируются копии отправленных netmail и изменения блогов; новому клиенту, появившемуся в списке, остальные отправляют накопленную историю.

### Refill между клиентами (#387)

Полное обновление одного устройства с других устройств того же адреса:

1. Requester создаёт контейнер `refill_client_<requesterClientID>` и кладёт
   `refillRequest {requestId, from, container}` в `outbound_client_<id>`
   каждого другого клиента.
2. Ответчик один раз выгружает свою локальную почту в контейнер requester'а
   чанками `refillChunk {requestId, from, index, entries:[{store, message}]}`
   и завершает `refillDone {requestId, from, messages, chunks}`.
3. Requester читает `refill_client_<me>` через `client_sync_read` с
   `{name, limit}` (например, 10 записей за поллинг), импортирует сообщения с
   дедупликацией по `message_id` и подтверждает прочитанные записи через
   `client_container_ack`. После `refillDone` от всех ожидаемых клиентов запрос
   завершается; оставшиеся записи удаляются cleanup-процессом узла.
