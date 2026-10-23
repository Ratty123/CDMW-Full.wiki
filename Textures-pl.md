# Tekstury

[⌂ Strona główna](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [☰ Indeks dokumentacji](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pl) · [🌐 Język](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Indeks dokumentacji</summary>

- [Tekstury](#workflow_overview)
- [Prowadnice Texture Workflow](#texture_workflow_guides)
- [Tekstury: Edytuj](#texture_editor)
- [Tekstury: Zastąp](#replace_assistant)
- [Tekstury: Pokoloruj ponownie](#texture_recolor)
- [Sprawdź i eksportuj](#compare_review)
- [Profile przepływu pracy](#workflow_profiles)
- [Zamówione zasady](#workflow_rules)
- [Dopasowane pliki](#workflow_matched_files)
- [Wyjście i etapowanie DDS](#dds_output)
- [Skalowanie w górę i backendy](#upscaling_backends)
- [Profile planisty](#workflow_planner_profiles)
- [Ścieżki planisty](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

## Tekstury

**Tekstury** zachowuje te same dokumenty, warstwy, historię, zaznaczenie i powiązania z oryginalnymi DDS podczas edycji, zastępowania, zmiany kolorów i skalowania.

- **Edytuj**: dodaj obrazy lub otwórz istniejący projekt, a następnie użyj edytora warstw.
- **Wymień**: otwórz folder plików PNG/DDS edytowanych poza aplikacją, automatycznie dopasuj oryginały i zbuduj mod. Wczytaj folder ponownie odświeża zestaw; Usuń zaznaczone i Wyczyść wszystko zarządzają nim bez edytowania każdego pliku.
- **Pokoloruj ponownie**: dodaj folder moda lub ZIP, wybierz tekstury lub obsługiwane kolory materiałów i sprawdź szablon.
- **Zwiększ rozdzielczość**: przeskanuj skonfigurowany katalog oryginalnych DDS lub użyj bieżących zasobów, ustaw ścieżki wyjściowe, profile, reguły i silnik, a następnie sprawdź podgląd zasad.
- **Sprawdź i eksportuj**: wybierz eksport zmienionych obrazów, dopasowanie zamienników, pakiety zmiany koloru lub obrazy o zwiększonej rozdzielczości. Niejednoznaczne oryginały wymagają jawnego dopasowania.

Zadania wsadowe przygotowują pliki i udostępniają je dopiero po sukcesie. Anulowanie lub błąd zachowuje poprzednie pliki wyjściowe. Te ścieżki eksportu nie zmieniają źródłowych modów ani archiwów gry.

<a id="texture_workflow_guides"></a>

## Prowadnice Texture Workflow

### Odbuduj DDS bez skalowania

1. Zestaw **Katalog główny oryginalnych DDS**, **Katalog główny PNG**, i **Katalog główny wyjścia**. Dołączony natywny moduł pomocniczy DDS jest wybierany automatycznie.
1. Ustaw backend na **Wyłączone**.
1. Umieść edytowane pliki PNG pod **Katalog główny PNG** przy użyciu pasujących ścieżek względnych.
1. Użyj **Skanuj**, następnie **Podgląd zasad**, następnie **Zacznij**.

### Bezpośredni test ekskluzywnej wersji NCNN

1. Skonfiguruj plik wykonywalny NCNN i folder modelu.
1. Zacznij od tylko zawartości koloru/UI/emisyjnej lub przypisz reguły dokładnej ścieżki do plików, które chcesz przetestować.
1. Użyj skromna wartość płytki, jeśli pamięć VRAM jest ograniczona. Jeśli backend zawiedzie, zmniejsz rozmiar kafelka przed zmianą modelu.
1. Sprawdź w Porównaj i dopiero potem rozwiń filtr.

### Użyj profili dla folderu mieszanego

1. Utwórz lub zduplikuj profile przepływu pracy dla widocznych kolorów, map technicznych do zachowania i wszelkich specjalnych potrzeb wyjściowych DDS.
1. Dodaj zasady szerokiego świata dla wspólnych rodzin przyrostków u góry.
1. Użyj **Dopasowane pliki** aby utworzyć reguły dokładnej ścieżki dla wyjątków na dole.
1. Otwórz **Podgląd zasad** i potwierdź ostatnią kolumnę akcji przed uruchomieniem.

<a id="texture_editor"></a>

## Tekstury: Edytuj

**Tekstury > Edytuj** udostępnia warstwy, maski, zaznaczenia, blokady kanałów, pędzle, klonowanie/korektę, rozmazywanie, wyostrzanie i zmiękczanie.

Przełączenie do zmiany koloru lub zwiększania rozdzielczości zachowuje te same sesje, historię, oryginalne DDS i powiązania celów. Użyj **Sprawdź i eksportuj** do zapisu DDS, PNG, projektu lub pakietu zamienników. Przekazywanie do Kreatora ikon pozostaje dostępne. Ograniczenia map technicznych nadal obowiązują.

<a id="replace_assistant"></a>

## Tekstury: Zastąp

Otwórz **Tekstury > Zastąp**. **Otwórz folder** zastępuje wspólne zadanie tekstur plikami PNG/DDS z folderu i jego podfolderów. **Wczytaj folder ponownie** ponownie odczytuje ten folder po edycji zewnętrznej; **Dodaj pliki** dodaje pliki. Anulowane, nieudane lub puste wczytanie folderu zachowuje bieżący zestaw.

Zaznacz wiersze dla **Usuń wybrane**, lub użyj **Wyczyść wszystko**. Pola wyboru określają zawartość eksportu. Zamknięcie istniejących dokumentów edytora wymaga jednego potwierdzenia; pliki źródłowe i wcześniejsze pakiety pozostają nienaruszone.

W sekcji **Oryginały do automatycznego dopasowania**, wybierz **Archiwa gry** aby dopasować pliki we wczytanym archiwum, lub **Lokalny folder DDS** i **Wybierz folder...** aby dopasować pliki w folderze i podfolderach. Kliknij **Automatyczne dopasowanie** ponownie po dodaniu oryginałów. W **Zaznaczony plik** wierszu dostępne są **Wybierz lokalny DDS...** i **Wybierz DDS z archiwum...** do przypisania jednego oryginału do jednego zamiennika.

Wskaż brakujące lub niejednoznaczne oryginały, wybierz profil pakietu i utwórz nieskompresowany pakiet zamienników. Importowane pliki nie otwierają się w edytorze. **Otwórz w edytorze** otwiera świadomie wybraną teksturę, a jej bieżące zmiany pozostają dostępne podczas budowania pakietu.

<a id="texture_recolor"></a>

## Tekstury: Pokoloruj ponownie

**Tekstury > Pokoloruj ponownie** obsługuje niespakowany folder moda lub ZIP. Cele pojawiają się na wspólnej liście zasobów.

Wybierz szablon i cele, sprawdź kolory na wspólnym płótnie i w razie potrzeby otwórz edytowalne tekstury w trybie edycji. Bieżące zmiany dokumentu trafiają do podglądów i eksportów zmiany koloru. Cele kolorów materiałów zachowują tożsamość plików pomocniczych.

Użyj **Sprawdź i eksportuj > Pakiet zmiany koloru** aby wybrać profile menedżera i pliki wyjściowe. Źródła pozostają bez zmian; nieudane zadania zachowują poprzednie wyniki.

<a id="compare_review"></a>

## Sprawdź i eksportuj

**Sprawdź i eksportuj** używa wybranych zasobów i bieżącego stanu dokumentu.

- **Edytowana tekstura**: wyeksportuj DDS lub PNG albo zapisz projekt z warstwami.
- **Dopasowania zamienników**: otwiera kartę Zastąp do importowania folderów, dopasowywania oryginałów i budowania pakietów. Niejednoznaczne dopasowania wybierz ręcznie.
- **Pakiet zmiany koloru**: wybierz profil menedżera i miejsce zapisu dla bieżącego szablonu zmiany koloru.
- **Pakiet o zwiększonej rozdzielczości**: sprawdź postęp przetwarzania wsadowego i ustawienia wyjściowe.

Wspólne płótno oferuje widok oryginału i podzielony. Wyniki eksportu pozostają dostępne po zmianie trybu; nieudane lub anulowane zadania wsadowe zachowują wcześniejsze użyteczne pliki wyjściowe.

<a id="workflow_profiles"></a>

## Profile przepływu pracy

<details>
<summary>Profile przepływu pracy</summary>

**Profile przepływu pracy** są nazwanymi zestawami zastąpień wielokrotnego użytku. Są one przypisywane według uporządkowanych reguł i zastępują jedynie pola, które wypełnisz. Puste pola dziedziczą bieżące globalne ustawienia przepływu pracy.

### Wybrane pola profilu

- **Imię**: wyświetlana nazwa używana w tabeli reguł i tabela dopasowanych plików.
- **Akcja**: wymuszanie jednego trybu działania dla pasujących plików. `Dziedzicz planer` pozwala planiście podjąć decyzję; `Skaluj, a następnie przebuduj`, `Odbuduj z PNG`, `Zachowaj oryginał`, i `Pomiń` wymuś ten wynik.
- **Format DDS / Rozmiar DDS / Mipmapy**: opcjonalne nadpisania danych wyjściowych DDS stosowane po dopasowaniu pliku.
- **Bezpośredni model NCNN / skala / płytka / dodatkowe argumenty / korekta końcowa**: opcjonalne bezpośrednie nadpisania NCNN dla poszczególnych plików. Mają one znaczenie tylko wtedy, gdy wybrany backend jest bezpośredni **Real-ESRGAN NCNN**.

### Profile startowe

- **Kolor startowy / Albedo**: wsadowe skalowanie w górę dla widocznych tekstur w stylu kolorów.
- **Rozrusznik normalny**: zachowanie pierwszej linii bazowej dla map normalnych.
- **Wysokość / przemieszczenie startera**: zachowanie pierwszej linii bazowej dla skalarnych map wysokości/przemieszczeń.
- **Start Specular**: zachowanie pierwszej linii bazowej dla masek skalarnych typu specular.

Rozruchy mają być rozsądne wartości domyślne, a nie uniwersalne „najlepsze” odpowiedzi. Jeśli naprawdę należy przebudować rodzinę plików lub skierować ją do NCNN, zduplikuj starter i utwórz bardziej agresywny wariant.

</details>

<a id="workflow_rules"></a>

## Zamówione zasady

<details>
<summary>Zamówione zasady</summary>

**Zamówione zasady** są oceniane od góry do dołu z **ostatnie dopasowanie wygrywa**. Reguły dokładnych ścieżek i reguły glob korzystają z jednej listy.

### Wybrane pola reguł

- **Włączone**: wyłączone reguły pozostają na liście, ale są ignorowane.
- **Mecz**: `Wzorzec glob` dopasowuje nazwę bazową lub względne wzorce ścieżki; `Dokładna ścieżka` celuje w jedną dokładną ścieżkę względną.
- **Wzór**: globalna lub dokładna ścieżka względna do dopasowania.
- **Profil przepływu pracy**: przypisuje jeden z powyższych profili przepływu pracy wielokrotnego użytku.
- **Semantyczny**: opcjonalna instrukcja zastąpienie semantyczne, takie jak `normal:normal` lub `height:displacement`.
- **Profil planisty**: opcjonalne zastąpienie profilu przetwarzania, które zmienia założenia planisty, takie jak preferowana kompresja, przestrzeń kolorów i zachowanie zachowania. Zobacz [Profile planisty](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl#workflow_planner_profiles).
- **Przestrzeń kolorów**: opcjonalne zastąpienie przestrzeni kolorów na poziomie reguły.
- **Polityka alfa**: opcjonalne zastąpienie obsługi alfa na poziomie reguły.
- **Ścieżka Planisty**: opcjonalne zastąpienie ścieżki, które informuje planistę, którą trasę pośrednią wybrać. Zobacz [Ścieżki planisty](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl#workflow_planner_paths).

### Notatki autorskie

- Umieść ogólne reguły rodzinne na górze, a jednorazowe poprawki dokładnej ścieżki na dole.
- Otwórz [Dopasowane pliki](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl#workflow_matched_files) tabela, jeśli chcesz szybko zamienić wybrane wiersze w reguły przypisywania dokładnej ścieżki.
- Jeśli nie masz pewności, sprawdź wynik w **Podgląd zasad** przed uruchomieniem **Zacznij**.

</details>

<a id="workflow_matched_files"></a>

## Dopasowane pliki

<details>
<summary>Dopasowane pliki</summary>

**Dopasowane pliki** to tabela na żywo dla bieżącego zestawu dopasowań przepływu pracy: Pliki DDS w ramach **Katalog główny oryginalnych DDS** które również pasują do bieżącego filtra folderu/pliku.

### Kolumny

- **Ścieżka**: ścieżka względna wewnątrz bieżącego oryginalnego katalogu głównego DDS.
- **Semantyczny**: bieżąca wywnioskowana lub zastąpiona semantyka typ/podtyp.
- **Reguła**: ostatnia pasująca uporządkowana reguła.
- **Przepływ pracy**: przypisany profil przepływu pracy, jeśli istnieje.
- **Wyjście DDS**: efektywne podsumowanie zastąpienia danych wyjściowych DDS.
- **NCNN**: efektywne podsumowanie bezpośrednie-NCNN dla tego pliku.
- **Akcja**: ostateczne zaplanowane działanie po połączeniu planisty, reguły, profilu, backendu i logiki bezpieczeństwa.

**Przypisz profil** tworzy nowe reguły dokładnej ścieżki dla wybranych wierszy. Ponieważ uporządkowane reguły wygrywają w ostatnim meczu, te jednorazowe reguły przypisania są dołączane na końcu bieżącej listy reguł.

</details>

<a id="dds_output"></a>

## Wyjście i etapowanie DDS

<details>
<summary>Wyjście i etapowanie DDS</summary>

**Wyjście DDS** definiuje globalne domyślne ustawienia przebudowy dla plików, które nie otrzymują nadpisania profilu przepływu pracy.

- **Sformatuj**: dopasuj oryginalny DDS lub wymuś jeden obsługiwany natywny format DDS.
- **Rozmiar**: przebudowa do rozmiaru PNG, oryginalnego rozmiaru DDS lub rozmiaru niestandardowego.
- **Mipmapy**: zachowaj oryginalną liczbę, wygeneruj pełny łańcuch, użyj pojedynczego mipa lub wymuś niestandardową liczbę.
- **Testowanie DDS**: po włączeniu opcji z modułem skalowania w górę aplikacja najpierw konwertuje dopasowane pliki DDS do tymczasowego katalogu głównego PNG przed uruchomieniem backendu.

Profile przepływu pracy mogą je zastąpić dla każdego pliku. Dlatego też wyjście DDS należy traktować jako globalną warstwę domyślną, a nie zawsze wynik końcowy.

</details>

<a id="upscaling_backends"></a>

## Skalowanie w górę i backendy

<details>
<summary>Skalowanie w górę i backendy</summary>

Aplikacja obsługuje trzy tryby wysokiego poziomu w **Skalowanie**.

- **Wyłączone**: brak ekskluzywnego zaplecza. W toku pracy nadal można odbudować DDS z istniejących danych wejściowych PNG.
- **Real-ESRGAN NCNN**: bezpośredni backend w aplikacji z modelem globalnym, skalą, kafelkami, dodatkowymi argumentami, zachowaniem ponawiania/awaryjnym i opcjonalną korektą po zakończeniu.
- **chaiNNer**: zewnętrzny backend oparty na łańcuchu. Łańcuch pozostaje źródłem prawdy o tym, co faktycznie się dzieje.

### Ważne uwagi

- Zastąpienia dla poszczególnych plików bezpośrednio w NCNN mają zastosowanie tylko wtedy, gdy wybrany backend jest bezpośredni **Real-ESRGAN NCNN**.
- Automatyczne reguły tekstur i zachowanie planisty nadal mają znaczenie nawet wtedy, gdy włączony jest ekskluzywny backend.
- **Podsumowanie biegu** to widok wstępny tylko do odczytu dla bieżących źródeł, zaplecza, ustawień tekstur i zachowań eksportowych.
- **Podgląd zasad** jest widokiem planu poszczególnych plików dla bieżącego zestawu dopasowań przepływu pracy.

</details>

<a id="workflow_planner_profiles"></a>

## Profile planisty

<details>
<summary>Profile planisty</summary>

**Profil planisty** to profil przetwarzania niskiego poziomu używany przez planistę. Wpływa na preferowany format tekstury, przestrzeń kolorów, zasady alfa, wskazówki dotyczące mipów, dozwolone rodzaje ścieżek i zachowanie polegające na zachowaniu.

- `color_default`: widoczne tekstury kolorów. Preferuje obsługę kolorów obsługującą sRGB i obróbkę mipów w stylu kolorów.
- `color_cutout_alpha`: widoczne tekstury z wycięciem alfa, w którym należy dokładniej zachować pokrycie alfa.
- `ui_alpha`: widoczne tekstury w stylu interfejsu użytkownika z wersją alfa.
- `normal_bc5`: normalne mapy. Liniowy, zorientowany na BC5, przede wszystkim zachowanie.
- `scalar_bc4`: ogólne jednokanałowe dane skalarne/maski. Liniowy, zorientowany na BC4, w pierwszej kolejności zachowuje.
- `scalar_high_precision_bc4`: kwalifikujące się skalarne mapy techniczne, które mogą wykorzystywać bardzo precyzyjną ścieżkę techniczną zamiast ogólnej widocznej ścieżki PNG.
- `packed_mask_preserve_layout`: maski upakowanych kanałów i mapy odpowiedzi. Najpierw zachowaj, aby uniknąć dryfowania kanałów.
- `premultiplied_alpha_review_required`: zawartość wstępnie zwielokrotniona alfa, którą należy przejrzeć ręcznie.
- `float_or_vector_preserve_only`: dane techniczne typu float, wektor i inne wrażliwe na precyzję dane techniczne, które powinny pozostać tylko zachowywane.

W praktyce używaj profili przepływu pracy dla zachowań wsadowych skierowanych do użytkownika, a profili planisty używaj tylko wtedy, gdy wyraźnie musisz zmienić założenia techniczne planisty dla dopasowanego pliku lub rodziny plików.

</details>

<a id="workflow_planner_paths"></a>

## Ścieżki planisty

<details>
<summary>Ścieżki planisty</summary>

**Ścieżka Planisty** wybiera trasę pośrednią, którą powinien preferować planista dla dopasowanego pliku.

- `visible_color_png_path`: Ścieżka PNG kolorów widocznych: ogólne 8-bitowe obrazy pośrednie dla tekstur kolorowych.
- `technical_preserve_path`: Techniczna ścieżka zachowania: pozostawia oryginalny DDS bez zmian, ponieważ bieżący proces nie jest uznany za wiarygodny dla tej tekstury.
- `technical_high_precision_path`: Techniczna ścieżka wysokiej precyzji: używa pośrednich PNG o dużej głębi bitowej dla odpowiednich skalarnych tekstur technicznych zamiast ogólnej ścieżki kolorów widocznych.

### Zachowanie backendu

- **Wyłączony backend**: ścieżka w widocznym kolorze jest odtwarzana z bieżących danych wejściowych PNG. Ścieżkę o wysokiej precyzji można odbudować na podstawie prawidłowych danych PNG o dużej głębi bitowej, jeśli są obecne.
- **Bezpośredni Real-ESRGAN NCNN**: obsługiwana jest ścieżka kolorów widocznych. Techniczna ścieżka o wysokiej precyzji nie jest obsługiwana w bieżącej transzy, więc w przypadku wybrania tej ścieżki wygrywa zachowanie zachowania.
- **chaiNNer**: w bieżącej transzy zaufana jest tylko ścieżka z widocznymi kolorami. Zachowanie techniczne/ścieżki o wysokiej precyzji pozostają najpierw zachowane.

Używaj ostrożnie zastąpień ścieżki planisty. Wymuszanie tekstur technicznych `visible_color_png_path` jest celowo traktowany jako wybór o większym ryzyku.

</details>

### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Textures) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant)
