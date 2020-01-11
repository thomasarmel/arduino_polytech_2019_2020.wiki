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