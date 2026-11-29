# Sensor Schema

Sensor readings that may prove useful later.

| Data            | Unit                                               | Type  |
| --------------- | -------------------------------------------------- | ----- |
| Temperature     | Celcius                                            | float |
| Humidity        | %                                                  | float |
| Air pressure    | Hectopascal                                        | int   |
| Light Intensity | Lux (if conversion from photoresistor is reliable) | float |

MQTT topic `sensors`

```json
{
  "device": "device_name",
  "temp": 33.5,
  "humidity": 45.2,
  "pressure": 1013,
  "light": 250,
  "timestamp": "2006-01-02T15:04:05.999999999Z07:00"
}
```

Create a table and cache for the latest value in influxDB

```sh
influxdb3 create table \
  --database main \
  --tags device \
  --fields "temp:float64,humidity:float64,pressure:uint64,light:float64" \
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
