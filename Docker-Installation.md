# Docker Installation

***
## Requirements
* A MQTT Broker is available
* Docker has been installed
* you need to choose the application you want: `main-latest`, `dev-latest`, or `vX.Y.Z`
## Installation
Create 3 directories :

```
mkdir ~/docker/diematic
mkdir ~/docker/diematic/conf
mkdir ~/docker/diematic/log
```
Copy configuration files Diematic32MQTT.conf and logging.conf into ~/docker/diematic/conf
Adjust parameters into Diematic32MQTT.conf (with docker it's safer to avoid using server name, localhost or 127.0.0.1 IP address)

Launch the application:
```
docker run --name diematic -v ~/docker/diematic/store/conf:/app/conf \
-v ~/docker/diematic/store/log:/app/log \
 ghcr.io/benoit3/diematic_to_mqtt:main-latest
```
## Stop
```
docker stop diematic
```



