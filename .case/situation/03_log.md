```
2026-12-07T09:12:04Z  INFO  orders  GET /orders -> 200 (text/plain)  31 bytes
2026-12-07T09:12:31Z  INFO  orders  GET /orders -> 200 (text/plain)  31 bytes
2026-12-07T09:13:02Z  INFO  orders  GET /orders -> 200 (text/plain)  31 bytes
```

Three calls, three identical answers. The access log line records the status and the media type the
service declared for each response; the byte count is the size of the orders array.
