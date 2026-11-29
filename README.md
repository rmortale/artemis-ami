# Create an AMI to run Apache Artemis Broker

* Launch Amazon Linux AMI
* ssh into it
* sudo yum update -y
* sudo yum install -y java-21-amazon-corretto
* Download latest artemis version with
```bash
  curl -L https://archive.apache.org/dist/artemis/artemis/2.57.0/apache-artemis-2.57.0-bin.tar.gz -o artemis.tar.gz
```
* tar xzf artemis.tar.gz
* cd apache-artemis-...
* bin/artemis create ../instance
* create service with:

```bash
cat << 'SERVICE' | sudo tee /etc/systemd/system/artemis.service
[Unit]
Description=Apache ActiveMQ Artemis Broker
After=network.target syslog.target

[Service]
Type=simple
User=ec2-user
Group=ec2-user
WorkingDirectory=/home/ec2-user/instance
EnvironmentFile=-/home/ec2-user/artemis.env
ExecStart=/home/ec2-user/instance/bin/artemis run
Restart=on-failure
RestartSec=10
LimitNOFILE=100000
# Java exits with code 143 on SIGTERM
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
SERVICE
```

* create artemis.env file with content (choose mx according to available memory) Xmx ~ 1/2 RAM and globalMaxSize = 1/2 Xmx.
  eg. 24Gb RAM = 12Gb mx = 6Gb gms or 16Gb mx and 8Gb gms.

```bash
JAVA_ARGS_APPEND="-Xmx1G \
  -XX:+UseG1GC \
  -XX:MaxGCPauseMillis=100 \
  -XX:+ExitOnOutOfMemoryError" 
```

* sudo systemctl daemon-reload
* sudo systemctl enable --now artemis
* remove files not needed like artemis.tar.gz...


