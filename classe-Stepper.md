# Classe Stepper

_#include <pancarstepper.h>_
***
_namespace pancar_

***

* **Stepper()**

        Constructeur par défaut, ne pas utiliser. Par défaut dirPin=2 et stepPin=3

* **Stepper(byte dirPin, byte stepPin);**

        Constructeur: argument 1: pin "dir", argument 2: pin "step"

* **void setDirection(bool forward)**

        Le sens de rotation du moteur, un booléen (true par défaut). Si true, le moteur tournera dans le sens anti-horaire.

* **void setSpeedDelayMicroseconds(unsigned int delayMicroseconds)**

        Le délai entre chaque pas (donc la vitesse). Sur nos moteurs QSH4218, la valeur 500 (par défaut) semble être la plus optimisée.

* **void move(unsigned long long nbSteps)**

        Faire tourner le moteur de _nbSteps_ pas. 200 pas = tour complet.

* **void moveOneStep()**

        N'avancer que d'un seul pas.

* **bool getDirectionForward() const**

        Renvoie le booléen correspondant au sens de rotation (cf setDirection()).

* **unsigned int getSpeedDelayMicroseconds() const**

        Renvoie le délai entre chaque pas (donc la vitesse). cf setSpeedDelayMicroseconds()

* **byte getDirPin() const**

        Renvoie la pin "dir".

* **byte getStepPin() const**

        Renvoie la pin "step".

* **bool getStateLastStep()**

        Renvoie le dernier état du moteur pas à pas. Utile avec moveOneStep()