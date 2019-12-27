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