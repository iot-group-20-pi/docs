# Status

## MQTT

Topic `status`

```json
{
  "device": "device_name",
  "buzzer_on": true,
  "gate_open": false,
  "light_on": true,
  "timestamp": 1709572232123456789
}
```

## InfluxDB

Table: `status`

```sh
influxdb3 create table \
  --database main \
  --tags device \
  --fields "buzzer_on:bool,gate_open:bool,light_on:bool" \
  status

influxdb3 create last_cache \
  --database main \
  --table status \
  --key-columns device \
  statusLastCache
```

## Telegraf

```telegraf.conf
[[inputs.mqtt_consumer]]
  servers = ["tcp://127.0.0.1:1883"]
  username = "username"
  password = "password"

  topics = ["status"]
  topic_tag = ""

  data_format = "json_v2"

  [[inputs.mqtt_consumer.json_v2]]
    measurement_name = "status"

    timestamp_path = "timestamp"
    timestamp_format = "unix_ns"

    [[inputs.mqtt_consumer.json_v2.tag]]
      path = "device"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "buzzer_on"
      type = "bool"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "gate_open"
      type = "bool"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "light_on"
      type = "bool"
```
