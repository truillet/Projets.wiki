# Une station météo low-cost
(en cours de rédaction) 

Nous allons ici voir la réalisation d'uns station météo utilisant un arduino (nodeMCU ici), le réseau wifi domestique pour émettre des données avec le protocole [MQTT](http://mqtt.org) et processing pour deux applications : une application desktop et une application android (avec le mode android de processing)

## Le matériel
* Un capteur DHT 22 (2,60 € environ) <img src="https://github.com/truillet/Projets/blob/master/images/DHT22.jpg" width=150>
* Un nodeMCU (7,50 € environ) <img src="https://github.com/truillet/Projets/blob/master/images/nodeMCU.jpg" width=150>
* Une batterie externe (14,00 € environ pour [celle-ci](https://www.amazon.fr/gp/product/B01CU1EC6Y/ref=oh_aui_detailpage_o04_s00?ie=UTF8&psc=1)) ou une prise usb 

## Le logiciel

### MQTT
Pour cette présentation, nous utiliserons le brocker du site [shiftr.io](https://shiftr.io//try) mais l'usage d'un broker interne (par exemple en utilisant mosquitto) est plus que conseillé.

### arduino
Le code arduino se décompose en 3 parties :
* l'accès au réseau wifi en DHCP
* la connexion au bus MQTT (et la reconnexion éventuelle)
* l'émission de données sur le bus MQTT

### processing
