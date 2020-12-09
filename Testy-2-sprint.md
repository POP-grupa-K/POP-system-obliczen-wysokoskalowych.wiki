# Testy akceptacyjne i z poziomu systemu

Scenariusze testowe:
* Wyświetlenie listy zadań
* Wyświetlenie szczegółów zadania
* Uruchomienie zadania
* Zatrzymanie zadania
* Usunięcie zadania
* Sprawdzenie statusu zadania
* Dodanie zadania do kokpitu (z poziomu appstore)
* Dodanie zadania do kokpitu (z poziomu szczegółów aplikacji)


## 1. Wyświetlenie listy zadań  
### Testy akceptacyjne  
PRE: Klient jest zalogowany.  

Scenariusz główny:  
1. Klient klika w zakładkę “Kokpit obliczeń” w menu bocznym.  
2. System wyświetla widok kokpitu obliczeń z listą zadań.  

### Testy z poziomu systemu  
PRE: Klient jest zalogowany.

Scenariusz główny:  
1. Klient klika  w zakładkę “Kokpit obliczeń” w menu bocznym.  
2. System pobiera z bazy danych listę zadań.  
3. System wyświetla okno kokpitu obliczeń z listą zadań.

## 2. Wyświetlenie szczegółów zadania
### Testy akceptacyjne
PRE: Klient jest na stronie kokpit obliczeń.

Scenariusz główny:
1. Klient klika w nazwę zadania, którego szczegóły chce wyświetlić.
2. System wyświetla okno ze szczegółami zadania.

### Testy z poziomu systemu
PRE: Klient jest na stronie kokpitu obliczeń.  

Scenariusz główny:
1. Klient klika w nazwę zadania, którego szczegóły chce wyświetlić.
2. System pobiera ID zadania.
3. System pobiera z bazy danych informacje o zadaniu.
4. System wyświetla okno ze szczegółami zadania.


## 3. Uruchomienie zadania
### Testy akceptacyjne
PRE: Klient jest na stronie kokpitu obliczeń.

Scenariusz główny:
1. Klient klika przycisk "START" w wierszu zadania, które chce uruchomić.  
2. System uruchamia zadanie.
3. System wyświetla informację o uruchomieniu zadania. 
4. System aktualizuje zużycie kredytów.  

Scenariusz alternatywny (Zadanie jest już uruchomione):   
1. System wyświetla przycisk "START", który jest nieaktywny.

### Testy z poziomu systemu
PRE: Klient jest na stronie kokpitu obliczeń.

Scenariusz główny:  
1. Klient klika przycisk “START” w wierszu zadania, które chce uruchomić.  
2. System pobiera ID zadania.
3. System przekazuje polecenie uruchomienia do TaskManagera.
4. System uruchamia zadanie.  
5. System zmienia stan zadania w bazie danych.  
6. System wyświetla klientowi informację o uruchomieniu zadania.  
7. System pobiera dane o zużyciu kredytów z TaskManagera. 
8. System wyświetla dane o zużyciu kredytów.

## 4. Zatrzymanie zadania
### Testy akceptacjne
PRE: Klient jest na stronie kokpitu obliczeń.

Scenariusz główny:
1. Klient klika przycisk "TERMINATE" w wierszu zadania, które chce zatrzymać.
2. System kończy zadanie.  
3. System wyświetla informację o zakończeniu zadania.

Scenariusz alternatywny(zadanie jest już uruchomione):   
1. System wyświetla przycisk "TERMINATE", który jest nieaktywny.

### Testy z poziomu systemu
PRE: Klient jest na stronie kokpitu obliczeń.  
Scenariusz główny:
1. Klient klika przycisk “TERMINATE” w wierszu zadania, które chce zatrzymać.
2. System pobiera ID zadania.
3. System przekazuje polecenie zatrzymania zadania do TaskManagera.
4. System zatrzymuje zadanie.  
5. System zmienia stan zadania w bazie danych.
6. System wyświetla klientowi informację o zatrzymaniu zadania.
7. System pobiera dane o zużyciu kredytów z TaskManagera.  
8. System wyświetla dane o zużyciu kredytów.  

## 5. Usunięcie zadania
### Testy akceptacyjne
PRE: Klient jest na stronie kokpitu obliczeń.

Scenariusz główny:
1. Klient klika przycisk "DELETE" w wierszu zadania, które chce usunąć.  
2. System wyświetla klientowi informację o usunięciu zadania.  

Scenariusz alternatywny (zadanie jest już uruchomione):  
1. System wyświetla przycisk "DELETE", który jest nieaktywny.  

### Testy z poziomu systemu  
PRE: Klient jest na stronie kokpitu obliczeń.  
Scenariusz główny:
1. Klient klika przycisk “DELETE” w wierszu zadania, które chce usunąć.
2. System pobiera ID zadania.  
3. System usuwa zadanie z bazy danych.  
4. System wyświetla klientowi informację o usunięciu zadania.  

## 6. Sprawdzenie statusu zadania
### Testy akceptacyjne  
PRE: Klient jest zalogowany.

Scenariusz główny: 
1. Klient  wyświetla okno kokpitu obliczeń.
2. System wyśwtetla listę zadań wraz z ich statusami.

### Testy z poziomu systemu  
PRE: Klient jest zalogowany.  
Scenariusz główny:
1. Klient wyświetla okno kokpitu obliczeń.  
2. System pobiera dane o wszystkuch zadaniach oraz ich statusach.  
3. System wyświetla listę zadań wraz z ich statusami.  

## 7. Edycja danych zadania
### Testy akceptacyjne
PRE: Klient jest na stronie kokpitu obliczeń.

Scenariusz główny:
1. Klient klika w nazwę zadania którego szczegóły chce wyświetlić.
2. System wyświetla okno ze szczegółami zadania.
3. Klient klika przycisk “EDIT”.
4. System wyświetla formularz edycji zadania.  
5. Klient wysyła wypełniony formularz.
6. System aktualizuje widok kokpitu obliczeń z nowymi danymi zadania.     

Scenariusz alternatywny (Klient anuluje edycje zadania):    
{1. - 4. - scenariusz główny}    
5. Klient analuje wypełnianie formularza.  
6. System wyświetla widok kokpitu obliczeń.   

Scenariusz altermatywny (Zadanie jest uruchomione):   
{1. - 2. - scenariusz główny}  
3. System wyświetla przycisk "EDIT", który jest nieaktywny.   

### Testy z poziomu systemu
PRE: Klient jest zalogowany.   
Scenariusz główny:  
1. Klient klika w nazwę zadania, którego szczegóły chce wyświetlić.
2. System pobiera ID zadania.
3. System pobiera z bazy danych dane zadania.  
4. System wyświetla okno ze szczegółami zadania.
5. Klient klika przycisk "EDIT". 
6. System wyświetla formularz edycji zadania z wypełnionymi danymi aplikacji.  
7. Klient wysyła wypełniony formularz.
8. System przetwarza formularz.
9. System aktualizuje dane zadania w bazie danych.  
10. System aktualizuje widok kokpitu obliczeń z nowymi danymi zadania.  


## 8. Dodanie zadania do kokpitu (z poziomu appstore)
### Testy akceptacyjne
PRE: Klient jest na stronie appstore.

Scenariusz główny: 
1. Klient naciska przycisk "Add to cockpit".
2. System wyświetla formularz dodania nowego zadania.
3. Klient wpisuje nazwę zadania w polu "Task name".
4. Klient wypełnia liczbę kredytów.
5. Klient naciska przycisk "ADD".
6. System wyświetla komunikat "Added task to [nazwa_aplikacji]".

Scenariusz alternatywny (klient anuluje dodanie zadania):     
{1. - 4. scenariusz główny}    
5. Klient klika przycisk "CANCEL".  
6. System wyświetla stronę appstore.

### Testy z poziomu systemu
PRE: Klient jest na stronie appstore  
Scenariusz główny:
1. Klient naciska przycisk "Add to cockpit".
2. System pobiera formularz dodania nowego zadania.
3. System wyświetla formularz dodania nowego zadania.
4. Klient wpisuje nazwę zadania w polu "Task name".
5. Klient wypełnia liczbę kredytów. 
6. Klient naciska przycisk "ADD".
7. System pobiera dane z formularza.
8. System aktualizuje dane w bazie danych.
9. System wyświetla komunikat o dodaniu aplikacji.

## 9. Dodanie zadania do kokpitu (z poziomu szczegółów aplikacji) 
### Testy akceptacyjne
PRE: Klient jest na stronie appstore.

Scenariusz główny: 
1. Klient naciska na komponent wybranej aplikacji.   
2. System wyświetla okno szczegółów aplikacji.
3. Klient naciska przycisk "Add to cockpit".  
4. System wyświetla formularz dodania nowego zadania.
5. Klient wpisuje nazwę zadania w polu “Task name".  
6. Klient wypełnia liczbę kredytów.  
7. Klient naciska przycisk “ADD”.  
8. System wyświetla komunikat “Added task to [nazwa_aplikacji]".    

Scenariusz alternatywny(klient anuluje dodanie zadania):    
7. Klient naciska przycisk "CANCEL".   
8. System wyświetla szczegóły aplikacji.    

### Testy z poziomu systemu
PRE: Klient jest na stronie szczegółów aplikacji.  
Scenariusz główny:
1. Klient naciska na komponent wybranej aplikacji.
2. System pobiera z bazy danych szczegóły aplikacji.
3. System wyświetla szczegóły aplikacji.
4. Klient naciska przycisk "Add to cockpit".  
5. System pobiera pusty formularz dodania nowego zadania.
6. System wyświetla formularz dodania nowego zadania.
7. Klient wpisuje nazwę zadania w polu “Task name".  
8. Klient wypełnia liczbę kredytów.  
9. Klient naciska przycisk “ADD”. 
10. System pobiera dane z formularza. 
11. System aktualizuje dane w bazie danych. 
12. System wyświetla komunikat o dodaniu aplikacji. 