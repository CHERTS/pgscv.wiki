When connecting to PostgreSQL, the PgSCV service checks a database instance parameters (version, extensions, etc).

If these parameters are changed during operation (for example, if the PostgreSQL version is updated), PgSCV will not be able to detect this without restarting, and some collectors may stop collecting data.

Enabling the `refresh_service_config_interval` parameter to allows PgSCV to periodically check database instance parameters.

You can also reload the parameters using the `/flush-services-config` endpoint, for example, using curl:

```
curl -sL http://127.0.0.1:9890/flush-services-config
```