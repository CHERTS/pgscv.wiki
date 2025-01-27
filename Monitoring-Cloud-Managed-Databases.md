Starting with pgSCV [0.10.0](https://github.com/CHERTS/pgscv/releases/tag/v0.10.0), it has become possible to discovery and monitoring Cloud Managed Databases.

Currently supported Cloud:
 - [Yandex Managed Service for PostgreSQL](https://yandex.cloud/ru/docs/managed-postgresql/)

### Yandex Managed Service for PostgreSQL

To automatically detect Yandex Managed Service for PostgreSQL clusters, you need to [create a service account](https://yandex.cloud/docs/iam/operations/sa/create) and [create an authorized key](https://yandex.cloud/docs/iam/operations/authorized-key/create) in json format, save it to a file, for example `/etc/pgscv_yandex.json`:
```
{
    "key": {
        "createdAt": "2018-10-30T15:55:00+00:00",
        "description": "",
        "id": "lfkoe35hsk58********",
        "keyAlgorithm": "RSA_2048",
        "publicKey": "-----BEGIN PUBLIC KEY-----\n...\n-----END PUBLIC KEY-----\n",
        "serviceAccountId": "ajepg0mjt06s********"
    },
    "privateKey": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
}
```

Next you need to edit the pgSCV configuration, for example `/etc/pgscv.yaml`:
```
listen_address: 0.0.0.0:9890
skip_conn_error_mode: false
conn_timeout: 3
discovery:
  yandex_mdb:
    type: yandex-mdb
    config:
      - authorized_key: /etc/pgscv_yandex.json
        folder_id: "ZZZZZZ"
        user: "postgres_exporter"
        password: "YYYYYY"
        #password_from_env: DB_PASSWORD
        refresh_interval: 5
        clusters:
          - name: ".*"
            db:
            exclude_name:
            exclude_db:
```

You must specify in `folder_id` the identifier of the folder in which pgSCV will search for the PostgreSQL cluster, and also specify the login (`user`) and password (`password`) of the PostgreSQL user who has rights for monitoring. 
You can specify the password via the environment variable specified in the `password_from_env` parameter (in this case, remove password from the `password` parameter).