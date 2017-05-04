## Kiindulás ##
![](http://i63.tinypic.com/v8fp5f.png)

## Tesztek ##
* **LiteralImpl**-hez tesztosztály készítve
* **QuadImpl**-hez tesztosztály készítve
* **TypesTest** bővítve
* A **DatasetImpl**, és a **GraphImpl** osztályokban is próbáltam növelni a kódlefedettséget, de voltak részek, amiket sehogy sem sikerült elérni. -- [Márk](https://github.com/Imdapro)
* A **QuadImpl** tesztosztályt kibővítettem, hogy az osztály minden funkcióját tesztelje, és 100%-ra növekedjen a kód lefedettség
* A **TripleImpl** és **IRIImpl** osztályokhoz tesztosztályokat készítettem
* A A **SimpleGraphTest** tesztosztályt kibővítettem, hogy a **GraphImpl.internallyMap** függvényt is tesztelje

## Eredmény ##
![](http://i66.tinypic.com/2iifqzo.png)

## Összegzés ##
Látható, hogy az utasítások lefedettsége **83%-ról 90%-ra** nőtt, az elágazásoké pedig **70%-ról 81%-ra**.