# Sensor Schema

Sensor readings that may prove useful later.

| Data            | Unit                                               | Type  |
| --------------- | -------------------------------------------------- | ----- |
| Temperature     | Celcius                                            | float |
| Humidity        | %                                                  | float |
| Air pressure    | Hectopascal                                        | float |
| Light Intensity | Lux (if conversion from photoresistor is reliable) | float |

## MQTT

Topic: `sensors`

```json
{
  "device": "device_name",
  "temp_dht11": 33.5,
  "temp_bmp180": 32.5,
  "humidity": 45.2,
  "pressure": 1013,
  "light": 250.2,
  "led_on": False,
  "timestamp": 1709572232123456789
}
```

## InfluxDB

Table: `sensors`

```sh
influxdb3 create table \
  --database main \
  --tags device \
  --fields "temp_dht11:float64,temp_bmp180:float64,humidity:float64,pressure:float64,light:float64,led_on:bool" \
  sensors

influxdb3 create last_cache \
  --database main \
  --table sensors \
  --key-columns device \
  sensorsLastCache
```

Retrieve the latest value

```sh
curl "http://localhost:8181/api/v3/query_sql" \
  --header "Authorization: Bearer INFLUX_TOKEN" \
  --json "{\"db\": \"main\", \"q\": \"SELECT * FROM last_cache('sensors', 'sensorsLastCache')\"}"
```

```js
const response = await fetch(`http://localhost:8181/api/v3/query_sql`, {
  headers: {
    Authorization: `Bearer API_TOKEN`,
    "Content-Type": "application/json",
  },
  method: "POST",
  body: JSON.stringify({
    db: "main",
    q: "SELECT * FROM last_cache('sensors', 'sensorsLastCache')",
    format: "json",
  }),
});
console.log(await response.json());
```

## Telegraf

```telegraf.conf
[[inputs.mqtt_consumer]]
  servers = ["tcp://127.0.0.1:1883"]
  username = "username"
  password = "password"

  topics = ["sensors"]
  topic_tag = ""

  data_format = "json_v2"

  [[inputs.mqtt_consumer.json_v2]]
    measurement_name = "sensors"

    timestamp_path = "timestamp"
    timestamp_format = "unix_ns"

    [[inputs.mqtt_consumer.json_v2.tag]]
      path = "device"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "temp_dht11"
      type = "float"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "temp_bmp180"
      type = "float"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "humidity"
      type = "float"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "pressure"
      type = "float"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "light"
      type = "float"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "led_on"
      type = "bool"
```
