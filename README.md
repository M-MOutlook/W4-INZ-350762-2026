# W4-IN--350762-2026
Pliki istalacyjne pracy inżynierskiej

frontend/ – skompilowana aplikacja kliencka Angular,
frontend/ekapi/ – pliki warstwy serwerowej (API w PHP),
frontend/ekapi/scripts/ – pliki skryptów
db/ – plik ze strukturą i danymi startowymi bazy danych (db_schema.sql),
/frontend/ekapi/composer.json  oraz /frontend/ekapi/composer.lock – pliki zależności PHP (dostawca Firebase JWT).

Instalacja systemu przebiega w następujących krokach:
Skopiować zawartość folderu frontend/ do katalogu dostępnego z poziomu serwera HTTP (np.: /var/www/html/frontend/).
Utworzyć bazę danych MySQL o wybranej przez użytkownika nazwie, następnie zaimportować dostarczony plik strukturalny tabeli:
  mysql -u root -p <NAZWA> < db/db_schema.sql
Z poziomu folderu ekapi/ zainstalować zależności PHP za pomocą polecenia:
	composer install –no-dev
Wypełnić dane niezbędne do połączenia z bazą danych w pliku ekapi/dbcon.php.
Ustawić statyczny adres IP maszyny pełniącej rolę serwera.
Skonfigurować adres API w pliku frontend/assets/config.json.
System dostarczany jest z wstępnie utworzonym kontem administratora o danych logowania:
Nazwa użytkownika: admin.
Hasło domyślne: admin123.
