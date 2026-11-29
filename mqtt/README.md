# MQTT using Eclipse Mosquitto

## Server

### Setup Mosquitto

The following is for EC2 instance running Amazon Linux 2023 for local installation see <https://mosquitto.org/download/>

Copied from <https://aws.plainenglish.io/installing-mosquitto-on-amazon-linux-2023-114956dd79d1>

```sh
sudo su

yum update
yum install -y cmake openssl-devel libxslt
yum groupinstall -y "Development Tools"

git clone https://github.com/DaveGamble/cJSON.git
cd cJSON
cmake . && make && make install
cd .. && sudo rm -r cJSON

useradd -r -U mosquitto

wget https://mosquitto.org/files/source/mosquitto-2.0.21.tar.gz
tar -xvzf mosquitto-2.0.21.tar.gz && sudo rm mosquitto-2.0.21.tar.gz
cd mosquitto-2.0.21
cmake . && make && make install
cd .. && sudo rm -r mosquitto-2.0.21
```

### Config

If no domain name is available, use pre-defined host like `mqtt.server` for the common name in certificate creation.
Also edit the `/etc/hosts` in raspberry pi to point to the EC2 instance IP address.

```txt
# /etc/hosts on raspberry pi or other client
# Change to the EC2 server IP address
1.1.1.1 mqtt.server
```

```sh
# Make sure to stay on root user permission

mkdir /etc/mosquitto
cd /etc/mosquitto

# Create username/password
mosquitto_passwd -c pwfile username
```

SSL/TLS (skip if you have certificate issued for your domain)

Request a new one using [letsencrypt](./letsencrypt.md) or use self-signed certificate

```sh
## Certificate Authority (remember CA password)
mkdir ca_certificates
openssl req -new -x509 -days 30 -extensions v3_ca \
-keyout ca_certificates/ca.key \
-out ca_certificates/ca.crt

## Server Certificate (remember server password)
mkdir certs
openssl genrsa -aes256 -out certs/server.key 2048
openssl req -out server.csr -key certs/server.key -new
openssl x509 -req -in server.csr \
-CA ca_certificates/ca.crt -CAkey ca_certificates/ca.key \
-CAcreateserial -out certs/server.crt -days 15
```

Copy to `mosquitto.conf`

```conf
user mosquitto
per_listener_settings true

listener 8883

cafile /etc/mosquitto/ca_certificates/ca.crt
certfile /etc/mosquitto/certs/server.crt
keyfile /etc/mosquitto/certs/server.key

# enable for client certificate verification (mTLS)
require_certificate false

allow_anonymous false
password_file /etc/mosquitto/pwfile
```

### Start Service

```sh
# Change owner permission to mosquitto user
chown -R mosquitto:mosquitto .

# Use the server password
mosquitto -c mosquitto.conf
```

To set it as system service so it starts automatically on reboot,  
Copy to `/etc/systemd/system/mosquitto.service`

```mosquitto.service
[Unit]
Description=Mosquitto service
Documentation=man:mosquitto(8)
Documentation=man:mosquitto.conf(5)
ConditionPathExists=/etc/mosquitto/mosquitto.conf
Requires=network.target

[Service]
ExecStart=/usr/local/sbin/mosquitto -c /etc/mosquitto/mosquitto.conf
ExecReload=/bin/kill -HUP $MAINPID
User=mosquitto
Restart=on-failure
RestartSec=15

[Install]
WantedBy=multi-user.target
```

And run

```sh
# If you use self-signed certificate,
# Remove PEM passphrase from the key to fix service hanging
openssl rsa -in certs/server.key -out certs/server.key

systemctl enable mosquitto.service
systemctl start mosquitto.service

systemctl status mosquitto.service
```

## Client

### Config

If you want to enable mTLS to verify the client run the following command

```sh
# Copy the ca.crt and ca.key to mosquitto directory
## If generated on ec2 instance (or just cat it and copy)
## The following command may not work because of permission conflict
scp -i key.pem ec2-user@mqtt.server:/etc/mosquitto/ca_certificates/ca.crt ca.crt
scp -i key.pem ec2-user@mqtt.server:/etc/mosquitto/ca_certificates/ca.key ca.key

# Client Certificate (remember client password)
openssl genrsa -aes256 -out client.key 2048
openssl req -out client.csr -key client.key -new
openssl x509 -req -in client.csr \
-CA ca.crt -CAkey ca.key \
-CAcreateserial -out client.crt -days 15
```

Test connection

```sh
# self-signed with mTLS
mosquitto_sub -h mqtt.server -t test -u username -P password \
--cafile ca.crt --cert client.crt --key client.key
mosquitto_pub -m test -h mqtt.server -t test -u username -P password \
--cafile ca.crt --cert client.crt --key client.key

# trusted root CA (no mTLS)
mosquitto_sub -h mqtt.server -p 8883 -t test -u username -P password
mosquitto_pub -m test -h mqtt.server -p 8883 -t test -u username -P password
```
