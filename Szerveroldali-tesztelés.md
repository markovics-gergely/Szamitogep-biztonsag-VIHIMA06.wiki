# [SonarQube](https://www.sonarqube.org/)
A SonarQube egy hatákony eszköz a kódminőség és biztonság ellenőrzésére és javítására. A tesztelés során a teljes szerveroldali kódot vizsgáltuk, ahol első futtatásra a következő eredményeket kaptuk:
 
| ![sonar](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/sonar1.PNG) |
|:--:|
| *SonarQube teszteredmény javítás előtt* |

A rendszer ilyen állapotában már véglegesnek tekinthető, teljes mértékben futásképes volt, azonban a rendszer jelzett 1 bugot és 27 "code smell"-t, ami többségében a felesleges változók deklarálását, függvényeknek átadását jelentette vagy esetleg egyes classok adattagok láthatóságának a "korlátozását" javasolta.

A teszt gyors újraindításához készült egy .bat fájl.

| ![sonar2](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/sonar2.PNG) |
|:--:|
| *SonarQube teszteredmény javítás után* |

Látható, hogy javítás után minden kategóriában a program "A" besorolást kapott, ami a lehető legjobb. A bugok eltűntek és code smell-ek száma is csökkent(a tesztelő program nem minden esetben jelez olyan hibát, ami tényleges javításra szorul)