# LOWHUB — centrum projektu

LOWHUB.PL to projekt serwera Minecraft rozwijany z myślą o stabilnej rozgrywce i społeczności. Obsidian Vault LOWHUB jest głównym źródłem dokumentacji; pamięć ChatGPT stanowi uzupełnienie.

## Szybki status
- Premiera: cel czerwiec/lipiec 2027 (termin planowany).
- Budżet początkowy: ok. 200 zł; zakładana skala: 40–50 graczy.
- Start: jedna instancja Paper 1.21.4; dodatkowe tryby jako światy Multiverse-Core.
- Własny plugin: LOWHUB Core (Java/Maven/Paper); LuckPerms zarządza rangami i permissions.
- Core i Database istnieją; ostatni znany `mvn clean package` po zmianach ModuleManager zakończył się BUILD SUCCESS.
- Audyt lifecycle i testy runtime DB/modułów nadal wymagane; Economy jest planowana, nieukończona.

## Dokumentacja
- [[01 - Architektura/Architektura serwera]]
- [[02 - LOWHUB Core/LOWHUB Core - status i architektura]]
- [[03 - Baza danych/Baza danych]]
- [[04 - Konfiguracja/Konfiguracja serwera]]
- [[05 - Testy i błędy/Testy i znane ryzyka]]
- [[06 - Plan rozwoju/Plan rozwoju]]
- [[07 - Historia decyzji/Historia decyzji]]
- [[08 - Organizacja/Promocja i organizacja]]

## Zasady
1. Oznaczać elementy jako wykonane, przetestowane, planowane lub wymagające weryfikacji.
2. BUILD SUCCESS oznacza kompilację, nie test runtime.
3. Sprawdzać walidację, limity, przypadki brzegowe, obsługę błędów i zgodność architektury.
4. Nie wykonywać blokującego DB I/O na głównym wątku Minecrafta.
5. Nie commitować haseł, tokenów ani danych dostępowych.
6. Zachowywać historię decyzji; zmiany dopisywać, nie usuwać po cichu.

Ostatnia aktualizacja: 2027-01-02.
