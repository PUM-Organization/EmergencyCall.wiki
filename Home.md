Welcome to the **EmergencyCall**(beta) wiki!

**Spis treści:**

1.  Informacje wstępne</br>
2.  Cele projektu</br>
3.  Szczegółowy opis aplikacji - kamienie milowe </br>
  a) Stworzenie graficznego interfejsu użytkownika </br>
  b) Odczyt oraz weryfikacja danych z akcelerometru</br>
  c) Odczyt danych z odbiornika GPS</br>
  d) Wysłanie krótkiej wiadomości tekstowej, bądź wiadomości e-mail do osoby bliskiej lub służb ratowniczych</br>
 
**1. Informacje wstępne**</br>
Aplikacja EmergencyCall została stworzona w ramach przedmiotu Programowanie Urządzeń Mobilnych przez studentów Elektroniki i telekomunikacji na Wojskowej Akademii Technicznej im. Jarosława Dąbrowskiego w Warszawie pod kierunkiem mgr inż. Marcina Głowackiego. Jej twórcami są Daniel Karwowski, Jarosław Kryśpiński, Kamil Małkowski i Andrzej Dziwiński. 

**2. Cele projektu**</br>
Celem grupy PUM-Organization jest stworzenie projektu EmergencyCall na platformę Android, która będzie przeznaczona szczególnie dla osób w podeszłym wieku oraz osób cierpiących na rożne choroby np. epilepsję. Jej zadaniem będzie emitowanie sygnału dźwiękowego oraz poinformowanie osoby bliskiej lub służb ratowniczych o wypadku (nagłej utracie równowagi), a także podanie współrzędnych geograficznych miejsca zdarzenia odczytanych z odbiornika GPS. Aplikacja EmergencyCall będzie jednorazowo uruchamiana i konfigurowana, po czym będzie przechodzić do pracy w tle, nie przeszkadzając użytkownikowi w normalnej obsłudze urządzenia.

**3. Szczegółowy opis aplikacji - kamienie milowe**</br>
Projekt EmergencyCall został napisany w środowisku programistycznym Android Studio w języku Java. 

**a) Stworzenie graficznego interfejsu użytkownika**</br>

**b) Odczyt oraz weryfikacja danych z akcelerometru**</br>
W celu odczytywania danych z akcelerometru została napisana prosta aplikacja sczytująca wartości ze wszystkich osi akcelerometru oraz zapisująca dane do arkusza obliczeniowego w formacie csv. Po stronie użytkownika aplikacja składała się z klawisza startu - uruchamiającego zapisywanie danych, klawisza stopu - zatrzymującego zapis i aktualnych wskazań akcelerometru na poszczególnych osiach. Aby wywołać aplikację EmergencyCall potrzeba poddać urządzenie odpowiedniemu przeciążeniu, dlatego grupa PUM-Organization przeprowadziła szereg testów symulując normalne funkcjonowanie urządzenia oraz nagły wypadek. Wyniki testów zostały zamieszczone na stronie: https://github.com/PUM-Organization/EmergencyCall/graphs. 

**c) Odczyt danych z odbiornika GPS**</br>

**d) Wysłanie krótkiej wiadomości tekstowej, bądź wiadomości e-mail do osoby bliskiej lub służb ratowniczych**</br>