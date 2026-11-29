# Command

Command from user or other process

## MQTT

Topic: `command`

```json
{
  "command": "buzzer_off" | "buzzer_on" | "gate_open" | "gate_close",
  "from": "web_service",
  "timestamp": 1709572232123456789
}
```

## InfluxDB

Table: `command`

```sh
influxdb3 create table \
  --database main \
  --tags command \
  --fields "from:utf8" \
  command

influxdb3 create last_cache \
  --database main \
  --table command \
  --key-columns command \
  commandLastCache
```

## Telegraf

```telegraf.conf
[[inputs.mqtt_consumer]]
  servers = ["tcp://127.0.0.1:1883"]
  username = "username"
  password = "password"

  topics = ["command"]
  topic_tag = ""

  data_format = "json_v2"

  [[inputs.mqtt_consumer.json_v2]]
    measurement_name = "command"

    timestamp_path = "timestamp"
    timestamp_format = "unix_ns"

    [[inputs.mqtt_consumer.json_v2.tag]]
      path = "command"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "from"
      type = "string"
```
