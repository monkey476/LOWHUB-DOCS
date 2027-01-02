# Baza danych LOWHUB

## Kierunek
MySQL jako planowany trwały magazyn danych; HikariCP do zarządzania pulą JDBC. Żadne blokujące połączenia ani zapytania SQL nie mogą działać na głównym wątku Minecrafta.

## Znane ustawienia config.yml
- `database.enabled`, `host`, `port`, `name`, `username`, `password`.
- Ustawienia puli: `maximum-size`, `minimum-size`.
To zestaw znanych kluczy, nie pełny odpis pliku. Przed zmianami sprawdzić lokalną konfigurację. Nigdy nie commitować prawdziwych haseł ani tokenów.

## Ostatni znany stan implementacji
- DatabaseManager korzysta z HikariCP.
- Datasource jest volatile; istnieje flaga shuttingDown.
- `connectAsync()` zwraca CompletableFuture i pomija połączenie, gdy database.enabled jest false.
- DatabaseModule inicjuje połączenie asynchronicznie, obsługuje błąd w whenComplete i wywołuje disconnect podczas disable.
Nie oznacza to, że wszystkie scenariusze współbieżności zostały już przetestowane.

## Wymagany audyt
1. Shutdown podczas nawiązywania połączenia.
2. Wielokrotne/równoległe connectAsync i ryzyko wielu pul.
3. Idempotentność disconnect i wyścig connect/disconnect.
4. Publikacja datasource po rozpoczęciu shutdown.
5. Błędy konfiguracji i niedostępność MySQL.
6. Zamykanie wszystkich zasobów, executorów i połączeń.
7. Brak DB I/O na main thread.
8. Przyszłe zapytania Economy przez PreparedStatement i parametryzację.
9. Brak wycieków połączeń.

## Kryteria akceptacji
Połączenie i zapytania nie blokują ticków; brak wycieków; shutdown zamyka pulę; database.enabled=false działa przewidywalnie; logi nie ujawniają haseł; scenariusze start/stop/awarii przechodzą testy runtime.
