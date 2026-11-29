# Database

## InfluxDB Setup

The following installation is for EC2 instance running Amazon Linux 2023 for local installation see <https://docs.influxdata.com/influxdb3/core/install>

Copied from <https://medium.com/brightergy-engineering/install-and-configure-influxdb-on-amazon-linux-b0c82b38ba2c>

```sh
# Install
curl --silent --location -O https://repos.influxdata.com/influxdata-archive.key
test -d /usr/share/influxdata-archive-keyring/keyrings || sudo mkdir -p /usr/share/influxdata-archive-keyring/keyrings
gpg --show-keys --with-fingerprint --with-colons ./influxdata-archive.key 2>&1 \
| grep -q '^fpr::*24C975CBA61A024EE1B631787C3D57159FC2F927:$' \
&& sudo cp ./influxdata-archive.key /usr/share/influxdata-archive-keyring/keyrings/influxdata-archive.asc \
&& cat <<EOF | sudo tee /etc/yum.repos.d/influxdata.repo
[influxdata]
name = InfluxData Repository - Stable
baseurl = https://repos.influxdata.com/stable/\$basearch/main
enabled = 1
gpgcheck = 1
gpgkey = file:///usr/share/influxdata-archive-keyring/keyrings/influxdata-archive.asc
EOF
sudo yum install influxdb3-core

# Check status
sudo systemctl status influxdb3-core
```

Mount database volume

```sh
# Run only on the first time of volume use
mkfs.ext4 /dev/sdb
mkdir -p /var/lib/influxdb3/{data,wal}
mount /dev/sdb /var/lib/influxdb3/data
```

Edit configuration at `/etc/influxdb3/influxdb3-core.conf`

```influxdb3-core.conf
node-id="primary-node"
object-store="file"
data-dir="/var/lib/influxdb3/data"

http-bind="0.0.0.0:8181"

plugin-dir="/var/lib/influxdb3/plugins"
```

Restart the service

```sh
sudo systemctl restart influxdb3-core.service
```

Create admin token for later use

```sh
influxdb3 create token --admin --offline --output-file /etc/influxdb3/influx-token.json
```

### Expose database (if you want to)

Add TLS config

```influxdb3-core.conf
tls-cert="/etc/influxdb3/ca.crt"
tls-key="/etc/influxdb3/ca.key"
admin-token-file="/etc/influxdb3/influx-token.json"
```

```sh
sudo systemctl restart influxdb3-core.service
```

## Telegraf

The following installation is for EC2 instance running Amazon Linux 2023 for local installation see <https://docs.influxdata.com/telegraf/v1/install>

```sh
cat <<EOF | sudo tee /etc/yum.repos.d/influxdata.repo
[influxdata]
name = InfluxData Repository - Stable
baseurl = https://repos.influxdata.com/stable/\$basearch/main
enabled = 1
gpgcheck = 1
gpgkey = https://repos.influxdata.com/influxdata-archive.key
EOF

sudo yum install telegraf

telegraf version
systemctl status telegraf
```

Copy to `/etc/telegraf/telegraf.conf` (also change the MQTT broker and influxDB URI)

```telegraf.conf
[agent]
  interval = "10s"
  round_interval = true

  metric_batch_size = 1000
  metric_buffer_limit = 1000
  collection_jitter = "0s"

  flush_interval = "3s"
  flush_jitter = "0s"

  precision = "0us"

  skip_processors_after_aggregators = true
  omit_hostname = true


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
    timestamp_format = "RFC3339Nano"

    [[inputs.mqtt_consumer.json_v2.tag]]
      path = "device"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "temp"
      type = "float"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "humidity"
      type = "float"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "pressure"
      type = "uint"

    [[inputs.mqtt_consumer.json_v2.field]]
      path = "light"
      type = "float"


[[outputs.influxdb_v3]]
  urls = ["http://127.0.0.1:8181"]
  token= "API_TOKEN"
  database = "main"
```

Restart service

```sh
sudo systemctl restart telegraf.service
```
