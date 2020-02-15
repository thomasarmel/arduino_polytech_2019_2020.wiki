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

* **void addValue(T value)**

        Ajoute un élément (par valeur)

* **T &get(unsigned int index) const**

        Retourne la référence de l'élément avec l'index en question

* **T &operator[](unsigned int index) const**

        Surcharge de l'opérateur [], équivalent à get()

* **void operator+=(Vector\<T\> v)**

        Surcharge de l'opérateur +=, ajoute les références des éléments de v au Vector courant

* **void operator+=(const T &element)**

        Surcharge de l'opérateur +=, ajoute la référence de élément au Vector courant

* **bool remove(unsigned int index, bool deletePointerToElement=false, void** pointerToPointerOfElementRemoved=nullptr)**

        Retire la référence avec l'index en question du Vector courant. Ne supprime les données que si deletePointerToElement est à true. pointerToPointerOfElementRemoved: Pointeur sur un pointeur pointant sur l'élément retiré du Vector.

* **int searchPtr(T \*ptr) const**

        Retourne l'index du pointeur ptr, -1 si non trouvé

* **bool getDestructorNeedsToDeletePointersToElements() const**

        Est-ce que le destructeur doit aussi supprimer les données référencées dans le Vector ? Getter Defaut: false

* **void setDestructorNeedsToDeletePointersToElements(bool needs)**

        Est-ce que le destructeur doit aussi supprimer les données référencées dans le Vector ? Setter


***


**Fonctions liées:**

* **Vector\<T\> operator+(Vector\<T\> const& a, Vector\<T\> const& b)**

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

  `v1.addValue(512);`

  `for(unsigned int i=0; i<v1.size(); i++) { // 14 15 17 18`

    `Serial.println(v1[i]);`

  `}`

`  Serial.println("Position de la variable int2 dans le tableau: "+String(v1.searchPtr(&int2)));`

`}`


`void loop() {`

`}`

Comment conserver une référence à la destruction de son environnement d'appel ? (exemple dans le userspace)

`#include <iostream>`

`#include "tvector.h"`

`using namespace std;`

`TVector<int*> v1;`

`void addPointerToVector();`

`int main()`

`{`

    `addPointerToVector();`

    `cout << "La variable v1[0] a une valeur=" << *v1[0] << " a l'adresse=" << v1[0] << endl;`

    `return 0;`

`}`

`void addPointerToVector()`

`{`

    `int *int1=new int(14);`

    `v1.addValue(int1);` /// OU

    `v1.add(*(new int*(int1)));`

    `cout << "La variable int1 a une valeur=" << *int1 << " a l'adresse=" << int1 << endl;`

`}`