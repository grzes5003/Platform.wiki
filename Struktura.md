## Struktura kodu

Kod składa się z 6 klas
* GameManager
* Object
* Physic
* Ridigbody
* Dialogue
* Camera

oraz kilku plików nie związanych z klasami
* main.cpp
* pos.h

### GameManager
Klasa odpowiedzialna za kierowanie grą. W jej metodach są symulowane wszystkie zdarzenia, obsługa interfejsów, okna gry.
Cała logika związana z wykonywaniem programu jest w niej zawarta.

### Ridigbody
Klasa zawierająca podstawowe metody związane z własnościami obiektów gier. Wykorzystywana potem przez **Physic**.
Zawiera takie parametry jak parametr `isPhysical`, `isStatic`, `position`.

### Object
Klasa dziedzicząca z `Ridigbody`. Każdy obiekt w grze jest instancją tej klasy.

###  