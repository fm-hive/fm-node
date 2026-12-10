# RECOVER — восстановление связи узлами

## Обзор

Протокол recover позволяет клиентам не терять связь с сетью при смене IP-адреса их узла. 
Клиент может подключиться к любому узлу сети, реализующему сервис `recover`, и через 
экстренную ЭГ (Emergency echo) дождаться появления своего узла с новым адресом.

## Участники

- Узел — узел, сменивший IP-адрес (пропал из сети)
- Recover-узел — узел, готовый принимать клиентов других узлов 
  (должен иметь настройку `node.recover_enabled: true`)
- Клиент — пользователь, потерявший связь со своим узлом

## Открытые ноды

Узел с `node.open_node: true` публично доступен для новых подключений:

- в HELLO передаётся `open_node: true`; URL и transport path включаются даже при
  `hello_url_off: true` (иначе ноду нельзя найти);
- recovery-узел принимает HELLO от **неизвестной** открытой ноды
  trust-on-first-use: проверяются `address == sender_address`,
  `sign_public_key` и совпадение его thumbprint с `kid` JWS; создаётся запись
  `nodes` с `is_open_node = 1`;
- после обнаружения recovery-узел запрашивает у открытой ноды PUBKEYS
  (`pubkey action:"sync"`), чтобы получить ключи её пользователей;
- recovery-узел публикует в Emergency echo сообщение `recover/open_nodes` со
  списком открытых нод: address, URL, node key, admin address и admin key.
  Список обновляется при изменении набора/ключей и доставляется новому
  recover-клиенту при регистрации.

Закрытые неизвестные HELLO по-прежнему игнорируются. Открытая нода — это
осознанно публичная точка входа, поэтому её URL и ключ не считаются секретом.

## HELLO broadcast

Узел при старте (и при смене адреса) посылает широковещательное сообщение HELLO.

```
type: 'broadcast',
data: {
    broadcast_type: 'HELLO',
    address: ':0:0',              # адрес узла
    url: 'https://node.example.com/api',  # публичный URL (см. hello_url_off)
    protocol: 'http',             # транспорт: http/files
    services: ['recover'],        # опционально: флаг recover-узла
    open_node: true,              # узел открыт для новых подключений
    sign_public_key: '...',       # Ed25519 ключ ноды (base64)
    kem_public_key: '...',        # ML-KEM-768 ключ ноды (base64, опционально)
    nonce: 'a1b2c3d4...'         # уникальный идентификатор для dedup
}
```

Два параметра конфигурации ноды управляют HELLO:

- `hello_url_off` (по умолчанию **true**) — не показывать `url` и
  `protocol_value` в HELLO. Принимающий узел в этом случае **не стирает**
  уже известный URL, а обновляет только `last_seen`/`is_recover_node`/ключ.
  URL всё ещё можно передать вручную: `fmadmin send hello -url …`;
- `start_hello_off` (по умолчанию false) — не отправлять HELLO при старте.
  Ручная команда `fmadmin send hello` при этом работает;
- `open_node` (по умолчанию false) — открытая нода: HELLO содержит
  `open_node: true` и всегда раскрывает URL.

### Обработка HELLO на принимающем узле

1. Извлекается `address`, `url`, `services` из broadcast data
2. Поиск узла в БД по `address`:
   - Если найден — обновляется `url` (только если он передан), `protocol` и
     `is_recover_node` (если `services` содержит `"recover"`, флаг ставится в
     `true`); пустой URL никогда не затирает известный
   - Если не найден — сообщение игнорируется
3. Копия HELLO постится как control-сообщение в **Emergency echo**
4. HELLO форвардится дальше всем пирам (через `queueBroadcastForOutbound`);
5. если узел открытый и recovery включён, публикуется обновлённый список
   `recover/open_nodes` в Emergency.

### Emergency echo

Экстренная ЭГ, в которую копируются HELLO-сообщения. 
Имя берётся из `special_echogroups.emergency` (параметр политики), 
по умолчанию — `"Emergency"`.

Emergency echo создаётся автоматически при первой необходимости 
(при получении HELLO или при обращении к recover endpoint).

## Recover-регистрация клиента

Когда клиент теряет связь со своим узлом, он может подключиться к любому 
recover-узлу и отправить запрос `recover`.

### Запрос

```
=>
{
    type: 'control',
    data: {
        request: 'recover',
        data: {
            address: ':0:1',        # адрес клиента в сети
            jws: '...'              # JWS подпись {address, node_address} 
        }                           # ключом клиента
    }
}
```

Клиент подписывает JSON `{"address": ":0:1", "node_address": ":0:1:0"}` 
своим Ed25519 ключом. `kid` в JWS header — это thumbprint ключа клиента.

### Обработка на recover-узле

1. Проверка `config.RecoverEnabled` (если false — отказ)
2. `ExtractKidFromJWS` → `GetUserByThumbprint(kid)`; если пользователя нет —
   ключ из `pubkey_cache` (PUBKEYS) или необязательного поля `pubkey` запроса
3. Проверка `user.Address == address`; при необходимости создаётся локальная
   запись `users` с `IsRecoverClient=true`, `Approved=true`
4. `VerifyJWS(jws, sign_public_key)` — верификация подписи
5. Проверка payload: `address` + `node_address` (должен совпадать с адресом recover-узла)
6. Установка `user.IsRecoverClient = true` (флаг не сбрасывается, пока клиент
   работает через recovery-узел; сброс происходит только на его домашнем узле)
7. Подписка пользователя на Emergency echo
8. Ответ:

```
<=
{
    type: 'control',
    data: {
        request: 'recover',
        data: {
            status: 'ok',
            emergency_echo: 'Emergency',
            echoes: ['Emergency']
        }
    }
}
```

### Voucher через открытую ноду

Если сеть использует ваучеры, recover-клиент может отправить netmail админу
открытой ноды (адрес и ключ есть в `recover/open_nodes`) с запросом ваучера.
Админ создаёт ваучер существующим API/UI и отвечает netmail-ссылкой
`https://node/app?pubkey=...&voucher=...`. Backend маршрутизирует оба письма;
автоматическая выдача ваучера не выполняется.

Netmail от recover-клиента содержит `seen_by` recovery-узла; каждый узел на
пути записывает маршрут до домашнего узла клиента через recovery-узел. Ответ
админа идёт по этому маршруту, а recovery-узел доставляет его локальному
recover-клиенту в `outbound_local`.

### Ограничения recover-клиента

После регистрации клиент имеет доступ **только** к emergency ЭГ:

- echoes — список ЭГ возвращает только Emergency
- echomail — разрешена отправка только в Emergency
- все остальные протоколы и апи запрещены

## Возвращение на свой узел

Когда узел клиента снова появляется в сети и посылает HELLO:

1. HELLO копируется в Emergency echo на recover-узле
2. Клиент видит HELLO от своего узла с новым URL
3. Клиент подключается к своему узлу по новому URL
4. При успешной аутентификации через JWS (любой API-запрос с JWS клиента)
   флаг `IsRecoverClient` автоматически сбрасывается в `false`

Если узел клиента был полностью переустановлен (данные потеряны), 
клиент может пройти обычную регистрацию `policy` заново — 
попасть в группу новичков и пройти аппрув администратора.

## HELLO broadcast при старте узла

При запуске сервер посылает HELLO broadcast через 2 секунды после старта 
(в фоновой горутине). Если `RecoverEnabled` — в `services` добавляется `"recover"`.

Узлы могут обновлять HELLO при изменении URL (в текущей реализации 
HELLO шлётся только при старте).

## API endpoints

### `request: "recover"`

Регистрация клиента на recover-узле.

| Параметр | Тип | Обязательный | Описание |
|----------|-----|-------------|----------|
| `address` | string | да | Адрес клиента в сети (например, `:0:1`) |
| `jws` | string | да | JWS подпись `{"address","node_address"}` ключом клиента |

Ответ: `{"status":"ok","emergency_echo":"Emergency","echoes":["Emergency"]}`

### `request: "nodes"`

Возвращает список узлов с полями `address`, `url`, `is_recover_node`, `last_seen`, `sign_public_key`, `kem_public_key` (ML-KEM-768) и (для админов) списком клиентов с их ключами.

## Конфигурация

```yaml
node:
  recover_enabled: true   # включить поддержку recover-клиентов
```

## Политика (special_echogroups)

```json
{
    "special_echogroups": {
        "emergency": "Emergency",
    }
}
```

Если параметр `emergency` не задан, используется значение по умолчанию `"Emergency"`.
