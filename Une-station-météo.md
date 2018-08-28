# Une station météo low-cost
(en cours de rédaction) 

Nous allons ici voir la réalisation d'uns station météo utilisant un arduino (nodeMCU ici), le réseau wifi domestique pour émettre des données avec le protocole [MQTT](http://mqtt.org) et processing pour deux applications : une application desktop et une application android (avec le mode android de processing)

## Le matériel
Le matériel est composé d'un capteur d'humidité et de température (mais on peut imaginer utiliser d'autres donnés comme la pression atmosphérique), un arduino "wifi" (compatible ESP32) et d'une alimentation. Voici les références utilisées :  
* un capteur DHT 22 (2,60 € environ) <img src="https://github.com/truillet/Projets/blob/master/images/DHT22.jpg" width=150>
* un nodeMCU (7,50 € environ) <img src="https://github.com/truillet/Projets/blob/master/images/nodeMCU.jpg" width=150>
* une batterie externe (14,00 € environ pour [celle-ci](https://www.amazon.fr/gp/product/B01CU1EC6Y/ref=oh_aui_detailpage_o04_s00?ie=UTF8&psc=1)) ou une prise usb 

## Le logiciel

### MQTT
Pour cette présentation, nous utiliserons le brocker du site [shiftr.io](https://shiftr.io//try) mais l'usage d'un broker interne (par exemple en utilisant mosquitto) est plus que conseillé.

### arduino
Le code arduino se décompose en 3 parties :
* l'accès au réseau wifi en DHCP
```C++
WiFi.begin(ssid, password);
while (WiFi.status() != WL_CONNECTED) {
   delay(500);
   Serial.println("Connecting to WiFi..");
}
```
* la connexion au bus MQTT (et la reconnexion éventuelle)
```C++
client.setServer(mqttServer, mqttPort);
while (!client.connected()) {
    reconnect();
}
client.publish("Arvieux_WS/home/test", "Hello from Arvieux Weather_Station");

...


void reconnect() {
  Serial.println("Connecting to MQTT..."); 
  if (client.connect("Arvieux_WS", mqttUser, mqttPassword )) { 
    Serial.println("connected");   
  }
  else { 
   Serial.print("failed with state ");
   Serial.print(client.state());
   delay(2000);
  }
}
```

* l'émission de données sur le bus MQTT
```C++
void loop() {
  client.loop();
  while (!client.connected()) {
    reconnect();
  }
  // Read data and store it to variables hum and temp
  hum = dht.readHumidity();
  if (!isnan(hum)) {
    Serial.print("Humidity=");  
    Serial.println(hum);
    dtostrf(hum,5,2,screen);
    client.publish("/home/office/humidity", screen);
  }
  temp= dht.readTemperature();
  if (!isnan(temp)) {
    Serial.print("Temperature=");  
    Serial.println(temp);
    dtostrf(temp,5,2,screen);  
    client.publish("/home/office/temperature", screen);
  }
  
  delay(60000); // 1 mn
}
```
Le code complet est disponible ici : __code arduino__

### processing
Le code processing s'appuie sur plusieurs classes objet écrites spécifiquement pour le projet
* une classe "capteur" gérant les données affichées par un des capteurs reçu
* une classe "localization" permettant le gérer le lieu où sont captées les données
* et une classe "écran" affichant l'ensemble de ces données (inspiré de l'interface "__Alone in Mars__")

La réception des messages est faite via un broker MQTT (l'usage d'internet est donc requis !)

Le code pour PC (avec usage de la webcam) : __code processing PC__

Le code pour android : __code processing android__
