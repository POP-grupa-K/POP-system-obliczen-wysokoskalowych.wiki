# Testy akceptacyjne

Scenariusze testowe:
* Dodanie aplikacji do AppStore
* Wyświetlenie szczegółów aplikacji
* Usunięcie aplikacji z AppStore
* Zmiana nazwy aplikacji
* Zmiana opisu aplikacji
* Zmiana zdjęcia aplikacji
* Dodanie oceny aplikacji
* Zmiana oceny aplikacji
* Usunięcie oceny aplikacji

### 1. Dodanie aplikacji do AppStore
PRE: Klient jest na stronie AppStore

Scenariusz główny:
1. Klient klika przycisk “ADD” oznaczający dodanie aplikacji
2. System wyświetla formularz dodawania aplikacji z polami: nazwa aplikacji, opis aplikacji, zdjęcie aplikacji
3. Klient odsyła wypełniony formularz
4. System wyświetla stronę AppStore z dodaną przed chwilą aplikacją i komunikatem o dodaniu aplikacji.

Scenariusz alternatywny (błędy w formularzu):   
{1. - 3. scenariusz główny}  
4a. System podkreśla na czerwono pola formularza, które użytkownik musi poprawić

### 2. Wyświetlenie szczegółów aplikacji
PRE: Klient jest na stronie AppStore

Scenariusz główny:
1. Klient klika w komponent aplikacji.
2. System wyświetla okno szczegółów aplikacji.

### 3. Usunięcie aplikacji z AppStore
PRE: Klient jest na strobue szczegółów aplikacji

Scenariusz główny:
1. Klient klika przycisk "DELETE".
2. System usuwa aplikację.

### 4. Zmiana nazwy aplikacji
PRE: Klient jest na stronie szczegółów aplikacji

Scenariusz główny:
1. Klient klika przycisk "EDIT".
2. System wyświetla formularz z danymi aplikacji.
3. Klient wpisuje dane i wysyła formularz ze zmienioną nazwą aplikacji. 
4. System wyświetla okno szczegółów aplikacji z informacją o zmianie nazwy aplikacji.

Scenariusz alternatywny(istnieje aplikacja o takiej nazwie):  
{1.-3. scenariusz główny}  
4a. System wyświetla okno szczegółów aplikacji z informacją, że nie udało się zmienić nazwy aplikacji.

### 5. Zmiana opisu aplikacji
PRE: Klient jest na stronie szczegółów aplikacji

Scenariusz główny:
1. Klient klika przycisk "EDIT".
2. System wyświetla formularz z danymi aplikacji.
3. Klient wpisuje wysyła formularz ze zmienionym opisem aplikacji
4. System wyświetla okno szczegółów aplikacji z nowymi danymi

### 6. Zmiana zdjęcia aplikacji
PRE: Klient jest na stronie szczegółów aplikacji

Scenariusz główny: 
1. Klient  klika przycisk “EDIT”.
2. System wyśwtetla formularz z danymi aplikacji.
3. Klient wybiera opcję “CHANGE PHOTO”.
4. System wyświetla okno wyboru plików.
5. Klient wczytuje plik.
6. System wyświetla okno szczegółów aplikacji ze zmienionym zdjęciem.

Scenariusz alternatywny(klient nie wybrał pliku):    
{1. - 4. scenariusz główny}  
5a. Klient anuluje wybór pliku.   
6a. System wyświetla okno szczegółów aplikacji.

### 7. Dodanie oceny aplikacji
PRE: Klient jest na stronie szczegółów aplikacji

Scenariusz główny:
1. Klient wpisuje recenzję aplikacji.
2. Klient klika przycisk “ADD COMMENT”.
3. System wyświetla okno szczegółów aplikacji ze zaktualizowanym widokiem oceny klienta. 

Scenariusz alteratywny(klient anulował dodawanie oceny):    
{1. - 2. scenariusz główny}      
3a. Klient klika przycisk "CANCEL".  
4. System czyści pole komentarza.

### 8. Zmiana oceny aplikacji
PRE: Klient jest na stronie szczegółów aplikacji

Scenariusz główny: 
1. Klient klika ikonę ołówka.
2. Klient wybiera ocenę aplikacji.
3. Klient wpisuje recenzję aplikacji.
4. Klient klika przycisk “CONFIRM”.
5. System wyświetla okno szczegółów aplikacji ze zaktualizowanym widokiem oceny klienta.

Scenariusz alternatywny (klient anulował dodawanie oceny):  
{1. - 3. scenariusz główny}    
4a. Klient klika przycisk "CANCEL".  
5a. System wyświetla okno szczegółów  aplikacji.

### 9. Usunięcie oceny aplikacji
PRE: Klient jest na stronie szczegółów aplikacji

Scenariusz główny: 
1. Klient klika ikonę kosza.   
[System usuwa ocenę]  
2. System wyświetla okno szczegółów aplikacji.
