# POLICY
Протокол `policy` являет собой двухфазную процедуру регистрации, первая фаза - запрос `правил сети` (policy), вторая фаза - пользователь принимает `правила`, подписывая их своим ключом, в ответ получая адрес сети. [Подключение](../connect.md).

Обе фазы могут (и по умолчанию должны) передаваться зашифрованными в `jwe` ключом ноды. Публичный ключ ноды клиент получает из QR-приглашения ([voucher](voucher.md)) или из кэша; в фазе 1 клиент передаёт свой публичный ключ (`pubkey`) и, если умеет, ML-KEM ключ (`kem_pubkey`), чтобы нода зашифровала ответ. С `kem_pubkey` ответ и последующие сообщения используют гибридное JWE v2; без него — совместимый JWE v1. Подписанный payload политики содержит `kem_public_key` ноды, поэтому клиент получает постквантовый ключ ноды, даже если его не было в приглашении.

```
=>
{
    request: 'policy',
    data: {
      pubkey: '$point_pkey',          // опционально; ответ будет зашифрован для клиента
      kem_pubkey: '$point_kem_pkey'   // опционально; включает гибридное JWE v2
    }
}

<=
  {
    request: 'policy',
    policy: 'JWS({ id => '', policy => '', data => '', kem_public_key => '' }, $node_pkey)',
    sig_pkey: '$node_pkey',
    kem_pkey: '$node_kem_pkey'        // ML-KEM-768 ноды (base64)
  }
  // или jwe(JWS(...)) когда клиент передал pubkey

=>
  {
    request: 'policy',
    policy: 'JWS({ id => '', policy => '', data => ''}, $point_pkey)',
    sig_pkey: '$point_pkey',
    kem_pubkey: '$point_kem_pkey',    // ML-KEM-768 клиента (base64)
    name: '$point_name',
    voucher: '$voucher_code'          // опционально, см. voucher
  }

<=
'$point_address'   // ответ зашифрован ключом клиента (jwe)
```

## Закрытый policy flow

Закрытый policy flow — параметр **политики сети** `encrypted_policy_flow` (по умолчанию `true`), а не настройка конфига: он един для всей сети и меняется через [change_policy](../proto/change_policy.md). При включённом параметре нода скрывает API от любого запроса, не зашифрованного её ключом: отвечает `502 Bad Gateway` с HTML-страницей ошибки www-сервера, стоящего перед нодой (как будто бэкенд недоступен). Это касается и клиентских, и межузловых запросов — узлы шифруют пакеты ключом ноды-получателя.

Клиент получает публичный ключ ноды из QR-приглашения ([voucher](voucher.md)) и кэширует его; без ключа нода недоступна, поэтому первое подключение к закрытой сети возможно только по приглашению.

При старте нода пробует получить страницу ошибки www-сервера, запрашивая несуществующий путь у `node.camouflage_url` (например `https://fm.example.com`), и запоминает её текст и заголовки `Server`/`Content-Type`. URL обязан быть абсолютным — относительное значение (например `/`) отклоняется с предупреждением в логе, и используется встроенная страница. Если www-сервер недоступен или URL не задан, тоже используется встроенная стандартная страница nginx.

```yaml
node:
  camouflage_url: "https://fm.example.com"
  camouflage_skip_tls_verify: false
```

## Ваучеры

Если в сети включены ваучеры (`voucher_enable`, по умолчанию `true`), новый пользователь может зарегистрироваться только по ваучеру: запрос фазы 2 без валидного `voucher` отклоняется той же маскировкой `502 Bad Gateway`, что и закрытый flow (нода не показывает, что ждёт приглашение). Существующие пользователи переподписывают политику без ваучера, а самый первый пользователь пустой ноды (администратор) регистрируется без ваучера — иначе ноду нечем инициализировать.

Если в запросе фазы 2 передан `voucher` (код приглашения), нода проверяет его: тип, срок действия, одноразовость и подпись выдавшего. Ваучеры бывают подписаны пользователем (кнопка «Послать ваучер» в клиенте) или нодой (`fmadmin create voucher`). При `voucher_autologin: true` пользователь получает аппрув автоматически. Подробнее: [voucher](voucher.md).

Когда регистрируется новый пользователь, нода публикует сообщение в конференции Network news; если использовался ваучер, в сообщении указывается, кто его выдал (нода-администратор или адрес и имя пользователя).

```plantuml
@startuml
actor User
participant FM
database DB

User -> FM: policy(data)
activate FM

alt data has pkey and policy (second phase)
FM -> FM: check_signature(policy, pkey)
activate FM
alt signature is valid
FM -> DB: select policy by id from decoded_jwt
activate DB
DB --> FM: policy
deactivate DB
alt policy exists and policy text matches
alt data has voucher
FM -> DB: select voucher by code
activate DB
DB --> FM: voucher
deactivate DB
FM -> FM: check_voucher(type, expiry, used, signature)
end
FM -> FM: generate thumbprint from pkey
FM -> DB: select nodes by thumbprint
activate DB
DB --> FM: node
deactivate DB
alt node exists
FM --> User: return node address
else
FM -> DB: select last node by point
activate DB
DB --> FM: last node
deactivate DB
FM -> FM: calculate new point and address
FM -> DB: insert new node
activate DB
DB --> FM: new node id
deactivate DB
FM -> DB: insert policy_signature
activate DB
DB --> FM: OK
deactivate DB
alt voucher is valid and voucher_autologin
FM -> DB: update node approved
end
FM --> User: return new address
end
else
FM --> User: die 'you signed wrong policy'
end
else
FM --> User: die 'bad signature or pkey'
end
else (first phase)
FM -> DB: select latest policy
activate DB
DB --> FM: policy
deactivate DB
alt policy exists
FM -> FM: encode policy as JWT with node private key
alt data has pubkey
FM -> FM: encrypt response for point
end
FM --> User: return JWT and node public key
else
FM --> User: die 'no policy'
end
end

deactivate FM
@enduml
```

## net_name

Параметр политики `net_name` задаёт отображаемое имя сети. По умолчанию `FM`.
Его можно изменить обычным изменением политики; имя показывается в тулбаре
fm-app и fm-android.

Требования: непустая строка, не длиннее 64 символов (пробелы по краям
обрезаются). Старые политики без параметра считаются сетью `FM`; миграция
добавляет `net_name` в существующие политики автоматически.

## rate_limit

Параметр политики `rate_limit` задаёт суточные лимиты сообщений на адрес:
`vote`, `echomail`, `reaction`, `netmail`, `poster` (0 = без лимита). Постер
голосования считается только как `poster`. За превышение узел автоматически
публикует наказание в `Network news` (warn → punishment → read-only во всех
эхо-группах → предложение исключения через `Admin council`), см.
[netrules](../netrules.md).
