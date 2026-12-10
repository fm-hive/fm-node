# SERVICE
Сервисные сообщения
Например, ACK пакетов.

```
client => node
{
    request: 'service',
    messages: [{type: 'ack'}, {type: 'pubkey'}, {..}]
}

<=
[{ответ}, {ответ}, {ответ}]
```

## ACK

```
{
    request: 'service',
    messages: [{
	type: 'ack',
	packet_nonce: "...",
   }]
}

```

## PUBKEY запрос публичного ключа для адреса: 

```
pubkey: 
client2 => node2
{
    request: 'service',
    messages: [{
	type: 'pubkey',
	address: ':0:1:22',
	requestor_pubkey: '...key',
	requestor_kem_key: '...ML-KEM-768 key (optional)',
   }]
}
<=
OK
```

Запрос для ключа `:0:1:22` узел отправляет узлу `:0:1:0`. Межнодовый запрос
содержит `requestor_address` (адрес клиента, запросившего ключ) и
`requestor_pubkey`:

```
node2 => node1
{
    request: 'send_receive',
    messages: [{
        type: 'pubkey',
        data: {
            type: 'pubkey',
            address: ':0:1:22',
            requestor_address: ':0:2:11',
            requestor_pubkey: '...key',
            requestor_kem_key: '...ML-KEM-768 key (optional)',
        }
    }]
}
```

Узел-владелец ключа отвечает **тому узлу, от которого пришёл запрос**, а не
ищет адрес запросившего в нодлисте (в дереве ответчик может не знать
downlink-узел как запись `nodes`). Ответ содержит исходного запросившего,
поэтому узел-инициатор может доставить ключ своему клиенту:

```
node1 => node2
{
    request: 'send_receive',
    messages: [{
        type: 'pubkey',
        data: {
            action: 'response',
            address: ':0:1:22',
            sign_public_key: '...key',
            kem_public_key: '...ML-KEM-768 key (optional)',
            key_thumbprint: '...',
            requestor_address: ':0:2:11',
            requestor_pubkey: '...key',
            requestor_kem_key: '...ML-KEM-768 key (optional)',
        }
    }]
}
```

node2 кэширует ключ в `pubkey_cache` и кладёт клиенту `:0:2:11` netmail с
`pubkey_response`; клиент сохраняет ключ локально (fm-app: localStorage,
fmclient: таблица `pubkeys`). Если ключа нет и в кэше узла-владельца, узел
может переслать `pubkey_request` netmail самому пользователю: тогда решение
отправлять ключ принимает его клиент (`allow_pubkey_requests`).

## PUBKEYS broadcast

Чтобы ключи новых пользователей не терялись при relay echomail, узел
анонсирует их node-signed broadcast'ом `PUBKEYS`:

```
{
    type: 'broadcast',
    broadcast_type: 'PUBKEYS',
    nonce: '...',
    users: [
        { address: ':0:1:22', sign_public_key: '...', kem_public_key: '...', key_thumbprint: '...' }
    ]
}
```

- Broadcast отправляется при регистрации пользователя, при старте узла и
  адресно новому узлу после HELLO.
- Получатель проверяет, что адрес принадлежит узлу-отправителю
  (`nodeAddressOf(address) == sender`), валидирует ключ и отпечаток, кэширует
  его и пересылает broadcast дальше по сети (multi-hop, nonce-дедуп).
- Ключ, пришедший в broadcast, доступен для проверки relay-сообщений до
  первого echomail нового пользователя.
- Если сообщение всё же пришло от неизвестного подписанта (например, от
  старого пира без PUBKEYS), узел best-effort запрашивает ключ у узла, который
  это сообщение relay-ил; ключ появится для следующих сообщений. Текущее
  сообщение при этом может быть потеряно — основной путь PUBKEYS такого не
  допускает.

Узел хранит публичные Ed25519 ключи пользователей в `pubkey_cache`, а ML-KEM-768
ключи — в `kem_keys` (миграция 046); `allow_pubkey_requests` управляет
автоматической выдачей ключа другим узлам. Новые клиенты передают
`requestor_kem_key` в запросе и получают `kem_public_key` в ответе, поэтому
netmail между ними шифруется гибридным JWE v2; при отсутствии ML-KEM ключа
используется совместимый JWE v1. Для клиента `fmclient pubkey list` показывает
локально сохранённые ключи.
