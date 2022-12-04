# Kliens struktúrája

A kliensoldali Angular alkalmazás elsősorban az MVC architektúra elveit követi. Fő feladata a felhasználóval való kommunikáció és a szükséges adatok továbbítása a szerver felé és lekérdezések eredményének prezentálása.

| ![client](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/client.PNG) |
|:--:|
| *Kliens példa komponens diagram* |

A felhasználó a kliens webalkalmazás segítségével jelentkezik be vagy regisztrál, ami HTTPS protokoll segítségével továbbítja a szervernek a szükséges információkat. Az autentikáció JSON web tokenek segítségével HTTP Bearer authentication használatával megy végbe. Ezt a tokent az egyes kliensek localstorage-ben tárolják el, hogy a felhasználó a kérések során ezzel azonosítsa magát.

# Autentikáció

Az alkalmazásban szerep szintű autentikáció van implementálva. Az általános felhasználókon felül definiálva van adminisztrációs jogokkal rendelkező felhasználó(k). Az adminisztrátornak joga van olyan műveletek elvégzésére, amit az általános felhasználók csak a saját feltöltött fájluk esetén tehetnek meg. Ilyen például a Caff fájl törlése, a megadott címének vagy leírásának változtatása, vagy a kommentek törlése más felhasználó caff fájlja alatt.

Mivel a JWT token tartalmazza a felhasználó szerepét is, így azt kiolvasva elkerülhető, hogy a szerverre hagyatkozzunk a felhasználó jogainak felismerésére. Így a felhasználó intuitíven, a saját szerepkörén belül láthatja a funkcióit, amit el tud végezni. Ezáltal a token segíti, hogy a felhasználónév és jelszó kevésszer szerepeljen a hívásokban.

# Teszt

## SonarLint

A fejlesztés során a SonarLint VSCode plugin volt használva, ami implementáció alatt figyelmeztetéseket ad az esetleges szintaktikai vagy dizájn hibákról, jelzi ha felesleges kódrészletet talál vagy minőségileg lehetne javítani a kódot. A statikus analízise segítségével sokban javítható a kód minősége és átláthatósága.

## Rendszer integrált tesztelése

A rendszer E2E teszteléséhez cypress volt használva. A telepítés után az angularhoz szükséges környezet beállítása utan az 'npx cypress open' paranccsal lehet előhozni a tesztelési és konfigurációs felületet. Ezen a felületen tudjuk elindítani az egyes tesztfájlokat, jelen esetben egyetlen fájl lett implementálva.

A gördülékeny futás kedvéért definiálva lett egy bejelentkeztető segédfüggvény, ami imitálja a szerver felé elküldött bejelentkezési kérést, és az abból jövő válasz tokent eltárolja a cypress localstorage tárolójába. a Cypress session függvényének sajátossága, hogy a kulcsként kapott felhasználónév segítségével cache-ből visszamenti a függvény futása utáni cookie és localstorage állapotot. Ezáltal nem terheli túl a szervert a tesztkérések fogadásával.
| ![command](https://user-images.githubusercontent.com/61557724/205481367-da4d1164-2a90-4732-8adb-edf30927ccc7.PNG) |
|:--:|
| *Bejelentkezési segédfüggvény* |
Ezt a függvényt a tesztek beforeeach blockjában alkalmazva nem kell törődnünk a bejelentkezési előkövetelményekkel a teszt írása során.

A tesztek alatt 5 fő funkció lett tesztelve. Caff cikk létrehozása, ahhoz hozzászólás készítése, cikk címének változtatása és a cikk törlése. Emellett egy cikk megvétele is megtalálható. Ahhoz, hogy a teszt ne akadjon össze esetleges meglévő elemekkel, a teszt randomgenerált cikkcímekkel dolgozik, amiknek kicsi az esélye, hogy van egyezése.

| ![test](https://user-images.githubusercontent.com/61557724/205481524-62e11af8-807e-47f0-b644-bd0a19aef8a4.PNG) |
|:--:|
| *Tesztek eredménye* |

## Penetrációs teszt

A weboldal penetrációs teszteléséhez az OWASP ZAP szoftver segítségét használtuk. A szoftver kényelmes felületet ad az alkalmazás publikus címének automatikus tesztelésére.
A szoftver a futása során 1055 kérést indított a kliens felé.

| ![zap1](https://user-images.githubusercontent.com/61557724/205481835-1776f17a-fe18-4ac4-a698-75274cb99a64.PNG) |
|:--:|
| *Kérések listája* |

A futás közben 10 figyelmeztetés keletkezett, amiknek főleg a lokális indításból adódó konfigurációs beállítások az okozói. Az alkalmazás telepítésekor ezeknek a megfelelő beállítása meg fogja akadályozni, hogy az OWASP ZAP problémát találjon az alkalmazásban.

| ![zap2](https://user-images.githubusercontent.com/61557724/205481910-c83d1169-c665-470b-baea-107473d69583.PNG) |
|:--:|
| *Riasztások listája* |

