Welcome to the **EmergencyCall**(beta) wiki!


**1. Informacje wstępne**

Aplikacja EmergencyCall została stworzona w ramach przedmiotu Programowanie Urządzeń Mobilnych przez studentów Elektroniki i telekomunikacji na Wojskowej Akademii Technicznej im. Jarosława Dąbrowskiego w Warszawie pod kierunkiem mgr inż. Marcina Głowackiego. Jej twórcami są Daniel Karwowski, Jarosław Kryśpiński, Kamil Małkowski i Andrzej Dziwiński. 


**3. Szczegółowy opis aplikacji - kamienie milowe**

Projekt EmergencyCall został napisany w środowisku programistycznym Android Studio w języku Java. 

**a) Stworzenie graficznego interfejsu użytkownika**

**b) Odczyt oraz weryfikacja danych z akcelerometru**

W celu odczytywania danych z akcelerometru została napisana prosta aplikacja sczytująca wartości ze wszystkich osi akcelerometru oraz zapisująca dane do arkusza obliczeniowego w formacie csv. Po stronie użytkownika aplikacja składała się z klawisza startu - uruchamiającego zapisywanie danych, klawisza stopu - zatrzymującego zapis i aktualnych wskazań akcelerometru na poszczególnych osiach. Aby wywołać aplikację EmergencyCall potrzeba poddać urządzenie odpowiedniemu przeciążeniu, dlatego grupa PUM-Organization przeprowadziła szereg testów symulując normalne funkcjonowanie urządzenia oraz nagły wypadek. Wyniki testów zostały zamieszczone w poniższych linkach: http://postimg.org/image/v4egq861z/
http://postimg.org/image/st2mh7wib/  <br>
http://screenshooter.net/102445826/bimouxb <br>
Na osi odciętych są numery kolejnych próbek pobieranych z akcelerometr, natomiast na osi rzędnych umieszczono pierwiastek z sumy kwadratów wszystkich składowych wartości pobieranych z akcelerometru. 

**c) Odczyt danych z odbiornika GPS**

Dane z odbiornika GPS są cyklicznie odczytywane, tak aby odbiornik mógł szybko ustalić pozycję użytkownika (tzw. warm/hot start).

**d) Wysłanie krótkiej wiadomości tekstowej, bądź wiadomości e-mail do osoby bliskiej lub służb ratowniczych**