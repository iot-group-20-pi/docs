# Train Alerts

Alert when a train is passing

## MQTT

Topic `train`

```json
{
  "device": "esp32-1",
  "detected": true,
  "passed": true,
  "timestamp": 1709572232123456789
}
```

## InfluxDB

Table: `train`

```sh
influxdb3 create table \
  --database main \
  --tags device \
  --fields "detected:bool,passed:bool" \
  train

influxdb3 create last_cache \
  --database main \
  --table train \
  --key-columns device \
  trainLastCache
```

## Telegraf

```telegraf.conf
[[inputs.mqtt_consumer]]
  servers = ["tcp://127.0.0.1:1883"]
  username = "username"
  password = "password"

  topics = ["alerts/train"]
  topic_tag = ""

  data_format = "json_v2"

  [[inputs.mqtt_consumer.json_v2]]
    measurement_name = "train"

    timestamp_path = "timestamp"
    timestamp_format = "unix_ns"

    [[inputs.mqtt_consumer.json_v2.tag]]
      path = "device"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "detected"
      type = "bool"
      optional = true

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "passed"
      type = "bool"
      optional = true
```
