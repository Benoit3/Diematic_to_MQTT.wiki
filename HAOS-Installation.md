# HASSOS Installation

Diematic32MQTT is still not packaged as an HASSOS addon. If you want to use it under HASSOS a workaround has been defined [Home Assistant forum](https://community.home-assistant.io/t/de-dietrich-diematic-modbus-to-mqtt-interface/363086/32) :

You have to install the following addon in order to have terminal:
[hassio-addons/addon-ssh: SSH & Web Terminal](https://github.com/hassio-addons/addon-ssh)

You can also install samba share to get access to Hassos file system from your computer:
[addons/samba at master · home-assistant/addons  master/samba](https://github.com/home-assistant/addons/tree/master/samba)

Then standard procedure by installing the script to the directory of your choice e.g addons/Diematic32MQTT and configure the conf file.
Then on terminal, browse to that directory :

cd addons/Diematic32MQTT

Install pytz package:

sudo pip3 install pytz

Install paho MQTT client:

sudo pip3 install paho-mqtt

Then run Benoit’s script

python3 Diematic32MQTT.py

Message on terminal: Connected to MQTT broker