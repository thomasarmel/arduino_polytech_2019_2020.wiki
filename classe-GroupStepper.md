# Classe GroupStepper
_#include <pancargroupstepper.h>_

***
_namespace pancar_

***
* **GroupStepper()**

        Constructeur

* **~GroupStepper()**

        Destructeur

* **bool push(Stepper &stepper)**

        Ajoute un nouvel objet Stepper. Renvoie false si on a plus d'objets que défini dans MAX_STEPPERS

* **void moveTogetherSameSpeed(unsigned long long nbSteps)**

        Fait tourner tous les moteurs de nbSteps pas. Chaque moteur tourne à la vitesse définie dans le premier moteur ajouté à la liste. Chaque moteur tourne dans son propre sens de rotation.

* **unsigned short getNbSteppers() const**

        Renvoie le nombre de moteurs contenus dans le groupe.

* **Stepper &get(unsigned short id)**

        Renvoie l'objet Stepper associé à id (précédemment ajouté via push()).


***
Exemple:

`#include <pancarstepper.h>`

`#include <pancargroupstepper.h>`

`pancar::Stepper stepper1(2, 3);`

`pancar::Stepper stepper2(4, 5);`

`pancar::GroupStepper groupStepper1;`

`void setup() {`

  `stepper1.setDirection(true);`

  `groupStepper1.push(stepper1);`

  `groupStepper1.push(stepper2);`

  `stepper2.setDirection(false);`

`}`

`void loop() {`

  `stepper1.move(200);`

  `delay(500);`

  `groupStepper1.get(1).move(200);`

  `delay(500);`

  `groupStepper1.moveTogetherSameSpeed(200);`

  `delay(1000);`

`}`