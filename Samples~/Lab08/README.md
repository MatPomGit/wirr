
# Lab 08: Wymyśl użyteczne 90 sekund XR

## Spis treści

- [Co będziesz badać](#co-będziesz-badać)
- [Jedno doświadczenie, trzy działania](#jedno-doświadczenie-trzy-działania)
- [Co zrobić na ocenę](#co-zrobić-na-ocenę)
- [Co sprawdzić w zapisanym wyniku](#co-sprawdzić-w-zapisanym-wyniku)
- [Jeden wniosek](#jeden-wniosek)
- [Oddanie całego bloku](#oddanie-całego-bloku)
- [Gdy stanowisko nie działa](#gdy-stanowisko-nie-działa)
- [Jak czytać schemat](#jak-czytać-schemat)


**Blok 04, część 2 z 2** · 90 minut · DESKTOP_SIM · 2.0.0-draft.3

**Pytanie:** Jak sprawdzić, czy mały demonstrator pomaga osiągnąć cel?

## Co będziesz badać

Demonstrator ma odbiorcę, jedno zadanie i rozpoznawalne zakończenie. Zmiana modułu ma usuwać problem użytkownika, nie tylko zmieniać wygląd. GUEST_HUMAN oznacza próbę z osobą, a GUEST_SIM test wcześniej zdefiniowanego scenariusza. Symulowany gość jest alternatywą dydaktyczną, ale nie stanowi badania zachowania człowieka.

## Jedno doświadczenie, trzy działania

Zacznij od 3.0. Kolejne poziomy rozwijają to samo doświadczenie. Możesz zakończyć na osiągniętym etapie i przejść do drugiego laboratorium bloku. Pracuj solo lub w parze; w parze zamieniajcie role operatora i obserwatora.

### 1. Uruchom gotowy demonstrator (3.0)

Otwórz Experience Studio i wybierz gotowy szablon inspekcji części. Uruchom bazę, sprawdź wskazane elementy i doprowadź zadanie do widocznego zakończenia. Zachowaj wynik bazowy. Nie zaczynaj od pustej sceny i nie pisz nowego kodu.

### 2. Zmień jeden moduł i wyjaśnij (3.5–4.0)

Dodaj do tego samego szablonu moduł wyróżniania aktualnie sprawdzanej części. Powtórz inspekcję, zachowując cel, części i sterowanie. Porównaj wynik z bazą (3.5). W jednym wniosku napisz, dla jakiego odbiorcy ta zmiana ma sens (4.0).

### 3. Dodaj informację zwrotną i sprawdź (4.5–5.0)

Dodaj drugi moduł: potwierdzenie zakończenia inspekcji. Uruchom przygotowany test GUEST_SIM, sprawdź sukces i błędy, a następnie popraw jedno ustawienie i ponów test (4.5). Pokaż działanie przez 60–90 s, wykonaj kontrpróbę przy drugim przygotowanym ustawieniu widoczności części i dopisz ograniczenie do tego samego wniosku (5.0). GUEST_SIM to symulowany scenariusz, nie badanie człowieka.

## Co zrobić na ocenę

| Poziom | Dowód z tego samego doświadczenia |
|---|---|
| 3.0 | Uruchom gotowy mini-demonstrator, użytkownik osiąga cel |
| 3.5 | Zmień jeden moduł i porównaj wynik |
| 4.0 | Wyjaśnij, dla jakiego użytkownika i problemu zmiana ma sens |
| 4.5 | Dobierz drugi moduł i sprawdź go w przygotowanym GUEST_SIM. Próbę GUEST_HUMAN, jeśli ją wykonasz, zapisz oddzielnie. |
| 5.0 | Ukaż zastosowanie w 60–90 s i jego ograniczenie na podstawie krótkiej kontrpróby |

Interpretację i ocenę końcową zatwierdza prowadzący.

## Co sprawdzić w zapisanym wyniku

| Wielkość | Jednostka | Kontrola |
|---|---|---|
| Cel, moduły i konfiguracje | opis | Zachowaj bazę, zmianę i poprawkę. |
| Sukces, błędy i źródło gościa | tak/nie / liczba | GUEST_SIM i GUEST_HUMAN są odrębne. |
| Czas pokazu i kontrpróba | s / opis | 60–90 s dotyczy pokazu, nie całej pracy. |

**Warunki porównania:** Ten sam cel i szablon w serii przed/po. Zmieniaj pojedynczy moduł przy porównaniu; drugi dodaj jako świadomą decyzję projektową.

**Nieważna próba:** Test prowadzony krok po kroku przez autora nie potwierdza samodzielnego wykonania. Błąd scenariusza gościa nie jest obserwacją błędu człowieka.

## Jeden wniosek

Próba GUEST_SIM sprawdza scenariusz, nie zachowanie człowieka. Ogranicz wniosek do trybu, który rzeczywiście zastosowano.

Demonstrator pomaga ___ w ___; kontrpróba pokazała ograniczenie ___.

## Oddanie całego bloku

1. Blok 04: Lab 07 i Lab 08. Zachowaj dwa osobne wyniki: numer labu, indeksy, grupę G1/G2, tryb danych, próby i osiągnięty etap. Od 4.0 dopisz jeden krótki wniosek na laboratorium.
2. Po każdym laboratorium zakończ Play i wybierz `WiRR → Nowe instrukcje → Przenieś wyniki do formularza raportu`. Wybierz zapisaną sesję właściwego bloku i bieżące laboratorium, a następnie otwórz `WiRR → Raporty → Formularz raportu laboratoryjnego`. Sprawdź numer labu i kompletność. Kliknij „Zapisz raport lokalnie (bez logowania)”. Unity zapisze JSON i rozpocznie wysyłkę. System automatycznie przekaże zgłoszenie do KIA-students/wirr. Nie zakładaj forka, nie używaj Git ani nie wysyłaj e-maila przy poprawnej wysyłce.
3. Na końcu bloku sprawdź potwierdzenie przyjęcia przez serwer dla obu laboratoriów. Sam zapis lokalny nie oznacza oddania. Przyjęcie przez serwer oznacza oczekiwanie na automatyczne przekazanie do repozytorium, a nie zatwierdzoną ocenę. W parze wystarczą dwa wyniki ze wspólnego stanowiska z oboma indeksami.
4. Brak potwierdzenia: zachowaj pliki i użyj „Wyślij ponownie zapisany raport”. Bez Internetu ponów po odzyskaniu połączenia. Jeśli nadal się nie udaje, zgłoś błąd prowadzącemu i awaryjnie wyślij lab07.json i lab08.json w ZIP WiRR-blok-04-G1-INDEKS.zip na m.pomianek@prz.edu.pl; temat: WiRR blok 04, grupa, indeksy. Wstaw własną grupę i indeksy; w parze wysyła jedna osoba.
5. Tylko gdy nie działa także eksport JSON, uzupełnij WiRR-blok-04-raport-awaryjny.md dla obu laboratoriów i wyślij ten jeden plik zamiast ZIP na ten sam adres. Zachowaj kopię. Nie dołączaj projektu Unity, slajdów ani dodatkowego sprawozdania.

## Gdy stanowisko nie działa

Po 5 minutach bez możliwości rozpoczęcia zgłoś prowadzącemu pierwszy błąd. Przejdź z jego pomocą do przygotowanego stanowiska desktop. Nie instaluj SDK, nie buduj APK ani nie pisz brakującego modułu. Zapisz rzeczywisty tryb i wykonane etapy; brakującej liczby nie zastępuj zerem.

Telefon i gogle nie są wymagane do żadnego progu. Nie zmieniaj komputera ani konfiguracji w trakcie porównania.

## Jak czytać schemat

**Jeden demonstrator:** Użyj gotowego szablonu inspekcji części. Rozwijasz jeden demonstrator i zachowujesz ten sam cel w kolejnych próbach.

**Dwie świadome zmiany:** Pierwszy moduł porównaj z bazą, drugi dobierz do celu. Poprawkę po teście zachowaj jako nową konfigurację.

**Nazwij źródło dowodu:** GUEST_SIM sprawdza ustalony scenariusz. GUEST_HUMAN dostarcza obserwacji konkretnej osoby; wyników nie opisuj zamiennie.

[Szablon tylko przy awarii eksportu JSON](../../Documentation~/WiRR2/WiRR-blok-04-raport-awaryjny.md).


---

<div style="break-before: page; page-break-before: always;"></div>

## Załączniki do druku

[Załącznik 1. Karta pomiarowa (08), Markdown do wydruku](https://github.com/MatPomGit/prz/blob/main/courses/wirtualna-i-rozszerzona-rzeczywistosc/laboratories/lab-08/karta-pomiarowa.md)

Każdy załącznik jest **osobnym plikiem Markdown** z podziałem strony na początku i logotypami PRz oraz KIA. Otwórz i wydrukuj go oddzielnie lub zachowaj podział stron w dokumencie zbiorczym. Karta pomiarowa służy do odręcznego notowania, nie jest potwierdzeniem przyjęcia raportu przez Supabase.
