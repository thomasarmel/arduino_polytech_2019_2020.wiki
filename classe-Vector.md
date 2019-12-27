# Classe Vector
_#include <pancarvector.h>_

***
namespace pancar

***
* **Vector()**

        Constructeur

* **~Vector()**

        Destructeur

* **unsigned int size() const**

        Renvoie le nombre d'éléments

* **void add(const T &element)**

        Ajoute un élément (via référence)

* **T &get(unsigned int index) const**

        Retourne la référence de l'élément avec l'index en question

* **T &operator[](unsigned int index) const**

        Surcharge de l'opérateur [], équivalent à get()

* **void operator+=(Vector<T> v)**

        Surcharge de l'opérateur +=, ajoute les références des éléments de v au Vector courant

* **void operator+=(const T &element)**

        Surcharge de l'opérateur +=, ajoute la référence de élément au Vector courant

* **bool remove(unsigned int index)**

        Retire la référence avec l'index en question du Vector courant (ne supprime pas les données)


***


**Fonctions liées:**

* **template<typename T> Vector<T> operator+(Vector<T> const& a, Vector<T> const& b)**

        Surcharge de l'opérateur +, concatène les Vector a et b


***

Exemple

`#include <pancarvector.h>`


`pancar::Vector<int> v1;`


`void setup() {`

  `Serial.begin(9600);`

  `int int1=14;`

  `int int2=15;`

  `v1.add(int1);`

  `v1.add(int2);`

  `v1.add(*(new int(16)));`

  `v1+=*(new int(17));`

  `pancar::Vector<int> v2;`

  `v2+=*(new int(18));`

  `v1+=v2;`

  `v1.remove(2);`

  `for(unsigned int i=0; i<v1.size(); i++) { // 14 15 17 18`

    `Serial.println(v1[i]);`

  `}`

`}`


`void loop() {`

`}`