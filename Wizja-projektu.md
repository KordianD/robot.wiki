# Wizja projektu
Celem jest stworzenie modułu sterowania robotem przez Bluetooth dla aplikacji InFun.
## Działanie
* Gracz, który wygrał daną rundę zostaje przekierowany przez główną aplikację na stronę sterowania robotem.
* Gdy gracz naciśnie przycisk, aplikacja wysyła odpowiednią komendę do robota przez port szeregowy na Bluetooth.
    * Korzystamy z Bluez (oficjalny stack Bluetooth dla Linuxa).
    * Komputer będzie parować się z robotem przy uruchamianiu serwera (albo przed).
* Kiedy okres kontroli nad robotem dobiegnie końca, gracz jest przekierowywany na stronę z grami, a zabezpieczenie jest zwalniane.
## Zagadnienia
* Przekierowywanie / komunikacja z głównym serwerem
* Zapewnienie połączenia przez Bluetooth
* Zabezpieczenie przed udostępnieniem kontroli kilku graczom jednocześnie lub przejęciu kontroli przez jednego gracza