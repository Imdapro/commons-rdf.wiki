# Feladat megoldása
[Issue](https://github.com/Imdapro/commons-rdf/issues/3)

## Választott tool: gitlab
A csapat úgy döntött, hogy szeretne megismerni egy újabb tool-t, amivel az üzleti életben is találkozhat. Így esett a választás a Gerrit-hez hasonló GitLab-ra.<br/>
A GitLab egy web alapú manager (elsősorban) git-es repok követésére, karbantartására, dokumentálására. A GitHub-hoz képest számos előnnyel rendelkezik, melyeket jelen házi feladat során ugyan nem merítettünk ki egytől egyig (SVN repo behúzása, issue-ból branch létrehozása még könnyebbé téve a nyomon követést, WIP védelem, beépített CI/CD tool és még sok más), mégis számításba vettük a döntésnél. Gerrit-tel is összemértük, és ismét a GitLab irányába dőlt a mérleg.<br/>
Így hát importáltuk a GitHub-os projektet [GitLab-on ](https://TitanillaGats@gitlab.com/TitanillaGats/commons-rdf.git) és ezzel tulajdonképpen lehetővé is tettük a feladat elvégzését.

## Megoldás menete
Arra jutottunk, hogy mivel a kód egy részét kell manuálisan átvizsgálnunk, így elkezdjük bújni a kódot és minden felmerülő kérdést, szépítést, javítást leírunk megjegyzésben.

### Általános észrevételek
**1. Issue-k követésének hiánya (az esetek 80%-ban)**<br/>
   A commit-ok nem köthetőek issue-khoz. Ami a pár szavas, vagy triviális commit üzeneteknél kifejezetten hátráltatja a változtatás megértését.<br/>
**2. Commit üzenetek minősíthetetlensége**<br/>
   Ahogy az előző pontban is említettem, a legtöbb commit egyszerűen pár szóban leírja, hogy szerinte mit csinált. Látszik, hogy nemrég történt ebben változás és elkezdték az issue-kat hivatkozni, de nem lett általános szabály vagy norma, amit minden közreműködő követne.<br/>
**3. Kommentek**<br/>
   Sok helyen, főleg ahol logika van implementálva, hiányzik a komment. Szó szerinti értelemben is, de az emberben is hiányérzetet kelt. Hiszen elhihetjük, hogy aki azt a kódot írta, becsületesen átnézte a vonatkozó szabályokat és azokat követve implementálta a kódrészletet. Magyarázat nélkül sosem tudhatjuk, hogy jól értette-e a feladatot, logikailag helyesen implementálta az adott függvényt, amennyiben azóta történt változás a szabályokban, érinti-e azt az adott részt és ha igen, akkor hogyan. Plusz munka lesz mindennek utánajárni annak a személynek, aki karban szeretné tartani a kódrészletet. Arról nem is beszélve, hogy az ember feledékeny és pár hónap vagy év távlatából, ismét fel kell az írónak is találni a meleg vizet, hogy hozzá tudjon nyúlni.<br/>
**4. Final jelző mindenen és bármin**<br/>
   Egyszer csak hirtelen minden elé írtak egy final jelzőt. A commit üzenetből nem derül ki más, mint hogy ez történt (*"Add final modifier to private fields."*). Issue sincs csatolva egyik ilyen commit-hoz sem, így attól tartok, már sosem értem meg, hogy miért történt.<br/>
**5. Impl**<br/>
   A CleanCode elveknek megy ellen a sok Impl postfix-szel, amik egyébként megtévesztőnek is bizonyultak. Ugyanis az Impl azt sugallja, hogy az egy implementációja valaminek. Egy szemi-kész dolog (lehet hogy kész van, de lehet hogy még csak halad afelé, mindenesetre nem absztrakt osztályról vagy interfész-ről van szó). Csakhogy nem minden implementációt jelölnek Impl postfixszel. Így van olyan osztály, amiről azt gondoljuk, hogy absztrakt vagy csak valamilyen interfész, közben azonban implementáció, szemi-kész osztály.

### AbstractRDFParser
Azért lett ez az osztály az első, mert megpróbáltuk futtatni a TypesTest fájlban definiált JUnit teszteket és hibát kaptunk, már a változtatásaink előtt. A JUnit teszt javítása a következő részfeladat, ezért inkább a hiba okára koncentráltunk a másik oldalon, ahol azt találtuk, hogy a repo tulajdonosa 2 hónappal ezelőtt, egyéb változtatások mellett, a tagváltozó hivatkozást metódus hívásra cserélte. A hivatkozott (RDFSyntax) osztály azonban nem változott. Értelmes commit üzenet sem volt hozzá.

### LiteralImpl
Azt találtam, hogy az ntriplesString() függvényben a speciális karakterek escape-elése picit el van rejtve. Egymás után fűzött replace hívásokkal cseréli le azokat a szekvenciákat, amikre ő gondolt. Ebben rögtön az első hibalehetőség az, hogy nem gondolt mindenre, vagy amennyiben bejön egy újabb kombináció, emlékezni kell, hogy ehhez hozzá kell adni azt a "kivételt" is. Pedig nincs másról szó, mint hogy van egy speciális karakter, a backslash, amit ahhoz, hogy a fordító ne értelmezzen, escape-elni kell. A cél érdekében tehát minden \ helyett \\-t szeretnénk, ami a replaceAll() segítségével könnyen megvalósítható. És van egy másik különlegesként kezelt karakter, ami az idézőjel, ezt is escapelni kell. Tehát " helyett \"-et szeretnénk.<br/>
Egyébként a jelenlegi kód elrejti azt, hogy az idézőjel maga is különleges karakter. Legalábbis kevésbé szembetűnő, mint a replaceAll() használatával.

### Types
Talán külön kezeltem volna a már ismert statikus típusokat, amiket definiál és felépít belőlük egy listát. Úgy jobban áttekinthető lenne az osztály, mivel most a háromnegyede statikus adat, ami az osztály végére szorítja az érdemi részt.<br/>
Tetszett, hogy éltek a komment adta lehetőséggel és leírták hogy mi történik és miért, ahol nem volt egyértelmű.

### IRIImpl
Egész szép kód, rövid osztály, behatárolt feladat. Mivel inkább tároló, mint bármi más, el is várt, hogy egyszerű legyen és ne legyen benne nagy logika.<br/>
Ami szembetűnt, az a konstruktor maga. Az URI.create() metódusát hívja a kapott stringen, ami kivételt eredményezhet. Még kommentben is megjegyzi, hogy IllegalArgumentException-t kell kapnunk, ha az iri string érvénytelen, mégsem kezd semmit a hibával. El kéne kapnia, vagy tovább dobnia. Bármelyik jobb döntés lenne ennél.