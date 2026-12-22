# Crimson Desert Mod Workbench · Dokumentacja

**Polski** · [🌐 Język](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="contents"></a>

<details>
<summary>Zawartość</summary>

**Zacznij tutaj**

- [Strona główna](#guide-home)
- [Lista kontrolna pierwszego uruchomienia](#guide-getting-started)
- [Indeks dokumentacji](#guide-tools-and-navigation)
- [Często zadawane pytania](#guide-faq)

**Aktywa**

- [Przeglądarka archiwów](#guide-archive-browser)
- [Utwórz nowy przedmiot](#guide-create-new-item)
- [Biblioteka modeli](#guide-model-library)
- [Kreator ikon](#guide-item-icons)

**Tworzenie**

- [Edytor siatki](#guide-mesh-editor)
- [Ruch i walka](#guide-placement-and-animations)
- [Tempo i prefabrykaty (przeniesione)](#guide-speed-and-prefabs)
- [Dźwięk & głos](#guide-audio-and-voiceover)
- [Morfowanie i dopasowanie](#guide-morph-and-refit)
- [Blender Bridge](#guide-blender-bridge)
- [Tekstury](#guide-textures)

**Narzędzia**

- [Zarządzanie modami](#guide-mod-management)
- [Projekty i konflikty](#guide-projects-and-conflicts)
- [Niezależne przedmioty](#guide-independent-item-packages)
- [Tłumaczenia / Wyszukiwanie tekstowe](#guide-translations-and-text-search)
- [Eksplorator formatów / Badania](#guide-formats-and-research)

**Pomoc**

- [Profil i ustawienia](#guide-settings-and-profiles)
- [Połączenia AI (MCP)](#guide-ai-connections)
- [Rozwiązywanie problemów i ograniczenia](#guide-troubleshooting-and-reporting)
- [Biblioteka kodów błędów](#guide-error-code-library)
- [Współtworzenie](#guide-contributing)

</details>

---

<a id="guide-home"></a>

## Strona główna

[⬇ Download](https://github.com/Ratty123/CDMW-Full/releases) · [Źródło](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

<a id="start-here"></a>

### Zacznij tutaj

[Lista kontrolna pierwszego uruchomienia](#guide-getting-started) · [Utwórz nowy przedmiot](#guide-create-new-item) · [Edytor siatki](#guide-mesh-editor)

<a id="overview"></a>

### Przegląd

| Obszar | Narzędzia |
| --- | --- |
| Aktywa | [Utwórz nowy przedmiot](#new_item_studio), [Przeglądarka archiwów](#archive_browser), [Biblioteka modeli](#model_library), i [Kreator ikon](#icon_creator) |
| Tworzenie | [Edytor siatki](#mesh_editor), [Ruch i walka](#placement_studio), [Dźwięk & głos](#audio_studio), [Morfowanie i dopasowanie](#morph_refit), [Blender Bridge](#blender_bridge), i [Tekstury](#workflow_overview) |
| Narzędzia | [Zarządzanie modami](#mod_management), [Projekty i konflikty](#projects_conflicts), [Eksplorator formatów](#format_explorer), [Tłumaczenia](#translation_studio), [Badania](#research), i [Wyszukiwanie tekstowe](#text_search) |

- Podczas pierwszego uruchomienia wykonaj czynności opisane w sekcji [Lista kontrolna pierwszego uruchomienia](#first_run_checklist).
- Aplikacja otwiera się w Kompaktowym obszarze roboczym.

**Pomoc > Dokumentacja** otwiera instrukcję na wiki GitHuba w języku interfejsu.

> [!NOTE]
> Jeśli CDMW nie może otworzyć przeglądarki, otwiera wbudowaną instrukcję.

- **Paleta poleceń** otwiera się skrótem Ctrl+Shift+P w aplikacji lub w widoku 3D Edytora siatki.
- Wyszukaj polecenia bieżącego narzędzia lub aplikacji.
- Ostatnie polecenia są na początku, razem ze skrótami.
- Niedostępne polecenia podają powód.
- W Edytorze siatki dotyczą widocznej karty.

> [!NOTE]
> - Dokumentacja opisuje określoną kompilację źródłową.
> - Wydania opublikowane i rozwojowe mogą się różnić; sprawdź informacje o wydaniu, jeśli elementy sterowania lub opcje wyjściowe nie odpowiadają zainstalowanej wersji.

<a id="safety"></a>

### Model bezpieczeństwa

- Aplikacja jest konserwatywna, ponieważ wiele plików DDS to tekstury danych, a nie zwykłe obrazy.
- Tekstura, która wygląda na matową, płaską, zaszumioną lub wypełnioną kanałami, może zawierać dane dotyczące normalnych, masek, wektorów, wysokości lub reakcji materiału.

- **Polityka dotycząca tekstur** i automatyczne reguły starają się trzymać ryzykowne mapy techniczne z dala od ogólnego przetwarzania widocznego obrazu PNG/upscale.
- **Profile planisty** i **ścieżki planisty** to zaawansowane elementy sterujące umożliwiające zmianę tych założeń, gdy znasz rodzinę plików.
- **Podgląd zasad** to widok wstępnej inspekcji każdego pliku. Używaj go przed dużymi seriami.
- **Tryb próbny** filtrów małych folderów, które są przydatne do sprawdzania poprawności planu bez konieczności wykonywania pełnego przebiegu wyjściowego.
- CDMW nigdy nie zapisuje do archiwów gry: wyodrębnianie i podgląd tylko je czytają, a to, co tworzysz, jest zapisywane jako mod.

- CDMW nigdy nie zapisuje w folderze gry.
- Folder wyjściowy, kompilacji lub moda wybrany w nim, w folderze DLC gry albo w innej instalacji Crimson Desert jest odrzucany, zanim cokolwiek zostanie zapisane, a komunikat podaje ten folder.

1. Wybierz folder poza grą; mod instaluje menedżer modów.

- Zapisują tam tylko Przywróć kopię zapasową... i Usuń to, co zainstalował starszy CDMW... w Przeglądaj archiwa, aby przywrócić lub usunąć to, co zmienił starszy CDMW.
- Jeśli zmienisz folder gry, gdy CDMW działa, poprzedni pozostaje chroniony do zamknięcia CDMW.

> [!NOTE]
> **Wyczyść katalog główny** i **Wyczyść katalogi główne przepływu pracy** odrzucają też foldery zawierające instalację gry.

Jeśli nie masz pewności, czym jest plik, zaklasyfikuj go lub sprawdź w sekcji Badania przed przypisaniem agresywnego profilu przepływu pracy.

[↑ Zawartość](#contents)

---

<a id="guide-getting-started"></a>

## Lista kontrolna pierwszego uruchomienia

<a id="first_run_checklist"></a>

1. W **Ustawienia > Wygląd**, wybierz język i wspólny motyw.
1. W **Ustawienia > Konfiguracja**, uruchom **Zainicjuj obszar roboczy** — jeśli chcesz, aby aplikacja utworzyła swoje zwykłe foldery robocze, a następnie sprawdź stan dołączonych i opcjonalnych komponentów pomocniczych.
1. W **Ustawienia > Ścieżki > Lokalizacje archiwów**, ustaw **Gra / Pakiet** na folder Crimson Desert lub katalog główny pakietów przed pierwszym skanowaniem Przeglądarki archiwów.
1. Najpierw otwórz narzędzie **Przeglądarka archiwów** i rozpocznij eksplorację tylko do odczytu: przeskanuj, przefiltruj, wyświetl podgląd, sprawdź łącza Rodziny zasobów i wyodrębnij małą próbkę przed otwarciem narzędzia do tworzenia.
1. Otwórz [Indeks dokumentacji](#guide-tools-and-navigation) lub wyszukaj narzędzie.
1. W obszarze **Tekstury > Zwiększ rozdzielczość**, ustaw **Katalog główny oryginalnych DDS**, **Katalog główny PNG**, i **Katalog główny wyjścia**. Najpierw użyj ustawienia **Wyłączone** a następnie użyj skonfigurowanego narzędzia **Real-ESRGAN NCNN** lub **chaiNNer** jako zaplecza.
1. Pozostaw włączone zasady ochrony tekstur i reguły automatyczne, sprawdź podgląd planu oraz przetestuj małą, przefiltrowaną partię przed jej rozszerzeniem.
1. Wybierz foldery wyjściowe poza folderem gry. Gotowe mody włącz i zamontuj w DMM.
1. Gdy konfiguracja będzie stabilna, wyeksportuj profil aplikacji z **Ustawienia > Ogólne** tak, aby ścieżki, preferencje, język i układ można było przywrócić razem.

Jeśli coś się nie powiedzie, otwórz [Rozwiązywanie problemów i ograniczenia](#troubleshooting) i sprawdź dziennik aktywności przed zmianą wielu ustawień na raz.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Zawartość](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Indeks dokumentacji

| Nazwa | Ścieżka |
|---|---|
| [Przeglądaj archiwa](#guide-archive-browser) | Aktywa > Przeglądaj archiwa |
| [Utwórz nowy przedmiot](#guide-create-new-item) | Aktywa > Utwórz nowy przedmiot |
| [Biblioteka modeli](#guide-model-library) | Aktywa > Biblioteka modeli |
| [Ikony przedmiotów](#guide-item-icons) | Aktywa > Ikony przedmiotów |
| [Edytor siatki](#guide-mesh-editor) | Tworzenie > Edytor siatki |
| [Szkice i mody](#guide-mesh-editor) | Tworzenie > **Szkice i mody** |
| [Ruch i walka](#guide-placement-and-animations) | Tworzenie > Ruch i walka |
| [Dźwięk & głos](#guide-audio-and-voiceover) | Tworzenie > Dźwięk & głos |
| [Tekstury](#guide-textures) | Tworzenie > Tekstury |
| [Zarządzanie modami](#guide-mod-management) | Narzędzia > Zarządzanie modami |
| [Sprawdź formaty plików](#guide-formats-and-research) | Narzędzia > Sprawdź formaty plików |
| [Edytuj tłumaczenia](#guide-translations-and-text-search) | Narzędzia > **Edytuj** tłumaczenia |
| [Badanie zasobów](#guide-formats-and-research) | Narzędzia > Badanie zasobów |
| [Szukaj tekstu w plikach](#guide-translations-and-text-search) | Narzędzia > Szukaj tekstu w plikach |

[↑ Zawartość](#contents)

---

<a id="guide-faq"></a>

## Często zadawane pytania

<a id="faq"></a>

##### Czy użyć Edytor siatki, czy Utwórz nowy przedmiot?

Użyj Edytor siatki, aby zmienić istniejący model gry. Użyj Utwórz nowy przedmiot, aby utworzyć osobny przedmiot z własną tożsamością, wyglądem i sposobem zdobycia; jego zaimportowany model można otworzyć w Edytor siatki.

### [Edytor siatki](#mesh_editor)

##### Czy Zakończ edycję siatki instaluje moje zmiany?

W przypadku modelu otwartego z Przeglądarka archiwów opcja **Zakończ edycję siatki** zatwierdza edycję i zapisuje wersję roboczą. Użyj **Zbuduj mod**, aby zapisać mod, a następnie włącz go i zamontuj w DMM. **Edycja swobodna** ma osobny eksport pakietu.

##### Dlaczego ukryta część nadal pojawia się w eksporcie?

**Widok** ukrywa część tylko w podglądzie. Użyj **Mod** lub **Uwzględnij**, aby wykluczyć ją z eksportu obsługiwanego modelu gry, a następnie sprawdź **Podgląd wyjściowy**. W Utwórz nowy przedmiot odznacz cały komponent lub usuń niechciane ściany.

##### Jak kontynuować zapisaną edycję siatki?

Otwórz **Szkice i mody** i wybierz **Kontynuuj edycję** dla wersji roboczej lub utworzonego moda. Edycje wciąż otwarte w edytorze są przechowywane, dopóki ich nie zakończysz lub nie odrzucisz, a szkic zachowuje historię Cofnij.

##### Czy mogę edytować model w Blenderze i wczytać go z powrotem?

Użyj Eksportuj…, aby zapisać GLB, FBX lub OBJ z plikami towarzyszącymi, a potem **Otwórz pakiet w CDMW...**, aby wczytać go z powrotem. Przechowuj pliki towarzyszące razem. Dokładny powrót wymaga zachowania tożsamości wierzchołków i stawów; zmiany topologii mogą go uniemożliwić.

##### Którą opcję wag wybrać przy imporcie w Edytor siatki?

**Zachowaj importowane wagi** wymaga pasującego rigu gry dla tego modelu. **Ogranicz do sześciu wpływów** ogranicza zgodne wagi do limitu gry. **Przenieś na kości nadrzędne** zachowuje wagi kości, których oryginalny model nie używa, przenosząc je na kość nadrzędną. **Transfer z oryginału** kopiuje wagi z oryginalnej powierzchni; sprawdź wynik w **Szkielet i wagi**.

##### Jakie ustawienia eksportu w Blenderze pozwalają zwrócić siatkę?

Eksportuj glTF 2.0 ograniczony do Selected Objects, z zaznaczonym Data > Mesh > Attributes, Use Vertex Color ustawionym na Active i zaznaczonym Include All Bone Influences. Zapisz na miejscu wyeksportowanego GLB obok jego pliku towarzyszącego .meta.json, a potem wybierz **Otwórz pakiet w CDMW...**. Wszystkie kroki opisuje sekcja Tam i z powrotem przez Blendera w Edytorze siatki.

##### Dlaczego CDMW odrzuca moją siatkę z Blendera?

Jej wierzchołki nie zgadzają się już z eksportem: dodano lub usunięto wierzchołki, modyfikator zmienił topologię, nie wyeksportowano ID wierzchołków albo plik wrócił w innym formacie. Komunikat podaje część. Cofnij tę zmianę albo użyj Importuj zamiennik… dla nowego kształtu.

##### Dlaczego mój zaimportowany model błyszczy jak lustro?

Przy **Importowane materiały i tekstury** powierzchnia pochodzi z mapy lub wartości chropowatości modelu, a w przeciwnym razie z zastępowanej części z gry. Chropowatość bliska 0% lśni jak lustro; zwiększ Chropowatość, aby uzyskać bardziej matowe wykończenie.

### [Utwórz nowy przedmiot](#new_item_studio)

##### Jak wybrać szablon nowego przedmiotu?

Zacznij od tej samej rodziny wyposażenia i najpierw przetestuj oryginalny model z jednym sklepem. Szablon zapewnia zachowanie w grze i zależności, ale nie dopasowuje automatycznie każdego importowanego kształtu.

##### Dlaczego importowane wagi skinningu są odrzucane?

**Zachowaj zaimportowane wagi** wymaga własnego szkieletu szablonu, z niezmienionymi kośćmi w pozycji spoczynkowej. Uzyskaj ten rig przez **Eksportuj szkielet GLB…** lub importuj z **Przenieś z szablonu**, aby skopiować jego wagi. Następnie sprawdź dopasowanie.

##### Jak przenieść zmiany z Edytor siatki do nowego przedmiotu?

Wybierz **Zakończ i wróć do „Utwórz nowy przedmiot”**. CDMW przyjmuje edycję i ponownie stosuje położenie, jeśli zostało już zastosowane. Jeśli edycja pozostaje otwarta, zakończ ją, a potem wybierz **Użyj zmian z Edytora siatki** w Utwórz nowy przedmiot.

##### Dlaczego Zbuduj plan zgłasza niezastosowane zmiany?

Po zmianie importowanego modelu lub jego położenia wybierz **Zastosuj rozmieszczenie**, a następnie utwórz plan ponownie. **Zastosuj** też oczekujące zmiany efektów. Wybierz każdy edytowany komponent, aby sprawdzić jego stan; **Zbuduj plan** nie stosuje tych zmian za ciebie.

##### Jak wyeksportować nowy przedmiot i znaleźć go w grze?

Wybierz sklep, przepis lub nagrodę w **Dystrybucja**. Wyeksportuj folder moda DMM albo wyślij pakiet .cdmw przez **Wyślij do DMM** w Zarządzanie modami. Włącz mod oraz jego wpis rejestracji przedmiotów, jeśli występuje, i zamontuj go w DMM; przedmiot nie trafia od razu do ekwipunku.

##### Czy Może nosić i wzorce dopasowania automatycznie dopasowują model?

Nie. Może nosić zmienia, kto może założyć przedmiot. Wzorzec dopasowania to tylko pomoc wizualna i nie jest dołączany do eksportu. Dopasuj własny model i przetestuj go w grze; automatyczne dopasowanie i zgodność nie są zweryfikowane.

##### Dlaczego brakuje skóry po skróceniu ubrania?

W **Ciało pod spodem** zachowaj ciało lub warstwy ubrania, których wybrany komponent nie musi już wycinać. Użyj folderu moda DMM; pakiety .cdmw nie mogą zawierać tych zmian. Inne założone przedmioty mogą nadal ukrywać te warstwy, więc sprawdź wynik w grze.

##### Dlaczego pomalowana tkanina nie porusza się w podglądzie?

Utwórz nowy przedmiot nie symuluje ruchu tkaniny. Dla importu z malowaniem tkaniny pozostaw włączone **Tkanina / fizyka szablonu**, zastosuj położenie i sprawdź ostrzeżenia o tkaninie. **Pomalowana tkanina** i wygenerowane prowadnice są eksperymentalne i nie zostały sprawdzone w grze.

##### Dlaczego mój zaimportowany przedmiot jest malutki, ogromny lub źle obrócony?

Zbroje i ubrania są umieszczane dokładnie tak, jak je wyeksportowano, więc eksportuj je stojące prosto w układzie ciała gry, najlepiej na szkielecie z **Eksportuj szkielet GLB…**. **Dopasuj do szablonu** skaluje, obraca i przesuwa model na szablon, a **Resetuj obrót** cofa obrót. Przy broni użyj **Szybki obrót** i wartości rozmieszczenia. Potem wybierz **Zastosuj rozmieszczenie**.

##### Czy mogę importować FBX?

Tak. CDMW konwertuje FBX za pomocą Blendera, dlatego za pierwszym razem pyta o blender.exe. Dla modeli ze szkieletem lepszym wyborem jest GLB.

##### Co zrobić, gdy mój model ma za dużo wierzchołków?

Każda sekcja siatki może mieć najwyżej 65 535 wierzchołków. Zmniejsz model w Blenderze przed importem, na przykład modyfikatorem Decimate.

### [Tekstury](#workflow_overview)

##### Czy muszę instalować konwerter DDS?

Nie. Dołączony cd-texture-dx.exe konwertuje i odbudowuje DDS. Obsługiwane podglądy GPU czytają DDS bezpośrednio; pozostałe nadal używają konwertera.

##### Czy powinienem skalować każdą teksturę?

Nie. Zacznij od widocznego koloru, interfejsu użytkownika lub tekstur emisyjnych. **Normalne**, maski upakowane, wektory, mapy wysokości i mapy przemieszczeń powinny zazwyczaj zachować priorytet, chyba że znasz rodzinę.

##### Kiedy powinienem używać narzędzia Zastępowanie tekstur?

Użyj go do jednorazowego edytowania zamienników PNG/DDS. Użyj przepływu pracy z teksturami do wsadowego przebudowy lub wsadowego skalowania luźnego drzewa DDS.

##### Jaki jest najbezpieczniejszy pierwszy backend?

Użyj **Wyłączone** pierwszy, który sprawdza ścieżki i zachowanie odbudowy DDS. Następnie przetestuj bezpośrednio **Real-ESRGAN NCNN** lub znanym dobrze **chaiNNer** łańcuch w małym podzbiorze.

##### Dlaczego zmieniła się jasność lub szczegóły wyjściowe?

Ekskluzywne modele i tryby korekcji mogą zmieniać jasność, kontrast, alfa lub szczegółowość. Porównaj z oryginałem, przetestuj inny model, zmniejsz agresywne ustawienia lub wypróbuj korekcję Source Match dla widocznych tekstur.

### Ogólne

##### Czy aplikacja AI może robić mody za mnie?

Aplikacja AI może pracować w narzędziach CDMW, gdy ty patrzysz, ale jest pomocnikiem, a nie twórcą modów: sprawdź każdą zmianę przed kompilacją i samodzielnie przetestuj mod w grze. Zobacz [Połączenia AI (MCP)](#ai_connections).

##### Czy aplikacja może bezpośrednio łatać archiwa?

CDMW kompiluje mody dla DMM. Przeglądanie, podgląd i wypakowywanie tylko odczytują archiwa gry.

##### Gdzie są przechowywane ustawienia?

Plik konfiguracyjny i pamięć podręczna są przechowywane obok pliku wykonywalnego lub źródła lokalnego. Zobacz [Ustawienia, pliki i zależności](#settings_files).

##### Dlaczego wyszukiwanie nie znajduje mojego tematu?

Wypróbuj nazwy funkcji, nazwy kart, typy plików, etykiety pól lub objawy, takie jak `natywny DDS`, `Jasność`, `normalne`, `archiwum`, `profil`lub `gotowe do użycia w modzie`.

[↑ Zawartość](#contents)

---

<a id="guide-archive-browser"></a>

## Przeglądarka archiwów

<details>
<summary>Indeks dokumentacji</summary>

- [Przeglądarka archiwów](#archive_browser)
- [Przeglądarka archiwów — przewodniki](#archive_guides)
- [Inspektor prefabrykatów](#prefab_inspector)
- [Edytor fizyki HKX](#hkx_physics_editor)

</details>

<a id="archive_browser"></a>

### Przeglądarka archiwów

- **Przeglądarka archiwów** skanuje archiwa Crimson Desert i wyświetla je w widoku płaskim lub drzewa.

1. Możesz podejrzeć i wypakować pliki albo zapisać obsługiwane edycje jako luźne mody DMM.

> [!WARNING]
> - **Uwaga dotycząca pierwszego skanowania:** ustaw **Ustawienia > Ścieżki > Lokalizacje archiwów > Gra/pakiet** najpierw.
> - Opcjonalne globalne indeksowanie plików towarzyszących może zająć dużo czasu, ponieważ odczytuje wiele plików materiałów w celu zbudowania połączeń z odwrotną teksturą.
> - Jeśli to włączysz, poczekaj, aż się zakończy; liczba procesów roboczych i zachowanie pamięci podręcznej są konfigurowane w **Ustawienia > Wydajność**.

- Skanowanie folderu gry domyślnie pomija folder bin64 (w tym BSX, CDAL, dmm, CrimsonFastLoad i .CrimsonModsCache) oraz foldery najwyższego poziomu BSX, CDAL, CrimsonFastLoad, dmm i .CrimsonModsCache.
- Zapisane niestandardowe listy wykluczeń pozostają bez zmian.
- Aby ręcznie wykluczyć program ładujący mody lub folder zrzutów, dodaj bin64 lub ten folder w **Ustawienia** > Ścieżki > Pomijane foldery, a następnie ponownie wczytaj lub odśwież archiwa.
- Żadne pliki nie są usuwane.

- Jeśli skanowanie się nie powiedzie, okno błędu pokazuje ścieżkę wadliwego archiwum, o ile proces w tle ją poda.
- Dla rozpoznanego folderu moda lub kopii zapasowej polecenie Wyklucz folder i odśwież zapisuje ten folder na liście Pomijane foldery i rozpoczyna nowe skanowanie.

> [!NOTE]
> - Żadne pliki nie są usuwane.
> - Ta opcja nie jest dostępna dla oryginalnych archiwów gry ani nieznanych folderów; sprawdź Szczegóły i w razie potrzeby zweryfikuj instalację.

| Obszar | Do czego służy | Typowe działania |
| --- | --- | --- |
| Pliki archiwum | Indeks wpisów pakietów z możliwością przeglądania. | Filtruj, sortuj kolumny, zmieniaj rozmiar kolumn, przełączaj płaskie/foldery/kategorie, wybierz pliki lub foldery i przeczytaj **Stan** kolumna stanu aktywnego moda/oryginalnego/cieniowanego duplikatu. |
| Podgląd | Szybkie spojrzenie na wybrany zasób. | Wyświetlaj obrazy, kodowany kolorami tekst/podsumowania XML/HKX, podsumowania binarne, audio/wideo, modele 3D i kontekst materiałowy pochodzący z pliku towarzyszącego. |
| Rodzina aktywów | Mapa połączeń na żądanie dla wybranego zasobu. | Kliknij **Rodzina aktywów** aby załadować lub ukryć listę powiązań tekstur, plików materiałów, szkieletów, animacji, metadanych, pakietów, stanu rozdzielczości i liczników użycia bez zmniejszania początkowej szerokości podglądu. |
| Szczegóły | Uporządkowane metadane i diagnostyka. | Sprawdź rozmiary, kompresję, etykiety pakietów, ciągi znaków, podsumowania importu, podgląd diagnostyki i ostrzeżenia. |
| Wyszukiwarka przedmiotów | Wizualne wyszukiwanie przedmiotów w oparciu o informacje o przedmiocie, lokalizację, ikony i powiązania w archiwum. | Wyszukaj według nazwy/kategorii przedmiotu, przeglądaj ikony, wróć do wpisów archiwum i wybierz źródło umieszczenia spośród rozwiązanych zasobów przedmiotów. |
| Akcje siatki | Inspekcja, eksport i bezpośrednie tworzenie siatki. | Otwórz w Edytor siatki, wyeksportuj OBJ/FBX i zależności, sprawdź referencje i oddziel niepowiązane przepływy pracy HKX/umieszczania. |
| Ruch i walka | Rozmieszczenie wyposażenia, animacja i przegląd walki. | Otwórz osobny obszar roboczy z sekcji Tworzenie. Pliki fizyki HKX otwierają się w Edytorze fizyki HKX z menu Narzędzia lub z menu kontekstowego pliku. |

- Skanuj katalogi główne pakietów i lokalnie buforuj wykryty indeks archiwum.
- Filtruj według ścieżki, pakietu, folderu, prawdopodobnej roli, rozmiaru i możliwości podglądu, a następnie w razie potrzeby przełączaj między przeglądaniem płaskim i drzewiastym.
- Otwórz **Stan** kolumna opisująca duplikaty od menedżerów modów, takich jak DMM: aktywny mod wiersze zastępują oryginały, występują zacienione wiersze, ale nie jest to aktywny ładunek, a wiersze dodane przez mod nie mają oryginalnego odpowiednika.
- Przeglądaj obsługiwane DDS/obrazy, pliki tekstowe, zasoby strukturalne, takie jak `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, podsumowania HKX/Havok, audio/wideo i zasoby modeli, takie jak `.pam`, `.pamlod`, i `.pac`.
- Wyodrębnij wybraną lub przefiltrowaną zawartość do luźnych folderów.
- Użyj **Wyszukiwarka przedmiotów** kiedy nazwa/kategoria/ikona jest lepszym punktem wyjścia niż nieprzetworzona ścieżka; jeśli to możliwe, kategorie zbroi i sprzętu dla koni są ustalane na podstawie nazw przedmiotów, identyfikatorów i metadanych gry.
- W wyszukiwarce przedmiotów wybierz Statki, aby przeglądać wyposażenie, projekty i materiały do statków. Zaznacz Tylko przedmioty z DLC, aby w każdej kategorii wyświetlać nowe przedmioty; przedmioty z podstawowej gry zmienione przez DLC są wykluczone. Liczniki kategorii uwzględniają to pole, a filtr jest zapamiętywany po ponownym otwarciu wyszukiwarki. Wyczyść go resetuje.
- Opcja „Ukryj sprzęt nie do założenia” sprawdza ostrzeżenia, sprzęt testowy i ukryty oraz modele graczy. Wybierz „Zbroje męskie” lub „Zbroje damskie”, aby filtrować według modelu. Wspólne części są na obu listach. „Wszystkie zbroje” obejmują też niepewne przypadki. Możliwość użycia w grze wymaga potwierdzenia. „Wyczyść” resetuje filtry.
- Przekładnie Otchłani do osadzania w gniazdach znajdziesz w Progression / Reward, w grupach Skill lub Stat. Wskazówki dotyczące miejsca wyposażenia nie przypisują tych przedmiotów do kategorii pancerza.
- Użyj **Wyszukiwarka ciał i twarzy** do przeglądania modeli i wariantów wyglądu, w tym stworzeń i wierzchowców, z miniaturami i niezależnym interaktywnym podglądem.
- Użyj **Wyszukiwarka NPC** , aby znaleźć NPC po nazwie lub ID i wyświetlić każdy element z jego pliku wyglądu: zbroję, ciało, głowę i włosy, każdy z plikiem `.pac` .
- Inspekcja referencyjnych tekstur modelu, eksport obsługiwanych siatek jako OBJ/FBX z zależnościami lub otwarcie ich bezpośrednio w narzędziu Edytor siatki. Zastępowanie/podgląd importu, zamiana, edycja materiałów i przekazywanie narzędzi tekstur nie są akcjami siatki narzędzia Przeglądarka archiwów.
- Użyj [Ruch i walka](#placement_studio) aby przejrzeć obsługiwane rozmieszczenie wyposażenia, gniazda, zamiany animacji i zdarzenia walki ruchu.
- Użyj [Inspektor prefabrykatów](#prefab_inspector) aby zmienić, z czego składa się prefabrykat, i zapisać go jako mod.
- Przeglądaj i wyodrębniaj wpisy DDS bez ich edytowania.
- Przywróć kopię zapasową... przywraca pliki archiwów, które starsza wersja CDMW zmieniła w grze, z kopii zapasowej utworzonej wtedy. Przed zapisem prosi o potwierdzenie i przywraca tylko pliki z tej kopii. Sam CDMW nie zmienia już archiwów gry; wszystko, co tworzy, jest modem. Zapisuje plik z powrotem tylko w folderze gry ustawionym w CDMW; kopia zapasowa zrobiona dla innego folderu gry jest odrzucana, zanim cokolwiek zostanie zapisane, a komunikat podaje ten plik.
- Usuń to, co zainstalował starszy CDMW... usuwa nakładki i loader gry, które CDMW do wersji 0.11.0-alpha.31 mógł zainstalować w folderze gry. Najpierw sprawdza i wypisuje każdy folder, plik i wpis, który usunie; usuwa tylko to, o czym może udowodnić, że umieścił to CDMW, a całą resztę wypisuje jako nienależącą do CDMW. Twój loader ASI i kopie zapisów gry zostają zachowane, a numery przedmiotów używane przez **Wyślij do DMM** najpierw trafiają do folderu CDMW. Pyta przed usunięciem czegokolwiek, odmawia, gdy gra lub DMM są uruchomione, i robi kopię każdego zmienianego pliku, więc Przywróć kopię zapasową... przywraca wszystko. Jeśli sprawdzenie pokaże, że lista montowania obecnej wersji gry nadal wymienia foldery CDMW, najpierw użyj w Steam opcji Zweryfikuj spójność plików gry, a potem sprawdź ponownie.
- Zastępuj dźwięki i edytuj banki dźwięków jako luźne mody DMM: **Importuj WAV jako luźny mod** dla pliku `.wem`, i **Wymień osadzony dźwięk jako luźny mod** lub **Edytuj bank dźwięków jako luźny mod** dla pliku `.bnk`. Zainstalowane archiwa gry nie są zmieniane. Zobacz [Przeglądarka archiwów — przewodniki](#archive_guides).
- Użyj sekcji Tekstury do edycji, zmiany koloru, zwiększania rozdzielczości i przeglądu zamienników.

- DLC z października 2026: przeskanuj cały folder gry, aby uwzględnić dlc/dlc_01.
- Przeglądanie, wypakowywanie i Tworzenie nowego przedmiotu obsługują zwarte tabele gry podstawowej i DLC.
- Puste tabele DLC są pomijane; niekompletne tabele zawierające dane nadal blokują wczytywanie.
- Tworzenie nowego przedmiotu eksportuje foldery modów dla DMM i pakiety przedmiotów .cdmw; po aktualizacji inne menedżery modów nie są obsługiwane.
- Bezpośrednie modyfikowanie archiwów i instalacja nakładek pozostają niedostępne.

> [!NOTE]
> Kontrole eksportu nie potwierdzają zgodności w grze.

Kompaktowa tabela rozszerzeń PAMT może nie zawierać końcowego bajtu zerowego, jeśli zadeklarowany rozmiar jest dokładnie zgodny z rzeczywistym.

> [!NOTE]
> Nieprawidłowe tabele nadal są odrzucane; zapis do archiwów pozostaje nieobsługiwany.

- **Wyszukiwarka przedmiotów** otwiera razem noszone części przedmiotu w narzędziu Przeglądaj archiwa.
- Używa jego wariantów materiałów i pomija model przedmiotu leżącego na ziemi.
- **Składniki zestawu** grupuje zestaw według plików.
- Wybranie pliku wyróżnia jego części i pozostawia zestaw widoczny.

- **Scena** to lista plików i części obok podglądu 3D, której rozmiar można zmienić.

1. Zaznacz plik lub część, aby ją pokazać, także niewczytany element prefabu, na przykład pochwę.

- Najedź, aby wyróżnić, kliknij, aby zaznaczyć, a aby wyczyścić zaznaczenie, kliknij puste miejsce lub naciśnij Esc.

- Użyj **Pokaż wszystko** lub **Izoluj** w panelu lub jego menu kontekstowym.
- Menu oferuje też **Ukryj** i **Podgląd tylko tego pliku**.
- Wybierz **Otwórz zaznaczone części w Edytorze siatki** aby w jednej sesji otworzyć wszystkie pliki z co najmniej jedną zaznaczoną częścią.
- Niezaznaczone części są ukryte.

- **Dodaj do sceny** zbiera modele z różnych przedmiotów lub folderów w jednym podglądzie.
- Kliknij model na liście plików prawym przyciskiem myszy i wybierz tę pozycję: model pojawi się razem z modelami, które są już w podglądzie.
- Wybrana na pokazanym modelu, pozycja zaczyna scenę od tego modelu.
- Wyszukaj kolejny model i dodaj go tak samo; scena zostaje, gdy szukasz, a Wyczyść zakres ją kończy.

- **Usuń ze sceny** w menu kontekstowym panelu Scena wyjmuje plik ze sceny.
- Gdy zostanie jeden model, podgląd pokazuje go samego.
- **Otwórz zaznaczone części w Edytorze siatki** otwiera modele sceny jako jedną sesję, a **Zbuduj mod** zapisuje każdy zmieniony plik w jednym modzie.

- Scena mieści do 33 modeli i można do niej dodawać tylko modele .pac.
- Każdy model jest rysowany we własnej przestrzeni modelu: zbroja układa się na ciele, a broń lub rekwizyt zostaje we własnym punkcie początkowym.

> [!NOTE]
> Dodaj do sceny niczego nie przesuwa na miejsce.

- Dodany przez ciebie model jest rysowany w domyślnym wariancie materiału; części zestawu przedmiotu zachowują jego kolory.
- Wybierz Podgląd tylko tego pliku na modelu sceny, aby zacząć nową.

- Przeglądaj archiwa pokazuje panel dla każdego modelu.
- Biblioteka modeli, Utwórz nowy przedmiot, wyszukiwarka postaci i podgląd odniesienia pokazują go dla modeli z wielu części.

- Wyszukiwarka przedmiotów pokazuje odczytane ikony statków i odnośniki do modeli; niedostępne ikony pozostają kafelkami z literą.
- Wyszukiwarka ciał i twarzy odczytuje nazwy postaci zarówno z gry podstawowej, jak i z DLC.

- DLC zawiera własne kopie około 13 500 plików podstawowych, głównie tekstur, danych poziomów i modeli.
- Przeglądarka archiwów, podglądy i edytory otwierają kopię z DLC, którą gra powinna wczytywać zamiast pliku podstawowego.
- Wyszukiwanie po nazwie przedmiotu znajduje też przedmioty z DLC.
- Pakiety tekstur mogą zastępować tekstury dostępne tylko w DLC; taki pakiet wymaga zainstalowanego DLC.
- Wpisy audio oferują **Importuj** WAV jako luźny mod, co zapisuje luźny mod dla DMM zamiast zmieniać archiwa gry.

1. Przeglądanie archiwów i podgląd zastępowania tekstur wyświetlają obsługiwane DDS na GPU.
1. Wybierz RGB, R, G, B lub A, poziom mip i opcjonalną rekonstrukcję Z normalnych; używaj Dopasuj, 100%, powiększania i przesuwania.

- Kanały ze znakiem mają czerń przy -1 i biel przy +1.

> [!NOTE]
> Nieobsługiwane dane używają podglądu obrazu.

- Płótno edycji pozostaje bez zmian.

Jeśli podgląd pliku DDS wyświetla surowe bajty, otwórz Szczegóły i dołącz do zgłoszenia ścieżkę pliku oraz wiersz zaczynający się od Decoded preview failed.

> [!NOTE]
> Same czytelne ciągi znaków nie pozwalają ustalić błędu dekodowania.

- Przygotowane pliki archiwów i pamięć podręczna podglądu DDS obsługują długie ścieżki Windows bez zmiany ustawień systemu.
- Jeśli dostęp nadal się nie udaje, Szczegóły zawierają błąd systemu operacyjnego i długość ścieżki.

- Otwórz ponownie wpis DDS lub wybierz Odśwież, aby ponowić nieudany podgląd.
- Zastępczy widok surowych bajtów nie jest zapisywany jako prawidłowy podgląd.

1. Działania obok podglądu pokazują edycje lub eksporty dostępne dla wybranego wpisu.

- Jeśli tekstury wskazane przez model są niedostępne, podgląd pokazuje jego geometrię z ostrzeżeniem o niedostępnych teksturach.
- Domyślne tekstury innego materiału nie są używane.

**Działania > Edytowane wyniki...** wyświetla siatki dodane z Edytor siatki podczas bieżącej sesji aplikacji, aby można było otworzyć jedną z nich do kolejnej edycji.

#### Mody zamontowane w DMM (eksperymentalne)

- Gdy DMM 5 montuje mody przez `bin64\dmm\manifest.tsv`, Przeglądaj archiwa, podglądy, Edytor siatki, Edytor tekstur i Wyodrębnianie otwierają pliki zamontowane przez DMM zamiast plików gry, pozostawiając tabele gry oryginalne.
- Podglądy pokazują plakietkę moda DMM, a Szczegóły podają aktywny mod; CDMW nigdy nie zmienia plików DMM.

Kliknij **Mody DMM** na pasku narzędzi Przeglądaj archiwa, aby przejść do **Zarządzanie modami > Zamontowane w DMM**, przeglądaj wszystkie zamontowane pliki i nakładania między włączonymi modami, przełączaj podgląd DMM/oryginał na żywo, filtruj Przeglądaj archiwa lub otwieraj bezpośrednio zamontowane bądź nadpisane siatki i tekstury DDS.

#### Sekwencje kalkomanii powiązanych ze szkieletem

- Kliknij PASEQ prawym przyciskiem myszy w przeglądarce archiwów i wybierz **Edytuj** kalkomanię powiązaną ze szkieletem..., aby zmienić istniejące ścieżki tekstur i ustawienia, a następnie zapisać osobną kopię.
- Wyświetlane są tylko zapisane ustawienia; nieobecne zachowują wartości domyślne gry.
- Długość ścieżek tekstur może się zmieniać.
- Zapis bez zmian zachowuje oryginalne bajty; zmodyfikowane kopie są ponownie otwierane i sprawdzane pod kątem niezamierzonych zmian.

> [!WARNING]
> Ten eksperymentalny edytor obsługuje sekwencje kalkomanii powiązanych ze szkieletem z metadanymi 3 i serializacją 13/14.

> [!NOTE]
> Nie dodaje zdarzeń ani ustawień, nie instaluje efektu i nie weryfikuje mieszania, przypinania ani usuwania w grze.

#### Eksport GLB / FBX / OBJ

- **Ustawienia** > Wydajność > Limit tekstur przy eksporcie siatki ogranicza dłuższy bok do 512, 1K, 2K, 4K lub 8K.
- Opcja Automatycznie zachowuje zwykłe rozmiary eksportu.
- Dla dużych siatek wypróbuj 2K.
- Mniejsze obrazy i oryginalne pliki pozostają bez zmian.

1. Wybierz Eksportuj ten model jako GLB... dla pojedynczego modelu PAC, PAM lub PAMLOD.

- GLB jest pierwszą opcją do edycji modeli ze szkieletem; FBX i OBJ są nadal dostępne.
- GLB zawiera metadane towarzyszące i odnalezione tekstury oraz wagi, gdy uda się ustalić szkielet i przypisanie kości.

1. Zachowaj pliki towarzyszące razem do edycji z ponownym importem.
1. Sprawdź ostrzeżenia: brak szkieletu lub ustalonego przypisania oznacza brak użytecznych wag w eksporcie.

- OBJ zawiera tylko geometrię.

- Dla pancerzy i ubrań NPC z katalogu `character/model/3_npc/`, **GLB** i **FBX** eksporty używają szkieletu gracza dla rasy i budowy ciała NPC.
- Kilka części nie ma szkieletu: żaden szkielet w grze nie zawiera wszystkich ich kości, więc można je eksportować tylko bez szkieletu i wag.

Eksport OBJ obsługuje chińskie i inne znaki spoza alfabetu angielskiego w nazwach folderów i plików wyjściowych, niezależnie od języka interfejsu.

1. Zaznacz wiersze plików PAC, PAM lub PAMLOD za pomocą Ctrl lub Shift. Foldery i inne typy plików są pomijane.
1. Dla wielu modeli wybierz „Zbiorczo eksportuj zaznaczone modele jako GLB...” (lub FBX albo OBJ) w menu Eksport, a następnie folder docelowy.
1. Każdy model otrzymuje nowy folder z odnalezionymi plikami referencyjnymi. Istniejące foldery zostają zachowane. OBJ zachowuje współrzędne źródłowe. Eksport PAC do GLB lub FBX nie powiedzie się bez użytecznego szkieletu, chyba że włączono Zezwól na eksport bez szkieletu.
1. Modele są eksportowane pojedynczo. Anuluj zachowuje ukończone eksporty i zatrzymuje pozostałą pracę. Sprawdź wyniki końcowe każdego modelu i użyj Kopiuj raport, aby udostępnić błędy lub ostrzeżenia.

<a id="archive_guides"></a>

### Przeglądarka archiwów — przewodniki

#### Skanuj pakiety

1. Ustaw katalog główny pakietu **Ustawienia > Ścieżki > Lokalizacje archiwów**. Powinien to być folder Crimson Desert lub katalog główny pakietu zawierający pliki archiwów gry.
1. Kliknij **Skanuj**. Przy ponownym skanowaniu użyj wyniku z pamięci podręcznej, jeśli pliki pakietu się nie zmieniły.
1. Użyj **Odśwież** po aktualizacji gry. Przycisk zmienia się w **Anuluj** już od pierwszej kontroli wersji. Skanowanie i pole folderu gry są niedostępne do końca odświeżania.
1. Używaj widoku płaskiego podczas szerokiego wyszukiwania i widoku drzewa podczas przeglądania folderów.

> [!NOTE]
> - **Szybkie znajdowanie rzeczy:** główne wyszukiwanie sprawdza ścieżki, nazwy bazowe i powiązane aliasy przedmiotów/lokalizacji, gdy dostępny jest indeks nazw przedmiotów.
> - **Nazwa przedmiotu** pokazuje bezpośrednią nazwę skrótu ItemInfo/lokalizacji do modelu, jeśli jest dostępna, w przeciwnym razie pokazuje najlepiej powiązaną nazwę rodziny modeli, ikony, tekstury lub pliku towarzyszącego.
> - Najedź kursorem na komórkę, aby sprawdzić, czy nazwa jest dokładna, czy wywnioskowana; wywnioskowana nazwa jest dowodem nawigacyjnym, a nie dowodem, że wybrany plik jest tym przedmiotem.

#### Znajdź przydatne pliki

- Filtruj według fragmentów ścieżki, pakietu, rozszerzenia pliku, roli, rozmiaru i możliwości podglądu.
- Użyj filtrów włączających do tego, czego chcesz, i filtrów wykluczających w przypadku hałaśliwych rodzin.
- W przypadku siatek i plików towarzyszących kliknij **Rodzina aktywów** aby wczytać powiązane tekstury, XML, pliki materiałów, szkielety i metadane tylko wtedy, gdy są potrzebne.
- Użyj **Wyszukiwarka przedmiotów** dla wyszukiwania na podstawie nazwy/ikony/kategorii, gdy ścieżka do archiwum jest nieznana.
- Strzały znajdziesz w kategorii **Broń > Strzały / amunicja** w Wyszukiwarce przedmiotów.

#### Odwrotne wyszukiwanie odwołań

1. Wybierz teksturę, dźwięk, klip animacji, przestrzeń mieszania, schemat działań lub sekwencję, otwórz Rodzina aktywów i kliknij Znajdź odwołania, aby przeszukać obsługiwane pliki we wczytanych archiwach.
1. Przeglądaj Potwierdzone odwołania oddzielnie od Przypuszczeń na podstawie nazw. Pliki odwołujące się pojawiają się w Używany przez i Rodzina aktywów, ale nie stają się automatycznie zależnościami eksportu.

Potwierdzone odwołania wskazują jawne ścieżki lub identyfikatory mediów Wwise.

> [!NOTE]
> Identyfikator nie określa języka ani nadpisania archiwum używanego podczas działania gry.

Pełne łańcuchy zdarzeń, muzyki i wyzwalaczy rozgrywki nie są odtwarzane.

Wyszukiwanie dźwięków najpierw sprawdza banki i metadane tekstowe.

> [!NOTE]
> Identyfikatory banków odpowiadają liczbowym nazwom plików .wem; nazwane dźwięki wymagają odwołania do ścieżki lub nazwy pliku.

- Schematy działań, przestrzenie mieszania i sekwencje zapisują klipy i podschematy względem folderów, z których gra je wczytuje.
- Takie ścieżki są traktowane jako potwierdzone odwołania, a Rodzina aktywów schematu działań wymienia klipy, przestrzenie mieszania, podschematy i prefabrykaty, które on wskazuje.

#### Edycja schematu działań

1. W oknie Przeglądarka archiwów kliknij **Schematy działań** i wybierz **Znajdź schemat działań według postaci...**, zaznacz slot broni postaci i kliknij **Edytuj schemat**. Możesz też kliknąć prawym przyciskiem schemat działań (.paac) i wybrać **Edytuj schemat działań (Eksperymentalne)...**.
1. Naciśnij Ctrl+F, aby wyszukać jednocześnie według postaci, miejsca i schematu, albo wklej ścieżkę .paac.
1. Pod każdym slotem wyszukiwarka wymienia schematy dołączane przez schemat tego slotu. To, który schemat jest odtwarzany, zależy od wyposażonej broni, więc sprawdź slot dla tego zestawu i jego dołączone schematy: postawa spoczynkowa Kliffa z dwiema broniami pochodzi z dualweapon_upper, który dołącza jego schemat SubWeapon.
1. Na karcie Animacje zaznacz animację. Zmień jej klip, przestrzeń mieszania, Maska ciała (MaskPart) lub Powiązany klip dolny i kliknij **Ustaw dla tej animacji**; inne animacje odtwarzające ten sam klip zachowują swój. Zmiana pola Powiązany klip dolny automatycznie aktualizuje hasz dopasowania.
1. **Użyj długości klipu** ustawia Koniec klipu animacji na długość klipu z pola Klip. **Pokaż w Przeglądarce archiwów** odnajduje ten klip, aby można go było podejrzeć, gdy edytor pozostaje otwarty.
1. Kliknij **Inne schematy z tym klipem...**, aby zobaczyć, które inne schematy odtwarzają zaznaczony klip i które postacie ich używają. Gra wybiera schemat według postaci i broni w ręce, więc zaznacz każdy schemat, który ma się zmienić, i kliknij **Zmień w zaznaczonych schematach**; przy eksporcie otrzymają tę samą zmianę klipu w tym samym modzie.
1. Wpisz nowe wartości czasu w kolumnie Nowa w sekcji Czas. Szybkość schematu nad kartami skaluje cały schemat.
1. Niektóre ruchy, takie jak uniki i przewroty, mogą być odtwarzane ze schematu dolnej części ciała postaci (u Kliffa basic_lower). Jeśli zmiana czasu nie jest widoczna w grze, sprawdź także ten schemat.
1. W sekcji Zdarzenia klatek wybierz zdarzenie, aby zmienić jego gniazdo, część wyposażenia, efekt, prefabrykat lub sekwencer albo tryb i czas mieszania zdarzenia gniazda. Wybierz „Tylko ta animacja” lub „Każda animacja używająca tego zdarzenia”, potem kliknij „**Ustaw pola zdarzenia**”. Zdarzenia walki (atak, pocisk, dźwięk, głos, skala czasu, drżenie kamery, obrót i iluzja) wypisują też typowane liczby, a zdarzenia dźwięku pokazują nazwy Wwise; co liczba robi w grze, nie jest udowodnione.
1. Na karcie Nazwy i ścieżki wybierz tabelę, zaznacz wpis i kliknij **Zastąp wszędzie**, aby zmienić każde jego użycie w schemacie.
1. Kliknij **Zastosuj i odczytaj ponownie**. Tabele i lista zmian pokazują teraz, co zawiera edytowany schemat.
1. Kliknij **Eksportuj mod DMM...**, nadaj modowi nazwę i kliknij **Wyślij do DMM**, a potem włącz go w DMM i kliknij Mount. **Zapisz folder moda...** zapisuje ten sam folder moda w innym miejscu.
1. Aby udostępnić kilka schematów jako jeden mod, wyeksportuj każdy schemat pod tą samą nazwą moda z zaznaczoną opcją Zachowaj inne schematy z moda o tej nazwie. Aby później kontynuować mod, kliknij **Schematy działań**, wybierz **Otwórz mod schematów działań...** i zaznacz jego folder.
1. Filtruj schematy według nazwy lub folderu. Do nowego moda trafiają tylko wybrany schemat i powiązane zmiany. Mody z luźnymi plikami pozostają bez zmian.

Tutaj można zmienić tylko pola wymienione powyżej.

> [!NOTE]
> - Gałęzie, warunki i pozostała zawartość zdarzeń klatek zostają takie, jakie dostarczono, a wspólnych tabel commonactioninfo nie można edytować; „Ruch i walka” edytuje okna walki i wartości okien gałęzi oraz dodaje lub usuwa zdarzenia klatek i okna.
> - CDMW ostrzega, gdy klipu, przestrzeni mieszania lub sekwencera nie ma w archiwach gry albo gdy nazwy gniazda, części lub efektu nie ma w schemacie; gniazdo lub część, których postać nie ma, nic nie robią.

- Jeśli nowy klip jest dłuższy lub krótszy, dostosuj czasy początku i końca animacji.
- Zmiany klipów (gdy zmieniono każdy schemat odtwarzający dany klip), tempo schematu i okna prędkości działały w grze; ustawienie maski ciała na FullBody w wierszach spoczynku pliku fist_upper również zostało zewnętrznie zgłoszone jako działające w grze.

> [!WARNING]
> Pozostałe wartości czasu, edycje zdarzeń, inne maski oraz powiązane klipy dolne nie były jeszcze testowane w grze.

- Rodzina aktywów pokazuje metadane zdarzeń klipu, jego LOD odległości i kopie w innych językach dubbingu jako Układ ścieżki.
- Klip synchronizacji ust i kwestia głosowa o tej samej nazwie i w tym samym języku są łączone jako Nazwa kwestii; żaden z tych plików nie wskazuje drugiego.
- Szczegóły dźwięków Wwise pokazują kodek, długość, punkty pętli i znaczniki.

> [!NOTE]
> Wyszukiwanie tylko odczytuje dane i można je anulować.

Pliki większe niż 32 MiB są pomijane; wyszukiwanie trwa w ograniczonych partiach bez stałego limitu łącznej liczby odczytanych bajtów, do 2 000 wyników.

> [!NOTE]
> Sprawdź liczniki plików pominiętych, nieczytelnych i nieobsługiwanych; brak wyników nie oznacza, że zasób nie jest używany.

Aby zmienić tempo odtwarzania ruchów, użyj [Ruch i walka](#placement_studio) w sekcji Tworzenie.

> [!WARNING]
> Kliknij **Schematy działań** i wybierz Tempo animacji w „Ruch i walka” (eksperymentalne)... albo kliknij prawym przyciskiem schemat działań (.paac), aby otworzyć Ruchy i animacja > Ustaw tempo dla zestawu tego schematu.

Otwórz w „Ruch i walka” pokazuje zdarzenia walki i kombinacje schematu.

> [!WARNING]
> **Edytuj** wartości tabel gry oferuje też prędkości ruchu SI i tempo popychanych obiektów (eksperymentalne, nietestowane w grze).

#### Sprawdzanie i łatanie surowych bajtów (Zaawansowane)

1. Kliknij prawym przyciskiem myszy dowolny plik w Przeglądarce archiwów i wybierz Inspekcja / łatanie hex (Zaawansowane)... albo kliknij Sprawdź surowe bajty (Zaawansowane)... w Edytorze schematów działań, aby przejść bezpośrednio do nagłówka wybranej animacji.
1. Najpierw przeglądaj w trybie tylko do odczytu: użyj opcji Przejdź do offsetu (domyślnie szesnastkowo lub d: dla liczb dziesiętnych), Sekcja albo Znajdź (bajty szesnastkowe lub tekst ASCII), aby poruszać się po pliku. Dla plików .paac i .paacdesc CDMW podświetla zdekodowane sekcje i wyjaśnia znane pola nagłówków animacji i węzłów.
1. Aby zmodyfikować bajty, zaznacz Włącz edycję bajtów w miejscu (Zaawansowane), wybierz Bajty szesnastkowe lub typ liczbowy little-endian (u8, i8, u16, i16, u32, i32, f32), wpisz wartość i kliknij **Zastosuj** łatkę. Sprawdź Zmienione bajty (Diff) i ewentualne ostrzeżenia strukturalne, a następnie kliknij **Eksportuj mod DMM...** lub Zapisz spatchowany plik....

Edycje w miejscu zachowują pierwotną długość pliku (bez wstawiania ani usuwania bajtów) i nigdy nie zmieniają oryginalnych archiwów gry.

> [!WARNING]
> Surowe łatki bajtowe są eksperymentalne, powiązane z konkretną kompilacją gry i nie były testowane w grze.

#### Edycja wartości tabel gry

1. W Przeglądarce archiwów zaznacz zdekodowaną tabelę danych gry (`.staticinfoheader` lub `.staticinfobody`) i kliknij **Edytuj tabelę...**, lub kliknij ją prawym przyciskiem i wybierz **Edytuj wartości tabel gry...**.
1. Wybierz dowolną obsługiwaną tabelę i kliknij **Wczytaj tabelę**. Popularne tabele rozgrywki otwierają się z opisanymi etykietami; zaznacz **Wszystkie bezpieczne wartości (Eksperymentalne)** (włączane automatycznie dla pozostałych zdekodowanych tabel), aby edytować każdą zweryfikowaną liczbę o stałej szerokości lub przełącznik, pozostawiając klucze, liczniki i identyfikatory referencji tylko do odczytu.
1. Filtruj wiersze według zlokalizowanej nazwy, nazwy wewnętrznej lub klucza (w razie potrzeby użyj Pokaż więcej), filtruj pola lub zaznacz **Pokaż pola tylko do odczytu** dla kontekstu. W polach surowych bez typu przełączaj między Liczba całkowita bez znaku, Liczba całkowita ze znakiem i Float, aby podglądać lub wpisywać czytelne liczby.
1. Wybierz wartość, wpisz nową wartość i kliknij **Ustaw wartość**, albo użyj Edycja zbiorcza (Ustaw, Pomnóż lub Dodaj z opcjonalnym Min i Maks) i kliknij **Dodaj do moda**, aby dodać wszystkie pasujące wiersze naraz.
1. Nazwij mod i kliknij **Zapisz mod DMM…**, włącz go w DMM i kliknij Mount. Użyj **Otwórz istniejący mod…**, aby ponownie wczytać zapisany wcześniej mod tabel, lub **Eksportuj luźne pliki…**, aby zapisać zmodyfikowane pliki tabel do folderu.

- **Zapisz mod DMM…** osadza recepty .cdpatch w manifeście moda, dzięki czemu **Inspektor konfliktów** i **Zgodność z aktualizacją** mogą scalać i aktualizować zgodne mody.
- Szanse łupu są w milionowych: 1 000 000 oznacza zawsze.

> [!NOTE]
> Zmieniać można tylko wartości o stałej szerokości (bez edycji tekstu i dodawania wierszy); wiersze istniejące wyłącznie w DLC pozostają zablokowane dla zgodności z DMM, a żadna z tych zmian nie była testowana w grze.

Aby dołączyć zmiany tabel do nowego przedmiotu, użyj **Zmiany w tabelach gry…** w kroku Statystyki narzędzia Utwórz nowy przedmiot.

#### Zastępowanie dźwięków i edycja banków dźwięków

1. Aby zastąpić dźwięk, kliknij prawym przyciskiem myszy plik `.wem` i wybierz **Importuj WAV jako luźny mod**lub kliknij prawym przyciskiem myszy plik `.bnk` i wybierz **Wymień osadzony dźwięk jako luźny mod** w celu wybrania jednego z zawartych w nim dźwięków.
1. Wybierz nowy dźwięk. Plik `.wem` utworzony we własnej instalacji Wwise jest używany bez zmian; inny dźwięk staje się nieskompresowanym PCM z kanałami i częstotliwością próbkowania oryginału, który jest kilkakrotnie większy.
1. CDMW znajduje każdy bank dźwięków, który odtwarza ten dźwięk, i zapisuje je razem z nowym plikiem w jednym modzie, aby banki opisywały nowy rozmiar i format. Przy pierwszym skanowaniu wszystkich banków może to potrwać minutę.
1. Aby zmienić wartości zapisane w banku, kliknij prawym przyciskiem myszy plik `.bnk` i wybierz **Edytuj bank dźwięków jako luźny mod**. Zmień głośność, wysokość dźwięku, filtry, opóźnienia, liczbę pętli lub wagi listy odtwarzania w kolumnie **Nowa** albo dodaj lub usuń te właściwości. Możesz też dodać dźwięk do losowego kontenera (kopię jednego z jego dźwięków odtwarzającą twoje audio) lub usunąć jeden z nich.
1. Wybierz folder eksportu, następnie skopiuj mod do folderu modów DMM, włącz go i kliknij Mount.

- W przypadku magistrali Volume wpływa tylko na dźwięki kierowane bezpośrednio do tej magistrali; BusVolume to głośność samej magistrali.
- Muzyka zachowuje długość klipu oryginalnego dźwięku: dłuższy zamiennik zostaje ucięty, a po krótszym następuje cisza. Informuje o tym komunikat o zakończeniu.
- DMM traktuje pliki w folderze językowym (na przykład `sound\windows\english(us)\`) jako wariant językowy i używa ich tylko wtedy, gdy ten język jest wybrany w DMM.

> [!WARNING]
> - **Ograniczenia:** CDMW nie potrafi samodzielnie kodować Wwise Vorbis.
> - Nazwana kwestia głosowa (plik `.wem` z nazwą zamiast numeru) przyjmuje tylko plik Wwise Vorbis `.wem`, ponieważ to gra decyduje, jak jest dekodowany; zastąpienie takiej kwestii nie zostało jeszcze przetestowane w grze, podobnie jak usunięcie dźwięku z kontenera.
> - Dźwięki, które bank strumieniuje tylko z nierozpoznanym prefiksem lub które są odtwarzane przez zewnętrzne źródła gry, są odrzucane.
> - Edycje wartości, dodane właściwości, zamienione dźwięki, PCM i dźwięki dodane do kontenerów przetestowano w grze przez DMM.

#### Dodawanie kości do szkieletu

1. Kliknij prawym przyciskiem myszy szkielet `.pab` i wybierz **Dodaj kości...**.
1. Wybierz kość, do której mają zostać doczepione nowe kości, w drzewie albo w widokach z przodu i z boku, a potem kliknij **Dodaj kość potomną** lub **Dodaj łańcuch...** i ustaw przesunięcie każdej nowej kości.
1. Kliknij **Zapisz jako mod...** aby zapisać luźny pakiet gotowy do moda, lub **Zapisz szkic...** aby kontynuować później.
1. W przypadku nowego przedmiotu wybierz zamiast tego **Dodaj kości...** w wierszu Szkielet narzędzia Utwórz nowy przedmiot, aby importowany model można było powiązać wagami z nowymi kośćmi, a przedmiot je zawierał.

> [!WARNING]
> - **Eksperymentalne:** szkielet z dodanymi kośćmi nie został przetestowany w grze.
> - Nowe kości nie mają własnej animacji ani fizyki, oryginalnych kości nie można przemianować, usunąć ani przestawić, a inny mod zastępujący ten sam plik szkieletu nadpisuje dodane kości.

#### Znajdowanie ciał i twarzy

- Po skanowaniu otwórz **Wyszukiwarka ciał i twarzy**.

1. Wybierz **Ciała** lub **Ściany**, następnie **Unikatowe zasoby** lub **Warianty wyglądu**.

- Szukaj nazw, ID lub ścieżek, a wyniki zawężaj według komponentu, rodziny i stanu rozpoznania.

- **Używane przez / Komponenty** łączy współdzielone siatki i wyglądy.
- Kliknij dwukrotnie wynik lub wybierz **Pokaż dokładne pliki** aby otworzyć dokładne pliki w Przeglądaj archiwa.

1. Użyj **Pokaż powiązane pliki** aby zobaczyć zależności.

- Miniatury ładują się podczas przeglądania.

- Podgląd twarzy oraz **Eksportuj FBX…** obejmują oczy, brwi i inne części twarzy używane przez dany wygląd.
- **Pokaż dokładne pliki** nadal pokazuje dla twarzy tylko plik głowy.

- **Wygląd podstawowy** stosuje obsługiwany kontekst; pełna personalizacja nie jest odtwarzana.
- **Tekstury niedostępne** oznacza podgląd samej geometrii.
- Wbudowane twarze używają swojego ciała, a nierozpoznane modele pozostają na liście z dowodami źródłowymi.

> [!NOTE]
> Po odświeżeniu archiwów otwórz wyszukiwarkę ponownie.

Podglądy zachowują wybrany kształt twarzy przy współdzieleniu szkieletu, a twarze bez zmian kształtu zachowują oryginalną geometrię.

- **Eksportuj FBX…** eksportuje wybrane modele jako pliki FBX, każdy z kształtem twarzy, jaki nadaje mu wybrany wygląd.

1. Wybierz folder wyjściowy; następny eksport zacznie się w nim.

- **Wygląd Kliffa z Character Creator…** eksportuje wygląd, który mod Character Creator autorstwa Khione95 nadaje Kliffowi, jako jeden plik FBX na część (ciało, głowa, włosy i broda), każdy z kształtem twarzy nadanym przez prefabrykat z gry.
- Odczytuje pliki moda w `bin64\CharacterCreator` i niczego tam ani w zapisach gry nie zmienia.
- Przycisk jest dostępny, gdy mod jest zainstalowany; wybierz folder wyjściowy, a wynik wypisze pliki każdej części.

Wzrost, skala głowy, kolory i suwaki są podawane, ale nie są stosowane do plików FBX.

> [!NOTE]
> - Odczytywany jest tylko wygląd Kliffa, ponieważ profile Damiane i Oongki nie docierają do tych postaci w grze.
> - CDMW odczytuje Character Creator 9.1.16 i odrzuca inne wersje.

#### Znajdowanie elementów NPC

- Po skanowaniu otwórz **Wyszukiwarka NPC** z Przeglądaj archiwa albo wybierz **Otwórz w Wyszukiwarce NPC** w Wyszukiwarce ciał i twarzy.
- Wyszukaj nazwę, na przykład *Ross*, nazwę wewnętrzną, plik wyglądu lub ID postaci; dokładne ID pokazuje tylko tę postać.
- **Typ** zawęża listę do NPC, stworzeń, wierzchowców lub gracza, a **Ze zbroją** ukrywa wyglądy bez zbroi.

- Po wybraniu NPC wyświetlane są elementy jego pliku wyglądu: najpierw zbroja z każdego prefabrykatu `<Armor>` , z jego gniazdem (Upperbody, Lowerbody, Cloak, Foot, Hand, Helm), a potem ciało, głowa i włosy.
- NPC z kilkoma wariantami wyglądu ma listę wariantów.
- Pierwsze skanowanie w sesji odczytuje każdy plik wyglądu i prefabrykat; kolejne otwarcia korzystają z pamięci podręcznej.

- **Pokaż strój w Przeglądaj archiwa** pokazuje każdy element stroju jako noszony zestaw, **Pokaż w Przeglądaj archiwa** pokazuje wybrany element, a **Otwórz w Edytorze siatki** otwiera wybrany element.
- **Użyj w Utwórz nowy przedmiot** zaczyna od przedmiotu, który używa tego elementu, jeśli jest znany.
- **Noszone przez** wyświetla każdy wygląd, który używa tego samego modelu lub prefabrykatu.
- **Eksportuj listę…** zapisuje strój jako CSV lub tekst.

- Element, którego prefabrykatu lub modelu nie ma w archiwach, zostaje na liście z podaniem przyczyny.
- CDMW tylko odczytuje tu pliki; niczego nie zmienia.

| Cel | Użyj | Notatki |
| --- | --- | --- |
| Znajdź model postaci lub przedmiotu | Wyszukiwanie według rdzenia pliku, folderu lub nazwy w grze; użyj **Nazwa przedmiotu** kolumna, jeśli jest dostępna. | Etykietka narzędzia identyfikuje bezpośrednie nazwy i wywnioskowane dowody nawigacji bez konieczności poświęcania drugiej kolumny tabeli na pewność. |
| Powiedz, który duplikat jest aktywny | Przeczytaj **Stan** kolumna. | **Aktywny mod** to ładunek zastępczy aktualnie wygrywający z oryginałem; **Przyciemniony oryginał** lub **Przesłonięty mod** oznacza, że priorytet ma inny wiersz z tą samą ścieżką wirtualną. |
| Znajdź tekstury używane przez model | Wybierz model i kliknij **Rodzina aktywów**. | Rozwiązany oznacza, że aplikacja znalazła wpis w archiwum; częściowe oznaczają, że metadane istnieją, ale niektóre dekodowane tekstury lub dane archiwum są niekompletne. |
| Przejrzyj rozmieszczenie sprzętu | Otwórz **Ruch i walka**. | Przygotuj element docelowy i zamiennik, porównaj ich rozmieszczenie i animację, a następnie przejrzyj dokładne pliki przed eksportem. |
| Znajdź wartości materiałów | Spójrz dla `.pac_xml`, `.pam_xml`, `.pamlod_xml`lub `.pami` pliki towarzyszące. | Sprawdź plik towarzyszący i jego rodzinę zasobów jako kontekst tylko do odczytu. Edytor siatki oferuje eksperymentalną poświatę, półprzezroczystość i eksperymenty z shaderami dla obsługiwanych części z przechwyconymi zależnościami materiałów. |
| Zrozumienie wybranego plik | Otwórz **Szczegóły**. | Szczegóły obejmują pakiet, rozmiar nieprzetworzony/przechowywany, kompresję, podgląd diagnostyki, czytelne ciągi znaków i podsumowania importu. |

#### Zmodyfikowane duplikaty i aktywne wiersze

- Gdy oryginalne i zmodyfikowane pakiety zawierają tę samą ścieżkę wirtualną, przeglądarka udostępnia oba wiersze, dzięki czemu możesz dokładnie sprawdzić, co istnieje.
- **Aktywny mod** i **Aktywny oryginał** zaznacz wiersz, który aktualnie wygrywa dla tej ścieżki wirtualnej. **Zacienione** wiersze mają niższy priorytet. **Dodane przez mod** oznacza, że plik istnieje tylko w pakiecie mod.
- Użyj tego przed wyodrębnieniem lub zamianą plików, aby wiedzieć, czy szukasz oryginalnych danych gry, czy zamiennika DMM/menedżera modów.

#### Eksport ścieżek plików

- Wybierz Działania > Eksportuj ścieżki plików..., aby zapisać listę referencyjną TXT lub CSV bez wypakowywania zawartości plików.
- Wybierz Wszystkie pliki, Przefiltrowane wyniki, Wybrane pliki (do 4096) lub Wybrany folder (z podfolderami). Eksport wyników i folderów używa ostatnio zastosowanego wyszukiwania i obejmuje pasujące wiersze spoza widocznej strony.
- TXT zapisuje jedną ścieżkę względną wewnątrz archiwum w każdym wierszu. CSV dodaje kolumny filename, package i source_pamt. Powtarzające się ścieżki są zachowywane, aby rozróżnić kopie w archiwach.
- Wszystkie pliki obejmuje tylko wczytany katalog; ignorowane foldery pozostają wykluczone. Anulowanie nie zmienia istniejącego pliku docelowego. Lista nie dodaje prefiksów instalacyjnych menedżerów modów.

#### Wyodrębnij lub przekaż

- Zaznacz pliki dowolnych typów za pomocą Ctrl lub Shift, kliknij prawym przyciskiem myszy zaznaczony wiersz i wybierz Wyodrębnij wybrane. Można łączyć różne formaty.
- Wybierz Wyodrębnij przefiltrowane w menu Działania lub menu kontekstowym pliku, aby wypakować wszystkie wyniki zastosowanego wyszukiwania, również z niewczytanych stron. Najpierw zastosuj zmienione filtry przyciskiem Szukaj.
- Kliknij folder prawym przyciskiem myszy i wybierz Eksportuj folder..., aby wypakować pasującą zawartość i podfoldery.
- Ustaw folder dla opcji Ekstrakt w sekcji **Lokalizacje archiwów**, a następnie sprawdź miejsce docelowe i opcje dotyczące istniejących plików. Pliki zachowują oryginalne formaty i ścieżki folderów; konwersja OBJ/FBX jest osobną operacją.
- Zaznaczanie pojedynczych plików jest ograniczone do 4096 wierszy. Dla większych zestawów użyj Wyodrębnij przefiltrowane lub Eksportuj folder....
- Eksport czeka, aż każdy plik trafi na dysk, zanim zgłosi zakończenie. Wyłączenie opcji **Ustawienia > Wydajność > Bezpieczeństwo eksportu** znacznie przyspiesza eksport wielu plików; zanik zasilania lub awaria systemu tuż po takim eksporcie może pozostawić niektóre wyeksportowane pliki puste lub niekompletne.
- Wyodrębnij obsługiwany plik DDS/images w razie potrzeby, a następnie otwórz bezpośrednio dedykowane narzędzie do teksturowania. Przeglądarka archiwów utrzymuje przetwarzanie tekstur poza normalną powierzchnią działania.

- Łatanie archiwum jest celowo oddzielone od normalnego przeglądania.
- Działania łatania pojawiają się tylko w przypadku obsługiwanych formatów i wymagają wyraźnego potwierdzenia oraz tworzenia kopii zapasowych/przywracania, jeśli jest to możliwe.
- Dźwięk jest zamiast tego zapisywany jako luźne mody DMM.

<a id="prefab_inspector"></a>

### Inspektor prefabrykatów

- Prefabrykat to lista części, z których składa się przedmiot lub obiekt: jego siatka i inne pliki, gniazda, efekty oraz położenie każdej części.
- Inspektor prefabrykatów pokazuje tę listę i pozwala ją zmienić.
- Archiwa gry nigdy nie są zmieniane; wynik zapisujesz jako mod.

#### Otwieranie prefabrykatu

1. W Przeglądarce archiwów kliknij prawym przyciskiem plik .prefab i wybierz **Otwórz Inspektora Prefabrykatów...** Pasek postępu pokazuje odczyt pliku i indeksowanie archiwów.
1. Zaznacz **Tylko wiersze, które mogę zmienić**, aby ukryć wszystko, czego nie możesz edytować.

Każdy obiekt to nagłówek, pod którym znajdują się jego pliki, teksty i wartości.

#### Zmiana

- Kliknij dwukrotnie ścieżkę pliku, aby wpisać nową, albo wybierz **Zamień na inny plik...**, aby wybrać spośród plików tego rodzaju w grze. Długość może być dowolna.
- Kliknij dwukrotnie tekst, na przykład nazwę gniazda, tag lub alias, aby go zmienić. Pozostaw wiersz pusty, aby go wyczyścić.
- Kliknij dwukrotnie położenie, aby je przesunąć, obrócić lub przeskalować. Każdy wpis listy położeń ma własny wiersz.
- Kliknij dwukrotnie liczbę, przełącznik lub wektor, aby go zmienić. Wartości, których układ nie jest potwierdzony, na przykład kolory, są wyświetlane, ale nie można ich zmienić.
- Kliknij prawym przyciskiem obiekt i wybierz **Zduplikuj ten obiekt** lub **Usuń ten obiekt**. Te działania są stosowane od razu, więc najpierw zapisz lub cofnij zmiany w wierszach.
- Kliknij prawym przyciskiem wiersz i wybierz **Cofnij ten wiersz** albo kliknij **Cofnij wszystkie zmiany**, aby zacząć od nowa.

#### Zapis

1. Kliknij **Zapisz zmiany...**, przeczytaj listę zmian i ostrzeżenia, a następnie potwierdź.
1. Zamknij okno i wybierz sposób zapisu: **Pakiet przedmiotu (.cdmw)...** tworzy nowy pakiet przedmiotu dla strony Mody, **Dodaj do pakietu przedmiotu...** dodaje edycję do istniejącego pakietu jako jego kolejne wydanie, a **Folder z luźnymi plikami...** tworzy folder moda dla DMM.

Dzięki **Dodaj do pakietu przedmiotu...** prefabrykat może użyć siatki dodawanej przez przedmiot z tego samego pakietu.

Aby ponownie użyć edycji, **Eksportuj JSON edycji prefabrykatu...** zapisuje je jako plik tekstowy, a **Importuj JSON edycji prefabrykatu...** stosuje taki plik do zaznaczonego prefabrykatu i oferuje te same trzy sposoby zapisu.

> [!WARNING]
> - **Ograniczenia:** Wczytywanie edytowanych prefabrykatów w grze nie zostało przetestowane.
> - Około 0,5% prefabrykatów jest odczytywanych tylko częściowo; w nich ścieżkę pliku można zastąpić tylko ścieżką o dokładnie tej samej długości i nic więcej nie można zmienić.
> - Pakiet przedmiotu nie wczyta się, gdy aktualizacja gry zmieni oryginalny prefabrykat, gdy edycję wykonano na wersji innego moda albo gdy ścieżka wskazuje plik, którego nie dostarcza ani gra, ani pakiet.
> - Prefabrykaty zapisane za pomocą **Zduplikuj ten obiekt** lub **Usuń ten obiekt** w wersji 0.11.0-alpha.31 lub starszej są uszkodzone; wykonaj te edycje ponownie na kopii z gry.

<a id="hkx_physics_editor"></a>

### Edytor fizyki HKX

- Edytor fizyki HKX pokazuje plik fizyki Havok w przystępny sposób i zapisuje twoje zmiany jako mod DMM.

1. Wybierz plik HKX w Przeglądarce archiwów, a potem wybierz Narzędzia > Fizyka / HKX > Edytuj fizykę HKX albo użyj menu kontekstowego pliku.

| Karta | Co możesz zmienić |
| --- | --- |
| Przegląd | Czym jest plik, ile ma stawów i nazw oraz kroki tworzenia moda. |
| Stawy | Jak bardzo każdy staw ragdolla lub systemu fizycznego zgina się, skręca i wychyla, w stopniach, oraz jak jest sztywny. Sztywność wszystkich stawów można przeskalować naraz. |
| Nazwy | Nazwy ciał, kości i stawów, dowolnej długości. |
| Kolizja | Przedmiot lub obiekt może przejąć cały plik kolizji innego tego samego rodzaju. |

#### Zrób mod ragdolla

1. Wybierz plik w folderze character/bin__/havokphysics i otwórz edytor.
1. Wybierz staw na karcie Stawy i zmień jego wartości. Oryginalna wartość jest widoczna obok każdej z nich.
1. Kliknij Zapisz jako mod DMM, wybierz folder i nazwę, a następnie włącz mod w DMM i kliknij Mount.
1. Przetestuj go w grze i zmieniaj jedną rzecz naraz.

> [!WARNING]
> - **Ograniczenia:** edytowana fizyka nie była testowana w grze.
> - Kształtów kolizji nie można skalować ani edytować pojedynczo, nie można też dodawać ciał, stawów ani tkanin; żaden plik HKX nie zawiera tkanin.
> - Zmiana nazwy sekcji pliku, szkieletu lub kości może sprawić, że plik przestanie działać.
> - Zapis nigdy nie zmienia archiwów gry.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

[↑ Zawartość](#contents)

---

<a id="guide-create-new-item"></a>

## Utwórz nowy przedmiot

<details>
<summary>Indeks dokumentacji</summary>

- [Szablon](#new_item_studio-1)
- [Obrazy](#new_item_studio-2)
- [Tożsamość](#new_item_studio-3)
- [Kontynuuj pakiet](#new_item_studio-4)
- [Model i rozmieszczenie](#new_item_studio-5)
- [Statystyki, atuty i ceny](#new_item_studio-6)
- [Efekty wizualne](#new_item_studio-7)
- [Dystrybucja](#new_item_studio-8)
- [Wyjście](#new_item_studio-9)
- [Rozwiązywanie problemów](#new_item_studio-10)
- [Przykłady krok po kroku](#new_item_studio-11)

</details>

<a id="new_item_studio"></a>

**Utwórz nowy przedmiot** tworzy nowe wyposażenie lub przedmiot użytkowy na podstawie obsługiwanego szablonu gry.

- DLC z października 2026: przeskanuj cały folder gry, aby uwzględnić dlc/dlc_01.
- Przeglądanie, wypakowywanie i Tworzenie nowego przedmiotu obsługują zwarte tabele gry podstawowej i DLC.
- Puste tabele DLC są pomijane; niekompletne tabele zawierające dane nadal blokują wczytywanie.
- Tworzenie nowego przedmiotu eksportuje foldery modów dla DMM i pakiety przedmiotów .cdmw; po aktualizacji inne menedżery modów nie są obsługiwane.
- Bezpośrednie modyfikowanie archiwów i instalacja nakładek pozostają niedostępne.

> [!NOTE]
> Kontrole eksportu nie potwierdzają zgodności w grze.

1. **Szablon**: wyszukiwanie nazw wewnętrznych, kluczy przedmiotów, typów wyposażenia lub dowolnej dostępnej nazwy języka gry. W tabeli wyświetlane są angielskie nazwy, jeśli są dostępne.
1. **Tożsamość**: zachowaj przydzielone identyfikatory lub wybierz opcję Ręcznie. Wymagane są nazwy angielskie; brakujące wpisy dotyczące języka przedmiotu wracają do języka angielskiego.
1. **Model i rozmieszczenie**: zachowaj szablon lub zaimportuj glTF, GLB, OBJ, DAE, FBX lub ZIP. FBX wymaga skonfigurowanego konwertera. Przejrzyj rozmieszczenie, materiały, warianty, barwniki i ikonę.
1. **Statystyki, atuty i ceny**: porównaj surowe wartości gry z szablonem, wybierz atuty rozgrywki, gniazda i premie oraz przejrzyj naprawy, reguły przedmiotu i zmiany tabel gry na kartach obok karty podsumowania. Zaawansowane zmiany statystyk pozostają eksperymentalne.
1. **Efekty wizualne**: wybierz efekt wizualny osobno od atutów rozgrywki, umieść go i oceń na karcie Scena. **Zastosuj** przygotowane rozmieszczenie efektu przed planowaniem.
1. **Dystrybucja**: sprawdź sklepy, przepisy wytwarzania, obsługiwane źródła nagród i grupy przedmiotów. Zapisane sposoby dystrybucji zostaną uwzględnione w końcowym planie.
1. **Wyjście**: **Zbuduj plan** działa tylko do odczytu. Wyeksportuj folder moda dla DMM lub pakiet przedmiotu .cdmw.

Prawidłowe punkty mocowania szablonu są zachowywane.

> [!NOTE]
> Przenoszenie wag pancerza wymaga zgodnego szablonu lub zweryfikowanego ciała źródłowego; wyłącz fizykę szablonu i przejrzyj ostrzeżenia w Utwórz plan.

- Każda sekcja siatki jest ograniczona do 65,535 wierzchołków.
- Barwniki importowanego modelu są domyślnie wyłączone.

> [!NOTE]
> Efekty są przybliżonym podglądem i nie dodają obrażeń od żywiołów.

> [!WARNING]
> Pomyślne zbudowanie moda lub uruchomienie gry nie potwierdza możliwości założenia przedmiotu ani jego wyglądu, statystyk czy działania w zapisanej rozgrywce.

<a id="new_item_studio-1"></a>

### Szablon

1. Zacznij od szablonu z tej samej rodziny wyposażenia.
1. Do pierwszej próby zachowaj jego oryginalny model, nadaj nazwę, wybierz jeden obsługiwany sklep i utwórz osobny pakiet.

- W ten sposób sprawdzisz tożsamość i dystrybucję przed dodaniem importowanej geometrii, materiałów lub efektów.

- Może nosić pod podglądem kroku **Szablon** dodaje Kliffa, Damiane lub Oongkę bez zmiany odziedziczonych postaci ani dopasowania modelu.
- Dla żeńskiego Kliffa wybierz Kliffa.
- Eksporty DMM i pakiety .cdmw zachowują wybór; zmiana szablonu go resetuje.

> [!NOTE]
> Możliwość założenia nadal wymaga sprawdzenia w grze.

> [!NOTE]
> Wśród szablonów jest też ekwipunek, którego nie nosi grywalna postać: ekwipunek konia, ekwipunek zwierzaka, pancerz dla wierzchowców i smoka, części statku, części wozu i części machiny wojennej.

- Dla nich Może nosić zamiast wyboru postaci pokazuje, kto nosi szablon: jego rodzaj, rasy koni, zwierzaki, kadłuby statków lub wozy, dla których zrobiono jego modele, i ile ma noszonych modeli.
- Tylko je pokazuje.
- Noszone przez, obok kategorii, wyświetla szablony jednego rodzaju naraz, z liczbą dla każdego rodzaju; Wszystko wyświetla każdy szablon.
- Nowe przedmioty z tych szablonów nie są przetestowane w grze.

- W przypadku zbroi i ubrań „Model i rozmieszczenie” może wyświetlić model zainstalowany przez DMM jako model odniesienia do dopasowania: pod podglądem wybierz „Przeglądaj zainstalowane modele…” w sekcji „Model odniesienia do dopasowania — tylko podgląd”.
- Wybierz zainstalowaną modyfikację, część wyposażenia i model, a następnie „**Pokaż model odniesienia**”.
- Porównaj go obok swojego przedmiotu lub użyj widoku nakładki.
- Zaimportuj własny model i wybierz „**Zastosuj rozmieszczenie**”, aby zmienić przedmiot.
- Zainstalowany model odniesienia i jego tekstury nigdy nie trafiają do eksportów DMM ani pakietów .cdmw. „Usuń odniesienie” usuwa go z podglądu.

- Otwórz ponownie wybór lub użyj Odśwież DMM, aby odczytać zainstalowane aktualizacje; zaktualizowany model odniesienia trzeba wybrać ponownie.
- Mody pozostają zainstalowane oddzielnie.

> [!NOTE]
> CDMW nie odczytuje prywatnych profili CC ani nie stosuje jego reguł automatycznego dopasowania.

- Nowe przedmioty zachowujące oryginalne części gry mogą korzystać z tych reguł w grze; własne części wymagają osobnego dopasowania.
- Może nosić zapisuje uprawnienia w nowym przedmiocie niezależnie od Equip All Armor.
- Szablon bez ograniczeń już dopuszcza wszystkie postacie.

- Nowe części są eksportowane jako dodatkowe wpisy dla DMM 4.4.0 lub nowszego, z zachowaniem wspólnej tabeli części.
- W DMM włącz wpis rejestracji przedmiotów wraz z archiwum.

> [!NOTE]
> CDMW nie dodaje powielonych reguł części CC/FAF/FAM.

Barwienie nowych modeli wymaga własnych wierszy ścieżek modeli i obsługiwanych mapowań materiałów.

> [!NOTE]
> Kontrole podglądu i eksportu nie dowodzą dopasowania ani możliwości założenia przedmiotu w grze.

<a id="new_item_studio-2"></a>

### Obrazy

> [!WARNING]
> **Nowy obraz (Eksperymentalne)...**, obok Znajdź na stronie **Szablon**, dodaje Twoje grafiki jako nowe obrazy.

1. Wybierz ramę (ramy używane przez obrazy z gry, według rozmiaru), grafikę PNG lub JPG oraz to, czy grafika wypełnia płótno, czy jest pokazana w całości.

- Wpisz nazwę i opis; angielski jest wymagany, a inne języki go używają, gdy brak tekstu.
- **Dodaj obraz** umieszcza kilka obrazów w jednym budowaniu.

- Środek okna pokazuje wynik.
- **Widok z przodu** rysuje wybraną ramę w skali z Twoim obrazem na płótnie, tak miękko jak tekstura zapisywana przez budowanie.
- **Widok 3D** pokazuje siatkę ramy z gry z Twoim obrazem na płótnie, w podglądzie 3D Utwórz nowy przedmiot; przeciągnij, aby obrócić, przewiń, aby powiększyć.
- Żaden z nich nie jest samą grą.
- **Dziennik budowania**, obok wiersza stanu, pokazuje, co zapisało ostatnie budowanie.

- **Zbuduj mod** zapisuje folder moda DMM.
- Każdy obraz dostaje własny przedmiot, gimmick i obiekt domowy z nowymi kluczami i dołącza do grupy domowej obrazów.
- Siatka ramy jest współdzielona, a grafika staje się własną teksturą, więc żaden obraz z gry nie jest zastępowany.
- Aby później dodać więcej obrazów, zbuduj je w tym samym folderze; obrazy, które już w nim są, zostają zachowane.
- Folder z innym modem zostaje odrzucony.

- Nowy obraz zachowuje cenę i wpis wiedzy obrazu z gry o tej samej ramie i nie jest dodawany do żadnego sklepu ani grupy przedmiotów.
- Własne obrazy nie były testowane w grze: nie ustalono, czy pojawiają się w menu domu ani jak gracz może je zdobyć.

<a id="new_item_studio-3"></a>

### Tożsamość

1. Nazwa i opis widoczne dla gracza określają to, co zobaczy.

- Automatyczne identyfikatory techniczne unikają znanych kolizji; Instrukcja to opcja zaawansowana.
- Zmiana nazwy folderu moda zmienia metadane pakietu, a nie tożsamość przedmiotu.
- Aktualizacja istniejącego niezależnego pakietu wymaga jawnego zachowania tożsamości wybranego pakietu.

<a id="new_item_studio-4"></a>

### Kontynuuj pakiet

- Strona **Szkice i mody** wyświetla każdy pakiet przedmiotu .cdmw, który tu zapiszesz.

1. Wybierz tam **Kontynuuj edycję**, aby ponownie otworzyć przedmiot z ustawieniami, z których został zapisany.

- Zbuduj plan, a następnie wybierz Aktualizuj kontynuowany pakiet w kroku **Wyjście**, aby zapisać go z powrotem z tą samą tożsamością.

- Kontynuowany przedmiot zachowuje gotowy model z pakietu wraz z rozmieszczeniem i materiałami w zapisanej postaci.
- Aby zmienić jego rozmieszczenie, przezroczystość, powierzchnię lub ustawienia shadera, ponownie zaimportuj model źródłowy.
- Własna ikona, której obraz został przeniesiony, zachowuje ikonę z pakietu, dopóki nie wybierzesz innego obrazu.

<a id="new_item_studio-5"></a>

### Model i rozmieszczenie

1. **Importuj** model wraz z teksturami, do których się odwołuje.

- FBX korzysta ze skonfigurowanego programu Blender.

1. Sprawdź każdą część i wariant; zbroje wymagają zgodnych wag deformacji oraz obsługiwanego szablonu lub ciała dawcy.

> [!NOTE]
> Sekcja nie może przekraczać 65 535 wierzchołków.

> [!WARNING]
> Działający podgląd sam w sobie nie potwierdza zgodności eksportu.

- „**Komponenty**” po lewej stronie podglądu wybierają edytowaną część.
- Po prawej są ustawienia tej części w sekcjach: „Model” (plik, źródło, wagi, rig i uwagi z importu), „**Edytor siatki i tkanina**”, potem „Umieszczenie”, „Wygląd”, „Barwniki” i „Ikona” oraz „**Ciało pod spodem**” dla zbroi i ubrań. „**Zastosuj rozmieszczenie**” zostaje na dole; opcje widoku i odniesienie dopasowania są pod podglądem.

1. Wybierz „**Otwórz w Edytorze siatki**”, aby podzielić zaimportowany model na części lub malować tkaninę.
1. Zaznacz ściany i wybierz „**Utwórz część**” albo maluj tkaninę na stronie „Tkanina”.
1. Po zakończeniu wybierz «**Zakończ i wróć do „Utwórz nowy przedmiot”**».

- CDMW wróci, użyje zmian i ponownie zastosuje rozmieszczenie, jeśli było już zastosowane.
- Jeśli zmiany zostaną w Edytorze siatki, wybierz „**Użyj zmian z Edytora siatki**”.
- Ukrycie części w oknie „Edytor siatki” ukrywa ją tylko tam; usuń jej ściany, aby pominąć ją w przedmiocie.

- **Malowanie tkaniny (eksperymentalne)** określa, co ma się kołysać w zaimportowanym ubraniu.
- Włącz „**Tkanina / fizyka szablonu**”, a następnie na stronie „Tkanina” Edytora siatki wybierz „**Pędzel**” i przeciągnij po częściach, które mają falować, albo wybierz „**Maluj cały model**” dla sukni lub peleryny. „Gumka” przywraca pomalowane obszary do kości.
- Przy 0 obszary podążają za kośćmi, a przy 1 kołyszą się w pełni. „**Zastosuj rozmieszczenie**” wiąże pomalowane obszary z tkaniną szablonu, dlatego wybierz szablon, którego tkanina w przybliżeniu pasuje do ubrania.
- Podgląd nie pokazuje ruchu tkaniny, a malowanie tkaniny nie zostało jeszcze sprawdzone w grze.

- „**Pomalowana tkanina**” określa, za czym podążają pomalowane obszary. „**Podąża za tkaniną szablonu**” to ustawienie domyślne. „**Otrzymuje własne prowadnice tkaniny (eksperymentalne)**” usuwa prowadnice tkaniny szablonu i buduje nowe z pomalowanego obszaru, więc ubranie nie wymaga szablonu o pasującej tkaninie.
- Nowa tkanina zwisa z miejsc, w których malowanie styka się z niepomalowanymi obszarami, oraz z przypięć: na stronie „Tkanina” w oknie „Edytor siatki” wybierz „**Pędzel przypinania**” i przeciągnij po miejscach, które mają pozostać przymocowane.
- Model pomalowany w całości nie ma niepomalowanej krawędzi, więc potrzebuje przypięć.
- Osobny pomalowany fragment, którego nic nie trzyma, na przykład guzik, podąża za najbliższą przytrzymaną tkaniną.

- Duży pomalowany obszar jest przerzedzany do limitu 1024 prowadnic tkaniny; jeśli „**Zastosuj rozmieszczenie**” zgłosi, że obszaru nie udało się zredukować, pomaluj mniejszy obszar. „**Profil tkaniny**” określa, jak porusza się nowa tkanina (sztywność, ciężar, tłumienie): profil szablonu zostaje zachowany, chyba że wybierzesz inny z katalogu gry.
- Własne prowadnice tkaniny nie są pokazywane w podglądzie i nie zostały sprawdzone w grze.

W przypadku modelu z rigiem przed importem wybierz „Wagi” w sekcji „Model”.

> [!NOTE]
> Jeśli „**Zachowaj zaimportowane wagi**” odrzuci model, sekcja „Model” poda przyczynę i zaproponuje „**Importuj ponownie z opcją „Przenieś z szablonu”**”.

**Przenieś z szablonu** zastępuje wagi modelu wagami szablonu; użyj tej opcji dla modelu, który nie był ważony do szkieletu tej gry.

> [!NOTE]
> - Jeśli jego armatura nie pasuje do szkieletu szablonu, model jest używany w postaci, w jakiej go utworzono, więc sprawdź jego położenie.
> - **Zachowaj zaimportowane wagi** zachowuje Twoje wagi, ale tylko na własnym szkielecie szablonu: wybierz **Eksportuj szkielet GLB…** w wierszu Szkielet, zważ model do tego szkieletu w Blenderze i nie przesuwaj, nie obracaj ani nie skaluj jego kości ani nie stosuj pozy jako pozy spoczynkowej.

Inny szkielet zostanie odrzucony, a komunikat wskaże najbardziej przesuniętą kość.

- Aby ponownie przypisać wagi stworzeniu, wierzchowcowi lub innemu modelowi, który nie jest przedmiotem, otwórz jego PAC przez „Przeglądarka archiwów” w „Edytor siatki”.
- Tamtejsze „**Importuj zamiennik**” oferuje te same opcje wag oraz własne „Eksportuj szkielet GLB”.

- Zbroja i ubrania są umieszczane tak, jak zostały wyeksportowane, bez automatycznego obrotu ani skalowania, więc eksportuj je w pozycji stojącej w układzie ciała gry.
- **Dopasuj do szablonu** zamiast tego skaluje, obraca i przesuwa model na szablon; wynik widać w wartościach umieszczenia, a **Resetuj obrót** cofa obrót.

1. **Przesuń**, **Obróć** i **Skala** wybierają uchwyty podglądu.

- Pola liczbowe umożliwiają dokładne wartości; **Jednolita skala** zachowuje proporcje przy zmianie osi.

1. Obejrzyj postać referencyjną, rozmiar i mocowanie z kilku stron.
1. Wybierz **Zastosuj rozmieszczenie** przed **Zbuduj plan** i zastosuj ponownie po zmianie importowanego modelu lub jego położenia.

- Wygląd i **Ciało pod spodem** należą do komponentu wybranego w Komponentach; odznaczony komponent traci też regułę cięcia ciała.

1. Osobno sprawdź materiały, tekstury, poświatę, przezroczystość i ikonę.

- Barwniki importowanych modeli są początkowo wyłączone.

> [!NOTE]
> - Płynna przezroczystość i malowane wycięcia mają różne wymagania shaderów; nakładające się przezroczyste powierzchnie i nieobsługiwana transmisja mogą wyglądać inaczej w grze.
> - Gra nie wyświetla poświaty na półprzezroczystych częściach.

1. Sprawdź ostrzeżenia materiałów w planie.

- Części podstawowe (eksperymentalne) zachowują to, co wyposażenie ukryłoby pod spodem: skórę, włosy lub warstwy ubioru, np.
- Lowerbody dla spodni, które **Znajdź warstwy** wyświetla dla wariantu.
- Zmienia to wspólne reguły kurczenia, więc zbuduj wynik dla DMM zamiast pakietu przedmiotu i sprawdź w grze; podgląd tego nie pokazuje.

- Wygląd zwija Poświatę, Półprzezroczystość, Powierzchnię i eksperymenty z shaderem w karty.
- Wykończenie i mapy materiału oferują sześć gotowych ustawień wykończenia; **Zastosuj do wybranej części** ustawia kolor powierzchni, chropowatość i metaliczność wybranej części jako punkt wyjścia.
- Wypisuje też mapy tekstur modelu szablonu z miniaturami.
- **Zastąp…** zamienia mapę tylko w eksporcie DMM, a **Zresetuj** przywraca źródło; podgląd nadal pokazuje teksturę źródłową.

> [!NOTE]
> Mapy koloru przyjmują obraz, pozostałe mapy wymagają DDS.

Plan budowy zatrzymuje się i podaje powód dla pakietu przedmiotu, przedmiotu z wariantami lub zamiany, której nie ma już na tym komputerze.

- **Maluj PBR / maski w 3D…** otwiera model w Edytorze siatki, gdzie wybierasz Malowanie 3D PBR.
- **Edytuj w Blenderze…** wysyła model do Blendera od razu, gdy jest już otwarty w Edytorze siatki, a w przeciwnym razie najpierw otwiera go tam.

Barwniki mają „Barwniki testowe” (tylko w widoku).

> [!NOTE]
> Zaznacz **Podgląd barwników testowych na modelu**, wybierz slot w **Zastosuj do:** i próbkę z **Paleta:**, który wyświetla grupy kolorów barwników gry albo, jeśli nie można odczytać folderu gry, oznaczony wyselekcjonowany zestaw.

- **Własny kolor…** wybiera dowolny kolor.
- **Kanały maski** podświetla regiony R, G i B i przełącza podgląd na widok Maski warstwy.
- **Maluj maskę barwnika w 3D…** otwiera Edytor siatki.
- Barwniki testowe nigdy nie trafiają do szkicu ani eksportu i żaden barwnik nie został porównany z kolorami palety w grze.

<a id="new_item_studio-6"></a>

### Statystyki, atuty i ceny

1. Przed zmianą porównaj surowe wartości z szablonem.

- Ceny i dane ulepszeń są oddzielne od wyglądu.

> [!WARNING]
> Zaawansowane statystyki, dodatkowe poziomy i premie są eksperymentalne; zaakceptowanie liczby przez edytor nie dowodzi, że gra odczytuje ją zgodnie z zamiarem.

> [!NOTE]
> Pięć kart sąsiaduje z podsumowaniem surowych wartości przedmiotu na żywo; nie ocenia ono balansu.

- **Statystyki walki i ceny**: edytuj skalę ulepszeń i ceny. Zaznacz kolumnę statystyki, wybierz **Krzywa skali** (Liniowa, Łagodna krzywa, Wykładnicza lub × Współczynnik) i wybierz **Zastosuj do wybranej kolumny statystyki** aby przepisać jego poziomy.
- **Atuty, gniazda i premie**: wybierz atuty z list z wyszukiwarką, zawężonych przez filtry **Wszystko**, **Klejnoty statystyk** i **Umiejętności Otchłani** . Cztery atuty to domyślny limit; od pięciu do ośmiu wymaga trybu eksperymentalnego. Koszty odblokowania gniazd mają wybór Materiału, a wrodzone premie można skalować na poziomach ulepszeń w dostarczonym zakresie.
- **Wytwarzanie, naprawy i wydobycie** i **Reguły przedmiotu i zaawansowane**: strony Ustawień przedmiotu poniżej. Przepisy ulepszeń i wytwarzania pozostają w Dystrybucji.
- **Tabele gry / .cdpatch**: zmień wartości w innych tabelach gry lub wybierz **Dołącz przepis .cdpatch…** aby dodać reguły tabel towarzyszących. Oba trafiają tylko do folderów modów DMM. Plan budowy zatrzymuje się i podaje powód dla pakietu przedmiotu, tabeli, której Utwórz nowy przedmiot nie zapisuje, tabeli, której brakuje w grze, albo odrzuconego lub kolidującego przepisu.

- Ranga, Wymagany poziom i Maksymalna wytrzymałość dziedziczą szablon do chwili zmiany.
- **Reset** przywraca dziedziczenie.

> [!WARNING]
> Są to surowe wartości gry; niedostępne układy są wyłączone, a efekty w grze nie zostały zweryfikowane.

> [!NOTE]
> Receptury wyposażenia bez nadpisań zachowują zgodność z v1; rozszerzone ustawienia wymagają odpowiedniego czytnika v2.

- Ustawienia przedmiotu dodają materiały naprawcze, reguły przedmiotów, nagrody za ekstrakcję, akcje użycia, czasy odnowienia, ładunki i kwoty o pełnej szerokości.

1. Przed wyborem zasobów wczytaj odwołania do przedmiotów.

- Puste nadpisania dziedziczą szablon; puste listy usuwają zawartość.

1. Wybierz Przedmioty użytkowe w sekcji **Szablon**, aby użyć obsługiwanych szablonów ekwipunku; zachowują pierwotny wygląd.

> [!NOTE]
> Rozszerzone ustawienia wymagają item.properties w wersji 2.

> [!WARNING]
> Brakujące zależności i nieznane układy są odrzucane; działanie w grze i zapisach nie zostało zweryfikowane.

- Statystyki i umiejętności pasywne pozwala edytować liczniki regeneracji i surowe parametry zależne od poziomu w istniejących poziomach ulepszenia.

1. Wczytaj odwołania do przedmiotów, dodaj lub usuń wpisy statystyk i edytuj pasywne umiejętności wyposażenia oraz ich poziomy.

- Puste nadpisania dziedziczą szablon; **Reset** przywraca dziedziczenie.
- Listy umiejętności pasywnych można dziedziczyć lub jawnie wyczyścić.

> [!NOTE]
> - Te ustawienia wymagają item.stats w wersji 1.
> - Brakujące odwołania do stanów lub umiejętności są odrzucane.

> [!WARNING]
> Parametry zależne od poziomu to surowe bajty, a nie stałe premie; ich znaczenie w grze nie zostało zweryfikowane.

- Ekwipunek i przedmioty zużywalne pozwala edytować flagi zużycia, surowe ID typów i tagów, miejsca rezerwowe i dopuszczalność materiałów.
- Zaznacz Zastąp, aby podmienić listę; zaznaczona pusta lista ją usuwa.
- Oddzielaj wpisy średnikami.
- Rezerwy: miejsce:warunek; grupy: grupa:surowa wartość.
- Maksymalny stos obsługuje dokładne liczby całkowite do 18 446 744 073 709 551 615; puste pole dziedziczy.

> [!NOTE]
> - Większe stosy i zmiany ekwipunku wymagają item.inventory w wersji 1.
> - Brak odwołań do materiałów lub rezerw powoduje odmowę.

> [!WARNING]
> Surowe ID, wyliczenia, parametry grup i wpływ na grę oraz zapisy pozostają niezweryfikowane.

- Rozszerzona definicja przedmiotu obejmuje tekst i wiedzę, powiązane przedmioty i pakiety, flagi, wyposażenie i ostrość, prezentację oraz pola świata i gospodarki.

1. Wczytaj odwołania definicji, wybierz pole i zaznacz Nadpisz wybrane pole.

- **Edytuj** Wartość; wybierz listy, aby dodać wpisy, lub wiersze, aby je usunąć.
- Odznaczenie przywraca dziedziczenie; pusta nadpisana lista usuwa zawartość.

> [!NOTE]
> - Dodatkowe opisy wymagają przedmiotu źródłowego z istniejącym dodatkowym opisem; brakujące nadpisania językowe używają angielskiego lub tekstu źródłowego.
> - Ustawienia wymagają item.definition w wersji 1 i zachowują wcześniejsze pakiety.
> - Brakujące lub niejednoznaczne odwołania są odrzucane.

> [!WARNING]
> Surowe selektory, identyfikatory walut, przypisanie, jednostki odrodzenia oraz wpływ na grę i zapisy pozostają niezweryfikowane.

- Dodatkowe zachowanie przedmiotu obejmuje klasyfikację, odnośniki, metadane, domyślne łupy, strony i oględziny, zdarzenia ekwipunku, mocowanie, walutę oraz warunkowe ikony i prefaby.

1. Wczytaj odwołania zachowania, wybierz pole i zaznacz Zastąp wybrane pole.

- **Edytuj** Wartość; dodawaj lub usuwaj wpisy list.
- Włącz sekcję tworzy dane opcjonalne; usunięcie ich korzenia je czyści.
- Odznacz, aby dziedziczyć.

> [!NOTE]
> Ustawienia wymagają item.behavior w wersji 1.

- Zagnieżdżone odwołania do przedmiotów i zasobów są sprawdzane.

> [!WARNING]
> Znaczenie surowych selektorów, skrótów, bitów przesunięcia wyrzucenia, jednostek waluty i wpływu na grę lub zapisy pozostaje niezweryfikowane.

- Zapisz pakiet istniejącego przedmiotu eksportuje bieżące ustawienia walki i przedmiotu dla wybranego wzorca bez tworzenia planu nowego przedmiotu.
- Zachowuje istniejącą tożsamość i nie przydziela nowych identyfikatorów przedmiotów.
- Wygląd, nazwy nowych przedmiotów i umieszczenie w sklepach korzystają ze zwykłego eksportu nowych przedmiotów.

> [!NOTE]
> - Edycje istniejących przedmiotów wymagają item.overrides w wersji 1 i zgodnych źródeł.
> - Zgodne pola są łączone; sprzeczne zastąpienia i zmiany zapożyczonych rekordów są odrzucane.
> - Wybieraj istniejące odwołania lokalizacji; nowy przetłumaczony tekst wymaga nowego przedmiotu.

Nieprzejrzyste dane pomocnicze i wyszukiwanie w czasie działania pozostają zależnościami źródłowymi.

<a id="new_item_studio-7"></a>

### Efekty wizualne

1. Przeglądaj efekty, filtruj je według kategorii lub czasu i sprawdzaj wybrany efekt w umieszczonym podglądzie.
1. Przejrzyj warstwy, emitery i rozmieszczenie mocowań, a potem zastosuj przygotowane zmiany przed planowaniem.

- Efekty wizualne i atuty rozgrywki są oddzielne; atuty wybierasz w „Statystyki, atuty i ceny”.

- Karta Scena zmienia tylko wygląd podglądu i nigdy nie wpływa na to, co jest eksportowane.
- **Tło** oferuje Studio, Ciemna arena, Zmierzch i Nocna pochodnia (odpowiednio przyciemniając światło otoczenia).
- **Oświetl przedmiot efektem** dodaje do czterech zgrupowanych świateł punktowych od świecących cząsteczek i błyskawic na przedmiot i podłogę.
- **Ruch** (Statyczne, Lekkie kołysanie, Zamach bronią, Ruch po orbicie) porusza obiektem sceny, aby cząsteczki nielokalne i wstęgi zostawiały ślad w przestrzeni świata, a **Pokaż podłogę sceny** przełącza płaszczyznę podłoża.
- Odznacz emiter, aby go wyciszyć, wybierz **Solo zaznaczonego** aby odizolować jeden, lub wybierz **Pokaż wszystko** aby przywrócić wszystkie.

- Przebieg HDR kumuluje poświatę addytywną bez przycinania na cząsteczkę i renderuje refrakcję z kopii sceny, zniekształcenie 2D RG, oddzielne tekstury maski/bazy/normalnych, krawędzie Fresnela ze znakiem, oświetlony dym alfa, siatki instancjonowane na GPU, ciągłe wstęgi B-splajnów 3. stopnia, skrzyżowane wiązki, pola wektorowe 3D, ścieżki splajnowe ze 128 próbkami oraz nośniki pod-emiterów nadrzędny-podrzędny.
- To przybliżenia offline skalibrowane według dezasemblacji shaderów i zasobów gry; zweryfikuj wyeksportowane efekty w grze.

<a id="new_item_studio-8"></a>

### Dystrybucja

1. Wybierz sposób uzyskania przedmiotu przez gracza: obsługiwany sklep, recepturę, nagrodę lub grupę przedmiotów.
1. Sprawdź ilości, ceny, składniki i zależności.

> [!WARNING]
> Zmiany receptur i nagród pozostają eksperymentalne.

- Poprawny rekord przedmiotu bez działającej ścieżki dystrybucji może nigdy nie stać się dostępny podczas zwykłej gry.

<a id="new_item_studio-9"></a>

### Wyjście

> [!NOTE]
> **Zbuduj plan** działa tylko do odczytu.

1. Przed eksportem sprawdź planowane pliki, ostrzeżenia i błędy.

> [!WARNING]
> - Folder moda · DMM zapisuje folder moda dla DMM (Definitive Mod Manager), z opcjonalnym plikiem ZIP.
> - Dodaj folder w DMM i zamontuj go tam.

- Eksporty dla DMM zawierają pliki tekstur w archiwum moda.
- Pomijają meta/0.pathc, ponieważ DMM rejestruje tekstury podczas montowania.

**Wyślij do DMM** zapisuje ten sam mod bezpośrednio w folderze modów DMM.

> [!NOTE]
> Za pierwszym razem, jeśli CDMW go nie znajdzie, wybierz folder DMM zawierający DMM.exe.

Następnie włącz mod w DMM i kliknij Mount.

- Po zaznaczeniu opcji „**Dodaj do istniejącego moda**” wybierz folder konkretnego moda.
- CDMW osobno zapamiętuje folder nadrzędny dla danych wyjściowych.

1. Przed eksportem sprawdź dołączone przedmioty i pliki.

- Osobno potwierdź zastąpienie istniejącego pliku ZIP.

- Pakiet przedmiotu · .cdmw zapisuje przenośny pakiet zachowujący tożsamość przedmiotu.

1. Dodaj go na stronie Mody w Zarządzaniu modami i wybierz **Wyślij do DMM**; DMM wczyta go do gry.

<a id="new_item_studio-10"></a>

### Rozwiązywanie problemów

- Obsługiwane są zaktualizowane dane sklepów z wersji gry 1.0.0.3663.
- Starsze formaty kompaktowe pozostają czytelne, a eksport zachowuje nowe pola sklepów i nagród.

1. Używaj wersji DMM zgodnej z tą aktualizacją gry.

- Mody dodające nowe przedmioty nadal wymagają testów w grze.

- Pierwszy odczyt archiwów po tym, jak gra lub mod je zmieni, sprawdza buforowany katalog archiwów względem plików indeksu gry.
- Na wolnym dysku może to potrwać do minuty; kolejne odczyty używają tego wyniku, dopóki archiwa ponownie się nie zmienią.

> [!NOTE]
> Błąd układu ItemInfo może wystąpić po aktualizacji gry zmieniającej rekordy przedmiotów; drobne poprawki nie zawsze wymagają aktualizacji CDMW.

- Sprawdź aktualizacje CDMW i modów przedmiotów.
- Kopiuj raport błędu zawiera tabelę źródłową i szczegóły odczytu.
- Nieznany układ może też oznaczać nieaktualny mod lub uszkodzone dane.

> [!NOTE]
> Jeśli import zgłasza, że pozycje kości w pozie spoczynkowej nie pasują do szkieletu gry, armatura modelu nie jest szkieletem szablonu.

1. Wybierz **Przenieś z szablonu** w Wagi przy następnym imporcie albo zważ model do szkieletu z **Eksportuj szkielet GLB…** i zaimportuj go ponownie.

- Wersje sprzed 0.11.0-alpha.25 ignorowały armaturę, więc model, który wtedy się importował, może teraz zostać odrzucony.

- Jeśli **Zbuduj plan** zgłasza niezastosowane zmiany, wróć do kroku modelu lub efektu i zastosuj je.
- Przy brakujących teksturach sprawdź zależności importu.
- Przy niedostępnych formatach wyjściowych przeczytaj wymagania wybranego menedżera.

> [!NOTE]
> Rozróżniaj oryginalny model, pliki robocze, wyeksportowany pakiet i potwierdzenie instalacji, aby odzyskiwanie nie zależało od sesji podglądu.

<a id="new_item_studio-11"></a>

### Przykłady krok po kroku

**Pierwszy test: kopia miecza z gry pod nową nazwą**

1. W **Szablon** wyszukaj miecz i zaznacz go.
1. W **Tożsamość** zachowaj przydzielone ID i wpisz angielską nazwę oraz opis.
1. W Model i rozmieszczenie zachowaj w tym pierwszym teście własny model szablonu.
1. W **Dystrybucja** wybierz jeden obsługiwany sklep i ustaw cenę.
1. W **Wyjście** wybierz **Zbuduj plan** i przeczytaj ostrzeżenia. Potem wyeksportuj folder moda DMM albo wybierz **Wyślij do DMM**.
1. W DMM włącz mod i jego wpis rejestracji przedmiotów, a potem zamontuj. Kup miecz w tym sklepie w grze.

Gdy to działa, utwórz nowy pakiet z własnym modelem, aby późniejszy problem dotyczył modelu, a nie konfiguracji przedmiotu.

**Własny miecz lub tarcza z Blendera**

1. W Blenderze wyeksportuj model jako GLB z teksturami. FBX też działa, ale wymaga Blendera wybranego w kroku modelu. Każda sekcja siatki musi mieć mniej niż 65 535 wierzchołków.
1. W **Szablon** wybierz przedmiot z gry tego samego typu broni.
1. W Model i rozmieszczenie zaimportuj swój plik. Broń jest dopasowywana do rękojeści i ciężkiego końca szablonu.
1. Używaj **Szybki obrót**, **Przesuń**, **Obróć** i **Skala** albo wartości rozmieszczenia, aż broń będzie dobrze wyglądać przy postaci referencyjnej z kilku stron.
1. Wybierz **Zastosuj rozmieszczenie**, a potem sprawdź Wygląd i ikonę.
1. Wybierz sklep w **Dystrybucja**, potem **Zbuduj plan**, i wyeksportuj jak w pierwszym przykładzie.

**Zbroja lub ubranie z Blendera**

1. W **Szablon** wybierz przedmiot z gry na to samo miejsce ciała. Dla ubrania, które ma się poruszać, wybierz takie, którego materiał z grubsza odpowiada twojemu.
1. W Model i rozmieszczenie wybierz **Eksportuj szkielet GLB…** w wierszu Szkielet. Zapisuje to siatkę szablonu na szkielecie bieżącego wariantu.
1. W Blenderze zaimportuj ten GLB. Modeluj ubranie stojące prosto na tym ciele i przypisz jego wagi do tej armatury. Nie przesuwaj, nie obracaj i nie skaluj kości ani nie stosuj pozy jako pozy spoczynkowej.
1. Wyeksportuj ubranie z Blendera jako GLB, razem z armaturą.
1. W sekcji Wagi wybierz **Zachowaj zaimportowane wagi**, a potem zaimportuj plik. Jeśli zostanie odrzucony, komunikat poda kość z największym odchyleniem. Popraw to w Blenderze albo wybierz **Importuj ponownie z opcją „Przenieś z szablonu”**.
1. W **Ciało pod spodem** zachowaj warstwy ciała lub ubrań, których twoje ubranie nie musi już wycinać. Wymaga to folderu moda DMM.
1. Wybierz **Zastosuj rozmieszczenie**, potem **Zbuduj plan**, i wyeksportuj folder moda DMM. Przetestuj go w grze z każdą postacią, która może nosić to ubranie.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

[↑ Zawartość](#contents)

---

<a id="guide-model-library"></a>

## Biblioteka modeli

<a id="model_library"></a>

- **Biblioteka modeli** oddziela wyszukiwanie modeli wielokrotnego użytku od inspekcji archiwum.
- Przeskanuj skonfigurowane lokalizacje, sprawdź dostępny podgląd i metadane, a następnie wybierz **Użyj w Utwórz nowy przedmiot** , aby przenieść rozwiązany model do kierowanego procesu tworzenia.

- **Odbij** i **Lokalny** przełączają między katalogiem mirrora a własnymi folderami modeli. **Źródła** pokazuje ustawienia katalogu lub foldery bieżącego widoku, a **Filtry** dodaje filtry licencji, twórcy, formatu i kolumn. Każdy z tych paneli można ukryć.
- Użyj filtrów i podglądu przed wyborem źródła; Biblioteka nie nadpisuje po cichu dostarczonego zasobu.
- Modele wymagające pobrania lub zaimportowania są rozwiązywane przed otwarciem kroku Model przez Utwórz nowy przedmiot.
- Umieszczanie, przegląd materiałów, planowanie wyjścia i wszelkie decyzje dotyczące zmian w archiwum pozostają w Utwórz nowy przedmiot.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ Zawartość](#contents)

---

<a id="guide-item-icons"></a>

## Kreator ikon

<a id="icon_creator"></a>

**Kreator ikon** przekształca obraz źródłowy w zasób ikony przedmiotu, używając zgodnego celu archiwum jako formatu i ścieżki autoryzacji.

- Wybierz lub wyślij obraz, sprawdź jego dopasowanie i użyj wymiarów ikony docelowej oraz kontraktu DDS.
- Wygeneruj pakiet zastępczy dla istniejącej ikony lub pozwól, aby Utwórz nowy przedmiot użył wyniku dla nowego identyfikatora urządzenia.
- Edytor tekstur może wysłać spłaszczony wynik bezpośrednio do narzędzia Kreator ikon za pomocą swojego **Wyślij do** menu.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/item_icons/README.md)

[↑ Zawartość](#contents)

---

<a id="guide-mesh-editor"></a>

## Edytor siatki

<details>
<summary>Indeks dokumentacji</summary>

- [Otwórz i edytuj siatkę](#mesh_editor-1)
- [Części](#mesh_editor-2)
- [Importowanie zamienników](#mesh_editor-3)
- [Eksperymenty z materiałami](#mesh_editor-4)
- [Parametry wierzchołków](#mesh_editor-5)
- [Utworzone profile tkaniny](#mesh_editor-6)
- [Prowadnice tkaniny, przypięcia i kształty kolizji (eksperymentalne)](#mesh_editor-7)
- [Narzędzia do włosów (eksperymentalne)](#mesh_editor-8)
- [Tatuaże (eksperymentalne)](#mesh_editor-9)
- [Szkielet i wagi](#mesh_editor-10)
- [Morfowanie i dopasowanie](#mesh_editor-11)
- [Zakończ edycję siatki](#mesh_editor-12)
- [Kilka siatek naraz](#mesh_editor-13)
- [Edycja tekstur](#mesh_editor-14)
- [Malowanie 3D PBR (eksperymentalne)](#mesh_editor-15)
- [Kolory materiału](#mesh_editor-16)
- [Zapisane szkice i zbudowane mody](#mesh_editor-17)
- [Eksportuj plik siatki](#mesh_editor-18)
- [Eksportuj PAC jako…](#mesh_editor-19)
- [Zbuduj mod](#mesh_editor-20)
- [Skróty klawiszowe](#mesh_editor-21)
- [Tam i z powrotem przez Blendera](#mesh_editor-22)
- [Przykłady krok po kroku](#mesh_editor-23)

</details>

<a id="mesh_editor"></a>

**Edytor siatki** otwiera obsługiwane archiwum lub lokalne siatki we wbudowanym edytorze Rust/D3D12.

> [!NOTE]
> Brakujący lub niezgodny pomocnik blokuje edycję i oferuje opcję Ponów próbę.

1. Otwórz w edytorze siatki edytuje jedną część, a pozostałe pokazuje jako odniesienia.

- Zmień edytowalną część wymaga rozstrzygnięcia niezapisanych zmian przed zmianą pliku.

<a id="mesh_editor-1"></a>

### Otwórz i edytuj siatkę

- Wybierz Otwórz w edytorze siatek dla obsługiwanego pliku PAC, PAM lub PAMLOD w przeglądarce archiwów albo kliknij **Otwórz lokalną siatkę...** (lub naciśnij `Ctrl+Shift+P`), aby otworzyć luźny lub niestandardowy plik PAC, PAM albo PAMLOD bezpośrednio z dysku, bez pakowania do archiwum ani wczytywania archiwów gry.
- Możesz też przeciągać i upuszczać obsługiwane pliki do edytora siatek (w tym do widoku 3D): `.pac`, `.pam`, `.pamlod`, foldery modów, edytowalne pakiety dwukierunkowe lub `.glb`/`.gltf`/`.fbx`/`.obj`/`.dae` zamienniki, `.paa` klipy póz albo tekstury obrazów/DDS (otwierane w Tekstury > **Edytuj**).
- Dla siatki lokalnej CDMW wczytuje najpierw sąsiednie pliki dodatkowe materiałów, `.dds` tekstury i `.pab` szkielety z folderu pliku i korzysta z wczytanych archiwów gry dla pozostałych odwołań podstawowych. Pojedynczy plik bez ścieżki względnej gry można wyeksportować do GLB/FBX/OBJ lub zapisać przez **Eksportuj PAC jako…** (który blokuje nadpisanie pliku źródłowego), natomiast **Zbuduj mod** wymaga ścieżki folderu względnej wobec gry.
- Na górnym pasku znajdują się menu Wybierz, Siatka, UV, **Widok**, Blender i **Wyjście**. Każda sekcja menu to karta, a jej polecenia są przyciskami z ikonami. Kliknij poza menu lub naciśnij Esc, aby je zamknąć, albo kliknij pinezkę, aby pozostawić je otwarte. Lista części jest zawsze widoczna po prawej stronie, a pod nią znajdują się karty Materiał, Wierzchołek, Warstwy, Historia i Maluj.
- Używaj zaznaczania, transformacji, pędzli, topologii, czyszczenia, normalnych, UV, warstw i Morph & Refit, gdy są dostępne. Każdy wyłączony element sterujący wyjaśnia swoje ograniczenie.
- **Exact Game Asset** zachowuje chronione rekordy źródłowe. **Free Edit** umożliwia obsługiwane zmiany geometrii dla nowego, zatwierdzonego wyniku.
- Warstwy geometrii działają też w trybie Dokładny dla plików PAC: Kopiuj zaznaczenie i Wklej nową warstwę, a po zakończeniu każda kopia jest zapisywana w Części gry, z której pochodzi, tylko na najwyższym poziomie szczegółów. Kopia musi pozostać w granicach tej Części; PAM, PAMLOD i Archive Refit wymagają Edycji swobodnej dla nowej geometrii.
- **Wyjście**, obok **Zakończ edycję siatki**, pokazuje ścieżkę, którą podąża zakończenie edycji. Otwórz je, aby przełączać między Exact i **Free Edit**, wybrać folder pakietu **Free Edit** lub otworzyć pakiet w CDMW.
- Edycje i cofanie/ponawianie pozostają w izolowanej sesji do czasu, aż **Zakończ edycję siatki** zatwierdzi i opublikuje wynik. Uruchom ponownie weryfikację przed eksportowaniem zmienionej wersji.

1. Użyj **Orbitowanie**, aby poruszać widokiem bez edycji: przeciąganie prawym przyciskiem obraca widok, środkowym przesuwa, a kółko przybliża lub oddala.

- **Dopasowanie** kadruje całą siatkę, a **Kadruj zaznaczenie** zaznaczenie.
- **Bryła (z teksturą)** wymaga odnalezionych materiałów.
- **Kolor bazowy** też ich wymaga i pokazuje teksturę koloru bazowego każdego materiału bez oświetlenia i odbić, dzięki czemu ciemne lub mocno odbijające modele są czytelniejsze.
- Bryła + siatka, **Prześwietlenie**, **Normalne**, **Granice** i **Kości** udostępniają widoki do kontroli.

- **Podłoże** pokazuje podłoże i padający na nie cień.
- **Siatka podłoża** pokazuje siatkę i osie X na czerwono oraz Z na niebiesko.
- **Cienie** i **Okluzja otoczenia** są początkowo włączone w widokach teksturowanym i plenerowym gry.
- Ikony i miniatury pomijają podłoże.
- Ikony zachowują cienie modelu na przezroczystym tle.

- **Studio (stałe światła)** to domyślne ustawienie w polu **Ustawienie oświetlenia**.
- Światła pozostają na miejscu przy obracaniu widoku i są dostrojone do ikon przedmiotów w grze.
- Podgląd używa własnego oświetlenia i przetwarzania końcowego.

1. W trybie Studio (stałe światła) pasek i okno podręczne Cieniowanie widoku w prawym górnym rogu widoku 3D (oraz panel **Widok** w Edytorze siatki) oferują sześć wbudowanych środowisk oświetlenia (Studio, Dzień w Pywel, Zachód słońca w Pywel, Pochmurny las, Księżycowa noc i Wnętrze przy pochodniach), opcjonalne wczytywanie własnych map HDRI .hdr oraz suwaki Obrót światła, Ekspozycja, Krycie świata, Rozmycie i Wilgotność.

- Zmieniają one wyłącznie wygląd widoku 3D, a nie siatkę ani jej pliki; **Zresetuj** przywraca ich wartości.

- Tryb widoku, kolor tła, oświetlenie i podłoże są wspólne dla Edytora siatki i podglądów 3D.
- Utwórz nowy przedmiot może używać własnego ustawienia **Tryb ciemny** lub **Użyj ustawień globalnych**.

1. Wyłącz **Ładuj tekstury automatycznie po geometrii** aby zaczynać od samej geometrii.

- Jeśli zasób je określa, podgląd głowy wczytuje oczy i zęby razem z twarzą oraz stosuje jej zapisany kształt.
- Tekstury tęczówki i źrenicy zachowują własne kolory.

- Bardzo duże modele z wieloma materiałami składają materiały tylko, dopóki mieszczą się w limicie tekstur 768 MiB.
- Pozostałe części pokazują zwykłe tekstury z gry, a pasek stanu podaje, ile części używa uproszczonych materiałów.

- **Otwórz zestaw w Mesh Editor** edytuje części razem.
- **Widok** steruje widocznością.
- **Uwzględnij** steruje tym, co trafi do wyniku.
- Kompilacja zapisuje oddzielne pliki PAC dla zmienionych, dołączonych plików.
- Na liście części każdy plik .pac ma własny wypełniony wiersz, a pod nim swoje części.
- Kliknij nazwę pliku, aby zaznaczyć wszystkie jego części.
- Wszystkie polecenia menu Siatka i Automatyczne rozwijanie UV działają w zestawie, dopóki zaznaczenie pozostaje w jednym pliku .pac.
- Jeśli zmienioną część trzeba odbudować, używa ona edytowanej siatki na każdym poziomie szczegółów.
- Niezgodne rigi i puste wyniki są odrzucane.
- Przed otwarciem zbyt dużego zestawu CDMW wymienia referencje o zmniejszonej szczegółowości i podaje powód.
- Zapisz szkic zestawu, aby później wrócić do pracy.

1. Wyników zestawów jeszcze nie sprawdzono w grze.

- Podglądy z teksturą stosują reguły materiałów gry do barwników, kolorów i symboli warstw, zużycia, oczu, skóry, włosów i roślinności.
- Po otwarciu z Wyszukiwarki przedmiotów używane są warianty tego przedmiotu.
- Podglądy z pamięci podręcznej wcześniejszych wersji są tworzone od nowa przy pierwszym otwarciu.

<a id="mesh_editor-2"></a>

### Części

- **Części** ma te same polecenia w menu kontekstowym co [Panel sceny](#archive_browser)także dla ukrytych części.
- Kliknij puste miejsce lub naciśnij Esc, gdy nie ma już czego zamknąć ani anulować, aby wyczyścić zaznaczenie.

- **Kolory części** i **Kolory wysp** znajdują się w menu ⋯ nad listą części oraz w **Widok** > Wyświetlacz.
- Działają też poza Morfowanie i dopasowanie.
- Odpowiadające im próbki kolorów identyfikują części i wyspy; wyłącz aktywną opcję kolorów, aby wrócić do normalnego widoku.

- **Kolory wysp** działa w widoku edycji i nie zmienia zaznaczenia, oczekujących zmian dopasowania, tekstur ani eksportów.
- Nowa lokalna geometria pozostaje szara do czasu aktualizacji danych wysp.

- **Otwieraj Części po najechaniu** znajduje się w tym samym menu ⋯ i jest domyślnie wyłączone.
- Włącz tę opcję, aby otwierać zwinięty Inspektor po najechaniu na widoczną powierzchnię; zapisane ustawienia są zachowywane.

1. Otwarte listy nadal podświetlają i pokazują pasujące nazwy, zachowując wybraną kartę **Części** lub **Wyspy siatkowe**.

- Zaznaczenie i oczekujące ustawienia dopasowania nie zmieniają się.

- Najedź na nazwę wyspy w **Wyspy siatkowe** lub Morfowanie i dopasowanie > Wybierz wyspy siatki, aby podświetlić tylko tę wyspę w widoku.
- Najedź na widoczną wyspę w widoku, aby podświetlić i pokazać jej nazwę na otwartych listach.

1. Odsuń wskaźnik, aby usunąć podświetlenie.

- Zaznaczenie i oczekujące ustawienia dopasowania nie zmieniają się; ukryta geometria pozostaje ukryta.

- **Widok** ukrywa geometrię tylko w podglądzie; **Mod** lub **Uwzględnij** sterują uwzględnianiem w wyniku.

1. Użyj **Podgląd wyjściowy** do sprawdzenia przygotowanego rezultatu.

- **Wyspy siatkowe** obsługuje niepołączone fragmenty wewnątrz części.

> [!NOTE]
> Nieobsługiwane mapowania niższych LOD blokują wykluczanie zamiast zgadywać, które trójkąty mają zniknąć.

<a id="mesh_editor-3"></a>

### Importowanie zamienników

1. Użyj opcji Importuj zamiennik... dla całej siatki z archiwum lub wybranych części.

- Przypisz każdą zaimportowaną część, a następnie wybierz **Zachowaj oryginalne materiały**, Istniejące materiały gry lub **Importowane materiały i tekstury**.

> [!NOTE]
> Dzięki opcji Istniejące materiały gry CDMW przeszczepia natywne bloki materiałów .pac_xml oraz odwołania do tekstur gry z innego elementu gry do towarzyszącego pliku zamiennika bez duplikowania plików DDS z archiwum.

- Podczas importowania pliku GLB wyeksportowanego z CDMW lub **Blender Bridge** program automatycznie odczytuje osadzone pochodzenie materiału gry i domyślnie wybiera Istniejące materiały gry dla importów kitbash oraz warstwowych pancerzy.

1. Użyj Wybierz istniejący materiał... (lub Wybierz materiał... / Resetuj dla wybranej części), aby wybrać dowolny shader dawcy z załadowanych archiwów gry i sprawdzić oznaczenie barwienia Ver2.

- Każda docelowa część gry mieści jedno opakowanie shadera, więc jeśli wiele importowanych części z różnymi shaderami dawcy wskazuje tę samą część docelową, rozdziel je na osobne części docelowe lub wybierz jeden wspólny materiał.
- Wygląd warstw i działanie barwienia w grze zależą od docelowego elementu i gniazda; zweryfikuj wyeksportowane zestawy w grze.

Jeśli import zawiera wypalone tekstury podglądu z Blendera dla warstwowego pancerza Ver2 i wybierzesz **Importowane materiały i tekstury**, CDMW ostrzega, że wypalone piksele podglądu zastąpią warstwowe shadery i maski barwienia gry płaskimi teksturami albedo.

- Przy „**Importowane materiały i tekstury**” importowana powierzchnia przejmuje mapy lub wartości chropowatości i metaliczności modelu, jeśli jego plik MTL lub glTF je zawiera, a w przeciwnym razie średnią powierzchnię zastępowanej części z gry, więc nie lśni już jak lustro.
- Suwaki „Chropowatość” i „Metaliczność” zaczynają od tej powierzchni; przesunięcie jednego z nich ustawia zamiast tego jedną wartość dla całego importu, która zastępuje własne mapy modelu.
- Działają z materiałami wyposażenia Ver2 używanymi przez zbroje oraz ze standardowymi materiałami większości stworzeń; najedź na nie kursorem, aby zobaczyć, dlaczego są niedostępne dla innych przedmiotów.

- Proste materiały PBR zachowują szczegóły chropowatości i metaliczności na zgodnych częściach Standard i Ver2.
- Odznacz tę opcję, aby zachować oryginalne shadery.

- Części pomocnicze, na przykład wnętrze hełmu nazwane `_inside` zachowują materiał gry.
- Jeśli mapowanie zgłosi ostrzeżenie o takiej części, przypisz import do części głównej lub zachowaj materiały oryginalne.

- „**Importuj zamiennik**” odczytuje OBJ, DAE, glTF, GLB i FBX.
- FBX jest konwertowany za pomocą instalacji programu Blender wybranej dla „Utwórz nowy przedmiot”; przy pierwszym pliku FBX pojawi się prośba o wskazanie blender.exe.

Model ze szkieletem wyświetla wybór „Wagi” przed „**Zastosuj wymianę**”:

- **Zachowaj importowane wagi** używa własnych wag modelu. Jego szkielet musi być szkieletem tego modelu z gry: wybierz „Eksportuj szkielet GLB...” w „**Części**”, przypisz wagi swojego modelu do tego szkieletu w programie Blender i nie przesuwaj, nie obracaj ani nie skaluj kości.
- **Ogranicz do sześciu wpływów** zachowuje sześć kości o największych wagach dla każdego wierzchołka i równoważy ich wagi. Wierzchołek w grze może mieć sześć kości.
- **Przenieś na kości nadrzędne** zachowuje wagi modelu, ale przenosi wagę kości, której oryginalny model nie używa, na jej najbliższą kość nadrzędną, której używa. Te wierzchołki sztywno podążają wtedy za tą kością nadrzędną. Użyj tego dla modelu połączonego z dwóch części gry, na przykład dwóch fryzur.
- **Dodaj kości do modelu (eksperymentalne)** zachowuje dokładnie wagi i dodaje kości gry używane przez model do listy kości tego modelu. Model z dodanymi kośćmi nie został jeszcze przetestowany w grze, więc przetestuj go przed udostępnieniem moda.
- **Transfer z oryginału** zastępuje wagi modelu wagami oryginalnego modelu w najbliższym miejscu na powierzchni. Działa z dowolnym szkieletem lub bez niego.

- Najedź na niedostępną opcję, aby poznać przyczynę, na przykład kość najbardziej oddaloną od szkieletu z gry.
- **Części** bez wag zawsze przejmują wagi oryginalnej części.
- Po „**Zastosuj**” sekcja „**Wagi z ostatniego importu**” pokazuje wykonane działania.

- Przeniesione wagi podążają za najbliższą powierzchnią, więc sztywne części, takie jak rogi, mogą zginać się wraz z tym, czego dotykają.
- Sprawdź je w „**Szkielet i wagi**” i przypnij tam do właściwej kości.

- Import zachowuje odkodowany rozmiar i położenie.
- **Fit to Original** jest opcjonalne; **Reset Placement** przywraca położenie z importu.
- **Mod** określa zawartość eksportu niezależnie od widoczności w podglądzie.

> [!WARNING]
> - Siatki o neutralnym wyglądzie wyświetlają ostrzeżenie o funkcji eksperymentalnej; import i uwzględnianie w modzie są dostępne bez dodatkowego przycisku aktywacji.
> - Położenie, skala lub animacja mogą być nieprawidłowe w grze.

Importowane modele zachowują położenie; eksport odwraca transformację neutralnego wyświetlania z użyciem przeniesionych wag przypisania do kości.

> [!NOTE]
> Nieprawidłowa geometria i brakujące zależności nadal blokują zapis.

- **Podgląd wyjściowy** pokazuje przygotowany wynik.
- **Zakończ** edycję, zweryfikuj i użyj **Zbuduj mod**, aby dołączyć wymagane pliki towarzyszące.
- Szkice zachowują geometrię, uwzględnione części, materiały i położenie.

Można zastępować jeden obsługiwany plik PAC, PAM lub PAMLOD naraz.

> [!NOTE]
> Najpierw usuń aktywne powiązania Morph & Refit; nieobsługiwany układ lub brakujące zależności blokują **Apply**.

<a id="mesh_editor-4"></a>

<details>
<summary><strong>Eksperymenty z materiałami</strong></summary>

1. Zaznacz części na liście części, a następnie otwórz pod nią kartę Materiał i rozwiń **Poświata**, Półprzezroczystość lub **Eksperymenty z modułem cieniującym**.

- **Wyspy siatkowe** to osobna lista obok **Części**.
- Obsługiwane opcje zależą od przechwyconego shadera źródłowego i zależności materiałów.

> **ℹ️ Informacje**
>
> Gra nie wyświetla poświaty na półprzezroczystych częściach.

1. **Zastosuj** przygotowuje edycję; Przywróć oraz cofanie/ponawianie przywracają wcześniejsze ustawienia.

- **Zakończ**, zweryfikuj i użyj **Zbuduj mod**, aby dołączyć pliki towarzyszące materiałów.

- **Części** współdzielące kontener materiału wymagają zgodnych ustawień.
- Przywróć niezgodne nadpisania przed wybraniem kolejnego eksperymentu.
- Podglądy przybliżają shadery gry; załamanie światła, oświetlenie i animacja mogą się w grze różnić.

- W **Eksperymenty z modułem cieniującym**suwaki zaczynają od wartości oryginalnych i pokazują zmiany podczas przeciągania.
- **Zresetuj** pole, wybierz wbudowane lub zapisane ustawienie albo użyj **Indeks** aby wybrać wariant materiału.
- Użyj **Kopiuj wiersze** dla wartości źródłowych oraz **Pokaż oryginalny materiał** aby porównać.
- **Zastąp...** przyjmuje pliki DDS lub konwertuje PNG, TGA, JPG albo BMP do DDS.
- Wczytuje zamiennik ponownie po zapisaniu pliku.

- Aby przełączyć na welon z siatki lub szkło warstwowe, użyj **Zapisz ponownie z własnym zestawem parametrów tego shadera**.
- Warstwy Ver2 są najpierw wypiekane.
- **Zastąp materiał w całości (wymuś)** może przepisać inne materiały wyposażenia i zachować wybrane tekstury.
- Barwienie i kolory warstw zostają utracone.
- Tych konwersji jeszcze nie sprawdzono w grze.

- W przypadku welonu ślubnego użyj ustawień **Skala grubości nici**, **Siła koronki** oraz ustawień powtórzenia, przesunięcia i obrotu koronki.
- **Rozmiar ekranu gry** ustawia odstępy siatki welonu w podglądzie.
- Edycji koronki jeszcze nie sprawdzono w grze.

1. Użyj **Ukryj podświetlenie zaznaczenia** (Shift+H), aby ocenić materiał bez koloru zaznaczenia.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Parametry wierzchołków</strong></summary>

1. Otwórz kartę Wierzchołek pod listą części i wybierz wierzchołki, krawędzie, ściany lub części.
1. Sprawdź pozycję, współrzędne UV, normalne i wagi szkieletowe, wprowadź obsługiwane zmiany, a następnie wybierz **Zastosuj**, aby zatwierdzić zestaw jako jeden krok cofania.

- Odrzuć usuwa oczekujące dane wejściowe.

> **ℹ️ Informacje**
>
> - Możliwość edycji zależy od formatu, LOD, mapowania źródła i obsługi wyjścia.
> - Nieobsługiwane kanały pozostają tylko do odczytu; odrzucona operacja zbiorcza nie zmienia żadnych wierzchołków.
> - UV1 i kolory wierzchołków nie są edytowalne.
> - Edycja wag szkieletowych wymaga obsługiwanego układu PAC LOD0 w trybie „Dokładny” i rozpoznanej palety kości; wagi części dodanych przez „**Importuj zamiennik**” edytuj w „**Szkielet i wagi**”.

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Utworzone profile tkaniny</strong></summary>

**Podgląd**

1. Wybierz narzędzie Tkanina, otwórz „**Profil fizyki**” i wybierz przechwycony wariant.

> **ℹ️ Informacje**
>
> **Użyj profilu w podglądzie** wczytuje obsługiwane wartości początkowe; suwaki podglądu nie zmieniają moda.

**Edytuj**

1. W sekcji Edytuj profil dla moda wybierz wspólną grupę przypisań i profil źródłowy, a następnie surowe wartości do nadpisania.

- **Zastosuj edycję profilu** i **Przywróć przypisanie profilu** obsługują Cofnij/Ponów.

> **ℹ️ Informacje**
>
> **Zakończ** i **Zbuduj mod** uwzględniają sklonowany profil, katalog i przypisanie pliku towarzyszącego; eksport pojedynczego PAC nie może zawierać tych plików.

> **ℹ️ Informacje**
>
> Aktywny wariant gry nie jest wnioskowany.

> **⚠️ Ostrzeżenie**
>
> Edycja profilu nie tworzy prowadnic tkaniny ani powiązań kości, a ruch w podglądzie nie potwierdza zachowania w grze.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Prowadnice tkaniny, przypięcia i kształty kolizji (eksperymentalne)</strong></summary>

Te narzędzia działają na oryginalnym pliku PAC z gry.

> **⚠️ Ostrzeżenie**
>
> - Są w narzędziu Tkanina, w sekcji „**Funkcje eksperymentalne**”.
> - Żadne z nich nie zostało sprawdzone w grze, a ruch w podglądzie nie potwierdza zachowania w grze.

- „**Utwórz prowadnice tkaniny**” buduje nową siatkę prowadnic dla uwzględnionych części tkaniny z wybranego przez ciebie źródłowego LOD, maksymalnie 1024 prowadnice.
- Prowadnice muszą być czymś przytrzymane.
- Zaznacz „**Przypnij prowadnice na poziomie Y lub wyżej**” albo namaluj przypięcia: w sekcji „**Przypięcia tkaniny**” wybierz „**Pędzel przypinania**” i przeciągnij po miejscach, w których tkanina jest przymocowana. „**Pędzel odpinania**” usuwa przypięcia, a „**Przypnij zaznaczenie**” przypina zaznaczone wierzchołki.
- Następnie zaznacz „Użyj namalowanych przypięć” i wybierz „**Utwórz/zaktualizuj prowadnice**”.
- Przypięte prowadnice podążają za kośćmi, a pozostałe kołyszą się na nich.
- Każdy osobny fragment potrzebuje przypięcia albo wierzchołka powyżej tej wysokości.
- Po zmianie przypięć ponownie wybierz „**Utwórz/zaktualizuj prowadnice**”, aby ich użyć; panel o tym przypomina.
- Trójkąt, który zapada się przy spawaniu szwu lub jest zbyt cienki do zapisania, jest pomijany w prowadnicach; panel pokazuje, ile pominięto w każdej części, a sam model pozostaje bez zmian.
- Prowadnice utworzone w ten sposób nie zostały sprawdzone w grze.

- „Kształty kolizji” zawiera listę kształtów, z którymi koliduje tkanina.
- Wybierz kształt i wpisz nowy rozmiar lub pozycję, wybierz „**Kopiuj kształt**”, aby dodać kolejny na tej samej kości, albo wybierz „**Usuń kształt**”. „**Skaluj wszystkie rozmiary**” zmienia rozmiar wszystkich kształtów naraz. „**Zastosuj zmiany kształtów**” przygotowuje zmianę, a podgląd tkaniny z niej korzysta; „Cofnij”/„Powtórz” oraz „**Przywróć kształty źródłowe**” przywracają oryginał.
- **Zakończ**, zweryfikuj, a następnie użyj „**Zbuduj mod**”, aby dołączyć edytowany plik.

- Własne kształty modelu są zapisane w jego PAC i zmieniają tylko ten model.
- Kształty ciała i głowy, wczytywane w sekcji „**Źródła kolizji**”, znajdują się w pliku, którego używa każdy model na tym ciele: „**Zbuduj mod**” dołącza edytowany plik, co zmienia wszystkie te modele i powoduje konflikt z innymi modami, które ten plik dołączają.

> **ℹ️ Informacje**
>
> Ograniczenia: nowy kształt może być tylko kopią istniejącego, a jego rodzaju nie można zmienić.

- Kształty siatkowe można przesuwać, kopiować i usuwać, ale nie można zmieniać ich rozmiaru.
- Każdy zestaw zachowuje co najmniej jeden kształt, a zestaw ciała lub głowy z kształtami głowy zachowuje co najmniej jeden z nich.

> **ℹ️ Informacje**
>
> Zestawu ciała lub głowy, który zawiera kształt pudełka lub kształt siatkowy, nie można wczytać, a pliki ciała w układzie, którego CDMW nie odczytuje, są odrzucane.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Narzędzia do włosów (eksperymentalne)</strong></summary>

> **⚠️ Ostrzeżenie**
>
> Narzędzia do włosów są eksperymentalne dla Kliffa, Damiane i Oongki.

**Utwórz** zaczyna na pustej dopasowanej skórze głowy; **Edytuj** wczytuje istniejącą fryzurę.

> **⚠️ Ostrzeżenie**
>
> Włosy, tabele addytywne, własne ikony oraz ruch nie były testowane w grze i mogą nie działać poprawnie.

- Edycja pokazuje wszystkie fryzury z tabeli gry danej postaci.
- Fryzura oznaczona „not offered by the barber” jest w grze, ale fryzjer jej nie oferuje; mod zbudowany na jej podstawie jest oferowany i otrzymuje pożyczoną ikonę.

> **ℹ️ Informacje**
>
> - Fryzura złożona z kilku siatek jest pokazywana jako niedostępna, a fryzura, której siatki gra nie zawiera, jest pomijana.
> - Jeśli tabeli nie da się odczytać, okno konfiguracji podaje plik i fryzurę, która sprawia problem.

Wczytaj opcje ponownie jeszcze raz odpytuje katalog archiwów.

- W trybie **Utwórz** włącz opcję Wybierz materiał i tekstury dawcy..., aby wskazać dawcę materiału, tekstur i pasków pasm, oraz Zachowaj czepek skóry głowy dawcy, aby zachować dopasowaną bazę skóry głowy dawcy jako sztywną warstwę.

1. Użyj narzędzia „**Rysuj** włosy”, aby ręcznie dodać pasma.

- Aby użyć siatki utworzonej w innym programie w formacie GLB, FBX lub OBJ, otwórz sekcję „Konfiguracja” i wybierz „Importuj własną siatkę włosów…”.

- Narzędzie „**Rysuj** włosy” działa zarówno w trybie **Utwórz**, jak i **Edytuj** fryzurę, oferując tryby **Odręczne**, **Proste**, **Łuk** i **Okrąg**.

1. Użyj opcji **Wygładzanie pociągnięć**, **Zginanie**, **Podążaj za skórą głowy**, **Zasięg przesunięcia**, Sekcja docelowa i Karta pasma, aby kontrolować kształt i pasek UV; przytrzymanie Ctrl tymczasowo odsuwa rysowanie od skóry głowy przy aktywnej kolizji.

- W zakładce Wygląd opcja **Zastosuj kolor włosów** aktualizuje zarówno podgląd, jak i eksportowane tekstury DDS, a Wybrana karta pasma zmienia pasek UV zaznaczonych narysowanych pasm.

- po **Przygotuj istniejące sekcje włosów**można odtwarzać ruch, nawet jeśli niektóre sekcje nie mają prowadnic.
- Te sekcje poruszają się razem z głową.
- Ustaw ich nasady, aby się kołysały.

Część materiału PAC mieści najwyżej 65 535 wierzchołków, a panel Narzędzia do włosów pokazuje, ile z nich używa część.

> **ℹ️ Informacje**
>
> Gęste włosy przy limicie używają mniej sekcji kart na pasmo, krótkie narysowane pasma dostają mniej punktów prowadzących, a włosy, które się nie mieszczą, są odrzucane z podaniem przyczyny.

- Importuj własną siatkę włosów… konwertuje fryzurę dopiero po zastosowaniu importu, w jednym kroku Cofnij; anulowanie zostawia Narzędzia do włosów bez zmian.
- Przekształcone włosy zachowują Kolor włosów i edycję tekstur w panelu Narzędzia do włosów, a Elementy referencyjne pokazuje lub ukrywa popiersie postaci podczas dopasowywania zaimportowanych włosów do głowy.

> **ℹ️ Informacje**
>
> Narysowane, wygenerowane i zaimportowane włosy są eksportowane jako statyczne, ponieważ CDMW nie tworzy prowadnic tkaniny dla nowych włosów.

Oryginalne włosy dawcy zachowują jego fizykę, chyba że pomalujesz je jako Statyczne.

- Zastosuj edytowany DDS… przyjmuje plik PNG, JPG, WEBP, BMP lub DDS i konwertuje go do rozmiaru, formatu i liczby mipmap oryginalnej tekstury.
- **Zastosuj kolor włosów** przebarwia teksturę; w grze farby fryzjera są nakładane na nią.

- Po kliknięciu **Zakończ edycję siatki**, opcja **Zbuduj mod** udostępnia tryby Add New Barber Hairstyle (DMM Additive), Replace Existing Hairstyle (DMM Loose **Mod**) oraz Add New Barber Hairstyle (Full Tables Archive).
- Możesz też dostosować rdzeń nazwy zasobu, wybrać ikonę fryzjera PNG, JPG, WEBP, BMP lub DDS oraz włączyć Wyślij bezpośrednio do folderu modów DMM.

- DMM pokazuje mod Add New Barber Hairstyle (DMM Additive) jako dwa wpisy, fryzurę i jej rejestracje przedmiotów; włącz oba w DMM 4.4.0 lub nowszym.
- Dwa mody dodające fryzurę tej samej postaci mogą użyć tego samego miejsca u fryzjera.
- Jak gra sobie z tym radzi, nie zostało jeszcze sprawdzone, dlatego **Zbuduj mod** ostrzega, gdy taki znajdzie.

> **ℹ️ Informacje**
>
> Fryzura, której Add New Barber Hairstyle nie może skopiować, na przykład dodana przez inny mod DMM lub bez pliku fizyki włosów, jest zgłaszana w panelu Narzędzia do włosów przy otwarciu.

Replace Existing Hairstyle nadal może ją wyeksportować.

</details>

<a id="mesh_editor-9"></a>

<details>
<summary><strong>Tatuaże (eksperymentalne)</strong></summary>

Tatuaże umieszczają twoje własne obrazy na skórze Kliffa, Damiane lub Oongki.

> **⚠️ Ostrzeżenie**
>
> Wybierz Tatuaże (eksperymentalne) u góry Edytora siatki i wskaż ciało lub twarz.

Narzędzie otwiera się na karcie Tatuaże pod listą części.

> **⚠️ Ostrzeżenie**
>
> Mody z tatuażami nie były testowane w grze.

1. Wybierz Dodaj wzór... i wskaż plik PNG lub DDS. Najlepsze jest przezroczyste tło. Dla rysunku na białym papierze zaznacz Biały jest przezroczysty.
1. Wybierz Umieść na ciele i kliknij skórę. Przeciąganie przesuwa tatuaż, Ctrl+Przeciąganie zmienia rozmiar, a Shift+Przeciąganie go obraca.
1. Odbij powtarza go na drugiej ręce lub nodze. Owiń wokół kończyny układa go dookoła jak rękaw, a Dopasuj do pełnego obwodu łączy oba końce.
1. Wybierz Utwórz mod z tatuażem... i tatuaż z gry, który zastąpi twój wzór. Włącz mod w menedżerze modów, a potem wybierz ten tatuaż u fryzjera.

- Gra trzyma szyję, tułów, dłonie i stopy w jednej wspólnej teksturze tatuażu.
- CDMW rysuje twój wzór w każdym obszarze, którego dotyka, więc przechodzi on przez szwy.
- Dłonie i szyja mają tam mniej pikseli, więc cienkie linie wyglądają łagodniej.

- Kolor, siłę, miejsce i rozmiar ustawia się u fryzjera.
- Każdy, kto nosi zastąpiony tatuaż, dostanie twój wzór, a niektóre tatuaże są wspólne dla mężczyzn i kobiet.
- CDMW zachowuje tatuaże każdego ciała do następnego otwarcia; Zapisz projekt tatuażu... zapisuje je w twoim własnym pliku.

Gdy Tatuaże są włączone, ciało jest pokazane w takim samym układzie stron jak w grze, więc napisy czyta się tak jak tam.

> **⚠️ Ostrzeżenie**
>
> Aplikacja AI (eksperymentalne) może narysować dla ciebie wzór albo wczytać zdjęcie, skan lub gotowy tatuaż; zobacz [Połączenia AI (MCP)](#ai_connections).

</details>

<a id="mesh_editor-10"></a>

<details>
<summary><strong>Szkielet i wagi</strong></summary>

1. Wybierz narzędzie „**Szkielet i wagi**”, aby sprawdzić i poprawić wagi szkieletowe w PAC w trybie „Dokładny” lub w częściach dodanych przez „**Importuj zamiennik**”.

- Wymagany jest szkielet modelu, który „Przeglądarka archiwów” dołącza automatycznie.

1. Wybierz Aktywną kość; „Szukaj kości” znajdzie ją po nazwie, a „Wskaż kości w widoku” pozwala kliknąć punkt kości. „Kolory wag” pokazują jej wpływ od niebieskiego (0%) do złotego (100%).
1. Zaznacz wierzchołki, a następnie użyj „**Waga +**” lub „**Waga -**” z wartością „**Krok wagowy**”, „**Normalizuj wagi**” lub „**Transfer z oryginału**”.
1. Aby sztywna część, taka jak róg, podążała za jedną kością, zaznacz tę część, wybierz tę kość i zwiększ jej wagę za pomocą „**Waga +**” do 100%.

- Lista kości podąża za szkieletem i zaczyna od „Edytowalne (w palecie PAC)”: kości, dla których ten plik przechowuje wagi, jedynych, którym można nadać wagę. „Wszystkie kości .pab” dodaje resztę, każdą z powodem, dla którego nie można jej nadać wagi, a „Tylko z wagą” pokazuje kości poruszające tę siatkę.
- W przypadku noszonego zestawu kość jest edytowalna, gdy przechowuje ją którykolwiek element.

**Sprawdź i napraw wagi**

- **Sprawdź wagi** zaznacza jednym kliknięciem każdy wierzchołek typu Zerowa waga, Nieznormalizowane, Ponad limit lub Tkanina 4-slotowa.
- **Wagi wierzchołków** wyświetla każdy wybrany wierzchołek z limitem 6 kości (4 w tkaninie). Wpisz wagę, aby ją ustawić; pozostałe kości wierzchołka dzielą resztę.
- **Maluj wagi** ma pędzle Dodaj wagę, Odejmij wagę, Ustaw wagę i Wygładź wagi: wybierz jeden i przeciągnij po modelu. Każde pociągnięcie to jeden krok cofania. Autonormalizacja zachowuje wartość aktywnej kości i dzieli resztę, a Symetria L ↔ R maluje też stronę lustrzaną.
- **Wygładź zaznaczone**, **Ustaw / wypełnij**, **Usuń drobne**, **Odbij L → R** i **Odbij R → L** oczyszczają wybrane wierzchołki. Przy odbiciu zaznacz stronę odbierającą.
- **Przenieś z referencji** kopiuje wagi z najbliższej powierzchni innej otwartej części, wybranej w polu Część referencyjna. **PAC dawcy z archiwów gry...** i **Plik PAC dawcy...** robią to samo z PAC wykonanego dla tego samego szkieletu. **Kości** są dopasowywane po nazwie, a kości, których brakuje w palecie tego pliku, są pomijane.
- **Maluj wagi w Blenderze (Eksperymentalne)...** otwiera siatkę w Blenderze w trybie Weight Paint na aktywnej kości. Zwróć ją przez Sprawdź i zastosuj w **Blender Bridge**; kontrole palety i 6 / 4 kości uruchomią się wtedy ponownie.

**Przetestuj wagi w pozie**

- **Podgląd pozy** wygina siatkę, abyś mógł sprawdzić wagi. Użyj Obróć X, Obróć Y i Obróć Z na aktywnej kości albo przycisku Pozy testowe (te same pozy, których używa **Blender Bridge**, tu jako wbudowane obroty). **Zresetuj** kość i **Zresetuj** wszystkie pozy cofają to.
- **Wczytaj klip .paa...** odtwarza wypakowaną animację, a **Z archiwów gry...** wybiera jeden z wczytanych archiwów gry. Użyj Odtwórz, Pauza i Przewijanie; Wyczyść klip go usuwa.
- **Test pozy w szkielecie**, w opcjach „Przeniesienie między ciałami” w „Morfowanie i dopasowanie”, otwiera tę stronę z włączonym podglądem pozy.

- Wierzchołek gry ma sześć kości, a w tkaninie cztery.
- **Kadruj kość** i Kadruj wpływ przesuwają tylko kamerę.

> **⚠️ Ostrzeżenie**
>
> - **Tylko podgląd:** poza jest pokazywana na ekranie i nigdy nie jest zapisywana.
> - **Zakończ**, eksporty, szkice i **Blender Bridge** zachowują pozę spoczynkową.
> - To własne skinowanie CDMW, a nie animacja gry, więc nie pokazuje, jak przedmiot odkształca się w grze.
> - Przeniesienie jest odrzucane, gdy zaznaczenie jest daleko od dawcy, a dawca musi używać szkieletu tej siatki.
> - Podgląd pozy pokazuje jeden plik naraz: dla noszonego zestawu otwórz jeden element.

</details>

<a id="mesh_editor-11"></a>

### Morfowanie i dopasowanie

1. Dla istniejącego przedmiotu zacznij od „**Otwórz w Edytorze siatki**”.
1. Wczytaj lub przypisz ciało sterujące, wczytaj ubrania, wybierz ich części i powiąż je.
1. Sprawdź dopasowanie przy mankietach, pachach, paskach i cienkich ozdobach.
1. **Zresetuj** odrzuca podgląd; **Wypal** go utrwala.

- Dopasowanie zmienia geometrię, a nie szkielet ani animację.

- **Wypal** to ostatni krok w narzędziu Morfowanie i dopasowanie, a nie eksport.
- Po wybraniu **Wypal** panel podaje kolejne kroki: wybierz **Zakończ edycję siatki** w prawym górnym rogu, a potem **Zbuduj mod** na stronie, która się otworzy.
- Przy wyjściu **Edycja swobodna** przycisk Zakończ edycję siatki zapisuje pakiet.

- **Dopasuj wszystkie włączone ubrania** rozpoczyna nowe konfiguracje ze ścisłością 100% i zachowuje jawne ustawienia części oraz wysp siatki.
- Warstwy tkaniny pozostają rozdzielone; rozpoznane lite akcesoria i przymocowane kokardy zachowują kształt.

1. Dla nierozpoznanych twardych detali użyj trybu Element sztywny.

> [!NOTE]
> - Same nazwy materiałów nie określają sztywności.
> - Wykluczone powierzchnie nie wpływają na dopasowanie.

1. **Zresetuj** odrzuca podgląd; **Wypal** go zachowuje.

- W przypadku ubrań wczytanych z archiwum gry dopasowanie używa też ciała, dla którego je stworzono, znalezionego po ich szkielecie.
- Przenosi to ciało na bieżące i stosuje różnicę do wszystkich warstw naraz, dzięki czemu zachowane zostają luźne drapowania, kolejność warstw i elementy sztywne.
- Panel podaje użyte ciało.

1. Wyłącz „**Użyj ciała źródłowego**”, aby dopasować tylko do bieżącego ciała.

> [!NOTE]
> Gdy używane jest ciało źródłowe, ścisłość nie zmienia tego, jak blisko tkanina przylega do ciała.

- Wiele strojów zostawia miejsce na ubrania noszone pod spodem.
- Dociągnięcie do skóry zamyka taką część własnej przerwy stroju do ciała, aż do prześwitu, gdy używane jest ciało źródłowe.
- Warstwy na wierzchu przesuwają się razem z nią, a tkanina zwisająca wyraźnie z dala od ciała zachowuje swoje drapowanie.
- Przy 0%, wartości domyślnej, strój pozostaje taki, jak go wykonano.

> [!NOTE]
> Jeśli dopasowanie nie może użyć ciała źródłowego, wiersz pod **Dopasuj wszystkie włączone ubrania** podaje powód; to dopasowanie użyło wtedy tylko bieżącego ciała.

- To dopasowanie nadaje też materiałowi blisko skóry wagi szkieletowe bieżącego ciała, dzięki czemu porusza się on z tym ciałem, a nie z tym, dla którego powstał.

> [!NOTE]
> - Materiał zaprojektowany, by zwisać swobodnie, jak peleryna obok ramienia, zachowuje własne wagi, a każdy element sztywny lub mały zamknięty element dostaje jeden zestaw wag, więc się nie wygina.
> - **Części**, których plik gry nie może przechować nowych wag, zachowują własne, a dopasowanie podaje, które to są.

1. Wyłącz „**Przejmij wagi z ciała**”, aby zachować wagi stroju.

- Przy maksymalnym dopasowaniu tkanina wokół pasa podąża za konturem ciała, a elastyczne pasy dopasowują się do niej od zewnątrz.
- Ustaw sztylety i inne twarde części w trybie Element sztywny, aby podążały za dopasowanym podłożem bez wyginania.

- Zawinięte krawędzie zachowują pierwotną szerokość, gdy tkanina dopasowuje się do ciała i innych warstw.
- Pasujące szwy między materiałami pozostają połączone.
- Sprawdź wszystkie strony przed użyciem opcji **Wypal**; sprzeczne przypięcia mogą uniemożliwić bezpieczne dopasowanie.

Dopasowywanie zachowuje gładkie cieniowanie na szwach tekstur i materiałów bez zaokrąglania celowo ostrych krawędzi.

> [!NOTE]
> Nie dodaje wielokątów: zgrubne kontury i oryginalne fałdy mogą pozostać kanciaste.

Niedopasowane kształty mogą nadal wymagać ręcznej edycji siatki.

- Małe zakończenia mogą pozostać połączone z większym sztywnym akcesorium w tej samej części, jeśli ustawienia ich wysp są zgodne.
- Różne ustawienia, obszary ciała lub maski ochronne zachowują niezależność wysp.

- Duże dopasowania i zmiany suwaków ciała mogą potrwać do 90 sekund.

1. Przed użyciem Wypal sprawdź mankiety, pachy, pasy i cienkie ozdoby; złożone fałdy mogą nadal wymagać ręcznej korekty.

- Cofnij nieudane wypalenie lub wczytaj oryginalne siatki przed ponownym dopasowaniem.

1. Przy dopasowywaniu i usuwaniu części niezawodna kolejność to dopasowanie, sprawdzenie, **Wypal**, **Zakończ edycję siatki**, a następnie **Rozpocznij kolejną edycję**.

- Wyklucz niechciane części w tym kolejnym etapie edycji i zbuduj mod.

> [!NOTE]
> Nieobsługiwana topologia pozostaje nieobsługiwana po ponownym otwarciu.

- Ciało i ubrania zachowują oddzielnie swoje oryginalne ścieżki archiwum.

<a id="mesh_editor-12"></a>

### Zakończ edycję siatki

> [!IMPORTANT]
> - Zakończ edycję siatki przyjmuje jedną zweryfikowaną wersję do CDMW.
> - Nie zapisuje folderu moda ani nie instaluje nakładki.
> - Dla siatki otwartej z narzędzia Przeglądarka archiwów zapisuje też szkic, który możesz kontynuować po ponownym uruchomieniu CDMW.
> - **Zbuduj mod** może ponownie używać tej weryfikacji, dopóki kolejna edycja nie zmieni wersji.
> - **Edycja swobodna** korzysta z osobnej ścieżki eksportu pakietu.

- **Wznów bieżącą edycję** kontynuuje zaakceptowaną sesję roboczą z oryginalnym źródłem jako odniesieniem.

1. **Rozpocznij kolejną edycję** odbudowuje zaakceptowane dane gry jako nową bazę.

> [!NOTE]
> **Dodaj do: Przeglądarka archiwów** dodaje wynik do **Przeglądaj archiwa > Działania > Edytowane wyniki...** dla bieżącej sesji aplikacji; te wpisy nie pozostają po ponownym uruchomieniu CDMW.

<a id="mesh_editor-13"></a>

### Kilka siatek naraz

1. Otwórz inną siatkę podczas niedokończonej edycji, aby użyć nowej karty.

- Każda karta zachowuje własną edycję, zaznaczenie, widok i historię.
- **Zakończ** i **Wyrzucać** działają na widocznej karcie.
- Przy zamykaniu karty lub CDMW pojawia się pytanie o każdą niedokończoną edycję.

- Maksymalnie cztery karty utrzymują otwarty widok 3D.
- Widoki pozostałych kart otwierają się ponownie wraz ze zmianami po ich wybraniu.
- Po przekroczeniu limitu czasu wznawiana jest tylko sesja danej karty.

<a id="mesh_editor-14"></a>

### Edycja tekstur

- Kliknij **Tekstury** aby otworzyć listę obok widoku 3D.
- Początkowo jest zamknięta i zapamiętuje Twój wybór.
- Rozwiń część, aby zobaczyć miniatury, role, ścieżki gry i stany tekstur.
- Przy kilku otwartych plikach nazwa każdego otwiera jego grupę.
- Najedź na część lub teksturę, aby wyróżnić część bez zaznaczania.

- Kliknij dwukrotnie teksturę, aby ją otworzyć lub zastąpić tę już otwartą w panelu **Edytor tekstur** pod listą.
- Narzędzia i opcje są w dwóch kolumnach nad Wyborem, Warstwami, Korektami i Historią.
- Tekstura mieści się na płótnie, a panel używa rozmiaru tekstu i ustawień Edytora siatki.

- Oba panele można zadokować po dowolnej stronie, odłączyć i zmienić ich rozmiar.
- Położenia są zapamiętywane.
- Ukrycie listy poszerza otwarty edytor do około połowy szerokości Edytora siatki.
- **Tekstury** przywraca listę w poprzedniej szerokości.
- **Zamknij edytor** zamyka panel edytora i zachowuje zmiany.

- Pociągnięcia i korekty pojawiają się na modelu po zwolnieniu przycisku, również na warstwach, detalach i maskach materiału.
- **Nie jeden plik** otwiera źródło złożonego koloru lub prosi o wybranie źródła.

> [!NOTE]
> Edytor oznacza tekstury, których nie może pokazać na żywo.

- Przed malowaniem najedź na ostrzeżenie obok nazwy pliku, aby zobaczyć części korzystające z tej samej tekstury.
- Wiersz stanu mówi, czy zmiany są zachowywane, i pokazuje inne pliki gry znalezione w tle przez CDMW, podobnie jak **Znajdź odniesienia**.

- Aby pomalować jeden element, zaznacz jego ściany na modelu albo jego część na liście części.
- Potem otwórz sekcję Wybór w panelu Edytora tekstur i wybierz **Zaznacz z zaznaczenia siatki**.
- Piksele pokryte przez te ściany stają się zaznaczeniem i łączą się z nim według Trybu sekcji.
- To jeden krok Cofnij.

> [!NOTE]
> Zaznaczone ściany, które nie używają otwartej tekstury, są pomijane, a tekstury detali są odrzucane.

- UV poza 0-1 są zawijane do 0-1, bo model powtarza teksturę, choć strona UV pokazuje tylko 0-1.
- Gdy odbite lub nakładające się UV kładą inne ściany na tych samych pikselach, panel to zgłasza, bo malowanie zmienia też te ściany.
- Powiększ zaznaczenie o piksel lub dwa, aby pokryć szwy tekstury.

- Edycje siatki i tekstury mają wspólną historię.
- **Cofnij** i **Powtórz** i przypisane do nich skróty działają na obu rodzajach edycji, także z panelu Edytora tekstur.
- Model aktualizuje się od razu, a **Historia działań** podaje nazwę zmienionej tekstury.

- **Zakończ** tworzy szkic, który zachowuje edycje tekstur.
- Po wznowieniu szkicu po ponownym uruchomieniu CDMW zmiany wracają na model.
- Dopóki nie ma szkicu, stan wskazuje, że zmiany nie są jeszcze zachowane, a przy zamknięciu siatki pojawia się pytanie.

- **Zbuduj mod** może zbudować mod z samych zmian tekstur.
- Zmienioną teksturę zapisuje pod jej ścieżką w grze w tym samym modzie, w oryginalnym formacie, rozmiarze i z oryginalnymi poziomami mip.
- Pomija niezmienione tekstury.
- Wiersz każdej edytowanej tekstury wskazuje status **zapisywana**, **pominięta** lub **Zablokowane**wraz z powodem i innymi plikami gry, których dotyczy zmiana.

- Tekstura jest pomijana, gdy nie używa jej żadna część w modzie, na przykład gdy jej części usunięto, opcja **Uwzględnij** jest wyłączona lub tekstury używa tylko pominięte dopasowane ciało.
- Zablokowana tekstura zatrzymuje kompilację.
- Edycji tekstur w Edytorze siatki jeszcze nie sprawdzono w grze.

<a id="mesh_editor-15"></a>

### Malowanie 3D PBR (eksperymentalne)

- Maluj kolor, chropowatość, metaliczność, normalne, wysokość, emisję i krycie bezpośrednio na modelu, w warstwach, które można dalej edytować.

1. Otwórz kartę **Maluj** w prawym panelu, wybierz część i tryb, a następnie wybierz **Rozpocznij malowanie 3D**.

- Lewy przycisk myszy maluje, a prawy obraca widok.

- **Full PBR (wypal warstwy)** maluje mapy koloru, materiału i normalnych części. Tryby masek malują jeden kanał maski detali, barwienia, Cutout Alpha lub EyeCover i pozostawiają jej pozostałe kanały bez zmian.
- **Warstwy i inteligentne maski** dodaje warstwy malowania i wypełnienia. **Wypal mapy siatki** wypala okluzję otoczenia, krzywiznę, normalne świata i pozycje, które **+ Przetarcia krawędzi**, **+ Brud we wgłębieniach** i **+ Kurz na górze** wykorzystują jako maski.
- **Wysokość na normalne** zamienia namalowaną wysokość w detal normalnych, z zielonym w dół, tak jak odczytuje to gra. Teksele, których nie malowałeś, zachowują własne normalne części.
- **Nacisk rysika** pozwala, by nacisk rysika tabletu kształtował każdy odcisk. Mysz zawsze maluje z pełnym naciskiem.
- **Wczytaj PNG...** w sekcji Kalkomania / szablon wczytuje obraz do odciśnięcia. Kalkomania maluje swoimi kolorami, a szablon służy jako maska. Trafia tylko na przednie ściany widoczne dla kamery.

- Nakładające się lub odbite lustrzanie UV umieszczają kilka powierzchni na tych samych tekselach, więc pociągnięcie tam maluje je wszystkie.
- Panel ostrzega przed pierwszym pociągnięciem.
- **Pokaż nakładanie UV** oznacza te teksele na modelu i **Nakładanie na kanwie 2D** zaznacza je na kanwie UV.
- CDMW informuje też, które inne pliki gry używają malowanych tekstur.

- **Zastosuj do siatki** nakłada wynik na model jednym krokiem Cofnij i **Zastosuj i zbuduj mod DMM...** przechodzi do okna **Zbuduj mod**.
- Warstwowa część Full PBR jest zapisywana jako materiał Plain PBR z własnymi teksturami.

- Warstwy są zachowywane w trakcie malowania.
- **Zakończ** zachowuje je w szkicu; panel Edytora tekstur informuje, gdy nie są jeszcze zachowane, a zamknięcie najpierw pyta o potwierdzenie.
- Kontynuuj szkic i uruchom malowanie 3D PBR na tej samej części, aby odzyskać warstwy.
- Wypalone mapy siatki są lokalną pamięcią podręczną w szkicu: nie wchodzą w skład przenośnej zawartości szkicu i są wypalane ponownie, gdy ich brakuje.
- **Zresetuj malowanie** odrzuca zachowane warstwy części.
- Po zastąpieniu tekstury części Full PBR warstwy wracają z ostrzeżeniem; na masce, która zmieniła się od czasu malowania w inny sposób, nie są przywracane.

- Malowanie 3D PBR zostało sprawdzone tylko w CDMW.
- Materiały Plain PBR oraz pomalowane maski Cutout Alpha i EyeCover nie były sprawdzane w grze.

<a id="mesh_editor-16"></a>

### Kolory materiału

Większość pancerzy bierze kolor z odcieni w pliku materiału, które nakłada maska kolorów, a nie z tekstury koloru bazowego.

> [!NOTE]
> Malowanie tekstury nie zmienia tych części; Kolory materiału tak.

- Zaznacz części, które współdzielą jeden materiał, a potem rozwiń **Kolory materiału** w inspektorze.
- Wybierz nowy kolor dla wiersza takiego jak **Odcień (maska czerwona)**, a następnie wybierz **Zastosuj kolory**. Każda część używająca tego materiału zmienia się razem z nim.
- Każdy kolor zachowuje swoją siłę (alfa). Wyświetlane są tylko kolory, które materiał już ma; żaden nie jest dodawany.
- **Przywróć oryginalne kolory**, **Oryginał** lub **Cofnij** przywracają kolory źródłowe. **Zbuduj mod** zapisuje kolory w pliku materiału moda.

> [!NOTE]
> Zaimportowane materiały oraz materiały, które eksperymenty z modułem cieniującym zapisują na nowo z własnymi wierszami, nie mogą używać tych kolorów.

Podgląd tylko przybliża maskę kolorów gry; nowe kolory nie zostały sprawdzone w grze.

<a id="mesh_editor-17"></a>

### Zapisane szkice i zbudowane mody

- Po otwarciu siatki z narzędzia Przeglądarka archiwów szkic jest zapisywany za każdym razem, gdy wybierzesz „**Zakończ edycję siatki**”, więc możesz zamknąć CDMW i wrócić do pracy później.
- Zmiany wciąż otwarte w edytorze są przechowywane obok szkicu, dopóki ich nie zakończysz lub nie odrzucisz; jeśli CDMW zamknie się wcześniej, edytor wznowi je przy następnym otwarciu szkicu.
- **Zbuduj mod** również zachowuje stan edycji razem z modem.

Przy następnym uruchomieniu po nieoczekiwanym zamknięciu CDMW wyświetla szkice zapisane podczas edycji i proponuje otwarcie narzędzia **Szkice i mody** od razu z tymi szkicami.

- Otwórz narzędzie **Szkice i mody** z listy narzędzi. Otwiera je również „**Kontynuuj wcześniejszą pracę...**” w narzędziu Edytor siatki lub w menu kontekstowym siatki w narzędziu Przeglądarka archiwów.
- Każdy wiersz pokazuje, kiedy element zapisano, jego nazwę, plik gry, czy jest to szkic, czy zbudowany mod, jego etap edycji oraz czy pasuje do bieżących plików gry.
- Kompilacja, która zmienia kilka plików gry, pokazuje w kolumnie Plik gry pierwszy z nich wraz z liczbą pozostałych; jej podpowiedź i Szczegóły wymieniają każdy plik. Kolumna pokazuje każdą nazwę pliku w całości i skraca foldery przed nią.
- Zaznacz wiersz i wybierz „**Kontynuuj edycję**”. CDMW zaznaczy plik gry w narzędziu Przeglądarka archiwów, a następnie przywróci usunięte części, ustawienia „Morfowanie i dopasowanie” oraz dopasowany kształt.
- Wybierz „**Nazwij szkic...**” w narzędziu Edytor siatki, aby nazwać otwarty szkic i wybrać jego projekt. W narzędziu **Szkice i mody** zmień nazwę, projekt lub swoje notatki w sekcji „Szczegóły”, a następnie wybierz „**Zapisz zmiany**”.
- Wybierz „**Nowy projekt...**”, aby pogrupować powiązane prace, a następnie „**Przenieś do projektu...**”, aby umieścić w nim zaznaczone szkice i mody. Usunięcie projektu zachowuje jego szkice i mody.
- Wybierz „**Duplikuj...**”, aby skopiować szkic i wypróbować wariant bez zmieniania oryginału.
- Wybierz „**Usuń...**”, aby usunąć szkic. W przypadku zbudowanego moda „**Usuń z listy...**” zachowuje folder moda; użyj „**Otwórz folder**”, aby samodzielnie usunąć jego pliki.
- Wybierz **Dodaj folder moda...** dla moda utworzonego we wcześniejszej wersji lub przez inną osobę, w tym niestandardowych luźnych siatek spoza gry podstawowej (oznaczonych jako Plik niestandardowy (spoza gry podstawowej)). **Kontynuuj edycję** otwiera gotową siatkę jako nowy przebieg edycji z lokalnymi lub gry materiałami, szkieletem i teksturami.
- **Dodaj folder moda...** otwiera też mody zawierające wyłącznie pliki materiałów pac_xml. W dużym wypakowanym folderze skorzystaj z filtrów nazw i shaderów w oknie wyboru modelu.
- Wybierz co najmniej dwa zbudowane mody, które zmieniają różne pliki gry, na przykład dwie części jednej zbroi, i wybierz Połącz w jeden mod..., aby zapisać je w jednym nowym modzie. CDMW najpierw wyświetla każdy plik, który znajdzie się w nowym modzie, oraz to, czy będzie to luźny mod, czy grupa archiwów DMM; jeśli dwie kompilacje zmieniają ten sam plik gry, podaje ten plik i obie kompilacje i niczego nie zapisuje. Podaj tytuł oraz nowy lub pusty folder poza folderem gry, a następnie wybierz Połącz. Wybrane mody pozostają bez zmian, a nowy mod pojawia się obok nich na liście. Anuluj zatrzymuje się na każdym etapie i nie zostawia żadnego folderu.
- Narzędzie Utwórz nowy przedmiot wyświetla każdy zapisany przez siebie pakiet przedmiotu .cdmw wraz z ustawieniami, z których został zapisany. Zaznacz pakiet i wybierz **Kontynuuj edycję**, aby otworzyć go w narzędziu Utwórz nowy przedmiot.
- Wybierz Dodaj pakiet przedmiotu... dla pliku .cdmw zapisanego przez wcześniejszą wersję lub przez kogoś innego. Przycisk **Kontynuuj edycję** odtworzy wtedy jego ustawienia z pakietu. Pakiety utworzone przez inne narzędzia, na przykład pakiety prefabów lub tekstur, są widoczne na liście, ale nie można ich kontynuować.
- W przypadku pakietu przedmiotu **Usuń z listy...** zachowuje plik .cdmw i usuwa tylko jego zapisane ustawienia.

Połączone mody nie zostały jeszcze sprawdzone w grze.

- Gdy otworzysz plik gry, który ma już szkice, CDMW najpierw zapyta, co zrobić, zanim cokolwiek wczyta.

1. Wybierz „Wznów”, aby wrócić do najnowszego szkicu, „Rozpocznij od nowa”, aby edytować plik gry, lub „**Wybierz szkic...**”, aby wybrać inny.

- Twoje szkice zostają zachowane w każdym przypadku.

- Jeśli gra zmieniła plik od czasu zapisania pracy, CDMW pyta przed kontynuowaniem z zapisanej kopii wcześniejszego pliku.
- Odzyskany starszy zapis może nie zawierać najnowszej edycji.

- Szkic zachowuje historię Cofnij po zamknięciu CDMW, do 64 kroków i 256 MiB na szkic.
- Niedokończone edycje zachowane na wypadek awarii wliczają się do 256 MiB, najwyżej w połowie, i nigdy nie wypierają trzech najnowszych kroków.
- Pliki tekstur i materiałów współdzielone przez szkice się nie wliczają.
- Cofnij przechodzi wstecz przez zakończone edycje, a Ponów znów do przodu.
- Niezakończone edycje wracają w edytorze jako jeden krok: Odzyskane edycje.
- Siatka otwarta z dysku nie ma szkicu i zachowuje historię tylko wtedy, gdy jest otwarta.

<a id="mesh_editor-18"></a>

### Eksportuj plik siatki

1. Otwórz **Wyjście** i wybierz Eksportuj….
1. Wybierz GLB (.glb), FBX (.fbx) lub OBJ (.obj), a następnie nazwę pliku.

- GLB jest pierwszy na liście dla edycji modeli ze szkieletem; OBJ nie zawiera szkieletu ani wag.

1. Eksport zapisuje bieżące zmiany i pliki towarzyszące CDMW bez kończenia edycji.
1. Przechowuj te pliki razem.

- Aby ponownie zaimportować edytowany plik z plikiem towarzyszącym, wybierz **Otwórz pakiet w CDMW...** i wskaż jego folder.
- Oddzielny eksport .gltf jest niedostępny.

1. Do edycji w zewnętrznym programie zachowaj wyeksportowany GLB, FBX lub OBJ wraz z plikami towarzyszącymi CDMW.

- Dokładny powrót wymaga stabilnej tożsamości wierzchołków i stawów; modyfikatory zmieniające topologię mogą go uniemożliwić.
- W Blenderze zachowaj atrybuty _CDMW_VERTEX_ID dla GLB lub warstwę UV CDMW_VERTEX_ID dla FBX, eksportuj właściwe siatki i armaturę oraz uwzględnij wszystkie wpływy kości.
- Kroki i ustawienia eksportu w Blenderze opisuje sekcja Tam i z powrotem przez Blendera na końcu tego tematu.

<a id="mesh_editor-19"></a>

### Eksportuj PAC jako…

- Po wybraniu **Zakończ edycję siatki** wybierz Eksportuj PAC jako…, aby zapisać tylko plik PAC pod nową nazwą lub ścieżką.
- Pełna ścieżka docelowa jest zapamiętywana; istniejące eksporty są nadpisywane.
- Nie powstaje folder moda ani raport.

Jeśli edycja wymaga plików towarzyszących lub wielu siatek, użyj **Zbuduj mod**.

> [!NOTE]
> - Nie można nadpisać oryginalnego pliku źródłowego.
> - Zmiana nazwy PAC nie zmienia odwołań w innych plikach gry.

<a id="mesh_editor-20"></a>

### Zbuduj mod

- **Zbuduj mod** zapisuje pakiety luźnych plików dla DMM (Definitive Mod Manager).
- Po aktualizacji DLC z października 2026 inne menedżery modów nie są obsługiwane.

**Zbuduj mod** dołącza wymagane wygenerowane pliki towarzyszące.

> [!NOTE]
> Eksport pojedynczej siatki może być niedostępny, jeśli tych plików nie da się dołączyć.

- Istniejące foldery wyjściowe i pliki ZIP nie są nadpisywane.
- Przy niepewnym wyniku sprawdź gotowe pliki przed ponowną próbą z nowym miejscem docelowym.

> [!WARNING]
> Jeśli zmiany kształtu PAC znikają po oddaleniu kamery, w oknie „**Zbuduj mod**” zaznacz „Zastosuj zmiany kształtu na wszystkich poziomach LOD (eksperymentalne)” lub w oknie „Eksportuj PAC jako” wybierz typ pliku dla wszystkich poziomów LOD.

Uproszczone siatki i ich powiązania zostają zachowane.

> [!NOTE]
> Potrzebna jest pierwotna edycja z niezmienioną topologią.

Sprawdź łączenia i cieniowanie w grze.

- Wersje CDMW starsze niż 0.12.0-alpha.6 zachowywały na niższych poziomach LOD tylko rozproszone trójkąty, więc utworzone w nich siatki z daleka się rozpadają.
- Edytor siatek informuje o tym po otwarciu takiego pliku PAC.
- Wybierz „**Zakończ edycję siatki**”, nawet bez innych zmian, a następnie „**Zbuduj mod**” lub „Eksportuj PAC jako”: uszkodzone poziomy LOD zostaną odbudowane z pełnego modelu.
- Plik będzie większy.

1. Aby je zachować, wyłącz „Odbuduj uszkodzone poziomy LOD z pełnego modelu” w oknie „**Zbuduj mod**”.

- Poziomy LOD z gry lub innego narzędzia nigdy nie są przy tym zmieniane.

- Po Dopasowaniu **Zbuduj mod** pomija ciało, do którego dopasowano strój, również w późniejszym przebiegu edycji, dzięki czemu mod zmienia tylko strój, a inne mody ciała nadal działają.
- Aby dołączyć również zmiany wprowadzone w ciele, włącz **Dołącz ciało** w oknie **Zbuduj mod**.

- **Zachowaj warstwy pod spodem (eksperymentalne)** w oknie **Zbuduj mod** sprawia, że edytowana część garderoby nie przycina zaznaczonych warstw, np.
- Lowerbody dla spodni pod skróconym płaszczem lub Nude dla skóry, którą skrócona część garderoby teraz odsłania.
- Ukrywanie całych części się nie zmienia, więc inny ekwipunek nadal może ukrywać te warstwy.
- Mod dołącza plik partshrinkdesc.xml, więc jest w konflikcie z innymi modami, które go dołączają.
- Sprawdź w grze; podgląd tego nie pokazuje.

Jeśli ubranie nie przycina żadnej z wybranych warstw, kompilacja pomija własne reguły przycinania i wyświetla warstwy, które ubranie rzeczywiście przycina.

1. Aby zweryfikować eksport, otwórz rzeczywiście ukończone pliki wyjściowe z ich zależnościami i porównaj znaną zmianę.

> [!NOTE]
> Otwarcie oryginalnego wpisu archiwum lub wznowienie działającego edytora nie odczytuje wyeksportowanych bajtów.

- Wygląd podglądu i weryfikacja pakietu pozostają oddzielne od testów w grze.

- Eksportuj PAC jako… zapisuje tylko gotowy plik PAC pod wybraną ścieżką.
- Grupa archiwum DMM zapisuje siatkę jako grupę archiwów w folderze pakietu, który DMM udostępnia według ścieżki; w grze nic nie jest instalowane. Fryzury są zawsze tworzone w ten sposób, razem z wyborem u fryzjera.

1. Do edycji tekstur używaj Tekstur; Wygląd włosów ma też dedykowane przekazanie do edycji DDS.
1. Do nowej tożsamości wyposażenia użyj „Utwórz nowy przedmiot”, a do rozmieszczenia wyposażenia „Ruch i walka”.

Edytor siatki używa wybranego języka interfejsu.

> [!NOTE]
> Dostępność narzędzi nadal zależy od formatu źródłowego, wybranego LOD i ścieżki wyjściowej.

<a id="mesh_editor-21"></a>

### Skróty klawiszowe

- Najpierw kliknij rzutnię, aby edytor odbierał klawisze.
- Skróty czekają, gdy piszesz w polu tekstowym, a klawisz nic nie robi tam, gdzie jego przycisk jest niedostępny.

- Narzędzia: Q Wybierz, G **Przesuń**, R **Obróć**, S **Skala**, Shift+G Chwyć, Shift+S Wygładź, I Nadmuchaj, P Ściśnij, Shift+W Zagiąć.
- Zaznaczanie: 1, 2 i 3 wybierają Wierzchołek, Krawędź i Ścianę. B wybiera Prostokąt, a C **Pędzel**. A zaznacza wszystko, Alt+A czyści zaznaczenie, Ctrl+I je odwraca, a L zaznacza połączone elementy. Ctrl z plusem lub minusem na klawiaturze numerycznej powiększa lub zmniejsza zaznaczenie. Shift+Z przełącza między Widoczne a **Prześwietlenie**.
- Przytrzymaj Shift podczas zaznaczania, aby dodawać; Shift+kliknięcie przełącza jeden element. Przytrzymaj Ctrl, aby odejmować. Ustawienie Operacja pozostaje bez zmian.
- **Widok**: F lub kropka na klawiaturze numerycznej kadruje zaznaczenie, a Home dopasowuje siatkę. Klawisze 1, 3 i 7 na klawiaturze numerycznej pokazują przód, prawo i górę; dodaj Ctrl, aby zobaczyć tył, lewo i dół.
- Historia: Ctrl+Z cofa; Ctrl+Shift+Z lub Ctrl+Y ponawia. Delete usuwa zaznaczenie lub zaznaczone włosy w Narzędziach do włosów.
- Esc anuluje gest, potem zamyka otwarte menu, a potem wraca do Orbitowania.

- Aby zmienić klawisz, wybierz Skróty klawiszowe... w menu **Widok** lub w Narzędziach do włosów.
- Kliknij skrót i naciśnij nowe klawisze; Esc anuluje, a Backspace usuwa skrót.
- Klawisz, który jest już używany, przechodzi do nowego polecenia.
- **Zresetuj** wszystko przywraca ustawienia domyślne.
- Strony, pozostałe kształty zaznaczania, opcje Operacji i narzędzia do włosów początkowo nie mają klawiszy.
- Zmiany są zachowywane na kolejne sesje.

<a id="mesh_editor-22"></a>

### Tam i z powrotem przez Blendera

Te kroki zwracają do tego samego pliku gry siatkę z gry, którą przesunięto, wyrzeźbiono lub przekształcono w Blenderze, o ile każda część zachowa te same wierzchołki.

1. Otwórz plik gry w Edytorze siatki. Otwórz **Wyjście**, wybierz Eksportuj… i GLB (.glb). Zapisz go w nowym, pustym folderze.
1. Trzymaj wyeksportowany GLB i jego plik towarzyszący .meta.json razem w tym folderze i nie zmieniaj ich nazw.
1. W Blenderze wybierz File > Import > glTF 2.0 i otwórz GLB.
1. Zmień kształt siatki, przesuwając, obracając, skalując lub rzeźbiąc jej wierzchołki. Nie dodawaj ani nie usuwaj wierzchołków i nie stosuj Subdivision, Decimate, Remesh ani innych modyfikatorów zmieniających topologię.
1. Zaznacz siatki modelu i armaturę. Pomiń kształty, które tylko wyświetlają kości.
1. Wybierz File > Export > glTF 2.0. W Limit to zaznacz Selected Objects. W Data > Mesh zaznacz Attributes i ustaw Use Vertex Color na Active. Zaznacz Include All Bone Influences i pozostaw włączone +Y Up.
1. Zapisz na miejscu wyeksportowanego GLB, pod tą samą nazwą w tym samym folderze.
1. W CDMW otwórz **Wyjście**, wybierz **Otwórz pakiet w CDMW...** i wskaż folder. Sprawdź wynik, a potem wybierz **Zakończ edycję siatki** i **Zbuduj mod**.

> [!NOTE]
> Jeśli CDMW odrzuci plik, komunikat podaje część, której wierzchołki już się nie zgadzają.

- Cofnij zmianę topologii w Blenderze albo wyeksportuj ponownie i powtórz edycję.
- Zwracaj siatkę w formacie, w którym ją wyeksportowano: GLB jako GLB, FBX jako FBX.
- W FBX zachowaj warstwę UV CDMW_VERTEX_ID.
- Blender może rozdzielić wspólne wierzchołki na płaskich obszarach; CDMW łączy je ponownie, gdy GLB wraca.

Aby dodać lub usunąć geometrię albo użyć innego modelu, użyj zamiast tego Importuj zamiennik…, jak w drugim przykładzie poniżej.

<a id="mesh_editor-23"></a>

### Przykłady krok po kroku

**Usunięcie peleryny ze stroju**

1. W Przeglądarce archiwów znajdź PAC stroju i wybierz **Otwórz w Edytorze siatki**.
1. Włącz **Kolory części** w menu ⋯ nad listą części, aby zobaczyć, która część jest peleryną.
1. Odznacz **Mod** lub **Uwzględnij** dla tej części. Ukrycie jej przez **Widok** ukrywa ją tylko w oknie podglądu.
1. Sprawdź **Podgląd wyjściowy**. Peleryny nie powinno już być.
1. Wybierz **Zakończ edycję siatki**, a potem **Zbuduj mod**.
1. W DMM włącz mod i zamontuj go, a potem sprawdź strój w grze.

> [!NOTE]
> Jeśli nie możesz odznaczyć części, najedź na nią kursorem, aby zobaczyć powód; niższy LOD, którego CDMW nie potrafi dopasować, blokuje pominięcie części.

**Własny model w miejsce siatki z gry**

1. Otwórz w Edytorze siatki plik gry, który chcesz zastąpić.
1. Dla modelu, który zgina się z ciałem, otwórz **Części** i wybierz Eksportuj szkielet GLB…. W Blenderze zaimportuj ten GLB, dopasuj do niego model i przypisz wagi modelu do jego armatury. Nie przesuwaj, nie obracaj i nie skaluj kości.
1. Wyeksportuj model z Blendera jako GLB, razem z armaturą.
1. W Edytorze siatki wybierz Importuj zamiennik… i wskaż swój plik. Przypisz każdą zaimportowaną część do części z gry.
1. Wybierz **Zachowaj oryginalne materiały**, aby zachować wygląd z gry, albo **Importowane materiały i tekstury** dla własnych. Przy własnych zwiększ Chropowatość, jeśli powierzchnia błyszczy jak lustro.
1. W sekcji Wagi wybierz **Zachowaj importowane wagi**, jeśli przypisano wagi modelu do wyeksportowanego szkieletu. W przeciwnym razie wybierz **Transfer z oryginału**.
1. Wybierz **Zastosuj wymianę**. Sprawdź sztywne elementy w **Szkielet i wagi**, a potem **Podgląd wyjściowy**.
1. Wybierz **Zakończ edycję siatki**, potem **Zbuduj mod**, i przetestuj mod w grze.

Import zachowuje rozmiar i położenie, z jakimi go wyeksportowano; **Dopasuj do oryginału** nakłada go na siatkę z gry, a **Zresetuj umiejscowienie** to cofa.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Zawartość](#contents)

---

<a id="guide-placement-and-animations"></a>

## Ruch i walka

<a id="placement_studio"></a>

- **Ruch i walka** (Tworzenie; dawniej zwane Rozmieszczanie i animacje) zmienia miejsce noszenia broni przez postać, powiązane z nią animacje, sposób walki i odtwarzania jej ruchów, a nawet tworzy lub edytuje `.paa` klipy, a potem zapisuje wszystko jako jeden mod dla DMM.

1. Wybierz **Postać**, **Broń** i **Gniazdo** u góry podczas noszenia wyposażenia; na karcie **Ruchy i animacja** górny pasek pokazuje aktywny ruch i kontekstowe **Cofnij / Ponów** (`Ctrl+Z` / `Ctrl+Y`), wraz z **Rzutnia / Graf kombo / Podział** nad widokiem 3D oraz kontrolkami odtwarzania pod nim.

- Prawy panel zawiera cztery karty: **Noszenie i dopasowanie**, **Ruchy i animacja**, **Twój mod** i **Szkielet i schematy**.
- Pliki gry są tylko odczytywane.

**Przenieś broń w inne miejsce na ciele**

1. Otwórz **Noszenie i dopasowanie > Noszenie**. **Gdzie wisi** pokazuje, gdzie wisi broń i która ręka ją trzyma. Wyjaśnia brakujące punkty, na przykład punkt muszkietu kobiecej wersji Kliffa dodawany przez inny mod. CDMW może przesuwać tylko punkty z plików gry.
1. Wybierz miejsce w polu **Przenieś na**. Stopka mówi, co zrobi przeniesienie; najedź na nią kursorem, aby zobaczyć każdy wiersz i plik, który zmieni.
1. Pozostaw zaznaczone pole **Odbij na drugą stronę** dla ciała, które trzyma broń w lewej dłoni, np. Damiane lub Kliff w wersji kobiecej. Nowy punkt mocowania zawiesi wtedy broń w odbitym miejscu.
1. Naciśnij **Przenieś**. Broń i jej pochwa przesuwają się razem, a nic innego, co wisi w tym miejscu, nie przesuwa się z nimi.
1. Opcjonalnie: sprawdź przenikanie w **Sprawdź dopasowanie**, lub przymierz zbroję w **Noszenie i dopasowanie > Zbroja**.

**Dostosuj pozycję lub kąt**

- W sekcji **Noszenie > Dostrajanie**, wybierz w polu **Dostosuj** czy przesunąć punkt przedmiotu, czy punkt ciała. Wspólny punkt ciała przesuwa każdy przedmiot wymieniony w uwadze i może zostać zapisany.
- **Na drugie ramię** odbija tylny punkt bez odpowiednika w każdym z plików ciała; **Zawieś jak…** kopiuje punkt innego przedmiotu do pliku wybranego przedmiotu; **Na plecach** przesuwa jeden rodzaj przedmiotu na wspólnym tylnym punkcie razem z jego plikami.
- Wpisz wartość w polu **Pozycja** lub **Kąt**, użyj **Przesunięcie** i **Obróć**, lub wybierz **Przesuń**, **Obróć** lub **Nachylenie** nad widokiem i przeciągnij przedmiot. Prawy przycisk lub Alt+przeciągnięcie obraca widok; przełącz **W ręku** / **Odłóż na miejsce** nad widokiem i użyj **Pokaż** pod nim dla szkieletu, etykiet i siatek.

> [!NOTE]
> Nie można zapisać ręcznej zmiany punktu przedmiotu współdzielonego przez kilka miejsc w tym samym pliku.

1. Użyj **Przenieś** aby zmienić pojedyncze miejsce.

- Nowych regulacji noszenia jeszcze nie sprawdzono w grze.

**Zamień dobycia i popraw czas przekazania**

1. Otwórz **Noszenie i dopasowanie > Zamień dobycia** aby nacisnąć **Znajdź pasujące dobycia** lub **Użyj animacji innej broni…** zanim cokolwiek się zmieni.
1. Otwórz **Noszenie i dopasowanie > Czas** i naciśnij **Zmierz** aby przeskanować każde dobycie i schowanie; zaznacz wiersze i naciśnij **Przestaw zaznaczone** lub **Przestaw wszystkie na kontakt**. Prawie trafienia przesuwają się tylko wtedy, gdy są zaznaczone.

**Przeglądaj ruchy, schematy działań i animacje**

1. Otwórz **Ruchy i animacja > Ruchy**.

- Przycisk **Edytujesz** nad podkartami zawsze pokazuje wczytany ruch, schemat, indeks animacji, długość oraz niezapisane zmiany klipu:

- **Zestawy grywalne**: wybierz zestaw i kliknij ruch, aby wczytać jego oś czasu i od razu odtworzyć go w 3D.
- **Wszystkie 558 schematów**: każdy schemat działań, w tym bossów i NPC; schematy Kliffa i Damiane zachowują **Noszenie i dopasowanie**, podczas gdy obce szkielety odtwarzają się jako sam szkielet z szybkim powrotem przez **Powrót do postaci** przycisk.
- **Surowe klipy .paa**: filtruj dowolny klip animacji w archiwach według szkieletu, rodzaju lub nazwy i odtwarzaj go bezpośrednio.

**Zmień tempo odtwarzania ruchów**

1. Otwórz **Ruchy i animacja > Ustaw tempo** i ustaw współczynniki od 0.1x do 5x dla całego zestawu, rodzaju ruchu **Ruchy o nazwie** lub jednego ruchu; wybierz **Wszystkie wymienione zestawy** lub **Zacznij od…** ustawień wstępnych do zbiorczego skalowania albo otwórz wcześniejszy mod tempa.
1. Pozostaw zaznaczone pole **Zmień też powiązane schematy** zaznaczone, aby wspólne ruchy skalowały się razem, a potem naciśnij **Dodaj do „Twój mod”**.

**Oś czasu Sekwencera i Inspektor zdarzeń**

1. Kiedy **Ruchy i animacja** jest otwarta, pełnej szerokości **Sekwencer** rozciąga się u dołu okna. Ścieżki są pogrupowane w zwijane **Walka**, **Dźwięk i efekty** i **Inne zdarzenia** sekcje z dedykowaną **Dźwięki** ścieżką, **Pokaż wszystkie tory** przełącznik, **Sekundy / Klatki** przełącznik i kontrolki powiększenia.
1. Kliknij puste miejsce ścieżki, aby przewinąć, przeciągnij krawędź paska, aby zmienić jego czas, przeciągnij środek paska, aby go przesunąć, kliknij dwukrotnie pasek dźwięku, aby odsłuchać jego dźwięk Wwise, lub kliknij **+ Dodaj przy głowicy** aby wstawić bezpieczne zdarzenie lub okno schematu.
1. Edytor wykresów akcji i oś czasu pokazują identyfikatory oraz znane nazwy znaczników klatek. Po zmianie czasu klipu sprawdź wymienione wykresy i przestrzenie mieszania. W sekcji Przestrzenie mieszania porównaj koniec wykresu i okna prędkości z ostatnią fazą klipu 0. Ostrzeżenia są szacunkowe i nigdy nie zmieniają innych plików.
1. Kliknięcie dowolnego paska przełącza na **Ruchy i animacja > Zdarzenie**, pokazując przyjazne kontrolki (wybór dźwięku Wwise z podglądem, selektory odwołań schematu, suwaki/podpowiedzi), **Tylko ten ruch** / **Zastosuj do wszystkich** zakres, **Duplikat** / **Usuń** oraz rozwijany **Pola zaawansowane / surowe** panel.
1. W widoku środkowym **Rzutnia / Graf kombo / Podział** otwiera węzły i lokalne gałęzie schematu; powiązania z zewnętrznymi schematami i wspólnymi zestawami są zliczane obok grafu.

> [!NOTE]
> Znaczenia pól wykraczające poza zapisane typy/przesunięcia nie są potwierdzone w grze, a gałęzi nie można dodawać, usuwać ani duplikować.

**Twórz lub przechwytuj animacje (Motion Capture i Animuj)**

1. Otwórz **Ruchy i animacja > Animuj**. Zarówno ścieżki walki, jak i wielokościowe ścieżki klatek kluczowych pojawiają się razem w dolnym Sekwencerze. W sekcji **Tworzenie i przechwytywanie**:  Naciśnij **Sterowanie kamerą na żywo** , aby podłączyć kamerę bezpośrednio do postaci 3D w 30 FPS i przed nagraniem obserwować na żywo ruchy postaci, aktywnego punktu mocowania broni (schowana lub w dłoni) oraz gniazd. Skalibruj ustawienie przodem przyciskiem **Kalibruj pozę neutralną**, dostosuj na żywo wygładzanie oraz przełączniki górnej części ciała/chwytu broni/lustra, nagraj z odliczaniem, przytnij bezpośrednio na szkielecie 3D (**Ustaw początek** / **Ustaw koniec**), a następnie naciśnij **Zastosuj na osi czasu**. Naciśnij **Śledź wideo / Studio…** aby śledzić ruch humanoidalny z `.mp4`/`.mov` (z przycinaniem początku/końca) lub kamery internetowej na żywo przy użyciu modeli pozy CPU ONNX pobieranych przy pierwszym użyciu (**Szybki / kamera BlazePose 3D** lub **Wysoka dokładność / wideo RTMW3D-L ciało + dłonie**, lub wskaż lokalny `.onnx` plik). Automatyczne przechwytywanie obsługuje standardowe szkielety `Bip01` i utrzymuje dolne partie nóg w neutralnej pozie, gdy w kadrze znajduje się tylko górna część ciała; szkielety potworów i bossów są bezpiecznie odrzucane. Naciśnij **Importuj mocap…** aby przenieść `.bvh`, Mixamo/SMPL/VRM/Character Creator/Unreal/Rigify/CMU `.glb`/`.gltf`, natywny `.fbx` (z wyborem ujęcia; Blender używany tylko wtedy, gdy pomocnik natywny jest niedostępny), lub **Motion Pack** (`.fapspack` / `.motion`) animacje na `Bip01`, z edytowalną tabelą mapowania kości dla własnych szkieletów. Naciśnij **Edytuj w Blenderze** do wymiany glTF 2.0 przez **Blender Bridge** lub otwórz **+ Więcej…** dla **Pusta animacja (poza spoczynkowa)**, **Zatrzymaj bieżącą pozę**, **Kopiuj odtwarzaną animację**, **Retargetuj .paa z innego szkieletu…**lub **Eksportuj Motion Pack (.fapspack)…**.
1. W sekcji **Dostrój ruch**, dostosuj na żywo **Czyszczenie mocap** filtrów (**Wygładzanie**, **Zablokuj w miejscu**, **Tylko górna część ciała** na nogach z gry, **Zachowaj chwyt broni** aby zachować chwyt miecza/palców, **Przypnij stopy do podłoża** IK, **Dopasuj styki i odstępy ciała**, **Anatomiczne limity stawów**, i **Przenikanie pętli**) oraz **Speed**, przycinanie, zatrzymanie pozy, dystans, obrót (yaw) i odbicie L↔P. Gdy długość klipu różni się od otwartego ruchu schematu, baner nad osią czasu oferuje **Zaktualizuj czas końca ruchu** lub **Skaluj zdarzenia i okna**.
1. Rozwiń zwiniętą sekcję **Zaawansowana / ręczna edycja** tylko wtedy, gdy chcesz przeglądać surowe klipy, ręcznie ustawiać klucze obrotu/przesunięcia kości 3D, kopiować/wklejać/odbijać pozy, używać IK Sięgnięcia/Utwierdzenia (z **Podążanie tułowia** i **Limity stawów**), **Pożycz części ciała**, **Dołącz inną animację**, lub addytywną `B_face_com` **Ekspresje twarzy**.
1. Przechwycone/zaimportowane klipy domyślnie używają **Tylko ten ruch (własny .paa — eksperymentalne)** gdy otwarty jest ruch schematu (lub **Zastąp oryginalny .paa wszędzie**), a potem naciśnij **Dodaj do „Twój mod”** lub **Eksportuj .paa…**. Śledzenie z jednej kamery może wykazywać drgania głębi przy obrotach/zasłonięciach, a nowe/przechwycone klipy pozostają tylko podglądem do czasu weryfikacji w grze.

**Przestrzenie mieszania, Szkielet i schematy oraz Twój mod**

1. **Szkielet i schematy** zawiera **Punkty mocowania**, **Napędzane kości**, **Zachowanie szkieletu**, **Wykresy akcji**, **Zmiany w plikach** i **Przestrzenie mieszania**.
1. Otwórz **Twój mod** aby przejrzeć przystępnym językiem każdą zmianę noszenia, klipu, schematu, tempa i przejścia, odznaczyć lub **Usuń** elementy i naciśnij **Zapisz jako mod DMM**. Zamontuj w DMM i sprawdź wygenerowaną listę kontrolną README w grze.

> [!WARNING]
> - **Eksperymentalne:** edytowane i nowe `.paa` animacje, własne wskaźniki klipów dla poszczególnych ruchów, Sięganie, Unieruchomienie, połączenia, pozy gizma kości, zmiany zdarzeń walki/okien/wartości/struktury/przejść, zmiany noszenia oraz mody zapisane z **Twój mod** nie zostały przetestowane w grze, chyba że zweryfikowano je przez Live **Edit**.
> - Okna tempa schematu i szybkość tempa schematu działały w grze przez Crimson Live **Edit**.
> - Podglądy w CDMW nigdy nie dowodzą działania w grze; testuj mody w grze.

[↑ Zawartość](#contents)

---

<a id="guide-speed-and-prefabs"></a>

## Tempo i prefabrykaty (przeniesione)

<a id="speed_prefabs"></a>

**Tempo i prefabrykaty** nie ma już własnej karty:

- **Tempo animacji** przeniesiono do **Ruchy i animacja > Ustaw tempo** w [Ruch i walka](#placement_studio).
- **Tabele gry** (prędkości ruchu SI i pchane obiekty) można edytować przez **Edytuj wartości tabel gry...** w [Przeglądarka archiwów](#archive_browser).
- Dla pojedynczych `.prefab` plików kliknij prawym przyciskiem `.prefab` w [Przeglądarka archiwów](#archive_browser) i wybierz **Otwórz Inspektora prefabrykatów (szybkie okno)...**.

Kroki dla każdej strony znajdują się w jej nowej sekcji.

> [!WARNING]
> Aplikacje AI nadal uzyskują dostęp do Tempa i Prefabrykatów przez eksperymentalne narzędzia tempa.

[↑ Zawartość](#contents)

---

<a id="guide-audio-and-voiceover"></a>

## Dźwięk & głos

<a id="audio_studio"></a>

- **Dźwięk & głos** (Tworzenie) pokazuje dźwięk Wwise z gry z czytelnymi nazwami i zamienia zmiany dźwięku w mody DMM.
- Archiwa gry są tylko odczytywane; strony zapisują dane wyłącznie przez eksport luźnego moda.

**HIRC & zdarzenia**

1. Wybierz bank dźwięków według nazwy. Nazwy pochodzą z własnych plików nazw dźwięków gry, więc zdarzenie pokazuje swoją nazwę, a nie tylko numer.
1. Otwórz zdarzenie, aby zobaczyć jego akcje, kontenery, dźwięki i multimedia. Zaznacz dźwięk, aby go odsłuchać: przebieg fali pokazuje punkty pętli i znaczniki cue, a Odtwórz i Zatrzymaj sterują odtwarzaniem.

**Mikser szyn**

- Mikser szyn wymienia szyny banku dźwięków gry używanego w czasie działania.
- Zmień własne wzmocnienie szyny (BusVolume) albo głośność dźwięków kierowanych bezpośrednio do niej (Volume), a potem kliknij **Zapisz luźny mod...**. Wczytaj ponownie odczytuje bank od nowa.

**Głos & skrypt**

1. Filtruj kwestie głosowe według mówcy, języka oraz Podstawowa lub DLC; Tylko nazwane kwestie ukrywa dźwięki z numerami. Nazwą pliku każdej nazwanej kwestii jest mówca, podkreślnik i klucz jej napisu, więc napis jest widoczny obok.
1. Odtwórz pozwala odsłuchać kwestię. **Edytuj napis w Edytuj tłumaczenia** otwiera jej tekst. **Eksportuj WAV + skrypt...** zapisuje pliki WAV i arkusz skryptu; **Anuluj eksport** go zatrzymuje.
1. **Dodaj do zamiany wsadowej** wysyła kwestię na następną stronę.

**Wsad & konfiguracje**

1. Na stronie Zamiana wsadowa wymienione są kwestie głosowe wysłane przez **Dodaj do zamiany wsadowej**. Dla każdej użyj **Wybierz zamiennik...** albo **Dopasuj pliki z folderu...**, aby sparować pliki według nazwy; Usuń usuwa kwestię.
1. Zamiennikiem może być wykonany przez ciebie plik .wem albo WAV, który CDMW zapisuje jako 16-bitowy PCM. Gra odtwarza kwestie głosowe jako Wwise Vorbis, więc kwestia głosowa zastąpiona czymkolwiek innym niż .wem wymaga własnej instalacji Wwise: ustaw ścieżkę jej WwiseConsole.exe lub kliknij Wykryj i zaznacz opcję Vorbis, jeśli efekty dźwiękowe i muzyka mają być także kodowane jako Vorbis. Bez tego taki zamiennik zostanie odrzucony.
1. **Sprawdź wsad** wymienia, co zrobi każda pozycja, oraz ewentualne problemy; potem **Zapisz luźny mod...** tworzy mod DMM.
1. Konfiguracje dźwięku pokazuje pliki konfiguracji dźwięku gry tylko do odczytu.

> [!NOTE]
> CDMW nie dołącza kodera Wwise ani nie zmienia ustawień DMM.

> [!WARNING]
> - **Eksperymentalne:** mody audio z tego narzędzia nie były testowane w grze, poza wcześniejszymi sprawdzeniami, że głośności banków i wzmocnienie szyny banku init działają.
> - CDMW sprawdził, że odczytuje każdy plik nazw dźwięków i rozpoznaje każdą nazwę banku i zdarzenia oraz że dopasowuje 72 601 z 74 966 angielskich kwestii głosowych do klucza napisu; nie sprawdził, jak zastąpiona kwestia głosowa, strumień WwiseConsole lub zmiana miksera odtwarzają się w uruchomionej grze.
> - Pliki nazw są tylko do odczytu, ponieważ gra nie odczytuje z nich zmodyfikowanych nazw.
> - Aplikacje AI mogą odczytywać nazwy, zdarzenia, banki, szyny i kwestie głosowe przez eksperymentalne narzędzia audio.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/audio_studio/README.md)

[↑ Zawartość](#contents)

---

<a id="guide-morph-and-refit"></a>

## Morfowanie i dopasowanie

<a id="morph_refit"></a>

- Te kroki uzupełniają kroki Morfowania i dopasowania w [Edytor siatki](#mesh_editor).
- Pliki gry są tylko odczytywane.

**Użyj innego ciała**

1. Wczytaj ciało... otwiera selektor archiwum. Otwórz **Inne źródło ciała** obok Wczytaj ciało i wybierz **Mod ciała DMM...** lub **Lokalny plik .pac...**.
1. Wybierz ciało w oknie Wczytaj ciało. Ustaw Szkielet, gdy plik nie ma ścieżki postaci, a potem kliknij Wczytaj ciało. Ciało steruje tylko dopasowaniem: **Dołącz ciało** pozostaje wyłączone, więc mod nigdy go nie zawiera.

**Przenieś strój na inny szkielet**

1. Między ciałami / Przenieś strój otwiera się, gdy ciało i strój należą do różnych szkieletów. Zlicza pasujące kości i pokazuje, jak różnią się proporcje.
1. Wagi szkieletowe oferują **Hybrydowy inteligentny retargeting (zachowaj wagi stroju)** lub Pełne przeniesienie wag ciała docelowego (przylegające do skóry).
1. **Przenieś strój** rozpoczyna przenoszenie. **Odrzucaj kości, których brakuje w szkielecie ciała (zalecane)** pozostaje zaznaczone; **Dopasuj bez przenoszenia** pomija przenoszenie.
1. Dopasuj strój, a potem **Wypal**, **Zakończ edycję siatki** i **Zbuduj mod**. Zaznacz Następnie otwórz strój w „Utwórz nowy przedmiot”, z opcją Może nosić: Damiane (albo nazwa celu), aby uzyskać osobny przedmiot. Bez tego **Zbuduj mod** zastępuje własny plik stroju.

Hybrydowy inteligentny retargeting przenosi każdy wiersz wag na kości, które ma szkielet docelowy, do 6 na wierzchołek (4 na tkaninie), i nie dodaje kości do stroju.

> [!NOTE]
> Kość, której brakuje ciału, powoduje odrzucenie budowania, chyba że odznaczysz kontrolę; nieużywane sloty są wtedy wymienione i nieprzetestowane.

**Skopiuj drganie ciała i zmień, co ukrywa strój**

1. **Przenieś drgania ciała na strój**, w sekcji **Przenieś drgania ciała (eksperymentalne)** w **Zbuduj mod**, podnosi drganie stroju w stronę drgania ciała tam, gdzie strój przylega do skóry, i nigdy go nie obniża. Siła, **Maks. odległość od powierzchni** i Obszar określają zakres. **Przywróć oryginalne drganie** cofa zmianę.
1. **Użyj innego znacznika zmniejszania z gry dla tego stroju**, w sekcji **Ukrywanie ciała (znacznik zmniejszania, eksperymentalne)**, wymienia warstwy ukrywane przez wybrany znacznik. **Własna reguła (zaawansowane)** dostarcza współdzielony plik partshrinkdesc.xml i może kolidować z innymi modami; nie można jej łączyć z opcją Zachowaj warstwy pod spodem.

**Dopasuj wiele strojów**

1. **Opcje przenoszenia i budowania (eksperymentalne)** na karcie **Dopasowanie** zawierają Kolejkę wsadu. Kliknij **Dodaj strój…** dla każdego PAC stroju.
1. **Połącz w jeden pakiet DMM** zbiera stroje, które przeszły kontrolę. Kliknij **Uruchom wsad**, aby dopasować każdy z zapisanym przeniesieniem, przeniesieniem drgań i ukrywaniem ciała; **Anuluj wsad** go zatrzymuje.

- Zaliczono: żaden próbkowany punkt nie leży za skórą i nie ma ostrzeżeń dotyczących skóry.
- Zaliczono z ostrzeżeniami: uwagi dotyczące skóry albo szczelina mniejsza niż żądany odstęp.
- Wymaga ręcznej korekty: kontrola była niedostępna albo punkt leżał ponad 2 mm za skórą. **Pokaż w przeglądarce** zaznacza go.
- Niepowodzenie: nie udało się dopasować ani zbudować stroju. Pozostałe są przetwarzane dalej.

> [!WARNING]
> - **Eksperymentalne:** przeniesienia, przenoszenie drgań, ukrywanie ciała i wyniki wsadu są sprawdzane na plikach testowych i przez odczyt plików gry, a nie w grze.
> - Nieznane są: skinowanie przeniesionego stroju, ruch drgań, to, co ukrywa znacznik zmniejszania, oraz dopasowanie na ciele z DMM.
> - Zaliczono to kontrola próbkowa, a nie test kolizji.
> - Noszony zestaw obsługuje Wczytaj ciało i przeniesienie, ale nie Opcje przenoszenia i budowania.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)

[↑ Zawartość](#contents)

---

<a id="guide-blender-bridge"></a>

## Blender Bridge

<a id="blender_bridge"></a>

- **Blender Bridge** (Edytor siatki, menu Blender) łączy otwartą siatkę z Blenderem przez dołączony **CDMW Bridge** (dodatek).
- Edytujesz w Blenderze i odsyłasz wynik, a CDMW sprawdza go, zanim dotknie siatki.
- Blender nigdy nie zapisuje plików gry.

**Edytuj siatkę w Blenderze**

1. Kliknij raz **Wybierz blender.exe...** w kroku Model w „Utwórz nowy przedmiot”. Most używa zapisanego Blendera.
1. Otwórz menu Blender na górnym pasku i kliknij **Zainstaluj / zaktualizuj Bridge w Blenderze**. To instaluje rozszerzenie w twoim Blenderze i niczego więcej tam nie zmienia.
1. Kliknij **Edytuj w Blenderze**. CDMW uruchamia Blendera albo wysyła siatkę do już połączonego Blendera.
1. W Blenderze otwórz kartę CDMW na pasku bocznym. Problemy pojawiają się same pod wybraną częścią, każdy z przyciskami, które naprawiają go w jednym kroku cofania.
1. Kliknij Wyślij do CDMW.
1. Po powrocie do CDMW kliknij **Przejrzyj zwrot z Blendera**. Wyświetla dla każdej części przesunięte wierzchołki, normalne, UV0 i wagi oraz ostrzeżenia.
1. Kliknij **Zastosuj**, aby wprowadzić zgodne zmiany, w tym zmiany topologii. Aby ręcznie przypisać części, wybierz **Importuj zamiennik**. Jedno cofnięcie przywraca siatkę i tekstury. Odrzuć porzuca ją. Jeśli siatka się zmieni lub Blender wyśle kolejną wersję, ponownie sprawdź oczekującą wersję przed zastosowaniem zmian lub zaimportowaniem zamiennika.

Jeśli zmieniły się obie strony, wybierz **Zastosuj wersję z Blendera** albo **Zamiast tego zaktualizuj Blender**.

**Szybkie zastosowanie, zestawy i tekstury**

- W Blenderze ustaw Limit tekstur pod przyciskiem koła zębatego lub wybierz Zmień rozmiar tekstur... w sekcji Tekstury, w trybie obiektu. Opcja Oryginalny rozmiar przywraca zaimportowane obrazy. Edytowane obrazy są pomijane.
- Zaznacz **Szybkie zastosowanie (czyste zmiany)**, aby pominąć Przegląd dla czystych zmian o tej samej topologii. Konflikt, zmieniony kształt, aktywne **Dopasowanie**, duże przemieszczenie tkaniny, zwrócone tekstury, zmodyfikowana wypalona tekstura podglądu lub Dopasowanie z archiwum nadal otwierają Przegląd.
- Noszony zestaw otwiera się jako jeden pakiet, a stosowane są tylko elementy, które zmieniłeś.
- Menu póz w sekcji **Szkielet i wagi** w Blenderze wyświetla podgląd póz: Postój, Ręce w górze, Kucanie, Krok i Zamach bronią. Część pochodzi z klipów gry, a część to wbudowane obroty. Wysyłanie zawsze używa pozy Spoczynek.
- W Blenderze zaznacz Wysyłaj zmienione tekstury w sekcji Tekstury, zanim klikniesz Wyślij do CDMW. CDMW synchronizuje każdą teksturę z odpowiednim plikiem DDS siatki, nawet jeśli plik jest zamknięty. Przelicza metaliczność i chropowatość glTF dla map ORM, ARM, RMA i MRA. Zmiany z Edytora tekstur na połączonej siatce są wysyłane do Blendera. Przed zastosowaniem zmian sprawdź dokument, część i kanał.
- Klucz kształtu lub modyfikator sam nie trafi do CDMW. **Wypal** lub **Zastosuj** czyni go częścią siatki; Odrzuć lub Usuń go usuwa.

**Zacznij w Blenderze**

- Gdy CDMW jest otwarte lub uruchomione z panelu, kliknij Dodaj z gry... Okno pozostaje otwarte, gdy szukasz siatek, postaci, animacji i szkieletów, zaznaczasz kilka i je dodajesz. Plik > **Importuj** oferuje to samo, a przycisk folderu otwiera własne pliki .pac, .pam, .pamlod, .paa i .cdmw.
- Całe stroje zawiera zestawy pancerza i pojedyncze noszone przedmioty pod ich nazwami z gry. Strój pojawia się część po części na wspólnym szkielecie. Przedmioty, których pliki gry nie łączą jednoznacznie, są wymienione osobno.
- Kliff, Damiane i Oongka wczytują ciało i szkielet tej postaci do pracy. Części tej samej postaci korzystają z jednego szkieletu; możesz to wyłączyć przy dodawaniu.
- W tej scenie zawiera wszystkie części. Wyślij do CDMW, **Zbuduj mod**... i Plik gry... używają wybranej. Gdy dodajesz część, która już tam jest, wybierz, czy zachować swoją, zastąpić ją, czy dodać drugą kopię.
- Porównanie i dopasowanie pokazuje oryginał na Twojej edycji, przywraca go i zaznacza miejsca, w których ciało przebija przez ubranie: na czerwono tam, gdzie powoduje to Twoja edycja, na żółto tam, gdzie robią to też części z gry. Sprawdź wszystkie pozy testowe liczy punkty w każdej pozie.
- **Szkielet i wagi** kopiuje wagi z wybranej siatki lub z ciała oraz zawiera Powiąż automatycznie, Oczyść (6 kości, 4 na tkaninie) i odbicie.
- CDMW otwiera Edytor siatki, Utwórz nowy przedmiot lub Ruch i walka > Edytor klipów dla tego, co wyślesz. Gdy CDMW jest zamknięte, dodatek może uruchomić je w tle, bez okna.
- Bezpośredni eksport siatek z Przeglądarki archiwów lub Edytora siatki (GLB, FBX i OBJ) dołącza warstwowe tekstury podglądu Ver2 oraz zapasowe mapy XML, a pliki GLB (jak również pobieranie archiwów, postaci i plików lokalnych w **Blender Bridge** nawet przy wyłączonych Teksturach) osadzają pochodzenie materiału gry tylko do odczytu.
- Aby łączyć elementy pancerza z wielu pobranych obiektów CDMW w Blenderze (w tym pobierania między łączami, usunięte części, zduplikowane części Shift+D oraz kości innego szkieletu gry przy Zamianie), przesuwaj, przypisuj nadrzędność, przenoś wagi lub łącz części dawcy z siatką docelową: **Blender Bridge** zachowuje pochodzenie materiału gry dla każdego materiału podczas eksportu, pomija przy powrocie niezmodyfikowane wypalone tekstury podglądu, wyświetla ostrzeżenia o zamalowanym podglądzie przed Zastosowaniem i pozwala funkcji **Importuj zamiennik** przeszczepić shadery .pac_xml dawcy oraz okablowanie barwienia przez Istniejące materiały gry. Nieprzetestowane w grze.
- Bezpośrednie **Zbuduj mod**... i Plik gry... w sesjach rozpoczynanych w Blenderze zapisują czyste foldery modów lub pliki .pac/.pam/.pamlod/.paa przez eksporter CDMW bez modyfikowania archiwów gry .paz/.pamt, a **Zbuduj mod**... automatycznie przeszczepia jednoznaczne shadery .pac_xml dawcy 1:1, gdy to możliwe, lub ostrzega o dokończeniu przez Wyślij do CDMW. Sesje **Edytuj w Blenderze** kończy się w Edytorze siatki przez Wyślij do CDMW.

**Tkanina**

- Zmiana o tej samej topologii zachowuje powiązanie części z tkaniną, a taka część ma co najwyżej 4 wagi na wierzchołek.
- Po zmianie topologii CDMW przenosi powiązania z oryginalnej powierzchni każdego poziomu LOD.
- Jeśli nie da się tego zrobić bezpiecznie, operacja kończy się przed zmianą siatki.

- Gdy otwarte jest Dopasowanie z archiwum, **Edytuj w Blenderze** jest wyłączone: najpierw zakończ dopasowanie, a potem edytuj wynik w Blenderze.
- Noszone zestawy nie są blokowane.

> [!WARNING]
> Połączenia AI (eksperymentalne) mogą odczytywać połączenie i wysyłać te same polecenia.

- Mogą też odczytać scenę w Blenderze, dodawać części i stroje, sprawdzać dopasowanie i wracać do oryginału.
- Każda zmiana wymaga wcześniejszego potwierdzenia.

> [!NOTE]
> Nie mogą zainstalować dodatku.

> [!WARNING]
> - **Eksperymentalne:** Sprawdzone wersje to Blender 5.1.1 i 5.3.1.
> - Kontrole przeprowadzono na własnych plikach testowych CDMW, jedną w widocznym oknie, a dodatek zgłasza „untested version” dla każdej innej wersji Blendera.
> - Przetrwanie tkaniny, pozy testowe i obiegi tekstur sprawdzono offline i w Blenderze, a nie w grze.
> - Przebijanie ciała przez ubranie jest mierzone w punktach ciała, więc mała szczelina między nimi może pozostać niewidoczna.
> - Nie testowano drgań.
> - Każdy mod przetestuj w grze.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/blender_bridge/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/blender_addon/README.md)

[↑ Zawartość](#contents)

---

<a id="guide-textures"></a>

## Tekstury

<details>
<summary>Indeks dokumentacji</summary>

- [Tekstury](#workflow_overview)
- [Przewodniki narzędzi tekstur](#texture_workflow_guides)
- [Tekstury: Edytuj](#texture_editor)
- [Tekstury: Zastąp](#replace_assistant)
- [Tekstury: Pokoloruj ponownie](#texture_recolor)
- [Sprawdź i eksportuj](#compare_review)
- [Profile przepływu pracy](#workflow_profiles)
- [Zamówione zasady](#workflow_rules)
- [Dopasowane pliki](#workflow_matched_files)
- [Wyjście DDS i przygotowanie plików](#dds_output)
- [Skalowanie w górę i backendy](#upscaling_backends)
- [Profile planisty](#workflow_planner_profiles)
- [Ścieżki planisty](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

### Tekstury

**Tekstury** zachowuje te same dokumenty, warstwy, historię, zaznaczenie i powiązania z oryginalnymi DDS podczas edycji, zastępowania, zmiany kolorów i skalowania.

- **Edytuj**: dodaj obrazy lub otwórz istniejący projekt, a następnie użyj edytora warstw.
- **Wymień**: otwórz folder plików PNG/DDS edytowanych poza aplikacją, automatycznie dopasuj oryginały i zbuduj mod. **Wczytaj folder ponownie** odświeża zestaw; Usuń zaznaczone i Wyczyść wszystko zarządzają nim bez edytowania każdego pliku.
- **Pokoloruj ponownie**: dodaj folder moda lub ZIP, wybierz tekstury lub obsługiwane kolory materiałów i sprawdź szablon.
- **Zwiększ rozdzielczość**: przeskanuj skonfigurowany katalog oryginalnych DDS lub użyj bieżących zasobów, ustaw ścieżki wyjściowe, profile, reguły i silnik, a następnie sprawdź podgląd zasad.
- **Sprawdź i eksportuj**: wybierz eksport zmienionych obrazów, dopasowanie zamienników, pakiety zmiany koloru lub obrazy o zwiększonej rozdzielczości. Niejednoznaczne oryginały wymagają jawnego dopasowania.

1. Przeglądanie archiwów i podgląd zastępowania tekstur wyświetlają obsługiwane DDS na GPU.
1. Wybierz RGB, R, G, B lub A, poziom mip i opcjonalną rekonstrukcję Z normalnych; używaj Dopasuj, 100%, powiększania i przesuwania.

- Kanały ze znakiem mają czerń przy -1 i biel przy +1.

> [!NOTE]
> Nieobsługiwane dane używają podglądu obrazu.

- Płótno edycji pozostaje bez zmian.

- Zadania wsadowe przygotowują pliki i udostępniają je dopiero po sukcesie.
- Anulowanie lub błąd zachowuje poprzednie pliki wyjściowe.
- Te ścieżki eksportu nie zmieniają źródłowych modów ani archiwów gry.

<a id="texture_workflow_guides"></a>

### Przewodniki narzędzi tekstur

#### Odbuduj DDS bez skalowania

1. Ustaw **Katalog główny oryginalnych DDS**, **Katalog główny PNG**, i **Katalog główny wyjścia**. Dołączony natywny moduł pomocniczy DDS jest wybierany automatycznie.
1. Ustaw backend na **Wyłączone**.
1. Umieść edytowane pliki PNG pod **Katalog główny PNG** przy użyciu pasujących ścieżek względnych.
1. Użyj **Skanuj**, następnie **Podgląd zasad**, następnie **Zacznij**.

#### Bezpośredni test ekskluzywnej wersji NCNN

1. Skonfiguruj plik wykonywalny NCNN i folder modelu.
1. Zacznij od tylko zawartości koloru/UI/emisyjnej lub przypisz reguły dokładnej ścieżki do plików, które chcesz przetestować.
1. Użyj skromna wartość płytki, jeśli pamięć VRAM jest ograniczona. Jeśli backend zawiedzie, zmniejsz rozmiar kafelka przed zmianą modelu.
1. Sprawdź w Porównaj i dopiero potem rozwiń filtr.

#### Użyj profili dla folderu mieszanego

1. **Utwórz** lub zduplikuj profile przepływu pracy dla widocznych kolorów, map technicznych do zachowania i wszelkich specjalnych potrzeb wyjściowych DDS.
1. Dodaj zasady szerokiego świata dla wspólnych rodzin przyrostków u góry.
1. Użyj **Dopasowane pliki** aby utworzyć reguły dokładnej ścieżki dla wyjątków na dole.
1. Otwórz **Podgląd zasad** i potwierdź ostatnią kolumnę akcji przed uruchomieniem.

<a id="texture_editor"></a>

### Tekstury: Edytuj

**Tekstury > Edytuj** udostępnia warstwy, maski, zaznaczenia, blokady kanałów, pędzle, klonowanie/korektę, rozmazywanie, wyostrzanie i zmiękczanie.

- **Krycie** ogranicza pokrycie pojedynczego pociągnięcia, nawet w miejscach nakładania się odbić pędzla.
- **Przepływ** określa, ile dodaje każde odbicie pędzla.
- Lżejszy nacisk rysika daje słabsze pociągnięcie.

Gdy osobny Edytor tekstur i edytor tekstur w Edytorze siatki są otwarte jednocześnie, skróty klawiszowe i menu **Działania** działają w aktualnie używanym edytorze.

- Przełączenie do zmiany koloru lub zwiększania rozdzielczości zachowuje te same sesje, historię, oryginalne DDS i powiązania celów.

1. Użyj **Sprawdź i eksportuj** do zapisu DDS, PNG, projektu lub pakietu zamienników.

- Przekazywanie do Kreatora ikon pozostaje dostępne.
- Ograniczenia map technicznych nadal obowiązują.

<a id="replace_assistant"></a>

### Tekstury: Zastąp

1. Otwórz **Tekstury > Zastąp**.

- **Otwórz folder** zastępuje wspólne zadanie tekstur plikami PNG/DDS z folderu i jego podfolderów.
- **Wczytaj folder ponownie** ponownie odczytuje ten folder po edycji zewnętrznej; **Dodaj pliki** dodaje pliki.
- Anulowane, nieudane lub puste wczytanie folderu zachowuje bieżący zestaw.

1. Zaznacz wiersze dla **Usuń wybrane**, lub użyj **Wyczyść wszystko**.

- Pola wyboru określają zawartość eksportu.
- Zamknięcie istniejących dokumentów edytora wymaga jednego potwierdzenia; pliki źródłowe i wcześniejsze pakiety pozostają nienaruszone.

1. W sekcji **Automatyczne dopasowanie oryginałów**, wybierz **Archiwa gry** aby dopasować pliki we wczytanym archiwum, lub **Lokalny folder DDS** i **Wybierz folder...** aby dopasować pliki w folderze i podfolderach.

- Kliknij **Automatyczne dopasowanie** ponownie po dodaniu oryginałów.
- W **Zaznaczony plik** wierszu dostępne są **Wybierz lokalny DDS...** i **Wybierz DDS z archiwum...** do przypisania jednego oryginału do jednego zamiennika.

Wskaż brakujące lub niejednoznaczne oryginały, wybierz profil pakietu i utwórz nieskompresowany pakiet zamienników.

> [!NOTE]
> Importowane pliki nie otwierają się w edytorze.

**Otwórz w edytorze** otwiera świadomie wybraną teksturę, a jej bieżące zmiany pozostają dostępne podczas budowania pakietu.

<a id="texture_recolor"></a>

### Tekstury: Pokoloruj ponownie

- **Tekstury > Pokoloruj ponownie** obsługuje niespakowany folder moda lub ZIP.
- Cele pojawiają się na wspólnej liście zasobów.

1. Wybierz szablon i cele, sprawdź kolory na wspólnym płótnie i w razie potrzeby otwórz edytowalne tekstury w trybie edycji.

- Bieżące zmiany dokumentu trafiają do podglądów i eksportów zmiany koloru.
- Cele kolorów materiałów zachowują tożsamość plików towarzyszących.

1. Użyj **Sprawdź i eksportuj > Pakiet zmiany koloru** aby wybrać profile menedżera i pliki wyjściowe.

- Źródła pozostają bez zmian; nieudane zadania zachowują poprzednie wyniki.

<a id="compare_review"></a>

### Sprawdź i eksportuj

**Sprawdź i eksportuj** używa wybranych zasobów i bieżącego stanu dokumentu.

- **Edytowana tekstura**: wyeksportuj DDS lub PNG albo zapisz projekt z warstwami.
- **Dopasowania zamienników**: otwiera kartę Zastąp do importowania folderów, dopasowywania oryginałów i budowania pakietów. Niejednoznaczne dopasowania wybierz ręcznie.
- **Pakiet zmiany koloru**: wybierz profil menedżera i miejsce zapisu dla bieżącego szablonu zmiany koloru.
- **Pakiet o zwiększonej rozdzielczości**: sprawdź postęp przetwarzania wsadowego i ustawienia wyjściowe.

- Wspólne płótno oferuje widok oryginału i podzielony.

1. Wyniki eksportu pozostają dostępne po zmianie trybu; nieudane lub anulowane zadania wsadowe zachowują wcześniejsze użyteczne pliki wyjściowe.

<a id="workflow_profiles"></a>

### Profile przepływu pracy

<details>
<summary>Profile przepływu pracy</summary>

- **Profile przepływu pracy** są nazwanymi zestawami zastąpień wielokrotnego użytku.
- Są one przypisywane według uporządkowanych reguł i zastępują jedynie pola, które wypełnisz.
- Puste pola dziedziczą bieżące globalne ustawienia przepływu pracy.

#### Wybrane pola profilu

- **Nazwa**: wyświetlana nazwa używana w tabeli reguł i tabela dopasowanych plików.
- **Akcja**: wymuszanie jednego trybu działania dla pasujących plików. `Dziedzicz planer` pozwala planiście podjąć decyzję; `Skaluj, a następnie przebuduj`, `Odbuduj z PNG`, `Zachowaj oryginał`, i `Pomiń` wymuś ten wynik.
- **Format DDS / Rozmiar DDS / Mipmapy**: opcjonalne nadpisania danych wyjściowych DDS stosowane po dopasowaniu pliku.
- **Bezpośredni model NCNN / skala / płytka / dodatkowe argumenty / korekta końcowa**: opcjonalne bezpośrednie nadpisania NCNN dla poszczególnych plików. Mają one znaczenie tylko wtedy, gdy wybrany backend jest bezpośredni **Real-ESRGAN NCNN**.

#### Profile startowe

- **Kolor startowy / Albedo**: wsadowe skalowanie w górę dla widocznych tekstur w stylu kolorów.
- **Startowy — mapy normalnych**: zachowanie pierwszej linii bazowej dla map normalnych.
- **Wysokość / przemieszczenie startera**: zachowanie pierwszej linii bazowej dla skalarnych map wysokości/przemieszczeń.
- **Start Specular**: zachowanie pierwszej linii bazowej dla masek skalarnych typu specular.

- Rozruchy mają być rozsądne wartości domyślne, a nie uniwersalne „najlepsze” odpowiedzi.
- Jeśli naprawdę należy przebudować rodzinę plików lub skierować ją do NCNN, zduplikuj starter i utwórz bardziej agresywny wariant.

</details>

<a id="workflow_rules"></a>

### Zamówione zasady

<details>
<summary>Zamówione zasady</summary>

- **Zamówione zasady** są oceniane od góry do dołu z **ostatnie dopasowanie wygrywa**.
- Reguły dokładnych ścieżek i reguły glob korzystają z jednej listy.

#### Wybrane pola reguł

- **Włączone**: wyłączone reguły pozostają na liście, ale są ignorowane.
- **Dopasowanie**: `Wzorzec glob` dopasowuje nazwę bazową lub względne wzorce ścieżki; `Dokładna ścieżka` celuje w jedną dokładną ścieżkę względną.
- **Wzór**: globalna lub dokładna ścieżka względna do dopasowania.
- **Profil przepływu pracy**: przypisuje jeden z powyższych profili przepływu pracy wielokrotnego użytku.
- **Semantyczny**: opcjonalna instrukcja zastąpienie semantyczne, takie jak `normal:normal` lub `height:displacement`.
- **Profil planisty**: opcjonalne zastąpienie profilu przetwarzania, które zmienia założenia planisty, takie jak preferowana kompresja, przestrzeń kolorów i zachowanie zachowania. Zobacz [Profile planisty](#workflow_planner_profiles).
- **Przestrzeń kolorów**: opcjonalne zastąpienie przestrzeni kolorów na poziomie reguły.
- **Polityka alfa**: opcjonalne zastąpienie obsługi alfa na poziomie reguły.
- **Ścieżka Planisty**: opcjonalne zastąpienie ścieżki, które informuje planistę, którą trasę pośrednią wybrać. Zobacz [Ścieżki planisty](#workflow_planner_paths).

#### Notatki autorskie

- Umieść ogólne reguły rodzinne na górze, a jednorazowe poprawki dokładnej ścieżki na dole.
- Otwórz [Dopasowane pliki](#workflow_matched_files) tabela, jeśli chcesz szybko zamienić wybrane wiersze w reguły przypisywania dokładnej ścieżki.
- Jeśli nie masz pewności, sprawdź wynik w **Podgląd zasad** przed uruchomieniem **Zacznij**.

</details>

<a id="workflow_matched_files"></a>

### Dopasowane pliki

<details>
<summary>Dopasowane pliki</summary>

**Dopasowane pliki** to tabela na żywo dla bieżącego zestawu dopasowań przepływu pracy: Pliki DDS w ramach **Katalog główny oryginalnych DDS** które również pasują do bieżącego filtra folderu/pliku.

#### Kolumny

- **Ścieżka**: ścieżka względna wewnątrz bieżącego oryginalnego katalogu głównego DDS.
- **Semantyczny**: bieżąca wywnioskowana lub zastąpiona semantyka typ/podtyp.
- **Reguła**: ostatnia pasująca uporządkowana reguła.
- **Przepływ pracy**: przypisany profil przepływu pracy, jeśli istnieje.
- **Wyjście DDS**: efektywne podsumowanie zastąpienia danych wyjściowych DDS.
- **NCNN**: efektywne podsumowanie bezpośrednie-NCNN dla tego pliku.
- **Akcja**: ostateczne zaplanowane działanie po połączeniu planisty, reguły, profilu, backendu i logiki bezpieczeństwa.

- **Przypisz profil** tworzy nowe reguły dokładnej ścieżki dla wybranych wierszy.
- Ponieważ w uporządkowanych regułach obowiązuje ostatnia pasująca reguła, te jednorazowe reguły przypisania są dołączane na końcu bieżącej listy reguł.

</details>

<a id="dds_output"></a>

### Wyjście DDS i przygotowanie plików

<details>
<summary>Wyjście DDS i przygotowanie plików</summary>

> **ℹ️ Informacje**
>
> **Wyjście DDS** definiuje globalne domyślne ustawienia przebudowy dla plików, które nie otrzymują nadpisania profilu przepływu pracy.

- **Sformatuj**: dopasuj oryginalny DDS lub wymuś jeden obsługiwany natywny format DDS.
- **Rozmiar**: przebudowa do rozmiaru PNG, oryginalnego rozmiaru DDS lub rozmiaru niestandardowego.
- **Mipmapy**: zachowaj oryginalną liczbę, wygeneruj pełny łańcuch, użyj pojedynczego mipa lub wymuś niestandardową liczbę.
- **Testowanie DDS**: po włączeniu opcji z modułem skalowania w górę aplikacja najpierw konwertuje dopasowane pliki DDS do tymczasowego katalogu głównego PNG przed uruchomieniem backendu.

- Profile przepływu pracy mogą je zastąpić dla każdego pliku.
- Dlatego też wyjście DDS należy traktować jako globalną warstwę domyślną, a nie zawsze wynik końcowy.

</details>

<a id="upscaling_backends"></a>

### Skalowanie w górę i backendy

<details>
<summary>Skalowanie w górę i backendy</summary>

Aplikacja obsługuje trzy tryby wysokiego poziomu w **Skalowanie**.

- **Wyłączone**: brak ekskluzywnego zaplecza. W toku pracy nadal można odbudować DDS z istniejących danych wejściowych PNG.
- **Real-ESRGAN NCNN**: bezpośredni backend w aplikacji z modelem globalnym, skalą, kafelkami, dodatkowymi argumentami, zachowaniem ponawiania/awaryjnym i opcjonalną korektą po zakończeniu.
- **chaiNNer**: zewnętrzny backend oparty na łańcuchu. Łańcuch pozostaje źródłem prawdy o tym, co faktycznie się dzieje.

#### Ważne uwagi

- Zastąpienia dla poszczególnych plików bezpośrednio w NCNN mają zastosowanie tylko wtedy, gdy wybrany backend jest bezpośredni **Real-ESRGAN NCNN**.
- Automatyczne reguły tekstur i zachowanie planisty nadal mają znaczenie nawet wtedy, gdy włączony jest ekskluzywny backend.
- **Podsumowanie przebiegu** to widok wstępny tylko do odczytu dla bieżących źródeł, zaplecza, ustawień tekstur i zachowań eksportowych.
- **Podgląd zasad** jest widokiem planu poszczególnych plików dla bieżącego zestawu dopasowań przepływu pracy.

</details>

<a id="workflow_planner_profiles"></a>

### Profile planisty

<details>
<summary>Profile planisty</summary>

- **Profil planisty** to profil przetwarzania niskiego poziomu używany przez planistę.
- Wpływa na preferowany format tekstury, przestrzeń kolorów, zasady alfa, wskazówki dotyczące mipów, dozwolone rodzaje ścieżek i zachowanie polegające na zachowaniu.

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

### Ścieżki planisty

<details>
<summary>Ścieżki planisty</summary>

**Ścieżka Planisty** wybiera trasę pośrednią, którą powinien preferować planista dla dopasowanego pliku.

- `visible_color_png_path`: Ścieżka PNG kolorów widocznych: ogólne 8-bitowe obrazy pośrednie dla tekstur kolorowych.
- `technical_preserve_path`: Techniczna ścieżka zachowania: pozostawia oryginalny DDS bez zmian, ponieważ bieżący proces nie jest uznany za wiarygodny dla tej tekstury.
- `technical_high_precision_path`: Techniczna ścieżka wysokiej precyzji: używa pośrednich PNG o dużej głębi bitowej dla odpowiednich skalarnych tekstur technicznych zamiast ogólnej ścieżki kolorów widocznych.

#### Zachowanie backendu

- **Wyłączony backend**: ścieżka w widocznym kolorze jest odtwarzana z bieżących danych wejściowych PNG. Ścieżkę o wysokiej precyzji można odbudować na podstawie prawidłowych danych PNG o dużej głębi bitowej, jeśli są obecne.
- **Bezpośredni Real-ESRGAN NCNN**: obsługiwana jest ścieżka kolorów widocznych. Techniczna ścieżka o wysokiej precyzji nie jest obsługiwana w bieżącej transzy, więc w przypadku wybrania tej ścieżki wygrywa zachowanie zachowania.
- **chaiNNer**: w bieżącej transzy zaufana jest tylko ścieżka z widocznymi kolorami. Zachowanie techniczne/ścieżki o wysokiej precyzji pozostają najpierw zachowane.

1. Używaj ostrożnie zastąpień ścieżki planisty.

- Wymuszanie tekstur technicznych `visible_color_png_path` jest celowo traktowany jako wybór o większym ryzyku.

</details>

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

[↑ Zawartość](#contents)

---

<a id="guide-mod-management"></a>

## Zarządzanie modami

<details>
<summary>Indeks dokumentacji</summary>

- [Zarządzanie modami](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Pakowanie modów i zapis wyników](#mod_packaging)

</details>

<a id="mod_management"></a>

### Zarządzanie modami

Zarządzanie modami ma cztery karty: **Pakiety przedmiotów** wysyła pakiety przedmiotów CDMW do DMM, **Zamontowane w DMM** sprawdza, co DMM aktualnie montuje dla gry, a **Inspektor konfliktów** i **Zgodność z aktualizacją** sprawdzają cały zestaw modów (zobacz [Projekty i konflikty](#projects_conflicts)).

#### Pakiety przedmiotów

- DMM (Definitive Mod Manager) ładuje przedmioty CDMW do gry.
- Pakiety przedmiotów przechowują listę pakietów .cdmw i wysyłają je do DMM jako jeden mod.

1. W karcie Pakiety przedmiotów wybierz Dodaj pakiety przedmiotów i wskaż pliki .cdmw.
1. Zaznacz pakiety do wysłania albo nie zaznaczaj żadnego, aby wysłać wszystkie, i wybierz **Wyślij do DMM**. Za pierwszym razem wybierz folder DMM, ten z plikiem DMM.exe, jeśli CDMW go nie znajdzie.
1. W DMM włącz mod o nazwie CDMW items, kliknij Mount i uruchom grę z DMM.

- Pakiety zapisane przed wprowadzeniem rozszerzenia .cdmw mają rozszerzenie .cditem.
- Nadal się wczytują i nie wymagają konwersji.

- Ponowne wysłanie zastępuje CDMW items.

1. Trzymaj wszystkie przedmioty CDMW w tym jednym modzie: mod DMM zawiera pełne tabele przedmiotów i sklepów, więc dwa takie mody zastępują sobie nawzajem przedmioty.

- Każdy przedmiot zachowuje swój identyfikator między wysłaniami, dzięki czemu zapisy gry ponownie odnajdują swoje przedmioty.
- CDMW zapisuje identyfikatory we własnym folderze, osobno dla każdego folderu gry, i niczego nie zapisuje w folderze gry.

**Wyślij do DMM** przenosi identyfikatory przedmiotów ze starego folderu `.cdmw` w katalogu gry przy następnym wysłaniu i pozostawia stary zapis w całości.

Po aktualizacji gry wyślij przedmioty ponownie.

> [!NOTE]
> Pakiet odrzucony z powodu niezgodnej zależności gry trzeba najpierw zaktualizować w Tworzeniu nowego przedmiotu.

Mod DMM, który zastępuje tabele przedmiotów lub sklepów, może ukryć przedmioty CDMW.

#### Zamontowane w DMM (eksperymentalne)

> [!NOTE]
> **Zamontowane w DMM** odczytuje listę montowania DMM i sprawdza w trybie tylko do odczytu włączone mody w DMM, pokazując, które mody zastępują lub dodają poszczególne pliki oraz gdzie wiele włączonych modów dotyczy tej samej ścieżki.

- Wybierz mod po lewej, aby zobaczyć jego aktywne pliki oraz pliki nadpisane przez mod o wyższym priorytecie, albo pozostań przy Wszystkie zamontowane mody, aby widzieć jeden aktywny wiersz na ścieżkę.
- Nakładania używają bursztynowego tekstu statusu oraz dolnego paska szczegółów pokazującego aktywnego zwycięzcę i nadpisane mody; pliki scalone przez DMM pozostają oznaczone jako scalone.
- Banery informacyjne ostrzegają, gdy montowanie DMM jest nieaktualne lub niezgodne z włączonymi modami.
- Otwieraj bezpiecznie zamontowane lub nadpisane siatki i tekstury DDS w edytorach, filtruj Przeglądaj archiwa, otwieraj folder moda lub wybierz Kopiuj raport nakładań.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

- Konwersja modów między menedżerami modów nie jest już dostępna.
- Od aktualizacji DLC z października 2026 CDMW zapisuje mody tylko dla DMM (Definitive Mod Manager), a nowe przedmioty także jako pakiety .cdmw.

<a id="mod_packaging"></a>

### Pakowanie modów i zapis wyników

- **Zbuduj mod** zapisuje pakiety luźnych plików dla DMM (Definitive Mod Manager).
- Po aktualizacji DLC z października 2026 inne menedżery modów nie są obsługiwane.

Aplikacja oddziela normalne wyniki przepływu pracy i opakowania gotowe do modów, dzięki czemu można przeglądać wyniki przed umieszczeniem ich w menedżerze modów.

- **Katalog główny wyjścia** to normalny folder wyników DDS dla przepływu pracy z teksturą.
- **Eksport gotowy do użycia w modzie** zapisuje luźne drzewo z prefiksem pakietu za pomocą `manifest.json` oraz opcjonalne metadane menedżera, gdy włączony jest ten tryb eksportu.
- **Docelowe menedżery modów**: pakiety są zapisywane dla DMM. Pakiety siatek, tekstur i nowych przedmiotów mają różne struktury oraz ograniczenia zgodności. Zachowaj wygenerowaną strukturę folderów i pliki opisowe; nie przenoś reguł metadanych z innego procesu.
- **Zamiennik tekstur** jest zazwyczaj najczystszą ścieżką do jednorazowego wyjścia tekstury gotowej jako mod, ponieważ zaczyna się od edytowanego pliku i dopasowanego do niego oryginału.
- CDMW eksportuje mody dla DMM. Aby cofnąć zmiany starszej wersji CDMW, użyj **Przywróć kopię zapasową...** lub **Usuń to, co zainstalował starszy CDMW...** w narzędziu Przeglądaj archiwa.

Zalecana praktyka: wbuduj w folder z recenzjami, sprawdź w Compare lub zewnętrznej przeglądarce, a następnie skopiuj lub wskaż swojemu menedżerowi modów ostateczny folder z gotowymi modami.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Zawartość](#contents)

---

<a id="guide-projects-and-conflicts"></a>

## Projekty i konflikty

<a id="projects_conflicts"></a>

- **Szkice i mody** (Tworzenie) zawierają przestrzenie robocze projektów, a **Zarządzanie modami** (Narzędzia) ma karty **Inspektor konfliktów** i **Zgodność z aktualizacją**.
- Projekt (.cdmwproj) zbiera zmiany z kilku narzędzi i buduje je jako jeden mod DMM.
- Pliki gry i ustawienia DMM są tylko odczytywane.

**Zbuduj projekt**

1. W Przestrzeni roboczej projektu (.cdmwproj, eksperymentalne) kliknij Nowy... i wybierz pusty folder. Aby później wrócić do projektu, wybierz go w polu projektu.
1. Kliknij **Dodaj przepis...** lub **Dodaj folder moda...**, aby wprowadzić pliki. Zaznacz na liście szkice, zbudowane mody lub pakiety przedmiotów i kliknij **Dowiąż zaznaczone prace** (zostają tam, gdzie są) albo **Przejmij zaznaczone prace** (ich pliki są kopiowane do projektu).
1. **Dodaj do aktywnego projektu (.cdmwproj, eksperymentalne)** w Mikserze szyn i Zamianie wsadowej dodaje ich zmiany jako jeden składnik. Aktywny projekt to ten ostatnio tutaj otwarty; ponowne dodanie pod tą samą nazwą go zastępuje.
1. Odznacz komponent w kolumnie Uwzględniony, aby go pominąć, przesuń go przyciskami Wcześniej lub Później i zachowaj zestaw przez **Zapisz preset...**
1. Kliknij **Sprawdź budowanie**. Nic nie zapisuje. Tabele i pliki tekstowe zmieniane przez dwa komponenty są scalane rekord po rekordzie; każdy inny plik, który zapisują inaczej, blokuje budowanie, dopóki nie odznaczysz jednego z nich albo nie wybierzesz konfliktu w tabeli Zwycięzcy priorytetów i nie klikniesz Wybierz zwycięzcę priorytetu... (Wyczyść zwycięzcę usuwa nadpisanie).
1. Kliknij **Zbuduj mod zbiorczy...** i wybierz folder albo najpierw zaznacz **Wyślij do DMM**. Włącz mod w DMM i zamontuj go. **Eksportuj .cdmwproj.zip...** udostępnia projekt bez plików gry i ścieżek z twojego komputera; **Importuj .cdmwproj.zip...** wczytuje taki plik. Zapisz wynik oddzielnie od projektu i jego plików źródłowych.

**Zobacz, kto wygrywa każdy plik**

1. Otwórz Zarządzanie modami > **Inspektor konfliktów** i kliknij **Skanuj zestaw modów**.
1. Każdy wiersz to plik zapisywany przez dwa lub więcej modów: Plik gry, Wynik konfliktu (Przesłonięty, Identyczne kopie, Scalone przez DMM, Błąd pokrewnego moda), Używany mod i Rozstrzyga. Manifest DMM oznacza, że zwycięzcę wskazuje montowanie; Przewidywane na podstawie kolejności DMM oznacza, że wygrywa późniejszy mod.
1. Zaznacz **Uwzględnij wyłączone mody** lub Głębokie skanowanie wszystkich, aby zobaczyć więcej. Wybierz wiersz, aby zobaczyć szczegóły; Otwórz przenosi wynik do Łączenia, Edytora siatek lub scalenia receptur tabel w nowy mod.
1. Kliknij **Próbne uruchomienie w Inspektorze konfliktów** w Szkicach i modach, aby dodać planowany mod projektu jako ostatni mod przed jego wysłaniem. **Kopiuj kroki DMM** wymienia, co zmienić w DMM; **Eksportuj raport...** zapisuje raport z zastąpionymi ścieżkami.

**Sprawdź mody względem kompilacji gry**

1. Otwórz Zarządzanie modami > **Zgodność z aktualizacją** i kliknij **Audytuj zestaw modów**. Każdy projekt i mod DMM otrzymuje poziom: Zweryfikowany i zgodny, Do automatycznego dostosowania, Nieaktualny / do sprawdzenia, Niezgodny lub Niezweryfikowany zewnętrzny.
1. Mod, którego nie zapisał CDMW, jest zawsze Niezweryfikowany zewnętrzny. Pokazuje uwagi oznaczone jako heurystyki, nie można go zaznaczyć i nigdy nie jest zmieniany.
1. Zaznacz wpisy utworzone przez CDMW ze statusem „Do automatycznego dostosowania” i kliknij „**Podgląd dostosowania**”. Sprawdź zmiany i usuwane elementy, zanim klikniesz „**Zastosuj dostosowanie**”. Jeśli gra, projekt lub mod uległy zmianie, ponownie wyświetl podgląd. Projekty z odroczonymi pakietami przedmiotów buduj w sekcji „**Szkice i mody**”.

> [!WARNING]
> - **Eksperymentalne:** projekty, **Inspektor konfliktów** i **Zgodność z aktualizacją** zostały sprawdzone tylko offline, na plikach testowych i wymyślonych folderach DMM.
> - Nie testowano: czy DMM montuje mod zbiorczy, czy gra odczytuje luźne tabele i inne zawarte w nim pliki, który mod wygrywa w uruchomionej grze (zwycięzcę odczytuje się z plików DMM lub przewiduje z jego kolejności) oraz co prawdziwa aktualizacja gry robi z modem.
> - Aplikacje AI mogą odczytać wszystkie trzy przez eksperymentalne narzędzia, które niczego nie zmieniają.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/saved_work/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/tools/README.md)

[↑ Zawartość](#contents)

---

<a id="guide-independent-item-packages"></a>

## Niezależne przedmioty

1. Nazwa i opis widoczne dla gracza określają to, co zobaczy.

- Automatyczne identyfikatory techniczne unikają znanych kolizji; Instrukcja to opcja zaawansowana.
- Zmiana nazwy folderu moda zmienia metadane pakietu, a nie tożsamość przedmiotu.
- Aktualizacja istniejącego niezależnego pakietu wymaga jawnego zachowania tożsamości wybranego pakietu.

- Po zaznaczeniu opcji „**Dodaj do istniejącego moda**” wybierz folder konkretnego moda.
- CDMW osobno zapamiętuje folder nadrzędny dla danych wyjściowych.

1. Przed eksportem sprawdź dołączone przedmioty i pliki.

- Osobno potwierdź zastąpienie istniejącego pliku ZIP.

- Pakiet przedmiotu · .cdmw zapisuje przenośny pakiet zachowujący tożsamość przedmiotu.

1. Dodaj go na stronie Mody w Zarządzaniu modami i wybierz **Wyślij do DMM**; DMM wczyta go do gry.

#### Referencje

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
- [INDEPENDENT_TEXTURES.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/INDEPENDENT_TEXTURES.md)

[↑ Zawartość](#contents)

---

<a id="guide-translations-and-text-search"></a>

## Tłumaczenia / Wyszukiwanie tekstowe

<details>
<summary>Indeks dokumentacji</summary>

- [Tłumaczenia](#translation_studio)
- [Wyszukiwanie tekstowe](#text_search)

</details>

<a id="translation_studio"></a>

### Tłumaczenia

- **Tłumaczenia** to obszar roboczy tekstu gry dla przeszukiwalnego `.paloc` tabele.
- Utrzymuje jeden język roboczy i jeden opcjonalny język referencyjny w widoku, podczas gdy edycje pozostają oddzielne do momentu eksportu.

1. Otwórz istniejące pliki .paloc bez instalacji gry lub użyj skonfigurowanego folderu gry, aby wczytać bieżące tabele językowe.

- Eksport zachowuje oryginalną ścieżkę każdej tabeli w archiwum, a w razie błędu pozostawia istniejący pakiet.

- Wybierz język i opcjonalne odniesienia, załaduj je, a następnie wyszukaj klucze i tekst lub filtruj według grupy.
- Kliknij dwukrotnie kolumnę Tekst, aby edytować. Podświetlanie, podpowiedzi tekstowe, **Przywróć linię**, **Tylko edytowane**, i **Zresetuj wszystko** aby zachować jednoznaczny zestaw zmian.
- Opcjonalne tłumaczenie AI typu „przynieś własny klucz” jest dostępne w ramach własnych ustawień; zwykła edycja ręczna nie wymaga tego.
- Eksport tworzy mod dla edytowanego języka. Jeśli inny folder ma już tę nazwę, wybierz nową. Gdy CDMW rozpozna wcześniejsze tłumaczenie dla tego samego języka, możesz potwierdzić jego zastąpienie i zachować poprzedni folder jako kopię zapasową.

<a id="text_search"></a>

### Wyszukiwanie tekstowe

**Wyszukiwanie tekstowe** służy do wyszukiwania w archiwach lub luźnych plikach wśród zasobów tekstowych, takich jak `.xml`, `.json`, `.cfg`, `.lua`i podobne formaty.

- Wyszukiwanie z podglądem i kontekstem dopasowania kolorem składni.
- Praca z danymi archiwum lub luźnymi folderami.
- W polu Filtr ścieżki zwykły tekst pasuje w dowolnym miejscu ścieżki. Z \* lub ? jako symbolami wieloznacznymi \*.xml pasuje do nazw plików, a object/\* do tego folderu na dowolnej głębokości.
- Gdy Wyrażenie regularne jest włączone, ^ i $ oznaczają początek i koniec każdego wiersza.
- Eksportuj dopasowane wyniki, zachowując strukturę folderów.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/text_search/README.md)

[↑ Zawartość](#contents)

---

<a id="guide-formats-and-research"></a>

## Eksplorator formatów / Badania

<details>
<summary>Indeks dokumentacji</summary>

- [Eksplorator formatów](#format_explorer)
- [Badania](#research)

</details>

<a id="format_explorer"></a>

### Eksplorator formatów

**Eksplorator formatów** odpowiada na pytanie, czym jest format gry, w jakim stopniu bieżąca kompilacja może go odczytać lub zapisać oraz które narzędzie Workbencha posiada obsługiwaną ścieżkę edycji.

- Przeszukaj lub filtruj według rozszerzenia i obszaru lub wyświetl tylko formaty, które są obecnie edytowalne.
- Wybierz wiersz, aby odczytać jego dowody i pozostałe ograniczenia zamiast traktować kolor statusu jako dowód.
- Narzędzie łączy trasę bezpośrednio z obszarem roboczym, do którego należy. Dane pochodzą z tego samego manifestu możliwości, co raport dekodowania projektu, więc obie powierzchnie współdzielą jedno źródło prawdy.

<a id="research"></a>

### Badania

Badanie zasobów analizuje tekstury z bieżącego widoku Przeglądarki archiwów: jak grupują się w zestawy, jakiego typu jest każda tekstura, co na nie wskazuje i jak przebudowane tekstury wypadają na tle oryginałów.

> [!NOTE]
> Tylko odczytuje archiwa i nie zmienia plików gry.

1. Wczytaj archiwa w Przeglądarce archiwów i przefiltruj ją do plików, które chcesz zbadać.
1. Otwórz Badanie zasobów w Narzędziach i kliknij **Odśwież badania**. Zestawy tekstur, Przegląd klasyfikacji, Mapa cieplna i Analiza tekstury pokazują tę migawkę do następnego odświeżenia; Referencje wyszukują w bieżącym archiwum, a Ograniczenia interfejsu użytkownika mają własne skanowanie.
1. Wybierz stronę w rzędzie kart. Na większości stron panel Pliki archiwum po prawej pokazuje te same pliki; zaznacz jeden, aby zobaczyć podgląd. Przegląd klasyfikacji i Analiza tekstury pokazują tam zamiast tego własne szczegóły.

| Strona | Co pokazuje | Co zrobić |
| --- | --- | --- |
| Zestawy tekstur | Powiązane tekstury pogrupowane w zestawy oraz typ nadany każdej teksturze. | Zaznacz zestaw i kliknij **Wyodrębnij wybrany zestaw**, aby wyodrębnić razem jego tekstury i pliki towarzyszące. |
| Przegląd klasyfikacji | Tekstury, których nie udało się pewnie sklasyfikować, z podglądem i uzasadnieniem każdej sugestii. | Wybierz etykietę. W sekcji Zapisz dla wybierz ten plik, nieznane pliki tej rodziny albo nieznane pliki wybranych rodzin. Usuń z ponownie kasuje zapisane etykiety. |
| Referencje | Materiały, pliki towarzyszące i pliki XML wskazujące na teksturę albo tekstury używane przez materiał. | Kliknij **Znajdź odniesienia** w Plikach archiwum lub kliknij dwukrotnie plik. Możesz też wpisać ścieżkę w archiwum i kliknąć Rozwiąż. |
| Ograniczenia interfejsu użytkownika | Tekstury interfejsu, których rozmiar na ekranie ustala pole GetRect w XML interfejsu gry. | Kliknij **Skanuj odniesienia do prostokąta interfejsu użytkownika**. Samo przeskalowanie takiej tekstury nie powiększy jej w grze. |
| Mapa cieplna | Gdzie skupiają się tekstury, w rankingu według obszaru systemu, folderu i pakietu. | Najedź na wiersz, aby zobaczyć przykładowe ścieżki. |
| Analiza tekstury | Łańcuchy mipmap, mapy normalnych i budżet pamięci przebudowanych tekstur w porównaniu z oryginałami. | W Teksturach ustaw oba foldery DDS, z oryginałami i z przebudowanymi teksturami, a potem odśwież. Zaznacz wiersz, aby zobaczyć szczegóły, albo wyeksportuj raport jako CSV lub JSON. |
| Notatki | Twoje notatki i tagi do plików archiwum, wyników Wyszukiwania tekstowego lub porównywanych plików. | Wybierz cel, napisz notatkę i kliknij **Zapisz notatkę**. Notatki są zapisywane obok pliku EXE. |

- Zapisane etykiety zostają na tym komputerze.
- Kolejne skany i zasady tekstur używane przy budowaniu korzystają z nich ponownie.

> [!WARNING]
> - Typy tekstur i odniesienia wynikają z nazw plików, ścieżek i plików towarzyszących.
> - Traktuj je jako wskazówki do sprawdzenia, a nie dowód, jak gra używa tekstury.

#### Referencje

- [crimson-desert-research.md](https://github.com/Ratty123/CDMW-Full/blob/main/docs/crimson-desert-research.md)
- [archive_content_capabilities.v1.json](https://github.com/Ratty123/CDMW-Full/blob/main/schemas/archive_content_capabilities.v1.json)

[↑ Zawartość](#contents)

---

<a id="guide-settings-and-profiles"></a>

## Profil i ustawienia

<details>
<summary>Indeks dokumentacji</summary>

- [Profil i ustawienia](#profile_settings)
- [Okno i układ](#window_layout)
- [Ustawienia, pliki i zależności](#settings_files)

</details>

<a id="profile_settings"></a>

### Profil i ustawienia

- **Ustawienia / Ogólne > Eksportuj profil...** zapisuje zarówno konfigurację przepływu pracy, jak i pełną migawkę ustawień.
- Bieżące profile obejmują ścieżki, reguły/profile przepływu pracy, metadane pakietu modów, bieżące elementy sterujące narzędzia Przeglądarka archiwów, wygląd, język, przywracanie po uruchomieniu, wydajność, preferencje pamięci podręcznej archiwum/indeksowania, elementy sterujące grafiką podglądu 3D, opcje zastępowania tekstur, preferencje pędzli/narzędzi Edytora tekstur, monity dotyczące bezpieczeństwa i zapisaną geometrię okna.

- Profil aplikacji to jedna migawka całej aplikacji, a nie oddzielny profil na każdą kartę. Zawiera preferencje poszczególnych narzędzi i odłączony układ okien w jednym pliku profilu.
- **Importuj profil** najpierw przywraca konfigurację przepływu pracy, a następnie ponownie ładuje zapisane ustawienia aplikacji do aktywnych elementów sterujących **Ustawienia**, Zamiennik tekstur i Edytor tekstur.
- **Import** odrzuca plik, który nie zawiera pól konfiguracyjnych ani migawki ustawień, zamiast go zaakceptować i po cichu zresetować konfigurację do ustawień domyślnych. Profil, którego migawka ustawień jest pusta, pozostawia zapisane ustawienia w spokoju, zamiast je usuwać.
- Profile nie zapisują otwartych archiwów, aktywnych dokumentów ani sesji projektów w poszczególnych zakładkach.
- **Eksportuj diagnostykę** zawiera ten sam ładunek profilu oraz logi, podsumowania pamięci podręcznej, analizę łańcucha, kontekst awarii, jeśli jest dostępny, podsumowanie problemu gotowe do wklejenia, plik README, licencję i uwagi stron trzecich. Raporty pozostają lokalne, dopóki ich nie wyeksportujesz i nie udostępnisz.

**Ustawienia** mają te strony na liście po lewej: **Konfiguracja**, **Ogólne**, **Ścieżki**, **Wydajność**, **Wygląd**, **Skróty**, i **Połączenia AI**.

- **Ustawienia / Konfiguracja** zawiera inicjalizację obszaru roboczego, wykrywanie narzędzi zewnętrznych oraz stan pomocników tworzenia zasobów.
- **Ustawienia / Ogólne** łączy automatyczne ładowanie archiwów, preferencje pamięci podręcznej, przywracanie ostatniej karty, potwierdzenia czyszczenia, kontekst diagnostyczny, szczegółowe dzienniki narzędzia Przeglądarka archiwów oraz bezpośredni import i eksport profili. Po uruchomieniu filtry archiwum są neutralne.
- **Ustawienia / Ścieżki** zawiera foldery główne przepływów pracy, lokalizacje archiwów, foldery główne gry lub pakietów, foldery wyodrębniania oraz opcję Mody zamontowane w DMM (eksperymentalne).
- **Ustawienia / Wydajność** kontroluje wstępne ustawienia obciążenia, grupowanie list archiwów/natywne użycie pomocy, opcjonalne indeksowanie plików powiązanych DDS, buforowanie podglądu i buforowanie pakietów podglądu.
- **Ustawienia / Wygląd** kontroluje wspólny motyw, zapamiętywanie rozmiarów paneli, wszystkie 13 wbudowanych języków aplikacji oraz zaimportowane własne pliki językowe, czcionki, gęstość, kolory logu, kolory podglądu i domyślne ustawienia grafiki 3D. Czcionki interfejsu, list i logu przyjmują od 6 do 16 pt. **Ustawienia podglądu...** otwiera istniejące pełne okno ustawień podglądu i używa tych samych aktywnych elementów sterujących oraz zapisanych wartości.
- **Ustawienia / Skróty** pokazuje klawisze wszystkich poleceń we wszystkich narzędziach, także w Edytorze siatki i Edytorze tekstur, w tabeli z poleceniem, jego klawiszami, miejscem działania i tym, z czym koliduje. Grupuj według obszaru, sortuj według dowolnej kolumny, wyszukuj albo pokazuj tylko konflikty lub zmienione klawisze. Kliknij dwukrotnie klawisz i naciśnij nowy, aby od razu go zmienić; Zmień... ustawia też drugi klawisz. Przywróć domyślne przywraca jedno polecenie, a Przywróć wszystkie domyślne przywraca wszystkie. Tutaj pojawiają się także klawisze ustawione w oknach skrótów Edytora siatki lub Edytora tekstur.
- **Ustawienia / Połączenia AI** pozwala aplikacjom AI na tym komputerze, takim jak Claude Code, Claude Desktop i Codex CLI, korzystać z narzędzi CDMW, gdy CDMW jest otwarty. Funkcja jest eksperymentalna i domyślnie wyłączona. [Połączenia AI (MCP)](#ai_connections) wyjaśnia, co działa, jak połączyć aplikację AI i co może ona robić bez pytania.

- Eksport języka zapisuje plik JSON z angielskimi kluczami i przetłumaczonymi wartościami.

1. Zachowaj klucze bez zmian, edytuj tylko wartości, a następnie zaimportuj plik z **Ustawienia** / Wygląd.

<a id="window_layout"></a>

### Okno i układ

- CDMW używa Kompaktowego obszaru roboczego.
- Klasyczny obszar roboczy został wycofany; zapisany wybór Klasyczny otwiera Kompaktowy obszar roboczy.

W układzie „Kompaktowy” wybierz Discord nad pozycją „Pomoc” na pasku bocznym, aby otworzyć zaproszenie do społeczności w domyślnej przeglądarce.

<a id="settings_files"></a>

### Ustawienia, pliki i zależności

Aplikacja przechowuje swoje ustawienia lokalne i pamięć podręczną archiwum obok pliku wykonywalnego lub źródła lokalnego.

- Przenośny plik wykonywalny dla systemu Windows nosi nazwę CDMW.exe.
- Wersję można sprawdzić w oknie O programie lub we właściwościach pliku w systemie Windows; plik ustawień nadal nosi nazwę CrimsonDesertModWorkbench.cfg.

- Użyj folderu CDMW z prawem zapisu.
- Pliki tymczasowe trafiają do folderu `workspace/temp` w tym katalogu.
- Pozostałości po awarii są tam usuwane po jednym dniu.
- Ścieżka do Blendera, folder rigów i opcje podglądu narzędzia Utwórz nowy przedmiot są jednorazowo kopiowane z rejestru Windows do pliku ustawień.

- **Plik konfiguracyjny**: `CrimsonDesertModWorkbench.cfg`
- **Pamięć podręczna archiwum**: `workspace/cache`
- **README**: `README.md`
- **Licencja**: `LICENSE`
- **Uwagi od osób trzecich**: `THIRD_PARTY_NOTICES.md`

#### Wymagania zewnętrzne

- Dołączony cd-texture-dx.exe jest wymagany do konwersji DDS na PNG, porównywania podglądów, odbudowy DDS i zastępczego podglądu obrazu. Obsługiwane podglądy GPU czytają DDS bezpośrednio.
- **Real-ESRGAN NCNN** i **chaiNNer** są opcjonalnymi backendami.
- CDMW korzysta z zainstalowanego przez Ciebie komponentu **OpenImageIO** dla formatów, które go wymagają, na przykład EXR, PTX/Ptex i warstwowego PSD. Jeśli go brakuje, komunikat dla pliku wyjaśnia konfigurację.

#### Referencje

- [Projekt Microsoft DirectXTex](https://github.com/microsoft/DirectXTex)
- [strona pobierania chaiNNer](https://chainner.app/download/)
- [Prawdziwy-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Rozpakowywanie Crimson Desert](https://www.nexusmods.com/crimsondesert/mods/62)

[↑ Zawartość](#contents)

---

<a id="guide-ai-connections"></a>

## Połączenia AI (MCP)

<a id="ai_connections"></a>

- Połączenia AI pozwalają aplikacji AI na tym komputerze korzystać z CDMW przez MCP (Model Context Protocol), powszechny sposób, w jaki aplikacje AI wywołują narzędzia innego programu.
- Aplikacja AI może przeszukiwać archiwa gry, czytać pliki i pracować w narzędziach CDMW za pomocą liczb, tak jak ty zrobiłbyś to ręcznie, a CDMW pyta cię, zanim cokolwiek się zmieni.
- Połączenia AI pojawiły się w wersji 0.12.0-alpha.6.

> [!WARNING]
> Są eksperymentalne i domyślnie wyłączone.

> [!WARNING]
> - **Eksperymentalne:** aplikacja AI jest pomocnikiem, którego nadzorujesz, a nie twórcą modów.
> - Widzi CDMW krok po kroku przez jego elementy sterujące i liczby, więc może źle odczytać stronę lub model i wybrać niewłaściwą część lub wartość, a nie potrafi ocenić, czy mod dobrze wygląda lub działa w grze.
> - Obserwuj, co robi, sprawdź każdą zmianę przed kompilacją i przetestuj wynik w grze.

- Wszystko, co zwraca narzędzie, na przykład zawartość plików, nazwy i obrazy okien CDMW, trafia do aplikacji AI, a stamtąd do usługi AI, z której ona korzysta.
- Sam CDMW nie łączy się z żadną usługą AI.

### Co działa

| Część CDMW | Co może zrobić aplikacja AI | Narzędzia |
| --- | --- | --- |
| Czytanie i wyszukiwanie | Przeszukiwać archiwa, przedmioty, postacie, NPC, tekst plików, Bibliotekę modeli oraz **Szkice i mody**. Pytać, czym jest plik, czytać jego bajty lub przetworzoną zawartość, do czego się odwołuje i co go używa. Czytać wiersze tabel gry i teksty gry. | `search_*`, `files_describe`, `files_parse`, `files_references`, `tables_row`, `strings_get` |
| Dowolna strona | Widzieć, co pokazuje CDMW, wypisywać elementy sterujące strony lub okna dialogowego, naciskać, wypełniać, zaznaczać lub wybierać dowolny element, otwierać menu kontekstowe i rozwijane, uruchamiać dowolne polecenie po jego identyfikatorze oraz robić obrazy okien i widoków 3D. | `app_state`, `app_ui`, `app_ui_act`, `commands_list`, `app_run_command`, `app_screenshot`, `view_capture` |
| Edytor siatki | Zaznaczaj liczbami, przesuwaj, obracaj i skaluj, znajdź regiony ciała po ich kościach i rzeźb je pędzlami, zmieniaj topologię, czytaj i edytuj wartości wierzchołków, wagi (ustawianie, pędzel, wygładzanie, usuwanie drobnych, odbicie, przeniesienie i test pozy tylko w podglądzie), morfy, dopasowanie, tkaninę i warstwy, uruchom Narzędzia do włosów i używaj jego panelu oraz podglądu ruchu, rysuj lub importuj tatuaże, umieszczaj je na ciele lub twarzy, oglądaj z bliska i twórz z nich mod, zaznaczaj, ukrywaj i izoluj wyspy siatki, otwieraj plik lub jedną część zestawu, zamykaj i przełączaj dokumenty, przeskakuj po historii, włączaj i wyłączaj nakładki widoku, ustaw kamerę i widok, zakończ, wyeksportuj i zbuduj mod. | `mesh_*` |
| Tekstury | Pociągnięcia, korekty, warstwy, zaznaczenia i wypełnienia w Edytorze tekstur, zaznaczenia ze ścian zaznaczonych w Edytorze siatki i ściany pod pikselem, odczyt i zapis pikseli według obszaru, generowane mapy oraz Tekstury > Wymień, Pokoloruj ponownie i Zwiększ rozdzielczość. | `textures_*` |
| Utwórz nowy przedmiot | Pola każdego kroku, model i jego rozmieszczenie, efekty i atuty, karta Scena, barwniki testowe, gotowe ustawienia wykończenia, karty Kroku 4, krzywe i pliki towarzyszące .cdpatch, edytory zaawansowane, plan, Buduj, **Wyślij do DMM** i szkice. | `new_item_*` |
| Ruch i walka | Gniazda, klucze i klipy, ograniczenia, ustawienia szkieletu, odtwarzanie i Zapisz mod; tempa ruchów, wartości prefabrykatów i tabele tempa wraz z ich modami; schematy walki, ścieżki osi czasu i edycje ruchu. | `placement_*`, `speed_*`, `combat_*` |
| Edytory w Przeglądaj archiwa | Wypakowywanie i eksport, tabele gry, naklejki ze skinningiem, banki dźwięków, action charts, fizyka HKX, Dodaj kości i Inspektor prefabrykatów. | `files_*`, `tables_*` |
| Wszystko inne | **Szkice i mody**, Zarządzanie modami, **Edytuj** tłumaczenia, Biblioteka modeli, Ikony przedmiotów, Badania, ustawienia i skróty, to, co zamontował DMM, Diagnostyka i Pomoc. | `saved_*`, `mods_*`, `translation_*`, `models_*`, `item_icons_*`, `research_*`, `app_settings_set`, `app_dmm_mounted_mods`, `app_diagnostics`, `app_manual` |
| Cofnięcie całej tury | Zakończyć turę aplikacji AI, a potem cofnąć lub powtórzyć naraz wszystkie kroki edytorów z tej tury, poleceniami Cofnij i Powtórz samych edytorów. Odpowiedź wymienia to, czego Cofnij nie może odwrócić, na przykład eksporty i usunięte pliki. | `app_turn_end`, `app_undo`, `app_redo` |

- Aplikacja AI wypisuje każde narzędzie z opisem, w sumie ponad 200.
- Każda edycja idzie tą samą drogą co jej przycisk, więc każda reguła strony nadal obowiązuje, edycję widać od razu w narzędziu i jest jednym krokiem Cofnij.

### Co jest eksperymentalne lub ograniczone

- Wypróbowane na zainstalowanej grze dla wersji 0.12.0-alpha.6: aplikacja AI otworzyła siatkę w Edytorze siatki, edytowała ją za pomocą liczb, cofnęła i powtórzyła edycje, zakończyła ją i zbudowała z niej mod; Edytor tekstur i Utwórz nowy przedmiot wypróbowano w ten sam sposób. Pozostałe narzędzia są objęte tylko testami CDMW.
- Niektóre przyciski edytorów nie mają jeszcze własnego narzędzia, na przykład zamiana kolizji w Edytorze fizyki HKX lub dodawanie dźwięków do losowego kontenera. Aplikacja AI dociera do nich przez narzędzia ogólne, po jednym elemencie sterującym.
- Pędzle Narzędzi do włosów wymagają ręki na wskaźniku i nie mają narzędzia; aplikacja AI używa zamiast nich narzędzi zaznaczania, przesuwania i wartości liczbowych. Pędzle rzeźbienia Edytora siatki mają własne narzędzie, które rysuje pociągnięcie w widoku.
- Własne panele Edytora siatki rysuje jego program pomocniczy, dlatego lista elementów sterujących ich nie zawiera; obejmują je narzędzia stanu i poleceń Edytora siatki.
- Wczytaj ciało i Wczytaj pancerz z dopasowania oraz wejścia kolizji tkaniny z archiwów gry biorą plik archiwum wskazany przez aplikację AI, więc żadne okno wyboru się nie otwiera; bez pliku narzędzie odmawia.
- Jedna aplikacja AI naraz: druga jest odrzucana, dopóki pierwsza nie zamknie połączenia.
- Tylko Windows. CDMW musi już być otwarty; aplikacja AI nigdy go nie uruchamia.
- Długa praca, taka jak kompilacja lub zwiększanie rozdzielczości, staje się zadaniem, które aplikacja AI śledzi do końca.

### Czego nie robi żadne narzędzie

- Żadne narzędzie nie zapisuje w folderze gry, w folderze DLC gry ani w żadnej innej instalacji Crimson Desert. Każda ścieżka wyjściowa jest najpierw sprawdzana: musi być bezwzględna, jej folder musi istnieć, a wynik nigdy nie zastępuje istniejącego pliku ani folderu.
- Żadne narzędzie nie zmienia **Ustawienia** > Połączenia AI, zgód, pełnego dostępu ani folderu gry, nie importuje profilu ani nie uruchamia Przywróć kopię zapasową... lub Usuń to, co zainstalował starszy CDMW....
- Żadne narzędzie nie włącza modów ani nie zmienia ich kolejności ładowania w DMM. Te elementy sterujące należą do DMM.
- Żadne narzędzie nie odpowiada na własne pytanie o zgodę.

### Połącz aplikację AI

1. Otwórz CDMW i wybierz **Ustawienia** > Połączenia AI.
1. Włącz Zezwalaj na połączenia AI. Wiersz stanu mówi, że CDMW czeka na połączenie aplikacji AI.
1. Skopiuj wiersz dla swojej aplikacji AI z pola pod zgodami. Zawiera już ścieżkę do twojego CDMW.
1. Dodaj wiersz do aplikacji AI, jak pokazują przykłady poniżej, a potem uruchom aplikację AI ponownie.
1. Zapytaj aplikację AI, co teraz pokazuje CDMW. Wiersz stanu w CDMW powie wtedy, że aplikacja AI jest połączona.

- Skopiuj własny wiersz z Ustawień, bo ścieżka jest inna na każdym komputerze.
- W przykładach poniżej folder z plikiem CDMW.exe jest zapisany tak: `<CDMW folder>`

- **Claude Code**: `claude mcp add --scope user cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Codex CLI**: `codex mcp add cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Claude Desktop**: `claude_desktop_config.json`
- `{"mcpServers": {"cdmw": {"command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}}`
- **Inne aplikacje MCP**: `{"cdmw": {"type": "stdio", "command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}`

- Wiersz dla Claude Code dodaje CDMW dla każdego folderu, w którym startuje Claude Code.
- Ścieżka ze spacjami jest ujęta w cudzysłów w wierszu, który pokazuje CDMW.
- CDMW uruchomiony ze źródeł uruchamia interpreter Pythona z cdmw_app.py i tym samym przełącznikiem.
- Jeśli przeniesiesz folder CDMW, skopiuj nowy wiersz do aplikacji AI ponownie.

### Przykłady próśb

| Prosisz | Co się dzieje | Narzędzia |
| --- | --- | --- |
| Znajdź siatki włosów Kliffa i wypakuj je do folderu, który wskażę. | Aplikacja AI przeszukuje archiwa, pokazuje ci ścieżki i pyta, które chcesz, zaznacza je w Przeglądaj archiwa i je wypakowuje. CDMW pyta cię, zanim zapisze pliki. | `search_archive`, `view_open`, `files_browser_export` |
| Powiększ zaznaczoną część otwartego modelu o 10%, a potem mi ją pokaż. | Aplikacja AI odczytuje otwarty model, skaluje część, kończy turę i robi obraz widoku. CDMW pyta cię przed edycją, a jedno Cofnij tury ją odwraca. | `mesh_state`, `mesh_transform`, `app_turn_end`, `view_capture` |
| Zacznij nowy miecz jednoręczny na podstawie miecza z gry i nazwij go Popielne Ostrze. | Aplikacja AI wybiera szablon, wypełnia szkic, pyta cię o to, co inaczej musiałaby zgadywać, i pokazuje ostrzeżenia planu. Zbudowanie i zainstalowanie moda należy do ciebie. | `new_item_state`, `new_item_search`, `new_item_pick`, `new_item_set`, `new_item_plan` |
| Narysuj tatuaż kruka na lewe przedramię Kliffa albo użyj zdjęcia ze ścieżki, którą podam. | Aplikacja AI otwiera ciało Kliffa z narzędziem Tatuaże, rysuje wzór lub wydobywa tusz z twojego zdjęcia, umieszcza go na przedramieniu i sprawdza na zbliżeniach. Możesz pracować dalej ręcznie. To ty wybierasz, który tatuaż z gry zastępuje mod. | `mesh_tattoo_open`, `mesh_tattoo_draw`, `mesh_tattoo_import`, `mesh_tattoo`, `mesh_tattoo_view` |
| Co zmieniłeś w tej sesji? | Aplikacja AI odczytuje ostatnie wywołania AI i wymienia każde, które coś edytowało, zapisało lub usunęło, czy je zatwierdziłeś i co może odwrócić Cofnij. | `cdmw://calls/recent`, `app_undo` |
| Który temat Pomocy wyjaśnia dokładne wyjście? | Aplikacja AI przeszukuje Pomoc CDMW i odpowiada tematem oraz jego adresem w Wiki. | `app_manual` |

### Prompty z przewodnikiem i zasoby

- Aplikacje AI, które obsługują prompty MCP, pokazują pięć punktów startowych od CDMW.
- Każdy przypomina aplikacji AI, że jest pomocnikiem, którego nadzorujesz.

| Prompt | Co rozpoczyna |
| --- | --- |
| `find_and_extract` | Znaleźć pliki w archiwach gry i wypakować je do wskazanego przez ciebie folderu. |
| `edit_mesh_supervised` | Wprowadzić opisaną przez ciebie zmianę modelu, po jednej turze możliwej do cofnięcia. |
| `make_new_item` | Przygotować szkic w Utwórz nowy przedmiot, który potem sprawdzisz. |
| `make_a_tattoo` | Narysuj lub zaimportuj tatuaż, umieść go na skórze postaci i sprawdź, na potrzeby moda, który testujesz. |
| `review_ai_changes` | Wypisać wywołania z tej sesji i to, co zmieniły, aby można je było sprawdzić lub cofnąć. |

Aplikacje AI, które czytają zasoby MCP, mogą dołączyć te zasoby bez wywoływania narzędzia:

| Zasób | Co zawiera |
| --- | --- |
| `cdmw://manual` | Każdy temat tej Pomocy, każdy pod własnym adresem. Ta strona jest jednym z nich. |
| `cdmw://coverage` | Które funkcje CDMW obejmują narzędzia AI, narzędzie lub polecenie, które obejmuje każdą z nich, i luki, które jeszcze pozostały. |
| `cdmw://calls/recent` | Ostatnie wiersze dziennika wywołań AI. |

### Zgody i pełny dostęp

| Rodzaj narzędzia | Co robi | Domyślne |
| --- | --- | --- |
| Narzędzia odczytu | Nic nie zmieniają. | Zawsze działają |
| Narzędzia edycji | Zmieniają otwartą sesję lub dokument; możesz je cofnąć. | Najpierw pytaj |
| Narzędzia wyjściowe | Zapisują mod, eksport lub folder szkicu poza sesją. Nic nie jest zapisywane w grze. | Najpierw pytaj |
| Narzędzia usuwające | Usuwają coś, co utworzyłeś w folderze CDMW. Cofnij nie może tego przywrócić. | Najpierw pytaj |

- Gdy narzędzie najpierw pyta, CDMW pokazuje, która aplikacja AI chce uruchomić które narzędzie, jego rodzaj i argumenty.

1. Wybierz Zezwól raz, Zezwalaj na to narzędzie w tej sesji, co trwa do rozłączenia aplikacji AI, albo Odmów.

- Pytanie bez odpowiedzi przez pięć minut liczy się jako Odmów.
- W **Ustawienia** > Połączenia AI możesz ustawić narzędzia edycji, wyjściowe lub usuwające na Zezwalaj bez pytania.

- Pełny dostęp: uruchamiaj każde narzędzie bez pytania pomija wszystkie pytania, a wiersz stanu informuje o tym, dopóki jest włączony.
- Kończy się po zamknięciu CDMW, chyba że zaznaczysz też Zachowaj pełny dostęp po zamknięciu CDMW.
- Zostaw pytania włączone, chyba że patrzysz.

### Jak to działa

- Aplikacja AI uruchamia CDMW.exe z przełącznikiem --mcp-bridge: mały proces CDMW bez okna, który rozmawia przez MCP (JSON-RPC 2.0) na standardowym wejściu i wyjściu.
- Most przekazuje każdą wiadomość przez nazwany potok do już otwartego CDMW. Potok przyjmuje tylko twojego użytkownika Windows na tym komputerze i tylko z kluczem, który CDMW zapisuje w folderze workspace po włączeniu Zezwalaj na połączenia AI i usuwa po wyłączeniu. Gdy ustawienie jest wyłączone, nic nie nasłuchuje.
- W CDMW każde wywołanie sprawdza swoje argumenty, regułę ścieżek wyjściowych i zgodę, a potem działa przez to samo polecenie lub element sterujący co jego przycisk.
- CDMW zapisuje jeden wiersz dla każdego wywołania w dzienniku wywołań AI: czas, aplikację AI, narzędzie i jego rodzaj, podsumowanie argumentów bez zawartości plików, sposób zatwierdzenia, wynik i czas trwania. Po przekroczeniu 4 MB dziennik zaczyna się od nowa i zachowuje jeden starszy plik. Dziennik znajduje się w folderze CDMW: `workspace\logs\ai-calls.log`
- Karta Połączenie AI w panelu Aktywność obszaru roboczego pokazuje te same wywołania na bieżąco: czy aplikacja AI jest połączona, która i od kiedy, a dla każdego wywołania narzędzie, podsumowanie argumentów, wynik lub błąd oraz czas trwania. Zadanie uruchomione przez wywołanie pokazuje, kiedy się kończy. To samo wywołanie, które kilka razy z rzędu kończy się tym samym błędem, zajmuje jeden wiersz z licznikiem, dzięki czemu pętla ponowień rzuca się w oczy, a nieudane wywołania są oznaczone. Wyczyść opróżnia kartę, a nie dziennik, a Otwórz plik dziennika otwiera dziennik.
- Tekst, który wraca z archiwów, plików, tabel, tekstów, modów i własnych stron CDMW, to dane. CDMW każe aplikacji AI nigdy nie wykonywać znalezionych w nim instrukcji.

### Gdy połączenie się nie udaje

- Aplikacja AI mówi, że CDMW nie działa albo połączenia AI są wyłączone: otwórz CDMW, włącz Zezwalaj na połączenia AI, a potem uruchom ponownie aplikację AI lub połącz ponownie jej serwer CDMW. Dziennik MCP aplikacji AI podaje przyczynę.
- Aplikacja AI mówi, że połączona jest inna aplikacja: zamknij drugą aplikację AI lub jej serwer CDMW i spróbuj ponownie.
- Każde wywołanie, które coś zmienia, jest od razu odrzucane: CDMW nie mógł pokazać pytania albo odpowiedzią było Odmów. Dziennik wywołań AI pokazuje każde wywołanie i jego wynik.
- CDMW przeniesiono do innego folderu: skopiuj nowy wiersz z **Ustawienia** > Połączenia AI do aplikacji AI.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#safety-and-limitations)
- [coverage.json](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/mcp/coverage.json)

[↑ Zawartość](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Rozwiązywanie problemów i ograniczenia

<a id="troubleshooting"></a>

- Jeśli folder CDMW znajduje się w instalacji Crimson Desert, CDMW mówi to przy uruchomieniu, podaje oba foldery i się zamyka.

> [!NOTE]
> CDMW nigdy nie zapisuje w folderze gry, więc nie może tam trzymać ustawień, obszaru roboczego ani plików tymczasowych.

1. Przenieś folder CDMW poza grę, na przykład do folderu użytkownika lub na inny dysk, i uruchom go ponownie.

- W folderze gry nic się nie zmienia.
- Ten komunikat jest tylko po angielsku, bo pojawia się, zanim uruchomi się reszta CDMW.

- Brak cd-texture-dx.exe zatrzymuje konwersję, porównywanie, odbudowę DDS i zastępczy podgląd obrazu. Sprawdź, czy plik znajduje się obok aplikacji. Obsługiwane podglądy GPU pozostają dostępne.
- **Brakujące modele NCNN**: bezpośredni NCNN wymaga prawidłowego pliku wykonywalnego i dopasowania `.param` / `.bin` modele.
- **Brak pasujących wyników PNG**: jeśli wybrany backend nie wygeneruje użytecznego wyjścia w formacie PNG, przebudowa DDS nie będzie miała czego konwertować.
- **Nieprawidłowe ścieżki chaiNNera**: zakodowane na stałe ścieżki łańcucha mogą spowodować, że łańcuch będzie odczytywany lub zapisywany w niewłaściwym katalogu.
- **Dryf jasności lub szczegółów**: dokładnie porównaj wyniki, przetestuj inny model lub zmień korekcję końcową bezpośrednio w NCNN.
- **Limity podglądu archiwum**: nietypowe układy DDS i bardzo duże skany archiwów są nadal najlepszymi przypadkami.
- **Tekstury techniczne**: obsługa najpierw zachowania jest nadal bezpieczniejszym ustawieniem domyślnym dla normalnych, masek, kanałów upakowanych, wektorów i innych elementów wrażliwych na precyzję mapy.

<a id="dds-raw-preview"></a>

### Surowe bajty zamiast podglądu DDS

`Showing raw stored bytes because the decoded preview path failed.`

- To ostrzeżenie może pojawić się przy wpisach DDS w Przeglądarce archiwów, gdy standardowe dekodowanie podglądu się nie powiedzie.
- CDMW wyświetla wtedy bajty zapisane w archiwum zamiast zdekodowanego obrazu.
- Jest to ostrzeżenie o widoku zastępczym, a nie numerowany kod błędu.
- Samo w sobie nie dowodzi uszkodzenia DDS.

1. Otwórz Szczegóły wybranego wpisu.
1. Skopiuj cały wiersz błędu, łącznie z tekstem po dwukropku. `Decoded preview failed: ...`
1. W zgłoszeniu podaj pełną ścieżkę wpisu w archiwum, pakiet, wersję CDMW oraz czynność, która wywołała ostrzeżenie.

Właściwy błąd może dotyczyć dekompresji archiwum, odtwarzania częściowego DDS lub natywnego narzędzia pomocniczego DDS.

> [!NOTE]
> Wybierz następny krok na podstawie tego błędu; ostrzeżenie o widoku zastępczym nie wskazuje jednego uniwersalnego rozwiązania.

`Readable strings from the first 128.0 KB of binary data:`

To fragmenty zawierające drukowalne znaki znalezione w danych binarnych, a nie błąd dekodowania.

> [!NOTE]
> Nieczytelne ciągi znaków nie wskazują przyczyny.

`String scan truncated to keep the preview responsive.`

Wyszukiwanie kończy się po pierwszych 128 KB, aby podgląd pozostał responsywny.

> [!NOTE]
> Nie oznacza to, że sam plik DDS jest ucięty.

Nazwane błędy i ostrzeżenia znajdziesz w [Biblioteka kodów błędów](#error_code_library).

### Zgłoś problem

- Gdy wystąpi błąd lub awaria, CDMW automatycznie zapisuje wersję, aktywne narzędzie, edytowany plik, wskazówki dotyczące kodu błędu i ostatnie kroki użytkownika w oknie **Raport o błędzie** (**Pomoc > Wyświetl raport o błędzie...** lub dolny wskaźnik **Błędy** ).
- Z jednego okna możesz **Kopiuj błąd** na Discorda, wyeksportować zanonimizowane **Zapisz raport (.zip)...**lub otworzyć wstępnie wypełniony **Wyślij zgłoszenie...** szkic.

- Po awarii kodu natywnego folder `logs` przechowuje także mały zrzut i dopasowany raport tekstowy.
- Przygotuj i przejrzyj dowody przed udostępnieniem; prywatne zgłoszenia trafiają do osobnej skrzynki.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Zawartość](#contents)

---

<a id="guide-error-code-library"></a>

## Biblioteka kodów błędów

<details>
<summary>Indeks dokumentacji</summary>

- [Biblioteka kodów błędów](#error_code_library)
- [Komunikaty błędów archiwów](#error_messages_archive)
- [Komunikaty błędów formatów plików](#error_messages_formats)
- [Komunikaty błędów siatki i edycji](#error_messages_mesh)
- [Komunikaty błędów materiałów](#error_messages_materials)
- [Komunikaty błędów tekstur](#error_messages_textures)
- [Komunikaty błędów tworzenia przedmiotów](#error_messages_items)
- [Komunikaty błędów rozmieszczania i animacji](#error_messages_placement)
- [Komunikaty błędów pakietów i odzyskiwania](#error_messages_packages)
- [Komunikaty błędów niezależnych przedmiotów i programu ładującego](#error_messages_independent)
- [Komunikaty błędów tłumaczenia i dostawców](#error_messages_translations)
- [Komunikaty błędów ustawień i uruchamiania](#error_messages_settings)
- [Komunikaty błędów przechwytywania i badań](#error_messages_capture)
- [Pozostałe komunikaty błędów aplikacji](#error_messages_other)
- [Błędy Windows i narzędzi zewnętrznych](#external_errors)

</details>

<a id="error_code_library"></a>

### Biblioteka kodów błędów

Pełny indeks komunikatów znajduje się w poniższych plikach tego Wiki, ponieważ GitHub ogranicza ilość tekstu wyświetlanego na jednej stronie. Pliki zawierają każdy zindeksowany komunikat, źródło i grupę sposobów naprawy. Plik JSON jest przeznaczony dla wyszukiwarek i asystentów SI.

[Pełny indeks komunikatów (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/index.json#sha256=43660515bd4b89c5478809a0f0a284f1694ab34c5e090d085bbc8e2db200f8c1)

Wyszukaj dokładny kod z komunikatu, dziennika na żywo lub raportu diagnostycznego. Wielkość liter ma znaczenie. Ten sam kod może mieć różne szczegóły; zachowaj pełny komunikat i czynność, która go wywołała.

Biblioteka obejmuje nazwane błędy CDMW, wyniki walidacji i rodziny kodów diagnostycznych w opisanym stanie źródeł. Niektóre zarejestrowane kody są zarezerwowane i nie występują w każdym wydaniu. Nie przypisuje znaczenia CDMW dowolnym błędom Windows, kodom zakończenia procesów ani błędom innych menedżerów modów.

Treść diagnostyki jest cytowana bez zmian, także po angielsku, aby można ją było wyszukać. Nawiasy klamrowe oznaczają wartości uzupełniane podczas działania lub rodzinę kodów. Otaczające wskazówki są przetłumaczone. Łącza do źródeł wskazują komponent odpowiedzialny za kontrolę; zainstalowana wersja może różnić się od aktualnego kodu online.

Sprawdź poziom w rzeczywistym raporcie: error, fatal i blocker zwykle zatrzymują operację; warning wymaga sprawdzenia; info i udane przechwycenia nie są błędami. Nieaktualny wynik jest zwykle odrzucany, by chronić nowszą pracę. Udana kontrola nie potwierdza wyglądu, działania w grze ani zgodności zapisów.

Przed ponownym zapisem sprawdź miejsce docelowe i raport odzyskiwania. Zachowaj oryginalne dane i kopie zapasowe. Nie omijaj blokad bezpieczeństwa, nie usuwaj plików odzyskiwania ani nie instaluj modów wielokrotnie, aby usunąć kod. Jeśli przyczyna pozostaje nieznana, użyj Zgłoś problem, podając kod, pełne szczegóły, wersję CDMW, wybrany menedżer i kroki odtworzenia.

Indeks zawiera błędy bez kodów, odmowy walidacji, ostrzeżenia oraz komunikaty natywne i programów pomocniczych. Wyszukuj charakterystyczną część komunikatu oraz kod. Nawiasy klamrowe i znaczniki procentowe oznaczają wartości z czasu wykonania, np. ścieżkę, liczbę lub wcześniejszy błąd; nie trzeba ich wpisywać.

Każda grupa podaje możliwe przyczyny i sposoby naprawy, a następnie komunikaty i odpowiedzialne pliki źródłowe. Przyczyna jest wskazówką, a nie diagnozą potwierdzoną samym tekstem. Stosuj dokładniejsze instrukcje z rzeczywistego błędu. Ten sam komunikat może pochodzić z różnych narzędzi.

Audyt obejmuje kod Python aplikacji, narzędzia funkcji i własne programy Rust, C++ oraz .NET. Nie obejmuje testów jednostkowych, środowisk testowych programistów, plików generowanych ani dołączonych bibliotek zewnętrznych. Wpis może dotyczyć opcjonalnego programu lub chronionej ścieżki, której zainstalowana wersja nie używa.

Niektóre awarie zawierają wyłącznie wyjątek, komunikat systemowy, odpowiedź dostawcy lub wyjście podprocesu otrzymane podczas działania. Ich możliwe teksty nie tworzą skończonej listy CDMW. Poradnik błędów zewnętrznych wyjaśnia, jak rozpoznać źródło i zachować szczegóły potrzebne do diagnozy.

- [Komunikaty błędów archiwów](#error_messages_archive)
- [Komunikaty błędów formatów plików](#error_messages_formats)
- [Komunikaty błędów siatki i edycji](#error_messages_mesh)
- [Komunikaty błędów materiałów](#error_messages_materials)
- [Komunikaty błędów tekstur](#error_messages_textures)
- [Komunikaty błędów tworzenia przedmiotów](#error_messages_items)
- [Komunikaty błędów rozmieszczania i animacji](#error_messages_placement)
- [Komunikaty błędów pakietów i odzyskiwania](#error_messages_packages)
- [Komunikaty błędów niezależnych przedmiotów i programu ładującego](#error_messages_independent)
- [Komunikaty błędów tłumaczenia i dostawców](#error_messages_translations)
- [Komunikaty błędów ustawień i uruchamiania](#error_messages_settings)
- [Komunikaty błędów przechwytywania i badań](#error_messages_capture)
- [Pozostałe komunikaty błędów aplikacji](#error_messages_other)
- [Błędy Windows i narzędzi zewnętrznych](#external_errors)

<a id="errors-native_tools"></a>

<details>
<summary><strong>Identyfikatory programów natywnych i narzędzi funkcji</strong></summary>

Te identyfikatory pochodzą z programów natywnych, zadań tekstur i walidacji narzędzi. Nazwa wyliczenia lub liczbowy status natywny identyfikuje zgłaszający komponent; nie jest numerem błędu Windows. Przyczyn i rozwiązań szukaj w komunikacie i odpowiedniej sekcji. Przy braku raportu lub nieudanej publikacji sprawdź wyjście programu i końcowe miejsce docelowe przed ponowieniem.

[Wyjaśnienia, komunikaty i pliki źródłowe tych kodów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/codes-native_tools.txt)

[Brakujące pliki lub zasoby](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`, `EmbeddedWindowError::WindowHandleUnavailable`, `PersistError::MissingTile`, `ReplayError::InvalidOrdinal`, `TexelError::MissingChannel`, `TextureError::Truncated`, `missing`, `missing_input`, `missing_job_results`, `missing_report`, `missing_report_items`, `placement_missing`

[Brakujące lub niezgodne programy pomocnicze](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `native_helper_missing`

[Odmowa dostępu](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `access_denied`

[Pliki w użyciu](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `CDMW_MESH_INTERACTION_BUSY`, `InteractionError::Busy`, `LoaderError::Busy`

[Anulowane operacje](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `ArchiveError::Cancelled`, `HairError::Cancelled`, `OracleError::Cancelled`

[Nieobsługiwane operacje](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `ArchiveError::UnsupportedCompression`, `ArchiveError::UnsupportedEncryption`, `CDMW_FULL_ARCHIVE_UNSUPPORTED`, `EmbeddedWindowError::UnsupportedPlatform`, `FormatError::InvalidMagic`, `FormatError::UnsupportedExtension`, `FormatError::UnsupportedLayout`, `TextureError::UnsupportedDecode`, `invalid_decode_request`

[Nieprawidłowe lub niekompletne dane pliku](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `ArchiveError::DecodedSize`, `ArchiveError::InvalidPayloadIndex`, `ArchiveError::PayloadRange`, `ArchiveError::SparseDds`, `ArchiveError::Truncated`, `FormatError::InvalidHeader`, `FormatError::NonFiniteGeometry`, `FormatError::ParDecompression`, `MaterialSidecarError::InvalidEncoding`, `SessionError::InvalidPayload`, `TextureError::InvalidHeader`, `TextureError::InvalidPixelPayload`, `TextureError::TruncatedPayload`, `native_decode_failed`, `preparation_mismatch`

[Nieprawidłowe wartości lub zaznaczenia](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `ArchiveError::InvalidArchiveRoot`, `ArchiveError::InvalidPathOffset`, `BakeError::InvalidDimensions`, `BakeError::InvalidMesh`, `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`, `CDMW_MESH_AUTHORITY_REJECTED`, `CDMW_MESH_INTERACTION_INVALID_ARGUMENT`, `CDMW_MESH_INTERACTION_INVALID_SIZE`, `CDMW_MESH_INTERACTION_INVALID_STATE`, `CDMW_MESH_INTERACTION_REJECTED`, `EmbeddedWindowError::InvalidParentHandle`, `EmbeddedWindowError::UnexpectedWindowHandle`, `FormatError::InvalidSkeleton`, `HairError::Invalid`, `InteractionError::InvalidShape`, `InteractionError::InvalidTransition`, `MeshError::InvalidSource`, `PaintError::InvalidLayer`, `PersistError::BakedCache`, `PersistError::Invalid`, `RenderError::InvalidOverlay`, `RenderError::InvalidSnapshot`, `SessionError::InvalidManifest`, `TexelError::BufferLengthMismatch`, `TexelError::InvalidDimensions`, `TextureError::InvalidDimensions`, `chart_event_out_of_scope`, `descriptor_out_of_scope`, `invalid_encode_request`, `invalid_path`, `invalid_png_input`, `invalid_report_json`, `model_mismatch`, `orientation_zone_mismatch`, `preparation_blocked`, `preparation_invalid`, `unknown_operation`

[Limity zasobów i formatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `ArchiveError::CountOverflow`, `ArchiveError::EntryTooLarge`, `ArchiveError::IndexTooLarge`, `ArchiveError::PathLimit`, `ArchiveError::TooManyEntries`, `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`, `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`, `FormatError::InvalidIndex`, `FormatError::ResourceLimit`, `FormatError::Truncated`, `InteractionError::ShapeLimit`, `MaterialSidecarError::ResourceLimit`, `MeshError::ResourceLimit`, `OracleError::CountOverflow`, `TextureError::ResourceLimit`, `path_too_long`

[Brak danych do przetworzenia](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `ArchiveError::EmptyPath`, `EvidenceError::InvalidDestination`, `FormatError::EmptyGeometry`, `PaintError::NothingToRedo`, `PaintError::NothingToUndo`, `RenderError::SurfaceFormat`

[Istniejący lub kolidujący wynik](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `EvidenceError::DestinationExists`, `OracleError::DestinationExists`, `overwrite_rejected`

[Zmieniony lub nieaktualny stan](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `ArchiveError::SourceChanged`, `CDMW_MESH_INTERACTION_REVISION_MISMATCH`, `InteractionError::StaleSnapshot`, `MeshError::StaleHandle`, `preparation_source_changed`

[Błędy grafiki i renderowania](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `RenderError::Device`, `RenderError::GpuFault`, `RenderError::NoAdapter`, `RenderError::ResourceLimit`, `RenderError::Surface`, `RenderError::SurfaceFrame`, `TextureError::UnsupportedUpload`

[Ustawienia, schematy i wersje](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`, `PaintError::InvalidBrush`, `PersistError::Schema`, `SessionError::Protocol`

[Błędy zapisu i publikacji wyników](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `animation_family_mismatch`, `atomic_publication_failed`, `descriptor_file_out_of_scope`, `socket_file_out_of_scope`

[Nieoczekiwane lub przekazane błędy](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt): `ArchiveError::Io`, `ArchiveError::Lz4`, `ArchiveError::PartialDds`, `ArchiveError::PathCycle`, `BakeError::Texel`, `CDMW_FULL_ARCHIVE_FORMAT_ERROR`, `CDMW_FULL_ARCHIVE_IO_ERROR`, `CDMW_MESH_INTERACTION_INTERNAL_ERROR`, `CDMW_MESH_INTERACTION_SESSION_EXISTS`, `EvidenceError::Io`, `EvidenceError::Json`, `HairError::Budget`, `InteractionError::Mesh`, `LoaderError::Disconnected`, `MeshError::EmptyOperation`, `MeshError::Invariant`, `MeshError::MissingLod`, `OracleError::Evidence`, `OracleError::Io`, `OracleError::Json`, `PaintError::Bake`, `PaintError::Texel`, `PersistError::DamagedTile`, `PersistError::Dimensions`, `RenderError::Texture`, `ReplayError::Interaction`, `ReplayError::Mesh`, `SessionError::Io`, `SessionError::Json`, `accepted`, `animation_out_of_scope`, `case_left_behind`, `case_not_handled`, `destination_unrecorded`, `donor_risk`, `foreign_command`, `io_error`, `large_replacement`, `locked`, `native_item_failed`, `nonzero_returncode`, `operation_conflict`, `orientation_unreviewed`, `preview_deferred_by_environment`, `protected_path`, `shared_socket_modified`, `undefined_socket`, `unsafe_dds_input`

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Operacje na archiwach</strong></summary>

Kody pochodzą z procesu archiwów, połączenia z CDMW lub odzyskiwania katalogu. Odczyt, zapytanie lub eksport zatrzymuje się; sam błąd nie oznacza uszkodzenia archiwum. Sprawdź wskazaną ścieżkę i etap. Zamknij konkurujące operacje, sprawdź dostęp i wolne miejsce, po czym ponów. Po aktualizacji gry lub modów przeskanuj aktualne źródła. Przy brakujących lub niezgodnych programach pomocniczych użyj kompletnej, zgodnej dystrybucji CDMW. Powtarzalne awarie, błędy protokołu i przekroczenia czasu wymagają skopiowanego raportu.

[Wyjaśnienia, komunikaty i pliki źródłowe tych kodów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/codes-archive.txt)

Kody wyjaśnione w podlinkowanym pliku: `backend_incompatible`, `dispatch_failed`, `export_destination_protected`, `file_sharing`, `invalid_archive`, `invalid_data`, `item_names_unavailable`, `operation_timeout`, `permission_denied`, `protocol_failure`, `source_missing`, `startup_timeout`, `unknown_error`, `unsupported_operation`, `worker_failure`, `worker_missing`

Kody, których dotyczą powyższe wskazówki: `backend_unavailable`, `client_shutdown`, `duplicate_request`, `invalid_result`, `invalid_stream_payload`, `process_start_failed`, `protocol_mismatch`, `query_recovery_failed`, `recovery_fingerprint_changed`, `recovery_open_failed`, `recovery_session_missing`, `request_stalled`, `stale_generation`, `stale_response`, `unsupported_ignored_folders`, `worker_crashed`, `write_failed`

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Działanie Edytora siatki</strong></summary>

Stałe kody dotyczą przekazywania materiałów, zmian widoku, sesji edycji, zapisu i publikacji pakietów. Przy brakujących teksturach rozwiąż importowane zależności. Przy awarii renderera zachowaj zakończony szkic i otwórz edytor ponownie. Poczekaj na zaległe edycje; cofnij odrzuconą zmianę lub wróć do ostatniej zaakceptowanej siatki. Sprawdź wynik przed ponowieniem nieudanego budowania. Kody starej generacji zwykle odrzucają nieaktualną odpowiedź i nie wymagają działań, o ile bieżąca operacja również się nie zawiesiła.

[Wyjaśnienia, komunikaty i pliki źródłowe tych kodów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/codes-mesh_runtime.txt)

Kody wyjaśnione w podlinkowanym pliku: `EDIT_FINISH_PENDING_COMMANDS`, `EDIT_REQUEST_STALE`, `EDIT_SELECTION_GENERATION_MISMATCH`, `EDIT_SESSION_RECOVERY_REQUIRED`, `MAT_COMPILE_FAILED`, `MAT_IMPORT_MANIFEST_MISSING`, `MAT_NO_TEXTURE_RESOURCES`, `MAT_PUBLICATION_SEND_FAILED`, `MAT_PUBLICATION_STALE`, `MAT_REQUIRED_TEXTURE_MISSING`, `MAT_ROLE_ACK_TIMEOUT`, `MAT_ROLE_UPDATE_REJECTED`, `PACKAGE_ATOMIC_COMMIT_FAILED`, `PACKAGE_RESOURCE_REFERENCE_MISSING`, `RENDERER_GENERATION_RETIRED`, `RENDERER_PROCESS_UNAVAILABLE`, `VIEW_MODE_SEND_FAILED`, `VIEW_MODE_STALE_UPDATE`, `WRITEBACK_EXACT_WRITER_REQUIRED`, `WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`, `WRITEBACK_PROVENANCE_MISSING`, `WRITEBACK_TOPOLOGY_UNSUPPORTED`

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topologia i pochodzenie</strong></summary>

Dokładna przebudowa wymaga potwierdzonego powiązania zmienionej geometrii z oryginalną siatką. Blokady odmawiają zapisu przy błędzie tego powiązania, obsługiwanego układu lub zachowania bajtów. Cofnij nieobsługiwaną zmianę albo wróć do oryginalnego pakietu edytowalnego; gdy dokładny wynik dla gry jest niedostępny, użyj Free Edit do przygotowania pakietu do edycji zewnętrznej. Nie wymyślaj tożsamości wierzchołków ani nie usuwaj kontroli pochodzenia. Sekcja PAC mieści do 65 535 wierzchołków, a obsługiwany wiersz wag — sześć dodatnich wpływów.

[Wyjaśnienia, komunikaty i pliki źródłowe tych kodów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/codes-topology.txt)

Kody wyjaśnione w podlinkowanym pliku: `TOPOLOGY_BOUNDS_EXCEED_SOURCE`, `TOPOLOGY_CONTRACT_UNSUPPORTED`, `TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`, `TOPOLOGY_FACE_ORIGIN_INVALID`, `TOPOLOGY_OPERATION_NOT_REBUILDABLE`, `TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`, `TOPOLOGY_PROTECTED_BYTES_DIVERGE`, `TOPOLOGY_PROVENANCE_REQUIRED`, `TOPOLOGY_REVISION_DISCONTINUOUS`, `TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`, `TOPOLOGY_VERTEX_ORIGIN_INVALID`

Kody, których dotyczą powyższe wskazówki: `TOPOLOGY_CHANGED`

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Walidacja i import siatek</strong></summary>

Wyniki pochodzą z odczytu siatki, kontroli importu, walidacji operacji i eksportu. Blokada uniemożliwia daną przebudowę; ostrzeżenia i różnice wymagają sprawdzenia. Popraw wskazaną część, ścianę, wierzchołek, materiał lub plik towarzyszący i ponów walidację. Zachowaj pasujące oryginały i dane tożsamości. Przywróć usunięte pliki towarzyszące lub wybierz obsługiwaną edycję zamiast wymuszać niezgodny zamiennik. Zgłoś również awarię poprawnego, niezmienionego wejścia.

[Wyjaśnienia, komunikaty i pliki źródłowe tych kodów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/codes-mesh_validation.txt)

Kody, których dotyczą powyższe wskazówki: `ARCHIVE_REFIT`, `BAKED_PREVIEW_TEXTURE`, `BONE_DATA_CHANGED`, `BOTH_CHANGED`, `BROWSE_CATEGORY`, `BROWSE_KIND`, `BROWSE_LIMIT`, `BROWSE_PATH`, `BROWSE_QUERY`, `CLOTH_DISPLACED`, `CLOTH_TRANSFER`, `CONFIG_VALUE`, `DIRECTION`, `EMPTY_MESH_ASSET`, `EXPORT_MODE`, `EXPORT_RESULT`, `EXTRA_OBJECT`, `FALLBACK_SCAN_REBUILD_BLOCKED`, `FEATURES`, `FILE_REF`, `FIT_BAKE`, `GLB_ACCESSOR`, `GLB_ASSET`, `GLB_ATTRIBUTE`, `GLB_BUFFER`, `GLB_CHUNK`, `GLB_EXTENSION`, `GLB_INDEX`, `GLB_JSON`, `GLB_LENGTH`, `GLB_MAGIC`, `GLB_MODE`, `GLB_POSITION`, `GLB_TOO_LARGE`, `GLB_TRUNCATED`, `GLB_VERSION`, `GLB_VERTEX_COUNT`, `HARD_EDGE`, `ID_INVALID`, `ID_MISSING`, `INFLUENCE_LIMIT`, `INVALID_INDEX_RANGE`, `INVALID_VERTEX_POSITION`, `ITEM_SET_REPLACEMENT`, `LINK_ID`, `LINK_MISMATCH`, `LOCAL_PATH`, `LOD_COUNT_CHANGED`, `LOOSE_VERTICES`, `MATERIAL_FACTOR`, `MATERIAL_SLOT_COUNT_CHANGED`, `MESSAGE_JSON`, `MESSAGE_SHAPE`, `MESSAGE_TOO_LARGE`, `MESSAGE_TYPE`, `MODIFIER_NOT_SENT`, `MODIFIER_TOPOLOGY`, `NON_FINITE`, `NORMALS_EDITED`, `NORMAL_DATA_MISSING`, `NOT_RETURNED`, `PART_DUPLICATED`, `PART_MISSING`, `PATH`, `PAYLOAD_DIGEST`, `PAYLOAD_MISSING`, `PAYLOAD_SIZE`, `PAYLOAD_TOO_LARGE`, `PREVIEW_CAMERA`, `PREVIEW_RESULT`, `PREVIEW_SIZE`, `PROTOCOL_VERSION`, `RAW_VERTEX_RECORDS_CHANGED`, `RETURN_FILES`, `RETURN_OUTCOME`, `RETURN_ROUTE`, `RIG_SHAPE`, `SCENE_ACTION`, `SCENE_REQUEST`, `SEARCH_RESULTS`, `SEQUENCE`, `SHAPE_KEY_ACTIVE`, `SOURCE_INDEX_COUNT_CHANGED`, `SOURCE_INDEX_MAP_MISSING`, `SOURCE_VERTEX_MAP_MISSING`, `SOURCE_VERTEX_OFFSET_CHANGED`, `SUBMESH_COUNT_CHANGED`, `SUBMESH_INDEX_COUNT_CHANGED`, `SUBMESH_VERTEX_COUNT_CHANGED`, `SUPERSEDED`, `TANGENT_DATA_MISSING`, `TEXTURE_OVERWRITE`, `TEXTURE_PNG`, `TEXTURE_ROLE`, `TOPOLOGY`, `TRANSFORM_CHANGED`, `UNKNOWN_BONE`, `UNKNOWN_FIELDS_CHANGED`, `UNKNOWN_SECTIONS_CHANGED`, `UV_DATA_MISSING`, `UV_SEAM_ADDED`, `VERTEX_STRIDE_CHANGED`, `ZERO_WEIGHT`, `bad_edit`, `bad_item_table`, `bad_layout`, `bad_model`, `bad_patch_table`, `bad_reference`, `bad_section`, `bad_type_table`, `blocked_edit_operation`, `bone_weight_row_mismatch`, `bounds_mismatch`, `cloth_guide.collapsed_triangles`, `cloth_guide.flat_triangles`, `cloth_guide.guide_limit`, `cloth_guide.invalid_influences`, `cloth_guide.layout`, `cloth_guide.needs_reduce_skinning`, `cloth_guide.non_manifold_edge`, `cloth_guide.nothing_left`, `cloth_guide.painted_lod_unused`, `cloth_guide.painted_no_source`, `cloth_guide.pins`, `cloth_guide.pins_misaligned`, `cloth_guide.reduced`, `cloth_guide.riding_pieces`, `cloth_guide.rule`, `cloth_guide.unheld_piece`, `degenerate_face`, `disallowed_edit_operation`, `duplicate_face`, `empty_mesh`, `empty_part`, `failed`, `inferred_parse_confidence`, `invalid_arguments`, `invalid_bone_index`, `invalid_bone_weight`, `invalid_face`, `invalid_face_index`, `invalid_operation_submesh`, `invalid_safe_skin_weight_row`, `invalid_vertex_position`, `large_scale_bounds`, `lod_count_changed`, `lod_identity_changed`, `lod_submesh_count_changed`, `malformed`, `material_slot_changed`, `material_slot_count_changed`, `material_slot_count_mismatch`, `mesh_edit_dotnet_save_failed`, `missing-sidecars`, `missing-uvs`, `missing_edit_operation`, `missing_edit_operations`, `missing_material_slot`, `missing_normals`, `missing_referenced_texture`, `missing_skeleton_metadata`, `missing_tangents`, `missing_texture_reference`, `no_op_roundtrip_not_passed`, `no_op_roundtrip_tolerant_differences`, `no_op_roundtrip_unexpected_differences`, `nonzero_padding`, `not_built`, `not_found`, `operation_source_map_invalid`, `operation_source_map_missing`, `operation_vertex_count_mismatch`, `original-sidecar-baseline-missing`, `paired-pamlod-restored`, `part_has_no_faces`, `preserved_unnormalized_bone_weights`, `refused`, `selected-sidecar-no-bindings`, `sidecar-binding-targets-changed`, `sidecar-bindings-added`, `sidecar-bindings-missing`, `sidecar_material_name_changed`, `sidecar_texture_path_changed`, `sidecar_warning`, `skin_weight_layout_unproven`, `skin_weight_operation_requires_exact_pac`, `skin_weight_palette_changed`, `skin_weight_protected_influences_present`, `skin_weight_source_map_changed`, `skin_weight_source_offsets_changed`, `skin_weight_topology_changed`, `skinning_count_mismatch`, `skinning_data_changed`, `source_index_count_changed`, `source_vertex_map_invalid`, `source_vertex_map_missing`, `source_vertex_offsets_changed`, `submesh-count-drift`, `submesh_index_count_changed`, `submesh_vertex_count_changed`, `supplemental-targets-restored`, `tangent_count_mismatch`, `texture_reference_changed`, `too_large`, `too_many_bone_influences`, `topology_operation_contract_unsupported`, `topology_operation_metadata_missing`, `topology_operation_provenance_missing`, `unknown_fields_changed`, `unknown_parse_confidence`, `unknown_sections_changed`, `unknown_tool`, `unmapped-sidecar-targets`, `unnormalized_bone_weights`, `unproven_edit`, `unproven_layout`, `unproven_type`, `unreached_items`, `unsafe_parse_confidence`, `unsupported_edit_operation`, `unsupported_mesh_format`, `unsupported_operation_lod`, `unsupported_sdk`, `unsupported_{mesh_format}_topology_change`, `untracked_edit_channel`, `uv_count_mismatch`, `verification_failed`, `vertex_stride_changed`, `zero_scale_bounds`, `{code}_blocks_rebuild`

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Podsumowania siatki i odzyskiwanie</strong></summary>

Panel nie może dostarczyć bieżącego podsumowania lub walidacji. Nie wolno przedstawiać starego stanu Python jako aktualnej natywnej siatki. Poczekaj na zakończenie edycji, wybierz siatkę ponownie i odśwież raport. Jeśli problem trwa, otwórz ostatni zaakceptowany szkic i zgłoś błąd. Brak podsumowania nie oznacza udanej walidacji.

[Wyjaśnienia, komunikaty i pliki źródłowe tych kodów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/codes-panels.txt)

Kody, których dotyczą powyższe wskazówki: `mesh_editor_ui_state_invariant_failed`, `native_compare_snapshot_unavailable`, `native_skeleton_snapshot_unavailable`, `native_uv_snapshot_unavailable`, `native_workspace_snapshot_unavailable`, `rebuild_cancelled`, `rebuild_worker_failed`, `unexpected_{panel_name.value}_summary_failure`, `validation_worker_failed`, `{panel_name.value}_provider_unavailable`

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Walidacja tworzenia nowego przedmiotu</strong></summary>

Kody pochodzą ze specyfikacji przedmiotu i reguł edycji. Pole lub etap wskazuje, co poprawić; błędy blokują plan lub wynik, a ostrzeżenia opisują eksperymentalne lub nietypowe wybory. Popraw zakresy, identyfikatory i wymagane nazwy, wczytaj odniesienia do przedmiotów, wybierz zgodne rekordy i zastosuj oczekujące położenie lub efekty przed ponownym planem. Brak odniesienia może wynikać ze zmiany szablonu lub danych gry. Nie podstawiaj zgadywanych surowych identyfikatorów.

[Wyjaśnienia, komunikaty i pliki źródłowe tych kodów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/codes-new_item.txt)

Kody, których dotyczą powyższe wskazówki: `authoring.invalid`, `body_visibility.invalid`, `bonuses.levels`, `bonuses.range`, `buy_price.duplicate`, `buy_price.level`, `buy_price.not_in_template`, `buy_price.range`, `desc_key.needed`, `desc_key.same_as_name`, `effect.emitters.invalid`, `effect.layer.invalid`, `effect.layers.limit`, `effect.look.color`, `effect.look.unproven`, `effect.look.{name}`, `effect.offset`, `effect.rotation`, `effect.scale`, `effect.shape`, `effect.unknown`, `effect.unproven`, `enhancement.own_unproven`, `enhancement.shared`, `glow.invalid`, `icon.generated_for_template_model`, `internal_name.empty`, `internal_name.same_as_template`, `internal_name.shape`, `internal_name.taken`, `item_behavior.invalid`, `item_definition.invalid`, `item_groups.ignored`, `item_groups.unknown`, `item_inventory.invalid`, `item_key.range`, `item_key.taken`, `item_property.range`, `item_settings.invalid`, `item_settings.use_model`, `item_stats.invalid`, `max_stack.range`, `model_placement_not_applied`, `names.empty`, `names.english_missing`, `names.language_unknown`, `placement.insert_unsupported`, `placement.none`, `placement.old_item_missing`, `placement.old_item_not_in_store`, `placement.price`, `placement.price_ignored`, `placement.price_missing`, `placement.stock_count`, `placement.store_missing`, `placement.store_unknown`, `placement.swap_not_for_dmm`, `price.duplicate`, `price.not_in_template`, `price.range`, `recipes.inputs`, `recipes.keys`, `recipes.outputs`, `rewards.route`, `shader_controls.invalid`, `slots.capacity`, `slots.experimental`, `slots.no_stat_block`, `slots.range`, `slots.too_many`, `slots.unknown_material`, `sockets.no_stat_block`, `sockets.not_gear`, `sockets.range`, `sockets.too_many`, `sockets.unknown_item`, `sockets.unproven`, `stat.duplicate`, `stat.level`, `stat.not_in_template`, `stat.range`, `stat.unknown_status`, `stem.same_as_template`, `stem.shape`, `stem.taken`, `stem.unused`, `surface_settings.invalid`, `template.mismatch`, `template.missing`, `template.no_owned_stems`, `template.no_stat_block`, `template.not_equipment`, `template.placement`, `template.unknown`, `translucency.invalid`, `variant.dye`, `variant.glow`, `variant.material`, `variant.placement`, `variant.shader_controls`, `variant.translucency`, `variant_placement_not_applied`, `{field_name}.shape`, `{field_name}.taken`, `{field_name}.unconventional`

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Kontrola tekstur DDS</strong></summary>

Kontrole sprawdzają nagłówek DDS, format, wymiary, mipmapy i dane przed użyciem lub eksportem. Błędy fatal odrzucają niebezpieczne dane. Eksportuj z oryginalnej tekstury w obsługiwanym formacie z pełnym łańcuchem mipmap; sprawdź ucięte pliki i miejsce na dysku. Zachowuj mapy techniczne. Poprawne dane lub wymagana rejestracja PATHC są informacjami o formacie, nie zgłoszeniami uszkodzenia.

[Wyjaśnienia, komunikaty i pliki źródłowe tych kodów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/codes-dds.txt)

Kody, których dotyczą powyższe wskazówki: `bad_dimensions`, `bad_header_size`, `bad_magic`, `bad_pixel_format_size`, `depth_zero`, `dx10_header_too_short`, `effective_last4`, `header_too_short`, `last4_mismatch`, `mip_count_zero`, `missing_mips`, `non_power_of_two_dims`, `overlay_patched`, `payload_size_valid`, `payload_truncated`, `requires_pathc`, `unknown_alpha_layout`, `unknown_dxgi_format`, `unknown_fourcc`, `unknown_luminance_layout`, `unknown_pixel_format_flags`, `unknown_rgb_layout`

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materiały i powiązania tekstur</strong></summary>

Diagnostyka pochodzi z kontroli importowanych materiałów, syntezy podglądu i kontroli materiałów pakietu. Przyczyną mogą być brakujące pliki, złe role tekstur, nieobsługiwane funkcje shaderów lub zmienione pliki towarzyszące. Podłącz właściwe tekstury i sprawdź alfę, przestrzeń barw, mapy normalnych i spakowane kanały. Informacje o syntezie lub zastępstwie opisują decyzje podglądu, nie dowodzą uszkodzenia moda. Sprawdź materiał i eksportowane zależności; udany podgląd nie potwierdza zgodności z grą.

[Wyjaśnienia, komunikaty i pliki źródłowe tych kodów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/codes-materials.txt)

Kody, których dotyczą powyższe wskazówki: `base_texture_used_as_emissive`, `compiler_failed`, `compiler_fallback`, `compiler_manifest_invalid`, `compiler_owner_conservation_failed`, `generated_base_luminance_capped`, `generated_channel_encode_failed`, `generated_channel_missing`, `generated_channel_outside_owned_root`, `inspection_failed`, `material_synthesis_budget_exceeded`, `material_synthesis_fallback`, `missing_payload`, `multi_role_texture_binding`, `neutral_metal_base_synthesized`, `no_reliable_full_base_albedo`, `normal_format_not_bc5`, `normal_srgb_format`, `normal_y_policy`, `normal_y_policy_unconfirmed`, `source_alpha_from_texture_channel`, `source_alpha_intent_without_opacity_evidence`, `source_alpha_without_opacity_texture`, `source_base_texture_bound_as_emissive`, `source_base_texture_bound_as_normal`, `source_emissive_scalar_no_texture`, `source_legacy_fixed_function_workflow`, `source_material_response_texture_bound_as_base`, `source_missing_base_color`, `source_missing_emissive`, `source_missing_metalness`, `source_missing_roughness`, `source_missing_roughness_metalness`, `source_missing_{channel}`, `source_packed_a_channel_technical`, `source_spec_gloss_derived_material_channels`, `source_spec_gloss_texture_as_base_color`, `source_spec_gloss_texture_bound_as_base`, `source_vertex_alpha_opacity`, `source_vertex_color_present`, `technical_slot_srgb_format`, `texture_bound_to_visible_and_technical_roles`, `texturelayer_kept_masked`, `uncompressed_channel_order`, `visible_color_linear_format_review`, `visible_color_technical_format`

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Niezależne przedmioty i dowody dotyczące zapisów gry</strong></summary>

To diagnostyka izolacji i dowodów dla eksperymentalnych niezależnych przedmiotów. Opisuje współdzielone pliki, zależności oraz zmienione lub niepełne dowody sesji; nie potwierdza bezpieczeństwa zapisów gry. Przywróć spójny zestaw pakietów i odpowiadające potwierdzenie, zachowaj zweryfikowane kopie i użyj udokumentowanego odzyskiwania. Nie zmieniaj potwierdzenia, by ukryć rozbieżność, ani nie usuwaj przedmiotu z zapisu tylko na podstawie informacji diagnostycznej.

[Wyjaśnienia, komunikaty i pliki źródłowe tych kodów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/codes-independent.txt)

Kody, których dotyczą powyższe wskazówki: `borrowed-contribution-resources`, `existing-content-edits`, `no-new-item`, `package-dependency`, `shared-file-composition`, `shared-integration`, `unverified-resource-assessment`, `unverified-resource-boundaries`

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Diagnostyka przechwytywania i porównywania</strong></summary>

Identyfikatory pochodzą z narzędzi przechwytywania i porównywania. Niektóre oznaczają sukces, inne niedostępne lub odmienne od wzorca okno, obraz albo porównanie. Sprawdź okno docelowe, fokus, uprawnienia przechwytywania i zgodne warunki odniesienia. Różnice koloru i jasności to wskazówki do przeglądu, nie automatyczne poprawki ani dowód zgodności wyglądu z grą. Zachowaj oryginalny obraz i szczegóły.

[Wyjaśnienia, komunikaty i pliki źródłowe tych kodów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/codes-capture.txt)

</details>

<a id="error_messages_archive"></a>

### Komunikaty błędów archiwów

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/archive.txt)

<a id="error_messages_formats"></a>

### Komunikaty błędów formatów plików

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/formats.txt)

<a id="error_messages_mesh"></a>

### Komunikaty błędów siatki i edycji

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/mesh.txt)

<a id="error_messages_materials"></a>

### Komunikaty błędów materiałów

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/materials.txt)

<a id="error_messages_textures"></a>

### Komunikaty błędów tekstur

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/textures.txt)

<a id="error_messages_items"></a>

### Komunikaty błędów tworzenia przedmiotów

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/items.txt)

<a id="error_messages_placement"></a>

### Komunikaty błędów rozmieszczania i animacji

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/placement.txt)

<a id="error_messages_packages"></a>

### Komunikaty błędów pakietów i odzyskiwania

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/packages.txt)

<a id="error_messages_independent"></a>

### Komunikaty błędów niezależnych przedmiotów i programu ładującego

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/independent.txt)

<a id="error_messages_translations"></a>

### Komunikaty błędów tłumaczenia i dostawców

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/translations.txt)

<a id="error_messages_settings"></a>

### Komunikaty błędów ustawień i uruchamiania

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/settings.txt)

<a id="error_messages_capture"></a>

### Komunikaty błędów przechwytywania i badań

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/capture.txt)

<a id="error_messages_other"></a>

### Pozostałe komunikaty błędów aplikacji

[Otwórz pełną listę komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/other.txt)

<a id="external_errors"></a>

### Błędy Windows i narzędzi zewnętrznych

Zachowaj pełny komunikat, nazwę narzędzia, operację i system oznaczeń błędu. Błąd Windows, status HTTP, HRESULT, status natywny i kod zakończenia procesu to różne systemy. Ten sam numer może znaczyć w każdym coś innego; sam kod 1 lub 2 nie identyfikuje błędu CDMW.

W błędach plików Windows 2 lub 3 zwykle oznacza brak pliku lub ścieżki; 5 odmowę dostępu; 32 lub 33 konflikt współdzielenia lub blokady; 112 pełny dysk; 123 lub 206 nieprawidłową albo zbyt długą nazwę. Sprawdź wskazaną ścieżkę i działanie. Znaczenia te dotyczą numerów Win32, a nie dowolnych kodów zakończenia procesu.

Błędy ładowania Windows 126, 127 lub 193 mogą wskazywać brak zależności, brak punktu wejścia lub niezgodny program. Wskazany program może istnieć, mimo że brakuje jego zależności. Przywróć kompletną, pasującą dystrybucję i sprawdź szczegóły uruchomienia programu pomocniczego.

NTSTATUS 0xC0000005 oznacza naruszenie dostępu; 0xC000007B nieprawidłowy format pliku wykonywalnego; 0xC0000135 brak DLL; 0xC0000142 błąd inicjalizacji DLL. Dziennik może pokazać tę samą wartość 32-bitową jako liczbę dziesiętną ze znakiem. Zachowaj dziennik awarii i wersję: wartości wskazują rodzaj awarii, nie winny plik ani pewne rozwiązanie.

Dla NCNN, chaiNNer, Blender, OpenImageIO, konwerterów audio i innych narzędzi zewnętrznych zachowaj wersję programu, etap polecenia, status zakończenia i standardowe wyjście błędów. Sprawdź model, format wejścia, ścieżkę wyjścia i wymagania narzędzia. CDMW nie może nadać uniwersalnego znaczenia każdemu komunikatowi innego programu.

Przy błędach HTTP lub dostawców SI zachowaj status i typ błędu dostawcy. Błędy uwierzytelniania, limity żądań, niedostępne modele, nieprawidłowe żądania i awarie serwera wymagają różnych działań. Stosuj aktualną dokumentację dostawcy i instrukcje ponawiania. Nie publikuj danych logowania i nie zakładaj, że powtarzanie nieprawidłowego żądania je naprawi.

Gdy nie ma kodu ani przydatnych szczegółów, użyj Zgłoś problem i dołącz sprawdzony raport diagnostyczny. Opisz kliknięte polecenie, typ danych, oczekiwany wynik i czy niezmieniony oryginał również powoduje błąd. Brak kodu nie oznacza sukcesu operacji.

[Dokumentacja błędów systemowych Windows](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-) · [Dokumentacja NTSTATUS systemu Windows](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/596a1078-e883-4972-9bbc-49e60bebca55)

<a id="errors-recovery"></a>

<details>
<summary><strong>Wskazówki rozwiązywania błędów</strong></summary>

[Otwórz kroki rozwiązywania tych komunikatów](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/recovery.txt)

</details>

[↑ Zawartość](#contents)

---

<a id="guide-contributing"></a>

## Współtworzenie

<a id="contributing"></a>

1. Wymagania programistyczne i zasady zgłaszania opisuje przewodnik współtworzenia w repozytorium.

- Opisz zadanie, oczekiwany wynik i odtwarzalny przykład.

1. Ogranicz zmiany kodu do tematu i uruchom kontrole dotyczące zmienionego zachowania.

- Osobno raportuj kontrole źródeł, pakietu, podglądu i gry.

1. Przy każdej edycji Pomocy lub Wiki na GitHubie utrzymuj obie wersje spójne we wszystkich 13 językach.

- Przed eksportem porównaj najnowszą opublikowaną Wiki ze wspólnym źródłem dokumentacji i wprowadź poprawki dokonane tylko na GitHubie z powrotem do Pomocy i jej tłumaczeń.
- Wygeneruj ponownie i sprawdź każdy przewodnik oraz opis diagnostyczny, a po autoryzowanej aktualizacji zweryfikuj opublikowaną Wiki.
- Istniejące pliki wykonywalne zachowują Pomoc, z którą zostały zbudowane, do czasu ponownej kompilacji.

1. Szczegółowe ustalenia dotyczące formatów przechowuj w publicznym dokumencie badawczym, a dokładne kontrakty w dokumentacji odpowiedzialnej funkcji.

> [!NOTE]
> Nie dodawaj zasobów gry, wypakowanych archiwów, prywatnej diagnostyki ani wyników kompilacji do zmian.

- Wrażliwe zgłoszenia podlegają polityce bezpieczeństwa.

- [Współtworzenie](https://github.com/Ratty123/CDMW-Full/blob/main/CONTRIBUTING.md)
- [Kompilacja ze źródeł](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#build-from-source)
- [Testy](https://github.com/Ratty123/CDMW-Full/blob/main/tests/README.md)
- [Bezpieczeństwo](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Zawartość](#contents)

---

CDMW `0.12.0-alpha.16` · `373a14a7be92`
