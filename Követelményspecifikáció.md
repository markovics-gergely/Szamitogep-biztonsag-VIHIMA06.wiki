#Követelményspecifikáció
A rendszerfejlesztés első fázisa a követelmények meghatározása, ahol megfogalmazzuk a rendszertől elvárt funkcionalitást klienns és szerveroldalon, valamint a biztonsági követelményeket.

## Funkcionális követelmények
### Felhasználókezelés
A rendszerben kétféle felhasználót különböztetünk meg. Az adminisztrátor felhasználó a többi felhasználóval szemben kiváltságokat élvez, mivel képes adatokat módosítani vagy törölni azokat.
A felhasználók regisztrálhatnak, majd a regisztrált felhasználók beléphetnek. A bejelentkezés segít az adminisztrátorok azonosításában.

### CAFF funkcionalitás
A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia és vele történő műveleteket.:

* feltölteni: A felhasználóknak tudni kell CAFF fájlt feltölteni, ami megjelenik az áruházban
* letölteni: A felhasználóknak tudni kell CAFF fájlt letölteni, amit az áruházban található elemek közül tehet meg
* keresni: A felhasználóknak tudni kell az áruház termékei között szűrni
* vásárolni: A felhasználóknak tudni kell az áruház termékei közül vásárolni, aminek hatására a kép megjelenik a saját "könyvtárában"

* (az adminisztrátor a korábbiakban említett módon tud adatok módosítani és törölni is)

![UML use-case diagram](/assets/usecase.png)

/* Crysis labor feladatkiírás
Funkcionalitás
felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni


Szerver oldali funkciókövetelmények
CAFF feldolgozási képesség
teljesítménymegfontolásokból C/C++ nyelven kell implementálni
feladat: a CAFF fájlból egy előnézet generálása a webshopban megjelenítéshez

Kliens oldali követelmények
*/
kliens, szerver, CAFF feldolgozó
STRIDE használata threatek meghatározásánál ?

## Biztonság:
Biztonsági követelmények
Biztonsági mechanizmusok