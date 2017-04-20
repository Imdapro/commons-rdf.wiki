## Feladat megoldása [Issue](https://github.com/Imdapro/commons-rdf/issues/2)
### A fork-on végzett SonarQube vizsgálat:
![](http://i64.tinypic.com/10dv1o2.png)
### Eredmény
![](http://i66.tinypic.com/9gy1hw.png)
### Összegzés
* 4 bug javítása történt meg
* 29 code smells javítás
* Az elértük a a passed szintet a qualitygate-n
### Megjegyzés a SonarQube vizsgálattal kapcsolatban
Nem minden bug és code smell került javításra, ennek oka pedig, hogy a
SonarQube olyan hibákat vélt felfedezni, amely többünk által ellenőrizve
sem volt az, például:
* Sérelmezte, hogy Optional<> típus get() metódusa hívódik előtte való 
isPresent() check nélkül, mikor a get() hívás előtt közvetlenül mindenhol 
vizsgálva volt a változó.
* Az okkal (RuntimeException dobatása érdekében) felüldefiniált clone() 
metódust copy konstruktorra szerette volna cseréltetni, és külön jelzett 
a kivétel dobásával kapcsolatban is.

A többi és egyben kijavított hibával egyetérthettünk a SonarQube analízis
eredményével, bár ilyen vizsgálat során néha szubjektív az, hogy az adott 
"hiba" az-e vagy sem.
