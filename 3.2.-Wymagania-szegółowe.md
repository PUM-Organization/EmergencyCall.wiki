**1. Wykrywanie upadków w oparciu o sensory w telefonie** – jedyną możliwością wykrycia upadku jest wykorzystanie dostępnych w telefonie czujników ruchu. Skanowanie sensorów powinno odbywać się z jak najmniejszą częstotliwością zapewniającą prawidłowe działanie. Jest to związane z większym poborem mocy przez telefon przy częstszym skanowaniu.

**2. Alarmowanie użytkownika o wykrytym upadku** - osoba korzystająca z aplikacji powinna być świadoma tego, że system wykrył niebezpieczną sytuacje. Ma to swoje uzasadnienie szczególnie w
przypadku fałszywych alarmów, gdzie poinformowany o tym zdarzeniu użytkownik, będzie mógł anulować ostrzeżenie.

**3. Możliwość anulowania alarmu w sytuacji błędnego rozpoznania** – użytkownik powinien być w stanie dezaktywować alarm w przypadku fałszywego wykrycia upadku. Anulowanie powinno być możliwe przez pewien czas (np. 30 sekund), po którym nastąpi realizacja ustalonych działań alarmujących.

**4. Podejmowanie określonych działań po upadku** - wysłanie SMS-a do bliskich - użytkownik powinien mieć możliwość wybrania osoby lub osób, które chce poinformować o zdarzeniu. Wiadomość musi zawierać informacje o lokalizacji użytkownika, które pomogą w jego znalezieniu. 

**5. Uzyskiwanie współrzędnych geograficznych z odbiornika GPS** – Dane powinny być cyklicznie odczytywane, tak aby odbiornik mógł szybko ustalić pozycję użytkownika (tzw. warm/hot start).

**6. Praca aplikacji (serwisu) w tle, bez konieczności interakcji z użytkownikiem** - aplikacja powinna być niewidoczna dla użytkownika w codziennym użytkowaniu telefonu. Jedynymi sytuacjami, kiedy użytkownik ma kontakt z aplikacją jest zmiana ustawień oraz wykrycie upadku.

**7. Automatyczne uruchomienie wraz ze startem systemu** – aplikacja powinna wymagać jak najmniejszego udziału użytkownika. Jednym z takich wymagań jest uruchomienie aplikacji w trybie niewidocznym dla użytkownika zaraz po starcie systemu.

**8. Interfejs graficzny ułatwiający obsługę osobom starszym** – widoki aplikacji powinny być zaprojektowane z użyciem dużych czcionek oraz przycisków znacznej wielkości. Ponadto ważna jest intuicyjność i prostota rozwiązania.

**9. Aplikacja musi działać poprawnie na urządzeniach z system operacyjnym Android 4.0 i nowszymi** – zdecydowana większość urządzeń na rynku spełnia to wymaganie. Jest ono podyktowane zmianami
w funkcjonalności oraz API, które nastąpiły w wersji 4.0.

**10. Wykrywanie upadku w czasie nie dłuższym niż 5 sekund po zdarzeniu** - algorytm powinien zapewniać odpowiedź na zdarzenie w czasie, który nie będzie groźny dla użytkownika (np. reakcja po 15 minutach może być niebezpieczna dla zdrowia i życia). Określony czas 5 sekund jest wystarczający dla wykonania niezbędnych obliczeń oraz jest pewnego rodzaju kompromisem pomiędzy responsywnością aplikacji i oszczędzaniem energii.

