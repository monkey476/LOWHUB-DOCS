# Architektura serwera LOWHUB

## Startowa architektura
Jedna instancja Paper 1.21.4. Lobby jest głównym światem, dodatkowe tryby to osobne światy zarządzane przez Multiverse-Core. Bez Velocity i osobnych backendów na start — wrócić do tematu przy wzroście skali, potrzebie izolacji lub problemach wydajnościowych.

## Skala i środowisko
- Zakładana skala: 40–50 graczy.
- Mapa/lobby: około 100 × 100.
- Obecne środowisko testowe: Paper 1.21.4.
- Rozważany zakres wersji Minecraft 1.21–1.24 wymaga potwierdzenia kompatybilności przed premierą.
- Główny tryb: BoxPvP.

## Światy i funkcje
- Lobby — główny świat, budowany przez kolegę użytkownika.
- BoxPvP — główny tryb.
- AFK — planowane 1$ za 5 minut.
- Strefa PvP bez możliwości używania elytry.
- Eventy jako dodatkowe światy/obszary.
- Planowana komenda `/ulepszenia`.
- KeyAll: planowane godziny 16:00 i 18:00.

## Pluginy i odpowiedzialności
- Paper — silnik.
- Multiverse-Core — wiele światów na jednej instancji.
- LuckPerms — rangi, grupy, prefixy i permissions.
- LOWHUB Core — własna logika i moduły LOWHUB.
- TAB — tablista/bossbar.
- HikariCP — pula JDBC w module Database.

Nie budować własnego systemu rang/permissionów. LOWHUB Core definiuje i sprawdza własne nodes, a ich przydział pozostaje w LuckPerms.

## Lobby
Planowane oznaczenia: AFK, strefa bezpieczna, PvP, skrzynki i obszary NPC. Teksty mają być konkretne, profesjonalne i minimalistyczne; bez generycznych sloganów.

## Skalowanie
Velocity/backendy rozważyć dopiero, gdy rzeczywiste obciążenie, liczba graczy lub potrzeba izolacji to uzasadnią.
