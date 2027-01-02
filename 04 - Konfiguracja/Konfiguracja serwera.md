# Konfiguracja i środowisko LOWHUB

## Środowisko developerskie
- Windows 11, PowerShell 5.1.
- Java 21.0.13.1 Microsoft LTS.
- Maven 3.10.3 w `C:\Tools\apache-maven`.
- Projekt Core: `C:\Users\dawid\Desktop\LOWHUB-CORE`.
- Lokalny serwer: folder `LOWHUB-LOCAL`, Paper 1.21.4, świat Void.

## Naprawione problemy
- Maven początkowo nie był w PATH — skonfigurowano.
- Wcześniej używana Java 1.8 — przełączono na Java 21.
- Problem z nazwą `paper.jar.jar`.
- Nieprawidłowy/zduplikowany prolog XML w pom.xml — poprawiono; `mvn validate` PASS.
- Kolejne `mvn clean package` kończyły się BUILD SUCCESS.

## Pluginy i konfiguracja
- Multiverse-Core — dodatkowe światy.
- LuckPerms — uprawnienia.
- HikariCP — pula DB w LOWHUB Core.
- FancyHolograms na Paper 1.21.4 nie działał zgodnie z oczekiwaniami; wymaga ponownej weryfikacji wersji i konfiguracji.

## TAB — wymagania
- Branding LOWHUB, liczba online, sklep `www.LOWHUB.PL`, Discord, lobby/status.
- Tekst „NIE SKANUJ KODÓW QR” bez animacji.
Nie zmieniać bez wyraźnego polecenia: kolejności scoreboardu, usuwania pustych wpisów ani tymczasowego placeholdera Vault (zostawić do czasu gotowego LOWHUB Economy).
Przy edycji zachować niezamówione sekcje configu i zweryfikować YAML oraz zgodność wersji pluginu.
