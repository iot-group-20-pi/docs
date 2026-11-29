# Lets Encrypt

This is for requesting certificate to your domain.

<https://medium.com/@besnikbelegu/enabling-tls-for-mosquitto-using-lets-encrypt-and-certbot-bf10bc863db>

```sh
sudo su

yum install certbot
certbot certonly --manual --preferred-challenges dns -d mqtt.server

mkdir ca_certificates certs
cp /etc/letsencrypt/archive/mqtt.server/fullchain1.pem /etc/mosquitto/ca_certificates/ca.crt
cp /etc/letsencrypt/archive/mqtt.server/cert1.pem /etc/mosquitto/certs/server.crt
cp /etc/letsencrypt/archive/mqtt.server/privkey1.pem /etc/mosquitto/certs/server.key
```
