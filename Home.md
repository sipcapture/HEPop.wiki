# DEV NOTES
The following notes are only intended for developers and testers!


## HEP
#### Protocols
HEP Protocols are indexed using the following logic:

`hep_proto` + `_` + `protocol_id` + `_` + `transaction_type`
#### Stats
HEP Stats are are indexed as timeseries in InfluxDB
```
SELECT mean("INVITE") AS "mean_INVITE", mean("INVITE:200") AS "mean_INVITE:200", mean("BYE") AS "mean_BYE", mean("BYE:200") AS "mean_BYE:200" FROM "hep"."autogen"."method" WHERE time > :dashboardTime: GROUP BY :interval: FILL(null)
```

## Janus
#### Events
RTC Protocols are indexed as type 1000 and can be JSON searched:
```
SELECT * from hep_proto_1000_default WHERE data_header->>'handle' like '8796940787397620' limit 1;
```
```
SELECT * from hep_proto_1000_default WHERE data_header->>'medium' like 'video' limit 1;
```
```
id | gid |        create_date         |                   protocol_header                   |                                        data_header                                        |                                                                                           raw                                                                                           
----+-----+----------------------------+-----------------------------------------------------+-------------------------------------------------------------------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  1 |   0 | 2018-04-08 13:21:00.647154 | {"address":"5.6.7.8","family":"IPv4","port":57064} | {"type": 32, "handle": 8796940787397620, "medium": "video", "session": "211476467382971"} | {"type":32,"timestamp":1499105775654525,"session_id":"211476467382971","handle_id":8796940787397620,"event":{"media":"video","receiving":true},"@timestamp":"2018-04-08T11:20:58.760Z"}
```
#### Stats
RTC Protocol media statistics are indexed as timeseries in InfluxDB
```
SELECT mean("nacks-sent") AS "mean_nacks-sent", mean("nacks-received") AS "mean_nacks-received" FROM "hep"."autogen"."janus" WHERE time > :dashboardTime: GROUP BY :interval: FILL(null)
```