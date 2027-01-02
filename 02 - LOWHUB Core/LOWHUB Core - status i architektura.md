# LOWHUB Core — status i architektura

## Cel i środowisko
Własny modułowy plugin Java dla Paper. Użytkownik rozwija go w VS Code i jest początkujący w Javie; instrukcje powinny być przystępne, a kod kompletny i dokładnie sprawdzony.

- Windows 11; projekt: `C:\Users\dawid\Desktop\LOWHUB-CORE`.
- Pakiet `pl.lowhub.core`; Java Microsoft 21; Maven 3.10.3.
- Paper 1.21.4; artifactId `lowhub-core`; wersja `1.0.0-SNAPSHOT`.
- Docelowy JAR: `LOWHUB-Core.jar`.

## Znane klasy i zasoby
- `LowhubCore`, `CoreModule`, `ModuleManager`, `ConfigManager`, `DatabaseManager`, `DatabaseModule`.
- Zasoby: `plugin.yml`, `config.yml`.
To ostatni znany stan; przed edycją sprawdzić aktualne pliki lokalne.

## ModuleManager — 31.12.2026
Użytkownik wdrożył poprawioną wersję:
- przekazanie `result` do obu wywołań `runOnMainThread`;
- synchronizacja rejestracji, startup i shutdown;
- defensywna, niemodyfikowalna kopia listy modułów.
Po zmianie `mvn clean package` zakończył się BUILD SUCCESS. Potwierdza to kompilację, nie pełne bezpieczeństwo lifecycle w runtime.

## Database
DatabaseManager używa HikariCP, pola datasource oznaczonego volatile i flagi shuttingDown. `connectAsync()` zwraca CompletableFuture i pomija połączenie, gdy baza jest wyłączona. DatabaseModule obsługuje wynik przez `whenComplete` i wywołuje disconnect przy wyłączaniu. Szczegóły: [[../03 - Baza danych/Baza danych]].

## Uprawnienia
LuckPerms jest jedynym systemem rang, grup, prefixów i przydziału uprawnień. Core deklaruje własne nodes, np.:
- `lowhub.economy.give`
- `lowhub.economy.take`
- `lowhub.economy.set`

## Planowany Economy
Po audycie DB/lifecycle: interfejs `EconomyStorage`, magazyn MySQL (planowana klasa `MySQLEconomyStorage`), `/money` oraz administracyjne give/take/set. Moduł nie jest ukończony.

## Standardy
- Brak blokującego JDBC/SQL na main thread.
- Asynchroniczne połączenia i zapytania; bezpieczne przekazywanie wyników na wątek serwera, gdy wymaga tego Paper API.
- Walidacja konfiguracji, argumentów, kwot i limitów.
- Obsługa wyjątków, czytelne logi bez sekretów.
- Idempotentne zamykanie zasobów.
- Build oraz testy runtime na lokalnym Paper.
