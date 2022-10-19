# Architektúra tervek

Az alkalmazást kliens-szerver architektúra segítségével tervezzük megvalósítani. Az architektúrában a kliensoldali alkalmazásként az Angular webalkalmazás-keretrendszert tervezzük kialakítani. A szerveroldali REST API alkalmazást pedig egy ASP.NET Core keretrendszerű komponens fogja megvalósítani.

A felhasználó a kliens webalkalmazás segítségével jelentkezik be vagy regisztrál, ami HTTPS protokoll segítségével továbbítja a szervernek a szükséges információkat. Az autentikáció JSON web tokenek segítségével HTTP Bearer authentication használatával fog végbemenni.

| ![clientserver](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/clientserver.PNG) |
|:--:|
| *Kliens-szerver architektúra leegyszerűsítve* |

# Struktúra tervek

Az alkalmazás struktúráját elsősorban komponens diagramokon mutatjuk be, külön-külön a kliens és szerver működésére.

## Kliens struktúrája

A kliensoldali Angular alkalmazás elsősorban az MVC architektúra elveit követi. Fő feladata a felhasználóval való kommunikáció és a szükséges adatok továbbítása a szerver felé és lekérdezések eredményének prezentálása.

| ![client](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/client.PNG) |
|:--:|
| *Kliens példa komponens diagram* |

## Szerveroldali struktúra

A szerver feladata egy REST API réteg szolgáltatása a kliens felé, és a képállományok eltárolása és kiszolgálása a felhasználóknak.

A szervert egy háromrétegű ASP.NET Core alkalmazás valósítja meg egy hozzácsatolt sql adatbázis szerverrel. 

A legfelső API réteg feladata a külső kapcsolat biztosítása controllereken keresztül, emellett tesztelésre egy Swagger felület biztosítása. Emellett biztosítja a jogosultságok megfelelő használatát a kívülről kapott token olvasásával.

A középső üzleti logikai réteg feladata a mindenféle logikai funkciók és átalakítások implementálása, majd a megfelelő adatbáziskezelő komponens felé továbbítása. Emellett a natív parser komponens kezelése is rá van bízva.

Az architektúrában legalsó adatelérési réteg feladata az adatbázis tábláinak beállítása, és a megfelelő elérési pontok biztosítása a lekérdezéseknek.

| ![server](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/server.PNG) |
|:--:|
| *Szerver komponens diagram* |

Az alkalmazásban 4-féle repository található, ahogy az ábra mutatja:

- UserRepository:  
    Itt találhatóak az egyes regisztrált felhasználók és nekik az adataik. A megfelelő titkosítási beállításokat használva.
- CommentRepository:  
    Ebben az egyes Caff fájlokhoz tudnak a felhasználók hozzászólásokat létrehozni vagy lekérdezni. Az adminisztrátornak kialakítva egy módósítási és törlési funkció.
- LogRepository:  
    Az alkalmazás naplózása található meg benne a rendszereseményekről és naplóbejegyzésekről az adminisztrátor számára az auditálási követelmény alapján.
- CaffRepository:  
    Rendszer fő funkciójának táblái találhatóak itt, az egyes Caff képállományok eltárolása a felhasználók számára.

A logikai rétegben ezek a repository-k vannak meghívva, ahol a megvalósított funkcióknak szüksége van rájuk. A naplózási repository például több szolgáltatásban is használva van, hogy többféle tevékenységet is lehessen naplózni.

Az alkalmazás legvastagabb szolgáltatása a CaffService, ami egyszerre foglalkozik a CaffRepository felé irányítással, és a Parser alkalmazás segítségével a bonyolultabb konverziókkal is.

Az egyes funkciókhoz az alkalmazáson belüli jogosultságkezelés a UserService szolgáltatáson keresztül történik, ami lekérdezi az aktuális felhasználóhoz köthető információkat és jogokat, amiket fel lehet használni a lekérdezések kialakításában.

A támadási felület csökkentésére nem csak a szolgáltatáson keresztüli jogosultságkezelés ad lehetőséget, hanem az egyes API végpontok jwt alapú védelem alatt is állnak. Tehát a bejelentkezett felhasználó tokenjét eltárolja a kliens, és az alapján ad neki engedélyt az egyes végpontokra. Ezáltal el tudjuk határolni az olyan funkciókat amikhez nem szükséges belépni, mint a regisztráció vagy belépés, vagy az olyan funkciókat amik csak az adminnak vannak megengedve.

# Rendszer viselkedése

A rendszer viselkedését pár példa szekvencián keresztül mutatjuk be, ahol a főbb funkciók használata van bemutatva.

![login](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/login.PNG)

![register](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/register.PNG)

![upload](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/upload.PNG)

![download](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/download.PNG)

![purchasecaff](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/purchasecaff.PNG)

![writecomment](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/writecomment.PNG)

![viewlibrary](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/viewlibrary.PNG)

![viewstore](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/viewstore.PNG)