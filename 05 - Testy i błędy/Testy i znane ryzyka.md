# Testy i znane ryzyka

## Statusy
- PASS — test wykonany i zaliczony.
- FAIL — wykonany i niezaliczony.
- BLOCKED — zablokowany zależnością.
- NOT RUN — niewykonany.
Nie oznaczać funkcji jako przetestowanej wyłącznie na podstawie kompilacji.

## Potwierdzone
| Test | Wynik | Zakres |
|---|---|---|
| Maven validate po poprawie XML | PASS | Podstawowa walidacja Maven |
| mvn clean package po DatabaseModule | PASS | Kompilacja klas i kopiowanie zasobów |
| mvn clean package po poprawie ModuleManager (31.12.2026) | PASS | Kompilacja aktualnego wtedy kodu |

BUILD SUCCESS nie potwierdza runtime, połączenia MySQL ani braku wyścigów.

## Do wykonania
- [ ] Uruchomić Core na lokalnym Paper 1.21.4.
- [ ] Sprawdzić startup/shutdown wszystkich modułów.
- [ ] Wyłączyć plugin podczas łączenia DB.
- [ ] Sprawdzić powtórne i równoległe connect/start/stop.
- [ ] Sprawdzić database.enabled=false.
- [ ] Sprawdzić błędne dane i niedostępność MySQL.
- [ ] Potwierdzić brak DB I/O na main thread.
- [ ] Potwierdzić brak pozostawionych tasków, wątków i puli po shutdown.
- [ ] Przetestować limity i przypadki brzegowe przyszłych komend Economy.

## Ryzyka
1. Wyścig connectAsync/disconnect.
2. Wielokrotne tworzenie puli.
3. Niepełne zamknięcie zasobów.
4. Nieprawidłowe przejścia stanów modułów.
5. Blokujące operacje DB na main thread.
6. Niezgodność wersji Paper/pluginów.
7. Brak runtime tests mimo pozytywnego builda.

Przed Economy wykonać audyt ModuleManager, DatabaseManager i DatabaseModule.
