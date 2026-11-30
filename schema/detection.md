# Status

## MQTT

Topic `detection`

```json
{
  "device": "device_name",
  "timestamp": 1709572232123456789,
  "object": {
    "person": 3,
    "car": 1,
    ...
  }
}
```

## InfluxDB

Table: `detection`

```sh
influxdb3 create table \
  --database main \
  --tags device \
  --fields "person:uint64" \
  detection

influxdb3 create last_cache \
  --database main \
  --table detection \
  --key-columns device \
  detectionLastCache
```

## Telegraf

```telegraf.conf
[[inputs.mqtt_consumer]]
  servers = ["tcp://127.0.0.1:1883"]
  username = "username"
  password = "password"

  topics = ["detection"]
  topic_tag = ""

  data_format = "json_v2"

  [[inputs.mqtt_consumer.json_v2]]
    measurement_name = "detection"

    timestamp_path = "timestamp"
    timestamp_format = "unix_ns"

    [[inputs.mqtt_consumer.json_v2.tag]]
      path = "device"

    [[inputs.mqtt_consumer.json_v2.object]]
      path = "object"
      optional = true
      disable_prepend_keys = true
```
