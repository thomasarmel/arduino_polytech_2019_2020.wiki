# Classe Wifi

_#include <pancarwifi.h>_

***

_namespace pancar_

***

* **Wifi()**

        Constructeur par défaut. RXPin=10, TXPin=11

* **Wifi(byte RXPin, byte TXPin)**

        Constructeur, en paramètre les pins RX et TX du module wifi (penser à croiser :-) )

* **~Wifi()**

        Destructeur

* **byte getRXPin() const**

        Getter de RXPin

* **byte getTXPin() const**

        Getter de TXPin

* **String getSSID() const**

        Getter du SSID wifi, défaut="pancarduino"

* **byte getChannel() const**

        Getter du canal wifi, défaut=11

* **bool getNeedListenAtServer() const**

        Getter pour: le module doit-il écouter les connexions entrantes ?

* **unsigned short getServerPort() const**

        Getter du port d'écoute des connexions entrantes

* **void setRXPin(byte RXPin)**

        Setter de RXPin, ne change pas la liaison série (utiliser initSoftwareSerial())

* **void setTXPin(byte TXPin)**

        Setter de TXPin, ne change pas la liaison série (utiliser initSoftwareSerial())

* **void setSSID(String SSID)**

        Setter du SSID wifi, n'envoie rien au module (utiliser flushSettings())

* **void setChannel(byte channel)**

        Setter du canal wifi, n'envoie rien au module (utiliser flushSettings())

* **void setNeedListenAtServer(bool needListen)**

        Setter de: le module doit-il écouter les connexions entrantes ? n'envoie rien au module (utiliser flushSettings())

* **void setServerPort(unsigned short serverPort)**

        Setter du port d'écoute des connexions entrantes, n'envoie rien au module (utiliser flushSettings())

* **void initSoftwareSerial()**

        Initialise la liaison série avec le module wifi avec les pins RX et TX

* **void flushSettings()**

        Envoie les paramètres précédemment définis à la carte (canal, SSID...)

* **bool listenForPoints(Vector<Point> &listPoints, unsigned long delayMaxMillis=0)**

        Attend l'envoi de points, et rempli le tableau listPoints. Renvoie true si les points sont reçus dans le délai delayMaxMillis, false sinon. Si delayMaxMillis=0, alors c'est une boucle infinie (déconseillé).