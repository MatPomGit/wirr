# WiRR | Wirtualna i rozszerzona rzeczywistość

Pakiet laboratoryjny dla **Unity 6000.6.5f1**. Osiem laboratoriów realizowanych w czterech blokach. Na każdym stanowisku zaczynasz od gotowego scenariusza, zapisujesz wynik bazowy i sprawdzasz efekt jednej zmiany. Pracujesz samodzielnie lub w parze.

## Laboratoria: cztery bloki po dwa ćwiczenia

Nowe instrukcje WiRR 2.0 są w wersji redakcyjnej **2.0.0-draft.3**. Gotowość scen i eksportu wymaga osobnego odbioru.

[Start i dokładny sposób oddania](Documentation~/Reference/QUICK_START.md) · [Cztery bloki](Documentation~/Campaign/README.md)

Otwórz przygotowany projekt, zapisz indeksy solo/para i grupę raz na blok, wykonaj oba laboratoria i zapisz ich raporty w Unity. Zapis uruchamia wysyłkę; system automatycznie przekazuje zgłoszenia do **KIA-students/wirr**. Sprawdź potwierdzenie przyjęcia przez serwer dla obu laboratoriów. E-mail na **m.pomianek@prz.edu.pl** jest wyłącznie awaryjną alternatywą przy nieskutecznej wysyłce. [Dokładne kroki i awaria](Documentation~/Reference/QUICK_START.md). Nie oddawaj dodatkowej karty sesji.

| Blok | Instrukcja | Co porównasz | Wykłady pomocnicze |
| --- | --- | --- | --- |
| 01 | [L01: Skala sceny i budżet klatki](Samples~/Lab01/README.md) | Porównaj 10 i 100 obiektów na tej samej trasie. Zapisz medianę i p95 czasu klatki w ms. | W01, W06 |
| 01 | [L02: Ergonomia manipulacji](Samples~/Lab02/README.md) | Porównaj chwyt bezpośredni i promień przy tym samym celu. Zapisz czas, sukcesy i pomyłki. | W02, W05 |
| 02 | [L03: Rejestracja i stabilność kotwic](Samples~/Lab03/README.md) | Oceń błąd względem znanej referencji, rozrzut i odzyskanie śledzenia. Raportuj REAL i SIM oddzielnie. | W03, W04 |
| 02 | [L04: Głębia, okluzja i błędy wskazań](Samples~/Lab04/README.md) | Porównaj poprawne wskazania oraz fałszywe alarmy przed i po jednej korekcie. | W04 |
| 03 | [L05: Optymalizacja CAD bez utraty funkcji](Samples~/Lab05/README.md) | Porównaj koszt modeli High/Low i sprawdź zachowanie wymaganej cechy, np. otworu montażowego. | W03, W06 |
| 03 | [L06: Aktualność stanu bliźniaka cyfrowego](Samples~/Lab06/README.md) | W przygotowanym REPLAY porównaj próg STALE, czas wykrycia i odzyskanie. Nie utożsamiaj odwzorowania z LIVE. | W07 |
| 04 | [L07: Użyteczność interfejsu XR](Samples~/Lab07/README.md) | Porównaj sukces, pomyłki i czas przed i po jednej zmianie interfejsu; zachowaj kolejność prób. | W02, W05 |
| 04 | [L08: Demonstrator integracyjny XR](Samples~/Lab08/README.md) | Porównaj bazę i zmianę, zweryfikuj zachowanie w przygotowanym scenariuszu gościa i przygotuj pokaz 60–90 s. | W05, W08 |

Wariant desktop wystarcza do realizacji podstawowej ścieżki. W raporcie rozróżniaj dane rzeczywiste, symulowane i odtwarzane. Braku odczytu nie zapisuj jako zera.

Stanowiska przygotowuje prowadzący. Adres instalacyjny pakietu dla przygotowania pracowni: `https://github.com/KIA-students/wirr.git#upm`.

## Wykłady: prezentacje PDF

- [W01: Wprowadzenie do technologii XR](WebSim~/site/lectures/WiRR-w01.pdf)
- [W02: Percepcja, optyka i ergonomia](WebSim~/site/lectures/WiRR-w02.pdf)
- [W03: Geometria, kalibracja i rejestracja](WebSim~/site/lectures/WiRR-w03.pdf)
- [W04: Śledzenie i rozumienie sceny](WebSim~/site/lectures/WiRR-w04.pdf)
- [W05: Interakcja człowiek–system w XR](WebSim~/site/lectures/WiRR-w05.pdf)
- [W06: Renderowanie i wydajność](WebSim~/site/lectures/WiRR-w06.pdf)
- [W07: Cyfrowy bliźniak, ROS 2 i teleoperacja](WebSim~/site/lectures/WiRR-w07.pdf)
- W08: Inteligentne systemy XR: integracja AI i robotyki. W tym repozytorium nie ma jeszcze studenckiego PDF-u.

## Potrzebujesz dodatkowej pomocy?

[Instalacja i problemy techniczne](Documentation~/Reference/OS_SETUP.md) ·
[Quest 3, Android AR i VITURE: podłączenie, budowanie i instalacja aplikacji](Documentation~/Reference/DEVICE_DEPLOYMENT_QUEST_ANDROID_VITURE.md) ·
[Instrukcje czterech bloków](Documentation~/Campaign/README.md) ·
[Pełny przewodnik pracy](Documentation~/Reference/UNITY_COURSE_JOURNEY.md) ·
[Raporty i kryteria](Documentation~/Reference/GRADING_MATRIX.md) ·
[Indeks dokumentacji](Documentation~/Reference/INDEX.md)

Materiały rozszerzające, **niewymagane na początku**: [HDRI/PBR](Documentation~/Reference/LIGHTWEIGHT_UPM.md), [komfort XR](Documentation~/Reference/COMFORT_STUDIES.md), [VITURE XR](Documentation~/Reference/VITURE_XR.md), [Liga XR](competition/README.md).

Pakiet opcjonalnych HDRI/PBR jest instalowany osobno: `https://github.com/KIA-students/wirr.git#assets`, a następnie importowany w Unity Package Manager przez zakładkę **Samples**. Nie jest częścią lekkiej instalacji.

[Repozytorium dla studentów](https://github.com/KIA-students/wirr) · [Strona kursu](https://kia-students.github.io/wirr/) · [Licencja](LICENSE)

**Uwaga dla prowadzących:** dokumentacja szczegółowa, narzędzia deweloperskie, architektura, release i materiały rozszerzające pozostają w katalogu `Documentation~/Reference/`. Nie trzeba ich przeglądać, aby rozpocząć laboratorium.


## Oddawanie prac

Jedyny adres repozytorium dla studentów: [KIA-students/wirr](https://github.com/KIA-students/wirr). Prace i raporty mają trafiać do `student-work/` przez kolejkę i kontrolowany PR. **Stan aktualny:** automatyczny eksporter zapisuje do obowiązującego `student-work/`. Zgłoszenia e-mail są awaryjne i muszą zostać przeniesione do tego samego rejestru po walidacji. [Reguły](STUDENT_WORKS.md).
