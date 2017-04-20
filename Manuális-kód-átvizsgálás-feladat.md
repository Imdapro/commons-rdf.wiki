# Feladat megoldása

## Választott tool: gitlab
A csapat úgy döntött, hogy szeretne megismerni egy újabb tool-t, amivel az üzleti életben is találkozhat. Így esett a váasztás a Gerrit-hez hasonló GitLab-ra.<br/>
A GitLab egy web alapú manager (elsősorban) git-es repok követésére, karbantartására, dokumentálására. A GitHub-hoz képest számos előnnyel rendelkezik, melyeket jelen házi feladat során ugyan nem merítettünk ki egytől egyig (SVN repo behúzása, issue-ból branch létrehozása még könnyebbé téve a nyomon követést, WIP védelem, beépített CI/CD tool és még sok más), mégis számításba vettük a döntésnél. Gerrit-tel is összemértük, és ismét a GitLab irányába dőlt a mérleg.<br/>
Így hát importáltuk a GitHub-os projektet [GitLab-on ](https://TitanillaGats@gitlab.com/TitanillaGats/commons-rdf.git) és ezzel tulajdonképpen lehetővé is tettük a feladat elvégzését.

## Megoldás menete
Arra jutottunk, hogy mivel a kód egy részét kell manuálisan átvizsgálnunk, így elkezdjük bújni a kódot és minden felmerülő kérdést, szépítést, javítást leírunk megjegyzésben.

### AbstractRDFParser
Azért lett ez az osztály az első, mert megpróbáltuk futtatni a TypesTest fájlban definiált JUnit teszteket és hibát kaptunk, már a változtatásaink előtt. A JUnit teszt javítása a következő részfeladat, ezért inkább a hiba okára koncentráltunk a másik oldalon, ahol azt találtuk, hogy a repo tulajdonosa 2 hónappal ezelőtt, egyéb változtatások mellett, a tagváltozó hivatkozást metódus hívásra cserélte. A hivatkozott (RDFSyntax) osztály azonban nem változott. Értelmes commit üzenet sem volt hozzá.

### LiteralImpl