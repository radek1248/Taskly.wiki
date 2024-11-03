# Wstępny plan

## 1. Profil Użytkownika
- Każdy użytkownik (Admin/User) może mieć profil z kluczowymi informacjami jak dane kontaktowe, biografia, specjalizacja, media społecznościowe.
- Personalizacja: Możliwość dodawania zdjęcia profilowego, linków do mediów społecznościowych, krótkiej biografii. 
- **Uprawnienia dostępu**: Opcja, aby tylko wybrane sekcje profilu były widoczne dla innych użytkowników lub tylko dla admina. *

## 2. System Notyfikacji i Przypomnień
- Powiadomienia push: Automatyczne powiadomienia o nowych wiadomościach, zmianach w kalendarzu lub aktualizacjach w to-do.
- **Przypomnienia o deadlinach**: Notyfikacje zbliżających się terminów zadań, wydarzeń lub współprac. *
- Alerty priorytetowe: Admin może oznaczyć określone zadania lub terminy jako „ważne”, co wywoła dodatkowe przypomnienia.

## 3. Zaawansowany System Briefów
- Podział na sekcje: Struktura briefów podzielona na różne sekcje, takie jak cele, harmonogram, budżet, wymagania kreatywne, z automatycznymi miejscami na wypełnienie.
- **Historia zmian**: Wersjonowanie briefów, aby można było przeglądać, kto wprowadzał zmiany i kiedy. *
- **Podgląd dla klienta**: Możliwość udostępnienia streszczenia briefu do wglądu zewnętrznym osobom (np. klientom). *

## 4. Zaawansowane Statystyki i Raporty (dodatkowe jak starczy czasu)
- **Śledzenie zaangażowania**: Analizy w czasie rzeczywistym, z automatycznym wykrywaniem „viralowych” postów. *
- **Raporty porównawcze**: Analiza wyników kampanii w oparciu o ustalone KPI, porównanie z poprzednimi postami, co pozwala ocenić postęp i trend. *
- **Eksport raportów**: Możliwość generowania raportów w PDF lub CSV do prezentacji dla klientów lub dla celów analitycznych. *

## 5. Automatyzacja Współpracy
- **Template’y współprac**: Gotowe szablony dla różnych rodzajów współprac, które można modyfikować i dostosowywać. *
- Checklisty dla kampanii: Lista kontrolna dla każdego projektu z punktami do odhaczenia (np. zatwierdzenie briefu, publikacja postów, raportowanie wyników).
- **Śledzenie zatwierdzeń**: System zatwierdzania materiałów (postów, grafik, video), który pozwala użytkownikom i adminowi na dodawanie komentarzy, zmian i oznaczeń „zaakceptowane”. *

## 6. Moduł Zarządzania Kontaktem
- **Książka kontaktów**: Baza danych współpracowników, klientów, partnerów biznesowych z dodatkowymi informacjami jak preferencje kontaktu, historia współpracy. *
- Automatyczne przypomnienia o follow-up’ach: Po zakończeniu kampanii system może przypominać o dalszej komunikacji z klientem.

## 7. Funkcja Zarządzania Zasobami (dodatkowe jak starczy czasu)
- **Biblioteka zasobów**: Przechowywanie plików graficznych, video, dokumentów związanych z kampanią lub profilem użytkownika. *
- **Tagowanie i kategoryzacja**: Możliwość dodawania tagów do materiałów, aby łatwo je odnaleźć (np. logo, grafiki promocyjne). *
- **Zarządzanie wersjami plików**: Historia wersji dokumentów lub grafik, aby łatwo wrócić do wcześniejszej wersji. *

## 8. Moduł Analityki Trendów w Mediach Społecznościowych (dodatkowe jak starczy czasu)
- **Analiza hashtagów**: Narzędzie do monitorowania, jakie hashtagi są popularne w danym momencie w mediach społecznościowych. *
- **Analiza sentymentu**: Analiza reakcji i komentarzy pod postami (pozytywne, negatywne, neutralne). *
- **Monitorowanie konkurencji**: Śledzenie aktywności konkurencji w social media, aby zobaczyć, jak wypadają nasze wyniki na tle branży. *

## 9. Funkcja Feedbacku i Oceny
- Ocena kampanii przez użytkowników: Możliwość, aby użytkownicy lub admin ocenili zakończone kampanie, co pozwoli na naukę na przyszłość.
- **Moduł komentarzy**: Użytkownicy mogą dodawać swoje spostrzeżenia, sugestie, co pozwala na bardziej interaktywną współpracę. *
- **Ankiety**: Krótkie ankiety dla zespołu lub klientów, aby ocenić poziom zadowolenia z wyników kampanii. *

## 10. Personalizacja Dashboardu 
- **Moduł widżetów**: Użytkownik może dodawać, usuwać lub przenosić różne widżety (np. statystyki, listę zadań, timeline), aby dashboard lepiej odpowiadał jego potrzebom. *
- **Kolorystyka i motywy**: Możliwość personalizacji kolorystyki i stylu dashboardu.

## Role Użytkowników i Ich Uprawnienia

### Admin
Ma pełny dostęp do wszystkich funkcji, wgląd w ustawienia aplikacji, zarządzanie dostępami oraz edycję zawartości, którą tworzą inni użytkownicy.

**Uprawnienia Admina:**
- Dashboard: Może dostosowywać i zarządzać widgetami na Dashboardzie, dodawać nowe sekcje oraz przypisywać je do odpowiednich użytkowników.
- Timeline/Kalendarz: Może dodawać, edytować i usuwać wydarzenia, zatwierdzać propozycje wydarzeń od innych użytkowników oraz oznaczać wydarzenia jako „publiczne” lub „prywatne”.
- Lista To-Do: Admin może tworzyć zadania, które będą widoczne dla całego zespołu lub tylko dla niego; ma też możliwość edycji i oznaczania przypomnień jako „publiczne”.
- Briefy reklamowe: Tworzy i modyfikuje briefy, które będą widoczne dla sztabu managerskiego i użytkowników. Może również oznaczać status briefu jako „zatwierdzony” lub „w trakcie realizacji”. 
- Statystyki i raporty: Może generować raporty kampanii, przeglądać wyniki wszystkich użytkowników, a także udostępniać je klientom. *
- Komunikator: Może prowadzić rozmowy z wszystkimi użytkownikami i ma wgląd w wiadomości wysyłane przez sztab managerski i użytkowników do klientów. *

### Sztab Managerski
Zarządza poszczególnymi osobami (użytkownikami) oraz kampaniami. Ma dostęp do edytowania treści oraz komunikowania się z klientami i użytkownikami.

**Uprawnienia Sztabu Managerskiego:**
- Dashboard: Widzi dostosowany dashboard z najważniejszymi informacjami o użytkownikach, statystykami kampanii oraz harmonogramem współprac.
- Timeline/Kalendarz: Może dodawać oraz proponować wydarzenia do kalendarza, komentować, ale potrzebuje zgody Admina na publikację ważnych terminów. *
- Lista To-Do: Może tworzyć zadania dla swoich podopiecznych oraz ustawiać priorytety dla kluczowych zadań. Widziana przez nich lista uwzględnia przypomnienia stworzone przez innych członków zespołu. *
- Briefy reklamowe: Może przeglądać briefy, dodawać uwagi i współpracować nad ostateczną wersją. Może też kontaktować się bezpośrednio z klientem przez system komentarzy w briefie. *
- Statystyki i raporty: Ma dostęp do wyników swoich podopiecznych, może generować raporty dla klientów, analizować skuteczność kampanii.
- Komunikator: Może komunikować się z Adminem, klientami oraz użytkownikami, delegować zadania i informować ich o aktualizacjach kampanii.

### User (Osoba zarządzana)
Osoba, której działania są monitorowane i koordynowane w systemie. Ma ograniczony dostęp do edytowania elementów publicznych, a większość treści i zadań widzi w formie przydzielonej przez sztab managerski i admina.

**Uprawnienia Usera:**
- Dashboard: Widzi dostosowany widok swojego harmonogramu, listy zadań oraz statystyk własnych postów.
- Timeline/Kalendarz: Może tworzyć wydarzenia „prywatne” lub sugerować je jako „publiczne”, co wymaga zatwierdzenia przez Admina lub sztab managerski. *
- Lista To-Do: Może edytować listę zadań dla własnych potrzeb i oznaczać, które mają być widoczne tylko dla niego, a które dla zespołu managerskiego. Ma ograniczoną możliwość edycji „publicznych” przypomnień. *
- Briefy reklamowe: Może przeglądać informacje zawarte w briefach, dodawać uwagi oraz zaznaczać swoje preferencje, lecz nie ma pełnych uprawnień do ich edytowania.
- Statystyki i raporty: Widzi statystyki swoich postów, może analizować efektywność kampanii i sprawdzać trendy.
- Komunikator: Może komunikować się bezpośrednio ze sztabem managerskim oraz z Adminem, otrzymywać wiadomości i aktualizacje kampanii.

### Profile Przedstawicieli Firm (Klienci)
Reprezentują firmy współpracujące, mają wgląd w wyniki kampanii i ich postęp, ale ograniczony dostęp do edycji zawartości.

**Uprawnienia Klienta:**
- Dashboard: Klient widzi dostosowane widżety z kluczowymi danymi, które dotyczą ich współpracy, jak brief, kalendarz kampanii, wyniki analizy postów.
- Timeline/Kalendarz: Widzi tylko wydarzenia związane ze swoją współpracą, bez możliwości edycji. *
- Lista To-Do: Widzi tylko przypomnienia i zadania związane z projektem, które są widoczne publicznie, bez możliwości edytowania. *
- Briefy reklamowe: Ma dostęp do finalnej wersji briefu oraz historii zmian, aby śledzić postęp kampanii.
- Statystyki i raporty: Może przeglądać statystyki związane ze swoimi projektami i generować raporty wyników. *
- Komunikator: Może kontaktować się bezpośrednio z sztabem managerskim oraz z adminem w celu monitorowania postępów lub przekazania uwag.

### Elementy Dashboardu
#### Kalendarz i Timeline
Wyświetla harmonogram wydarzeń oraz przypomnienia i zadania z listy To-Do.
Każdy użytkownik widzi kalendarz dostosowany do swoich uprawnień:
- Admin: Widzi wszystkie wydarzenia, może przeglądać, dodawać, edytować oraz oznaczać wydarzenia jako publiczne lub prywatne.
- Sztab Managerski: Widzi wszystkie wydarzenia dotyczące swoich użytkowników, może dodawać komentarze i proponować nowe wydarzenia.
- User: Widzi wydarzenia, w których uczestniczy, może dodać prywatne przypomnienia.
- Klient: Widzi kalendarz wydarzeń związanych z kampanią bez możliwości edytowania. *

#### Lista To-Do
Zorganizowana lista zadań, która może być filtrowana po tagach, priorytetach oraz terminach.
Dostępne funkcje:
- Admin: Może dodawać i edytować zadania, ustawiać je jako publiczne lub prywatne.
- Sztab Managerski: Może dodawać przypomnienia dla swoich użytkowników.
- User: Może edytować zadanie i dodawać zadania, które będą wyświetlać się tylko u niego.
- Klient: Widzi zadania przypisane do projektu. *

#### Moduł Briefów Reklamowych
Wyświetla streszczenie i szczegóły kampanii.
Funkcje:
- Admin i Sztab Managerski: Pełna edycja briefu. 
- User: Widzi jedynie finalną wersję z opcją dodawania komentarzy. 
- Klient: Wgląd do wersji końcowej i historia zmian. *

#### Statystyki i Raporty *
Widżet wyświetla dane dotyczące zaangażowania, zasięgu oraz popularności postów.
Uprawnienia:
- Admin i Sztab Managerski: Generowanie pełnych raportów. *
- User: Podgląd wyników własnych kampanii. *
- Klient: Dostęp do statystyk swoich kampanii. *

#### Komunikator *
Służy do szybkiej komunikacji między użytkownikami, z opcją oznaczania wiadomości jako ważne.
Uprawnienia:
- Admin: Może kontaktować się z wszystkimi użytkownikami. *
- Sztab Managerski: Może prowadzić rozmowy z użytkownikami oraz klientami. *
- User: Komunikacja z zespołem managerskim i Adminem. *
- Klient: Może kontaktować się z Adminem i sztabem managerskim w sprawach związanych z kampanią. *
