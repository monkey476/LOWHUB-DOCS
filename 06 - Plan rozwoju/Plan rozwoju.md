# Plan rozwoju LOWHUB

Plan orientacyjny — aktualizować wraz z postępem.

## Etap 1 — fundament
- [x] Projekt Core i konfiguracja Maven.
- [x] Architektura modułów.
- [x] DatabaseManager/DatabaseModule z HikariCP.
- [x] Poprawa ModuleManager i BUILD SUCCESS.
- [ ] Audyt lifecycle modułów i DB.
- [ ] Testy runtime na Paper 1.21.4.

## Etap 2 — Economy
Po audycie:
- interfejs EconomyStorage;
- MySQL storage;
- asynchroniczne operacje;
- /money oraz administracyjne give/take/set;
- permissions LuckPerms: lowhub.economy.give/take/set;
- walidacja kwot, limitów, precyzji i przypadków brzegowych;
- testy poprawności salda i współbieżności.

## Etap 3 — rozgrywka
Lobby (buduje kolega), światy Multiverse-Core, BoxPvP, strefa PvP bez elytry, AFK (1$ / 5 min), /ulepszenia, KeyAll 16:00 i 18:00, hologramy/NPC, TAB.

## Etap 4 — społeczność
Discord, TikTok, YouTube Shorts, materiały promocyjne, rozważenie TikTok Live i YouTube Live, testy z ekipą, support i moderacja.

## Etap 5 — premiera
Cel: czerwiec/lipiec 2027. Przed otwarciem potwierdzić hosting, koszty, backupy, ochronę, wydajność, wersję Minecraft i kompatybilność pluginów; wykonać test obciążeniowy i checklistę launchową.

## Założenia
Budżet ok. 200 zł; skala 40–50 graczy. Rola OG po 50 członkach (wcześniej rozważano 45; aktualniejszy wariant 50).
