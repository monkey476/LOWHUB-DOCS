# Historia decyzji LOWHUB

Historia zachowuje starsze ustalenia; nowsze wpisy wskazują aktualny kierunek.

## 2026-12-18 — koncepcja
LOWHUB.PL, planowana premiera czerwiec/lipiec 2027, budżet początkowy ok. 200 zł, budowanie społeczności przed premierą.

## 2026-12-23/24 — LOWHUB Core
Własny plugin Java dla Paper, Java 21, Maven, Paper 1.21.4, architektura modułowa, HikariCP i asynchroniczna inicjalizacja DB.

## 2026-12-24 — uprawnienia
LuckPerms zarządza rangami, grupami, prefixami i permissions. Bez własnego systemu rang. Core definiuje własne nodes.

## 2026-12-24 — architektura serwera
Jedna instancja Paper, lobby jako główny świat, dodatkowe tryby przez Multiverse-Core. Bez Velocity na start.

## 2026-12-31 — ModuleManager
Synchronizacja rejestracji/startu/shutdown, defensywna niemodyfikowalna kopia listy modułów, przekazanie result do runOnMainThread. Build SUCCESS; runtime nadal do testów.

## 2027-01-02 — dokumentacja
Obsidian Vault LOWHUB ma być trwałym źródłem dokumentacji projektu. Repo: monkey476/LOWHUB-DOCS. Ważne decyzje, postępy, błędy i testy mają być dopisywane. Pamięć ChatGPT jest uzupełnieniem Vaulta.
