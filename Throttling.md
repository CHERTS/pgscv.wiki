Starting with pgSCV [0.10.0](https://github.com/CHERTS/pgscv/releases/tag/v0.10.0), it has become possible to throttling the interval at which Prometheus data is returned.

When scraping metrics from `/metrics` and `/metrics?target=XXX` endpoints is very frequent, it can create an extra load on the database.
This can happen when we use a cluster version of VictoriaMetrics where different vmagents (from different availability zones) access one pgSCV for data.

If you set the `throttling_interval` parameter (environment variable `PGSCV_THROTTLING_INTERVAL`), any attempt to get metrics from the `/metrics` and `/metrics?target=XXX` endpoints will return an empty result (http code 200), and the connection to the database will not be established.

This way we can guarantee that any metrics collection agent will not be able to get data more often than once every `throttling_interval` seconds.