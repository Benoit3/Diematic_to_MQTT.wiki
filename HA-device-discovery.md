To have HA automatic discovery working with default parameters you need to set MQTT integration with following values : 
* have birth message topic set to : homeassistant/status
* have birth message payload set to : online
* have birth message retain mode set to : True