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
- [Rozmieszczanie i animacje](#guide-placement-and-animations)
- [Tekstury](#guide-textures)

**Narzędzia**

- [Zarządzanie modami](#guide-mod-management)
- [Niezależne przedmioty](#guide-independent-item-packages)
- [Tłumaczenia / Wyszukiwanie tekstowe](#guide-translations-and-text-search)
- [Eksplorator formatów / Badania](#guide-formats-and-research)

**Pomoc**

- [Profil i ustawienia](#guide-settings-and-profiles)
- [Rozwiązywanie problemów i ograniczenia](#guide-troubleshooting-and-reporting)
- [Współtworzenie](#guide-contributing)

</details>

---

<a id="guide-home"></a>

## Strona główna

[⬇ Download](https://github.com/Ratty123/CDMW-Full/releases) · [Źródło](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

<a id="start-here"></a>

### Zacznij tutaj

[Lista kontrolna pierwszego uruchomienia](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-getting-started) · [Utwórz nowy przedmiot](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-create-new-item) · [Edytor siatki](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-mesh-editor)

<a id="overview"></a>

### Przegląd

| Obszar | Narzędzia |
| --- | --- |
| Aktywa | [Utwórz nowy przedmiot](https://github.com/Ratty123/CDMW-Full/wiki/Polski#new_item_studio), [Przeglądarka archiwów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#archive_browser), [Biblioteka modeli](https://github.com/Ratty123/CDMW-Full/wiki/Polski#model_library), i [Kreator ikon](https://github.com/Ratty123/CDMW-Full/wiki/Polski#icon_creator) |
| Tworzenie | [Edytor siatki](https://github.com/Ratty123/CDMW-Full/wiki/Polski#mesh_editor), [Rozmieszczanie i animacje](https://github.com/Ratty123/CDMW-Full/wiki/Polski#placement_studio), i [Tekstury](https://github.com/Ratty123/CDMW-Full/wiki/Polski#workflow_overview) |
| Narzędzia | [Zarządzanie modami](https://github.com/Ratty123/CDMW-Full/wiki/Polski#mod_management) (w tym [Przepakuj](https://github.com/Ratty123/CDMW-Full/wiki/Polski#mod_package_retrofit)), [Eksplorator formatów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#format_explorer), [Tłumaczenia](https://github.com/Ratty123/CDMW-Full/wiki/Polski#translation_studio), [Badania](https://github.com/Ratty123/CDMW-Full/wiki/Polski#research), i [Wyszukiwanie tekstowe](https://github.com/Ratty123/CDMW-Full/wiki/Polski#text_search) |

- Podczas pierwszego uruchomienia wykonaj czynności opisane w sekcji [Lista kontrolna pierwszego uruchomienia](https://github.com/Ratty123/CDMW-Full/wiki/Polski#first_run_checklist).
- Kompaktowy obszar roboczy jest układem pierwszego uruchomienia; zapisany wybór układu Kompaktowego lub Klasycznego pozostaje nadrzędny.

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
- Łatanie archiwów wymaga wyraźnych działań i wykorzystuje kopie zapasowe, jeśli jest to możliwe; wyodrębnianie i podgląd są tylko do odczytu.

Jeśli nie masz pewności, czym jest plik, zaklasyfikuj go lub sprawdź w sekcji Badania przed przypisaniem agresywnego profilu przepływu pracy.

### Indeks dokumentacji

- [Lista kontrolna pierwszego uruchomienia](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-getting-started)
- [Indeks dokumentacji](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-tools-and-navigation)
- [Przeglądarka archiwów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-archive-browser)
- [Utwórz nowy przedmiot](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-create-new-item)
- [Edytor siatki](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-mesh-editor)
- [Tekstury](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-textures)
- [Rozmieszczanie i animacje](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-placement-and-animations)
- [Biblioteka modeli](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-model-library)
- [Kreator ikon](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-item-icons)
- [Zarządzanie modami](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-mod-management)
- [Niezależne przedmioty](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-independent-item-packages)
- [Tłumaczenia / Wyszukiwanie tekstowe](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-translations-and-text-search)
- [Eksplorator formatów / Badania](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-formats-and-research)
- [Profil i ustawienia](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-settings-and-profiles)
- [Rozwiązywanie problemów i ograniczenia](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-troubleshooting-and-reporting)
- [Często zadawane pytania](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-faq)
- [Współtworzenie](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-contributing)

[↑ Zawartość](#contents)

---

<a id="guide-getting-started"></a>

## Lista kontrolna pierwszego uruchomienia

<a id="first_run_checklist"></a>

1. W **Ustawienia > Wygląd**, wybierz język, wspólny motyw oraz układ Kompaktowy lub Klasyczny. Układ Kompaktowy jest domyślny przy pierwszym uruchomieniu; zapisany wybór pozostaje nadrzędny.
1. W **Ustawienia > Konfiguracja**, uruchom **Zainicjuj obszar roboczy** — jeśli chcesz, aby aplikacja utworzyła swoje zwykłe foldery robocze, a następnie sprawdź stan dołączonych i opcjonalnych komponentów pomocniczych.
1. W **Ustawienia > Ścieżki > Lokalizacje archiwów**, ustaw **Gra / Pakiet** na folder Crimson Desert lub katalog główny pakietów przed pierwszym skanowaniem Przeglądarki archiwów.
1. Najpierw otwórz narzędzie **Przeglądarka archiwów** i rozpocznij eksplorację tylko do odczytu: przeskanuj, przefiltruj, wyświetl podgląd, sprawdź łącza Rodziny zasobów i wyodrębnij małą próbkę przed otwarciem narzędzia do tworzenia.
1. Otwórz [Indeks dokumentacji](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-tools-and-navigation) lub wyszukaj narzędzie.
1. W obszarze **Tekstury > Zwiększ rozdzielczość**, ustaw **Katalog główny oryginalnych DDS**, **Katalog główny PNG**, i **Katalog główny wyjścia**. Najpierw użyj ustawienia **Wyłączone** a następnie użyj skonfigurowanego narzędzia **Real-ESRGAN NCNN** lub **chaiNNer** jako zaplecza.
1. Pozostaw włączone zasady ochrony tekstur i reguły automatyczne, sprawdź podgląd planu oraz przetestuj małą, przefiltrowaną partię przed jej rozszerzeniem.
1. Traktuj działania instalacji i łatania archiwów jako świadome operacje zapisu: sprawdź cel, potwierdzenie, kopię zapasową i tryb wyjścia. Zwykły podgląd, wyodrębnianie i tworzenie luźnych pakietów nie modyfikują archiwów.
1. Gdy konfiguracja będzie stabilna, wyeksportuj profil aplikacji z **Ustawienia > Ogólne** tak, aby ścieżki, preferencje, język i układ można było przywrócić razem.

Jeśli coś się nie powiedzie, otwórz [Rozwiązywanie problemów i ograniczenia](https://github.com/Ratty123/CDMW-Full/wiki/Polski#troubleshooting) i sprawdź dziennik aktywności przed zmianą wielu ustawień na raz.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Zawartość](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Indeks dokumentacji

| Nazwa | Ścieżka |
|---|---|
| [Przeglądaj archiwa](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-archive-browser) | Aktywa > Przeglądaj archiwa |
| [Utwórz nowy przedmiot](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-create-new-item) | Aktywa > **Utwórz** nowy przedmiot |
| [Biblioteka modeli](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-model-library) | Aktywa > Biblioteka modeli |
| [Ikony przedmiotów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-item-icons) | Aktywa > Ikony przedmiotów |
| [Edytor siatki](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-mesh-editor) | Tworzenie > Edytor siatki |
| [Szkice i mody](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-mesh-editor) | Tworzenie > **Szkice i mody** |
| [Rozmieszczanie i animacje](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-placement-and-animations) | Tworzenie > Rozmieszczanie i animacje |
| [Tekstury](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-textures) | Tworzenie > Tekstury |
| [Zarządzanie modami](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-mod-management) | Narzędzia > Zarządzanie modami |
| [Sprawdź formaty plików](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-formats-and-research) | Narzędzia > Sprawdź formaty plików |
| [Edytuj tłumaczenia](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-translations-and-text-search) | Narzędzia > **Edytuj** tłumaczenia |
| [Badanie zasobów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-formats-and-research) | Narzędzia > Badanie zasobów |
| [Szukaj tekstu w plikach](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-translations-and-text-search) | Narzędzia > Szukaj tekstu w plikach |

### Indeks dokumentacji

- [Crimson Desert Mod Workbench · Dokumentacja](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-home)
- [Lista kontrolna pierwszego uruchomienia](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-getting-started)
- [Przeglądarka archiwów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-archive-browser)
- [Utwórz nowy przedmiot](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-create-new-item)
- [Edytor siatki](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-mesh-editor)
- [Tekstury](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-textures)
- [Rozmieszczanie i animacje](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-placement-and-animations)
- [Biblioteka modeli](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-model-library)
- [Kreator ikon](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-item-icons)
- [Zarządzanie modami](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-mod-management)
- [Niezależne przedmioty](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-independent-item-packages)
- [Tłumaczenia / Wyszukiwanie tekstowe](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-translations-and-text-search)
- [Eksplorator formatów / Badania](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-formats-and-research)
- [Profil i ustawienia](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-settings-and-profiles)
- [Rozwiązywanie problemów i ograniczenia](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-troubleshooting-and-reporting)
- [Często zadawane pytania](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-faq)
- [Współtworzenie](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-contributing)

[↑ Zawartość](#contents)

---

<a id="guide-faq"></a>

## Często zadawane pytania

<a id="faq"></a>

##### Czy muszę instalować konwerter DDS?

- Nie.
- Pakiety CDMW **cd-texture-dx.exe** i użyj go we wszystkich procesach podglądu i przebudowy DDS.

##### Czy powinienem skalować każdą teksturę?

- Nie.

1. Zacznij od widocznego koloru, interfejsu użytkownika lub tekstur emisyjnych.

- **Normalne**, maski upakowane, wektory, mapy wysokości i mapy przemieszczeń powinny zazwyczaj zachować priorytet, chyba że znasz rodzinę.

##### Kiedy powinienem używać narzędzia Zastępowanie tekstur?

1. Użyj go do jednorazowego edytowania zamienników PNG/DDS.
1. Użyj przepływu pracy z teksturami do wsadowego przebudowy lub wsadowego skalowania luźnego drzewa DDS.

##### Jaki jest najbezpieczniejszy pierwszy backend?

1. Użyj **Wyłączone** pierwszy, który sprawdza ścieżki i zachowanie odbudowy DDS.

- Następnie przetestuj bezpośrednio **Real-ESRGAN NCNN** lub znanym dobrze **chaiNNer** łańcuch w małym podzbiorze.

##### Dlaczego zmieniła się jasność lub szczegóły wyjściowe?

- Ekskluzywne modele i tryby korekcji mogą zmieniać jasność, kontrast, alfa lub szczegółowość.

1. Porównaj z oryginałem, przetestuj inny model, zmniejsz agresywne ustawienia lub wypróbuj korekcję Source Match dla widocznych tekstur.

##### Czy aplikacja może bezpośrednio łatać archiwa?

Tylko w przypadku obsługiwanych przepływów pracy.

> [!NOTE]
> Zwykłe przeglądanie, podgląd i wyodrębnianie są dostępne tylko do odczytu; działania łatania wymagają wyraźnego potwierdzenia i korzystania z obsługi tworzenia kopii zapasowych/przywracania, jeśli są zaimplementowane.

##### Gdzie są przechowywane ustawienia?

- Plik konfiguracyjny i pamięć podręczna są przechowywane obok pliku wykonywalnego lub źródła lokalnego.
- Zobacz [Ustawienia, pliki i zależności](https://github.com/Ratty123/CDMW-Full/wiki/Polski#profile_settings).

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

</details>

<a id="archive_browser"></a>

### Przeglądarka archiwów

- **Przeglądarka archiwów** to w aplikacji miejsce do sprawdzania danych pakietu Crimson Desert.
- Może przeglądać archiwa w widoku płaskim lub drzewiastym, bezpośrednio wyświetlać podgląd wielu obsługiwanych formatów, wyodrębniać pliki, a w przypadku obsługiwanych przepływów pracy albo łatać archiwa gier, albo zapisywać luźne dane wyjściowe gotowego moda z potwierdzeniem i obsługą kopii zapasowych.

> [!WARNING]
> - **Uwaga dotycząca pierwszego skanowania:** ustaw **Ustawienia > Ścieżki > Lokalizacje archiwów > Gra/pakiet** najpierw.
> - Opcjonalne globalne indeksowanie plików towarzyszących może zająć dużo czasu, ponieważ odczytuje wiele plików materiałów w celu zbudowania połączeń z odwrotną teksturą.
> - Jeśli to włączysz, poczekaj, aż się zakończy; liczba procesów roboczych i zachowanie pamięci podręcznej są konfigurowane w **Ustawienia > Wydajność**.

| Obszar | Do czego służy | Typowe działania |
| --- | --- | --- |
| Pliki archiwum | Indeks wpisów pakietów z możliwością przeglądania. | Filtruj, sortuj kolumny, zmieniaj rozmiar kolumn, przełączaj płaskie/foldery/kategorie, wybierz pliki lub foldery i przeczytaj **Stan** kolumna stanu aktywnego moda/oryginalnego/cieniowanego duplikatu. |
| Podgląd | Szybkie spojrzenie na wybrany zasób. | Wyświetlaj obrazy, kodowany kolorami tekst/podsumowania XML/HKX, podsumowania binarne, audio/wideo, modele 3D i kontekst materiałowy pochodzący z pliku towarzyszącego. |
| Rodzina aktywów | Mapa połączeń na żądanie dla wybranego zasobu. | Kliknij **Rodzina aktywów** aby załadować lub ukryć listę powiązań tekstur, plików materiałów, szkieletów, animacji, metadanych, pakietów, stanu rozdzielczości i liczników użycia bez zmniejszania początkowej szerokości podglądu. |
| Szczegóły | Uporządkowane metadane i diagnostyka. | Sprawdź rozmiary, kompresję, etykiety pakietów, ciągi znaków, podsumowania importu, podgląd diagnostyki i ostrzeżenia. |
| Wyszukiwarka przedmiotów | Wizualne wyszukiwanie przedmiotów w oparciu o informacje o przedmiocie, lokalizację, ikony i powiązania w archiwum. | Wyszukaj według nazwy/kategorii przedmiotu, przeglądaj ikony, wróć do wpisów archiwum i wybierz źródło umieszczenia spośród rozwiązanych zasobów przedmiotów. |
| Akcje siatki | Inspekcja, eksport i bezpośrednie tworzenie siatki. | Otwórz w Edytor siatki, wyeksportuj OBJ/FBX i zależności, sprawdź referencje i oddziel niepowiązane przepływy pracy HKX/umieszczania. |
| Rozmieszczanie i animacje | Przegląd rozmieszczenia sprzętu i animacji. | Otwórz dedykowany obszar roboczy z poziomu tworzenia. Akcje HKX są chwilowo nieobecne w menu kontekstowym Narzędzia i plików; kontrola w trybie tylko do odczytu pozostaje dostępna. |

- Skanuj katalogi główne pakietów i lokalnie buforuj wykryty indeks archiwum.
- Filtruj według ścieżki, pakietu, folderu, prawdopodobnej roli, rozmiaru i możliwości podglądu, a następnie w razie potrzeby przełączaj między przeglądaniem płaskim i drzewiastym.
- Otwórz **Stan** kolumna opisująca duplikaty od menedżerów modów, takich jak DMM: aktywny mod wiersze zastępują oryginały, występują zacienione wiersze, ale nie jest to aktywny ładunek, a wiersze dodane przez mod nie mają oryginalnego odpowiednika.
- Przeglądaj obsługiwane DDS/obrazy, pliki tekstowe, zasoby strukturalne, takie jak `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, podsumowania HKX/Havok, audio/wideo i zasoby modeli, takie jak `.pam`, `.pamlod`, i `.pac`.
- Wyodrębnij wybraną lub przefiltrowaną zawartość do luźnych folderów.
- Użyj **Wyszukiwarka przedmiotów** kiedy nazwa/kategoria/ikona jest lepszym punktem wyjścia niż nieprzetworzona ścieżka; jeśli to możliwe, kategorie zbroi i sprzętu dla koni są ustalane na podstawie nazw przedmiotów, identyfikatorów i metadanych gry.
- Użyj **Wyszukiwarka ciał i twarzy** do przeglądania modeli i wariantów wyglądu, w tym stworzeń i wierzchowców, z miniaturami i niezależnym interaktywnym podglądem.
- Inspekcja referencyjnych tekstur modelu, eksport obsługiwanych siatek jako OBJ/FBX z zależnościami lub otwarcie ich bezpośrednio w narzędziu Edytor siatki. Zastępowanie/podgląd importu, zamiana, edycja materiałów i przekazywanie narzędzi tekstur nie są akcjami siatki narzędzia Przeglądarka archiwów.
- Użyj [Rozmieszczanie i animacje](https://github.com/Ratty123/CDMW-Full/wiki/Polski#placement_studio) aby przejrzeć rozmieszczenie obsługiwanego sprzętu, gniazda i wymianę animacji.
- Sprawdź i wyodrębnij wpisy DDS bez ich edycji, załataj obsługiwane wpisy audio i przywróć kopie zapasowe utworzone przez obsługiwane operacje łatania inne niż tekstury.
- Użyj sekcji Tekstury do edycji, zmiany koloru, zwiększania rozdzielczości i przeglądu zamienników.

- Nie każdy format archiwum można edytować.
- Obsługa przeglądania i podglądu jest szersza niż obsługa łatek, więc użyj widocznych akcji obok podglądu, aby zobaczyć, co jest aktualnie dostępne dla wybranego wpisu.

<a id="archive_guides"></a>

### Przeglądarka archiwów — przewodniki

#### Skanuj pakiety

1. Ustaw katalog główny pakietu **Ustawienia > Ścieżki > Lokalizacje archiwów**. Powinien to być folder Crimson Desert lub katalog główny pakietu zawierający pliki archiwów gry.
1. Kliknij **Skanuj**. Przy ponownym skanowaniu użyj wyniku z pamięci podręcznej, jeśli pliki pakietu się nie zmieniły.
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

#### Znajdowanie ciał i twarzy

- Po skanowaniu otwórz **Wyszukiwarka ciał i twarzy**.

1. Wybierz **Ciała** lub **Ściany**, następnie **Unikatowe zasoby** lub **Warianty wyglądu**.

- Szukaj nazw, ID lub ścieżek, a wyniki zawężaj według komponentu, rodziny i stanu rozpoznania.

- **Używane przez / Komponenty** łączy współdzielone siatki z wyglądami.
- **Pokaż dokładne pliki** lub **Pokaż powiązane pliki** przenosi wybór do przeglądarki archiwów w celu wypakowania lub eksportu.
- Miniatury ładują się podczas przeglądania.

- **Wygląd podstawowy** stosuje obsługiwany kontekst; pełna personalizacja nie jest odtwarzana.
- **Tekstury niedostępne** oznacza podgląd samej geometrii.
- Wbudowane twarze używają swojego ciała, a nierozpoznane modele pozostają na liście z dowodami źródłowymi.

> [!NOTE]
> Po odświeżeniu archiwów otwórz wyszukiwarkę ponownie.

- **Eksportuj FBX…** eksportuje wybrane modele jako pliki FBX, każdy z kształtem twarzy, jaki nadaje mu wybrany wygląd.

1. Wybierz folder wyjściowy; następny eksport zacznie się w nim.

- **Wygląd Kliffa z Character Creator…** eksportuje wygląd, który mod Character Creator autorstwa Khione95 nadaje Kliffowi, jako jeden plik FBX na część (ciało, głowa, włosy i broda), każdy z kształtem twarzy nadanym przez prefabrykat z gry.
- Odczytuje pliki moda w `bin64\CharacterCreator` i niczego tam ani w zapisach gry nie zmienia.
- Przycisk jest dostępny, gdy mod jest zainstalowany; wybierz folder wyjściowy, a wynik wypisze pliki każdej części.

Wzrost, skala głowy, kolory i suwaki są podawane, ale nie są stosowane do plików FBX.

> [!NOTE]
> - Odczytywany jest tylko wygląd Kliffa, ponieważ profile Damiane i Oongki nie docierają do tych postaci w grze.
> - CDMW odczytuje Character Creator 9.1.16 i odrzuca inne wersje.

| Cel | Użyj | Notatki |
| --- | --- | --- |
| Znajdź model postaci lub przedmiotu | Wyszukiwanie według rdzenia pliku, folderu lub nazwy w grze; użyj **Nazwa przedmiotu** kolumna, jeśli jest dostępna. | Etykietka narzędzia identyfikuje bezpośrednie nazwy i wywnioskowane dowody nawigacji bez konieczności poświęcania drugiej kolumny tabeli na pewność. |
| Powiedz, który duplikat jest aktywny | Przeczytaj **Stan** kolumna. | **Aktywny mod** to ładunek zastępczy aktualnie wygrywający z oryginałem; **Przyciemniony oryginał** lub **Przesłonięty mod** oznacza, że priorytet ma inny wiersz z tą samą ścieżką wirtualną. |
| Znajdź tekstury używane przez model | Wybierz model i kliknij **Rodzina aktywów**. | Rozwiązany oznacza, że aplikacja znalazła wpis w archiwum; częściowe oznaczają, że metadane istnieją, ale niektóre dekodowane tekstury lub dane archiwum są niekompletne. |
| Przejrzyj rozmieszczenie sprzętu | Otwórz **Rozmieszczanie i animacje**. | Przygotuj element docelowy i zamiennik, porównaj ich rozmieszczenie i animację, a następnie przejrzyj dokładne pliki przed eksportem. |
| Znajdź wartości materiałów | Spójrz dla `.pac_xml`, `.pam_xml`, `.pamlod_xml`lub `.pami` pliki towarzyszące. | Sprawdź plik towarzyszący i jego rodzinę zasobów jako kontekst tylko do odczytu. Edytor siatki oferuje eksperymentalną poświatę, półprzezroczystość i eksperymenty z shaderami dla obsługiwanych części z przechwyconymi zależnościami materiałów. |
| Zrozumienie wybranego plik | Otwórz **Szczegóły**. | Szczegóły obejmują pakiet, rozmiar nieprzetworzony/przechowywany, kompresję, podgląd diagnostyki, czytelne ciągi znaków i podsumowania importu. |

#### Zmodyfikowane duplikaty i aktywne wiersze

- Gdy oryginalne i zmodyfikowane pakiety zawierają tę samą ścieżkę wirtualną, przeglądarka udostępnia oba wiersze, dzięki czemu możesz dokładnie sprawdzić, co istnieje.
- **Aktywny mod** i **Aktywny oryginał** zaznacz wiersz, który aktualnie wygrywa dla tej ścieżki wirtualnej. **Zacienione** wiersze mają niższy priorytet. **Dodane przez mod** oznacza, że plik istnieje tylko w pakiecie mod.
- Użyj tego przed wyodrębnieniem lub zamianą plików, aby wiedzieć, czy szukasz oryginalnych danych gry, czy zamiennika DMM/menedżera modów.

#### Wyodrębnij lub przekaż

- **Eksportuj wybrane** to najbezpieczniejsza ścieżka dla małej liczby plików.
- **Eksportuj wszystko** lub ekstrakcja filtrowana jest przydatna po sprawdzeniu, czy filtr pasuje dokładnie do oczekiwań.
- Wyodrębnij obsługiwany plik DDS/images w razie potrzeby, a następnie otwórz bezpośrednio dedykowane narzędzie do teksturowania. Przeglądarka archiwów utrzymuje przetwarzanie tekstur poza normalną powierzchnią działania.

- Łatanie archiwum jest celowo oddzielone od normalnego przeglądania.
- Działania łatania pojawiają się tylko w przypadku obsługiwanych formatów i wymagają wyraźnego potwierdzenia oraz tworzenia kopii zapasowych/przywracania, jeśli jest to możliwe.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

[↑ Zawartość](#contents)

---

<a id="guide-create-new-item"></a>

## Utwórz nowy przedmiot

<details>
<summary>Indeks dokumentacji</summary>

- [Szablon](#new_item_studio-1)
- [Tożsamość](#new_item_studio-2)
- [Model i rozmieszczenie](#new_item_studio-3)
- [Statystyki i ceny](#new_item_studio-4)
- [Efekty i korzyści](#new_item_studio-5)
- [Dystrybucja](#new_item_studio-6)
- [Wyjście](#new_item_studio-7)
- [Rozwiązywanie problemów](#new_item_studio-8)

</details>

<a id="new_item_studio"></a>

**Utwórz nowy przedmiot** tworzy nowe wyposażenie lub przedmiot użytkowy na podstawie obsługiwanego szablonu gry.

1. **Szablon**: wyszukiwanie nazw wewnętrznych, kluczy przedmiotów, typów wyposażenia lub dowolnej dostępnej nazwy języka gry. W tabeli wyświetlane są angielskie nazwy, jeśli są dostępne.
1. **Tożsamość**: zachowaj przydzielone identyfikatory lub wybierz opcję Ręcznie. Wymagane są nazwy angielskie; brakujące wpisy dotyczące języka przedmiotu wracają do języka angielskiego.
1. **Model i rozmieszczenie**: zachowaj szablon lub zaimportuj glTF, GLB, OBJ, DAE, FBX lub ZIP. FBX wymaga skonfigurowanego konwertera. Przejrzyj rozmieszczenie, materiały, warianty, barwniki i ikonę.
1. **Statystyki i ceny**: porównaj surowe wartości gry z szablonem. Zaawansowane zmiany statystyk pozostają w fazie eksperymentalnej.
1. **Efekty i korzyści**: wybieraj zalety rozgrywki niezależnie od efektów wizualnych. Domyślny limit to cztery atuty; od pięciu do ośmiu wymaga trybu eksperymentalnego. Przed planowaniem zastosuj etapowe rozmieszczenie efektów.
1. **Dystrybucja**: sprawdź sklepy, przepisy wytwarzania, obsługiwane źródła nagród i grupy przedmiotów. Zapisane sposoby dystrybucji zostaną uwzględnione w końcowym planie.
1. **Wyjście**: **Utwórz** plan działa tylko do odczytu. Wyeksportuj pakiet moda albo przejrzyj i potwierdź instalację nakładki. **Utwórz** nowy przedmiot nie instaluje w oryginalnych archiwach gry.

Prawidłowe punkty mocowania szablonu są zachowywane.

> [!NOTE]
> Przenoszenie wag pancerza wymaga zgodnego szablonu lub zweryfikowanego ciała źródłowego; wyłącz fizykę szablonu i przejrzyj ostrzeżenia w **Utwórz** plan.

- Każda sekcja siatki jest ograniczona do 65,535 wierzchołków.
- Barwniki importowanego modelu są domyślnie wyłączone.

Zainstalowane nakładki usuwa wybraną instalację CDMW, zachowując pozostałe.

> [!NOTE]
> Konflikty współdzielonych plików i zależności receptur mogą zablokować usunięcie.

- Scal mody zapisuje osobny pakiet DMM ze zgodnych folderów modów.

> [!NOTE]
> Konflikty blokują eksport.

1. Używaj scalonego pakietu zamiast jego pakietów źródłowych.

- Sprawdź mody po aktualizacji gry porównuje zapisane oryginały z obecną grą.

1. Przejrzyj konflikty przed zapisaniem osobnego, zaktualizowanego pakietu DMM; mody źródłowe i pliki gry pozostają bez zmian.

> [!NOTE]
> Efekty są przybliżonym podglądem i nie dodają obrażeń od żywiołów.

> [!WARNING]
> Pomyślne zbudowanie moda lub uruchomienie gry nie potwierdza możliwości założenia przedmiotu ani jego wyglądu, statystyk czy działania w zapisanej rozgrywce.

<a id="new_item_studio-1"></a>

### Szablon

1. Zacznij od szablonu z tej samej rodziny wyposażenia.
1. Do pierwszej próby zachowaj jego oryginalny model, nadaj nazwę, wybierz jeden obsługiwany sklep i utwórz osobny pakiet.

- W ten sposób sprawdzisz tożsamość i dystrybucję przed dodaniem importowanej geometrii, materiałów lub efektów.

<a id="new_item_studio-2"></a>

### Tożsamość

1. Nazwa i opis widoczne dla gracza określają to, co zobaczy.

- Automatyczne identyfikatory techniczne unikają znanych kolizji; Instrukcja to opcja zaawansowana.
- Zmiana nazwy folderu moda zmienia metadane pakietu, a nie tożsamość przedmiotu.
- Aktualizacja istniejącego niezależnego pakietu wymaga jawnego zachowania tożsamości wybranego pakietu.

<a id="new_item_studio-3"></a>

### Model i rozmieszczenie

1. **Importuj** model wraz z teksturami, do których się odwołuje.

- FBX korzysta ze skonfigurowanego programu Blender.

1. Sprawdź każdą część i wariant; zbroje wymagają zgodnych wag deformacji oraz obsługiwanego szablonu lub ciała dawcy.

> [!NOTE]
> Sekcja nie może przekraczać 65 535 wierzchołków.

> [!WARNING]
> Działający podgląd sam w sobie nie potwierdza zgodności eksportu.

1. **Przesuń**, **Obróć** i **Skala** wybierają uchwyty podglądu.

- Pola liczbowe umożliwiają dokładne wartości; **Jednolita skala** zachowuje proporcje przy zmianie osi.

1. Obejrzyj postać referencyjną, rozmiar i mocowanie z kilku stron.
1. Wybierz **Zastosuj rozmieszczenie** przed **Zbuduj plan** i zastosuj ponownie po zmianie importowanego modelu lub jego położenia.

- Wygląd należy do wybranego wariantu modelu.

1. Osobno sprawdź materiały, tekstury, poświatę, przezroczystość i ikonę.

- Barwniki importowanych modeli są początkowo wyłączone.

> [!NOTE]
> - Płynna przezroczystość i malowane wycięcia mają różne wymagania shaderów; nakładające się przezroczyste powierzchnie i nieobsługiwana transmisja mogą wyglądać inaczej w grze.
> - Gra nie wyświetla poświaty na półprzezroczystych częściach.

1. Sprawdź ostrzeżenia materiałów w planie.

<a id="new_item_studio-4"></a>

### Statystyki i ceny

1. Przed zmianą porównaj surowe wartości z szablonem.

- Ceny i dane ulepszeń są oddzielne od wyglądu.

> [!WARNING]
> Zaawansowane statystyki, dodatkowe poziomy i premie są eksperymentalne; zaakceptowanie liczby przez edytor nie dowodzi, że gra odczytuje ją zgodnie z zamiarem.

- Ranga, Wymagany poziom i Maksymalna wytrzymałość dziedziczą szablon do chwili zmiany.
- **Reset** przywraca dziedziczenie.

> [!WARNING]
> Są to surowe wartości gry; niedostępne układy są wyłączone, a efekty w grze nie zostały zweryfikowane.

> [!NOTE]
> Receptury wyposażenia bez nadpisań zachowują zgodność z v1; rozszerzone ustawienia wymagają odpowiedniego czytnika v2.

- **Ustawienia** przedmiotu dodają materiały naprawcze, reguły przedmiotów, nagrody za ekstrakcję, akcje użycia, czasy odnowienia, ładunki i kwoty o pełnej szerokości.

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
> - **Ustawienia** wymagają item.definition w wersji 1 i zachowują wcześniejsze pakiety.
> - Brakujące lub niejednoznaczne odwołania są odrzucane.

> [!WARNING]
> Surowe selektory, identyfikatory walut, przypisanie, jednostki odrodzenia oraz wpływ na grę i zapisy pozostają niezweryfikowane.

- Dodatkowe zachowanie przedmiotu obejmuje klasyfikację, odnośniki, metadane, domyślne łupy, strony i oględziny, zdarzenia ekwipunku, mocowanie, walutę oraz warunkowe ikony i prefaby.

1. Wczytaj odwołania zachowania, wybierz pole i zaznacz Zastąp wybrane pole.

- **Edytuj** Wartość; dodawaj lub usuwaj wpisy list.
- Włącz sekcję tworzy dane opcjonalne; usunięcie ich korzenia je czyści.
- Odznacz, aby dziedziczyć.

> [!NOTE]
> **Ustawienia** wymagają item.behavior w wersji 1.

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

<a id="new_item_studio-5"></a>

### Efekty i korzyści

1. Przeglądaj efekty, filtruj według kategorii lub zachowania w czasie i obejrzyj wybrany efekt w podglądzie po umieszczeniu.
1. Sprawdź warstwy, emitery i punkty mocowania, a następnie zastosuj oczekujące zmiany przed planowaniem.

- Efekty wizualne i korzyści rozgrywki są oddzielne.

> [!WARNING]
> Zachowaj domyślny limit czterech korzyści, chyba że świadomie testujesz wyższy limit eksperymentalny.

> [!NOTE]
> Cząsteczki typu sprite ignorują nieużywane odwołania do siatek, więc brak plików siatek ich nie ukrywa.

- Cząsteczki siatkowe zachowują swoją geometrię.
- Smugi wstęgowe i ścieżki poruszających się emiterów nie są w pełni symulowane.
- Cząstki zależne od emitera nadrzędnego nie powstają, gdy jego liczba generowanych cząstek wynosi zero.
- Cząstki o nieskończonym czasie życia, takie jak płomień w Torch 4, pozostają w podglądzie tam, gdzie kończy się ich określony czas życia, i nadal odtwarzają swoją animację; sposób, w jaki gra porusza je później, nie został odczytany.
- Pętla, domyślnie włączone, ponownie odtwarza efekty odtwarzane jednorazowo.

<a id="new_item_studio-6"></a>

### Dystrybucja

1. Wybierz sposób uzyskania przedmiotu przez gracza: obsługiwany sklep, recepturę, nagrodę lub grupę przedmiotów.
1. Sprawdź ilości, ceny, składniki i zależności.

> [!WARNING]
> Zmiany receptur i nagród pozostają eksperymentalne.

- Poprawny rekord przedmiotu bez działającej ścieżki dystrybucji może nigdy nie stać się dostępny podczas zwykłej gry.

<a id="new_item_studio-7"></a>

### Wyjście

1. Wybierz typ wyjścia i ewentualny istniejący mod bazowy, a następnie wybierz **Zbuduj plan** pod stanem planu w sekcji Miejsce docelowe.
1. Przeczytaj planowane dodatki, zależności, ostrzeżenia i błędy blokujące.

- Zmiany przedmiotu, istniejącego moda bazowego lub wyboru pakietu przedmiotu usuwają plan, a stan podaje przyczynę.
- Folder wyjściowy, menedżer, nazwa moda i numer folderu nakładki są stosowane podczas zapisu i zachowują plan.

> [!NOTE]
> **Zbuduj plan** tylko odczytuje; eksport folderu, zapis pakietu i instalacja nakładki to osobne działania.

> [!WARNING]
> - **Folder moda** obsługuje CDUMM, JMM oraz DMM zależnie od kompilacji, z opcjonalnym ZIP-em.
> - DMM ponownie włączono do testów z nowszym menedżerem; zachowanie nowych przedmiotów i tekstur wymaga jeszcze sprawdzenia w grze.
> - Starsze kompilacje blokują tę ścieżkę.
> - Przed wyborem sprawdź zainstalowane wersje i informacje o wydaniu.

1. **Dodaj do istniejącego moda** celowo rozszerza wybrany pakiet.

- **Dołącz zamontowane przedmioty do nowego moda** kopiuje obsługiwane przedmioty z zainstalowanych nakładek do osobnego pakietu.

1. Sprawdź wszystkie dołączone przedmioty i archiwa oraz postępuj zgodnie z wygenerowanymi instrukcjami zastępowania i wycofywania zmian, zamiast jednocześnie włączać pakiety źródłowe i połączony.

Pakiet niezależnego przedmiotu zapisuje przenośny pakiet autorski .cditem, a nie archiwum gry.

> [!WARNING]
> Dodaj go w Zarządzanie modami, sprawdź **Zastosuj zmiany** i użyj udokumentowanej eksperymentalnej metody uruchamiania.

Instalacja fizyczna jest osobnym działaniem zaawansowanym.

> [!NOTE]
> Nierozstrzygnięte konflikty własności, brakujące zależności i nieobsługiwane moduły pozostają blokowane.

> [!WARNING]
> W Plikach współdzielonych przeskanuj niezależne przedmioty zainstalowane w archiwach, włącz JSON pól DMM V3 (eksperymentalne), a następnie Eksportuj zainstalowane przedmioty.

- Scalanie modów oferuje tę samą opcję dla zachowanych eksportów semantycznych.
- Opcja jest początkowo wyłączona.

> [!NOTE]
> Obsługiwane są tylko istniejące modele i ikony; inne zmiany są odrzucane.

- Nowe pozycje sklepu są dopisywane na końcu.

1. Zaimportuj lub ponownie wyeksportuj cdmw-source/cdmw-semantic.cditem przez CDMW, aby zachować oryginalne tożsamości, przypisane identyfikatory i dowody zależności.

Włącz pakiet DMM zamiast jego oryginalnych składników.

> [!NOTE]
> DMM nie wymusza skrótów źródeł przy montowaniu: po aktualizacji gry ponownie wyeksportuj pakiet i sprawdź dziennik.

> [!WARNING]
> Montowanie w DMM, działanie w grze i zgodność zapisów pozostają niezweryfikowane.

<a id="new_item_studio-8"></a>

### Rozwiązywanie problemów

- Pierwszy odczyt archiwów po tym, jak gra lub mod je zmieni, sprawdza buforowany katalog archiwów względem plików indeksu gry.
- Na wolnym dysku może to potrwać do minuty; kolejne odczyty używają tego wyniku, dopóki archiwa ponownie się nie zmienią.

- Jeśli **Zbuduj plan** zgłasza niezastosowane zmiany, wróć do kroku modelu lub efektu i zastosuj je.
- Przy brakujących teksturach sprawdź zależności importu.
- Przy niedostępnych formatach wyjściowych przeczytaj wymagania wybranego menedżera.

> [!NOTE]
> Rozróżniaj oryginalny model, pliki robocze, wyeksportowany pakiet i potwierdzenie instalacji, aby odzyskiwanie nie zależało od sesji podglądu.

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
- Modele wymagające pobrania lub zaimportowania są rozwiązywane przed otwarciem kroku Model przez **Utwórz** nowy przedmiot.
- Umieszczanie, przegląd materiałów, planowanie wyjścia i wszelkie decyzje dotyczące zmian w archiwum pozostają w **Utwórz** nowy przedmiot.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ Zawartość](#contents)

---

<a id="guide-item-icons"></a>

## Kreator ikon

<a id="icon_creator"></a>

**Kreator ikon** przekształca obraz źródłowy w zasób ikony przedmiotu, używając zgodnego celu archiwum jako formatu i ścieżki autoryzacji.

- Wybierz lub wyślij obraz, sprawdź jego dopasowanie i użyj wymiarów ikony docelowej oraz kontraktu DDS.
- Wygeneruj pakiet zastępczy dla istniejącej ikony lub pozwól, aby **Utwórz** nowy przedmiot użył wyniku dla nowego identyfikatora urządzenia.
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
- [Narzędzia do włosów (eksperymentalne)](#mesh_editor-7)
- [Szkielet i wagi](#mesh_editor-8)
- [Morfowanie i dopasowanie](#mesh_editor-9)
- [Zakończ edycję siatki](#mesh_editor-10)
- [Zapisane szkice i zbudowane mody](#mesh_editor-11)
- [Eksportuj plik siatki](#mesh_editor-12)
- [Zbuduj mod](#mesh_editor-13)
- [Skróty klawiszowe](#mesh_editor-14)

</details>

<a id="mesh_editor"></a>

**Edytor siatki** otwiera obsługiwane archiwum lub lokalne siatki we wbudowanym edytorze Rust/D3D12.

> [!NOTE]
> Brakujący lub niezgodny pomocnik blokuje edycję i oferuje opcję Ponów próbę.

<a id="mesh_editor-1"></a>

### Otwórz i edytuj siatkę

- Wybierz opcję Otwórz w edytorze siatki dla obsługiwanego PAC, PAM lub PAMLOD. Zaimportowana geometria korzysta z dostępnej trasy **Free Edit**.
- Używaj zaznaczania, transformacji, pędzli, topologii, czyszczenia, normalnych, UV, warstw i Morph & Refit, gdy są dostępne. Każdy wyłączony element sterujący wyjaśnia swoje ograniczenie.
- **Exact Game Asset** zachowuje chronione rekordy źródłowe. **Free Edit** umożliwia obsługiwane zmiany geometrii dla nowego, zatwierdzonego wyniku.
- Warstwy geometrii działają też w trybie Dokładny dla plików PAC: Kopiuj zaznaczenie i Wklej nową warstwę, a po zakończeniu każda kopia jest zapisywana w **Części** gry, z której pochodzi, tylko na najwyższym poziomie szczegółów. Kopia musi pozostać w granicach tej **Części**; PAM, PAMLOD i Archive Refit wymagają Edycji swobodnej dla nowej geometrii.
- **Wyjście**, obok **Zakończ edycję siatki** i na górze Narzędzi, pokazuje ścieżkę, którą podąża zakończenie edycji. Otwórz je, aby przełączać między Exact i **Free Edit**, wybrać folder pakietu **Free Edit** lub otworzyć pakiet w CDMW.
- Edycje i cofanie/ponawianie pozostają w izolowanej sesji do czasu, aż **Zakończ edycję siatki** zatwierdzi i opublikuje wynik. Uruchom ponownie weryfikację przed eksportowaniem zmienionej wersji.

1. Użyj **Orbitowanie**, aby poruszać widokiem bez edycji: przeciąganie prawym przyciskiem obraca widok, środkowym przesuwa, a kółko przybliża lub oddala.

- **Dopasowanie** kadruje całą siatkę, a **Kadruj zaznaczenie** zaznaczenie.
- **Bryła (z teksturą)** wymaga odnalezionych materiałów.
- Bryła + siatka, **Prześwietlenie**, **Normalne**, **Granice** i **Kości** udostępniają widoki do kontroli.

<a id="mesh_editor-2"></a>

### Części

1. Otwórz **Części**, aby znaleźć **Kolory części** i **Kolory wysp** nad obiema listami.

- Opcje te są też dostępne w Rzutnia > Wyświetlacz i działają poza Morfowanie i dopasowanie.
- Odpowiadające im próbki kolorów identyfikują części i wyspy; wyłącz aktywną opcję kolorów, aby wrócić do normalnego widoku.

- **Kolory wysp** działa w widoku edycji i nie zmienia zaznaczenia, oczekujących zmian dopasowania, tekstur ani eksportów.
- Nowa lokalna geometria pozostaje szara do czasu aktualizacji danych wysp.

- **Otwieraj Części po najechaniu** znajduje się pod opcjami kolorów w **Części** i jest domyślnie wyłączone.
- Włącz tę opcję, aby otwierać listę po najechaniu na widoczną powierzchnię; zapisane ustawienia są zachowywane.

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

1. Użyj **Import Replacement...**, aby zastąpić całą siatkę z archiwum lub wybrane części.

- Przypisz każdą importowaną część, a następnie wybierz materiały oryginalne albo importowane materiały i tekstury.

- **Import** zachowuje odkodowany rozmiar i położenie.
- **Fit** to Original jest opcjonalne; **Reset** Placement przywraca położenie z importu.
- **Mod** określa zawartość eksportu niezależnie od widoczności w podglądzie.

> [!WARNING]
> - Siatki o neutralnym wyglądzie wyświetlają ostrzeżenie o funkcji eksperymentalnej; import i uwzględnianie w modzie są dostępne bez dodatkowego przycisku aktywacji.
> - Położenie, skala lub animacja mogą być nieprawidłowe w grze.

Importowane modele zachowują położenie; eksport odwraca transformację neutralnego wyświetlania z użyciem przeniesionych wag przypisania do kości.

> [!NOTE]
> Nieprawidłowa geometria i brakujące zależności nadal blokują zapis.

- **Podgląd wyjściowy** pokazuje przygotowany wynik.
- Zakończ edycję, zweryfikuj i użyj **Zbuduj mod**, aby dołączyć wymagane pliki towarzyszące.
- Szkice zachowują geometrię, uwzględnione części, materiały i położenie.

Można zastępować jeden obsługiwany plik PAC, PAM lub PAMLOD naraz.

> [!NOTE]
> Najpierw usuń aktywne powiązania Morph & Refit; nieobsługiwany układ lub brakujące zależności blokują **Apply**.

<a id="mesh_editor-4"></a>

<details>
<summary><strong>Eksperymenty z materiałami</strong></summary>

1. Otwórz **Części** u góry Inspektora i zaznacz tam części.
1. Wybierz **Powrót do inspektora**, a następnie rozwiń **Poświata**, Półprzezroczystość lub **Eksperymenty z modułem cieniującym** pod osobnymi nagłówkami w Inspektorze.

- Strona **Części** zastępuje Inspektor, więc te sekcje są ukryte, dopóki jest otwarta.
- **Wyspy siatkowe** to osobna karta na stronie **Części**.
- Obsługiwane opcje zależą od przechwyconego shadera źródłowego i zależności materiałów.

> **ℹ️ Informacje**
>
> Gra nie wyświetla poświaty na półprzezroczystych częściach.

1. **Zastosuj** przygotowuje edycję; Przywróć oraz cofanie/ponawianie przywracają wcześniejsze ustawienia.

- Zakończ, zweryfikuj i użyj **Zbuduj mod**, aby dołączyć pliki towarzyszące materiałów.

- **Części** współdzielące kontener materiału wymagają zgodnych ustawień.
- Przywróć niezgodne nadpisania przed wybraniem kolejnego eksperymentu.
- Podglądy przybliżają shadery gry; załamanie światła, oświetlenie i animacja mogą się w grze różnić.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Parametry wierzchołków</strong></summary>

1. Otwórz **Dane siatki** > **Parametry wierzchołków** i wybierz wierzchołki, krawędzie, ściany lub części.
1. Sprawdź pozycję, współrzędne UV, normalne i wagi szkieletowe, wprowadź obsługiwane zmiany, a następnie wybierz **Zastosuj**, aby zatwierdzić zestaw jako jeden krok cofania.

- Odrzuć usuwa oczekujące dane wejściowe.

> **ℹ️ Informacje**
>
> - Edycja zależy od formatu, LOD, mapowania źródłowego i obsługi wyjścia.
> - Nieobsługiwane kanały pozostają tylko do odczytu; odrzucony zestaw zmian nie zmienia żadnych wierzchołków.
> - UV1 i kolory wierzchołków nie są edytowalne.
> - Edycja wag szkieletowych wymaga obsługiwanego dokładnego układu PAC LOD0 i rozwiązanej palety kości; osobne narzędzie Szkielet i wagi pozostaje ukryte.

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Utworzone profile tkaniny</strong></summary>

**Podgląd**

1. Otwórz **Dane siatki** > Tkanina > Utworzony profil tkaniny i wybierz przechwycony wariant.

> **ℹ️ Informacje**
>
> **Użyj profilu w podglądzie** wczytuje obsługiwane wartości początkowe; suwaki podglądu nie zmieniają moda.

**Edytuj**

1. W sekcji **Edytuj** profil dla moda wybierz wspólną grupę przypisań i profil źródłowy, a następnie surowe wartości do nadpisania.

- **Zastosuj edycję profilu** i **Przywróć przypisanie profilu** obsługują Cofnij/Ponów.

> **ℹ️ Informacje**
>
> Zakończ i **Zbuduj mod** uwzględniają sklonowany profil, katalog i przypisanie pliku towarzyszącego; eksport pojedynczego PAC nie może zawierać tych plików.

> **ℹ️ Informacje**
>
> Aktywny wariant gry nie jest wnioskowany.

> **⚠️ Ostrzeżenie**
>
> Edycja profilu nie tworzy prowadnic tkaniny ani powiązań kości, a ruch w podglądzie nie potwierdza zachowania w grze.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Narzędzia do włosów (eksperymentalne)</strong></summary>

> **⚠️ Ostrzeżenie**
>
> Narzędzia do włosów dla Kliffa, Damiane i Oongki są eksperymentalne.

Tworzenie zaczyna się od pustej skóry głowy do dopasowania; edycja wczytuje istniejącą fryzurę.

> **⚠️ Ostrzeżenie**
>
> Włosy i ruch nie zostały przetestowane w grze i mogą działać nieprawidłowo.

- **Draw** oferuje **Freehand**, **Straight**, **Arc** i **Circle**.

1. Użyj **Stroke smoothing**, **Bend**, **Follow scalp** i **Move reach**, aby kontrolować kształt.

- Ctrl pozwala tymczasowo rysować z dala od skóry głowy, przy zachowaniu aktywnych kolizji.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Szkielet i wagi</strong></summary>

> **ℹ️ Informacje**
>
> Narzędzie Szkielet i wagi jest tymczasowo ukryte na pasku narzędzi.

Jego implementacja została zachowana.

</details>

<a id="mesh_editor-9"></a>

### Morfowanie i dopasowanie

1. Dla istniejącego przedmiotu zacznij od „**Otwórz w Edytorze siatki**”.
1. Wczytaj lub przypisz ciało sterujące, wczytaj ubrania, wybierz ich części i powiąż je.
1. Sprawdź dopasowanie przy mankietach, pachach, paskach i cienkich ozdobach.
1. **Zresetuj** odrzuca podgląd; **Wypal** go utrwala.

- **Dopasowanie** zmienia geometrię, a nie szkielet ani animację.

- **Wypal** to ostatni krok w narzędziu Morfowanie i dopasowanie, a nie eksport.
- Po wybraniu **Wypal** panel podaje kolejne kroki: wybierz **Zakończ edycję siatki** w prawym górnym rogu, a potem **Zbuduj mod** na stronie, która się otworzy.
- Przy wyjściu **Edycja swobodna** przycisk **Zakończ edycję siatki** zapisuje pakiet.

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

1. Przed użyciem **Wypal** sprawdź mankiety, pachy, pasy i cienkie ozdoby; złożone fałdy mogą nadal wymagać ręcznej korekty.

- Cofnij nieudane wypalenie lub wczytaj oryginalne siatki przed ponownym dopasowaniem.

1. Przy dopasowywaniu i usuwaniu części niezawodna kolejność to dopasowanie, sprawdzenie, **Wypal**, **Zakończ edycję siatki**, a następnie **Rozpocznij kolejną edycję**.

- Wyklucz niechciane części w tym kolejnym etapie edycji i zbuduj mod.

> [!NOTE]
> Nieobsługiwana topologia pozostaje nieobsługiwana po ponownym otwarciu.

- Ciało i ubrania zachowują oddzielnie swoje oryginalne ścieżki archiwum.

<a id="mesh_editor-10"></a>

### Zakończ edycję siatki

> [!IMPORTANT]
> - **Zakończ edycję siatki** przyjmuje jedną zweryfikowaną wersję do CDMW.
> - Nie zapisuje folderu moda ani nie instaluje nakładki.
> - Dla siatki otwartej z narzędzia Przeglądarka archiwów zapisuje też szkic, który możesz kontynuować po ponownym uruchomieniu CDMW.
> - **Zbuduj mod** może ponownie używać tej weryfikacji, dopóki kolejna edycja nie zmieni wersji.
> - **Edycja swobodna** korzysta z osobnej ścieżki eksportu pakietu.

- **Wznów bieżącą edycję** kontynuuje zaakceptowaną sesję roboczą z oryginalnym źródłem jako odniesieniem.

1. **Rozpocznij kolejną edycję** odbudowuje zaakceptowane dane gry jako nową bazę.

> [!NOTE]
> **Dodaj do: Przeglądarka archiwów** przygotowuje **Wyniki edycji** dla bieżącej sesji aplikacji; te wpisy nie pozostają po ponownym uruchomieniu CDMW.

<a id="mesh_editor-11"></a>

### Zapisane szkice i zbudowane mody

- Po otwarciu siatki z narzędzia Przeglądarka archiwów szkic jest zapisywany za każdym razem, gdy wybierzesz „**Zakończ edycję siatki**”, więc możesz zamknąć CDMW i wrócić do pracy później.
- Zmiany wciąż otwarte w edytorze zostaną zapisane po zakończeniu edycji.
- **Zbuduj mod** również zachowuje stan edycji razem z modem.

- Otwórz narzędzie **Szkice i mody** z listy narzędzi. Otwiera je również „**Kontynuuj wcześniejszą pracę...**” w narzędziu Edytor siatki lub w menu kontekstowym siatki w narzędziu Przeglądarka archiwów.
- Każdy wiersz pokazuje, kiedy element zapisano, jego nazwę, plik gry, czy jest to szkic, czy zbudowany mod, jego etap edycji oraz czy pasuje do bieżących plików gry.
- Zaznacz wiersz i wybierz „**Kontynuuj edycję**”. CDMW zaznaczy plik gry w narzędziu Przeglądarka archiwów, a następnie przywróci usunięte części, ustawienia „Morfowanie i dopasowanie” oraz dopasowany kształt.
- Wybierz „**Nazwij szkic...**” w narzędziu Edytor siatki, aby nazwać otwarty szkic i wybrać jego projekt. W narzędziu **Szkice i mody** zmień nazwę, projekt lub swoje notatki w sekcji „Szczegóły”, a następnie wybierz „**Zapisz zmiany**”.
- Wybierz „**Nowy projekt...**”, aby pogrupować powiązane prace, a następnie „**Przenieś do projektu...**”, aby umieścić w nim zaznaczone szkice i mody. Usunięcie projektu zachowuje jego szkice i mody.
- Wybierz „**Duplikuj...**”, aby skopiować szkic i wypróbować wariant bez zmieniania oryginału.
- Wybierz „**Usuń...**”, aby usunąć szkic. W przypadku zbudowanego moda „**Usuń z listy...**” zachowuje folder moda; użyj „**Otwórz folder**”, aby samodzielnie usunąć jego pliki.
- Wybierz „**Dodaj folder moda...**” dla moda zbudowanego we wcześniejszej wersji lub przez kogoś innego. Przycisk „**Kontynuuj edycję**” otwiera jego gotową siatkę jako nowy etap edycji, z materiałami, szkieletem i teksturami pochodzącymi z gry.

- Gdy otworzysz plik gry, który ma już szkice, CDMW najpierw zapyta, co zrobić, zanim cokolwiek wczyta.

1. Wybierz „Wznów”, aby wrócić do najnowszego szkicu, „Rozpocznij od nowa”, aby edytować plik gry, lub „**Wybierz szkic...**”, aby wybrać inny.

- Twoje szkice zostają zachowane w każdym przypadku.

- Jeśli gra zmieniła plik od czasu zapisania pracy, CDMW zapyta, zanim będzie kontynuować z zapisanej kopii wcześniejszego pliku.
- Historia Cofnij/Powtórz nie jest zapisywana.
- Odzyskany starszy zapis może nie zawierać najnowszej edycji.

<a id="mesh_editor-12"></a>

### Eksportuj plik siatki

1. Do edycji w zewnętrznym programie zachowaj wyeksportowany GLB, FBX lub OBJ wraz z plikami towarzyszącymi CDMW.

- Dokładny powrót wymaga stabilnej tożsamości wierzchołków i stawów; modyfikatory zmieniające topologię mogą go uniemożliwić.
- W Blenderze zachowaj atrybuty _CDMW_VERTEX_ID dla GLB lub warstwę UV CDMW_VERTEX_ID dla FBX, eksportuj właściwe siatki i armaturę oraz uwzględnij wszystkie wpływy kości.

1. **Ustawienia** dla poszczególnych formatów opisuje przewodnik wymiany edytowalnej.

<a id="mesh_editor-13"></a>

### Zbuduj mod

**Zbuduj mod** dołącza wymagane wygenerowane pliki towarzyszące.

> [!NOTE]
> Eksport pojedynczej siatki może być niedostępny, jeśli tych plików nie da się dołączyć.

- Istniejące foldery wyjściowe i pliki ZIP nie są nadpisywane.
- Przy niepewnym wyniku sprawdź gotowe pliki przed ponowną próbą z nowym miejscem docelowym.

- Po Dopasowaniu **Zbuduj mod** pomija ciało, do którego dopasowano strój, również w późniejszym przebiegu edycji, dzięki czemu mod zmienia tylko strój, a inne mody ciała nadal działają.
- Zainstaluj jako nakładkę także je pomija.
- Aby dołączyć również zmiany wprowadzone w ciele, włącz **Dołącz ciało** w oknie **Zbuduj mod**.

1. Aby zweryfikować eksport, otwórz rzeczywiście ukończone pliki wyjściowe z ich zależnościami i porównaj znaną zmianę.

> [!NOTE]
> Otwarcie oryginalnego wpisu archiwum lub wznowienie działającego edytora nie odczytuje wyeksportowanych bajtów.

- Wygląd podglądu i weryfikacja pakietu pozostają oddzielne od testów w grze.

- **Eksportuj plik siatki** zapisuje oddzielny, przebudowany zasób. **Zbuduj mod** zapisuje luźny pakiet menedżera lub pakiet grupy archiwum DMM.
- Instalacja jako nakładka wymaga sprawdzenia, potwierdzenia, zamkniętej gry i zweryfikowanego odzyskiwania. Przywróć ostatnią instalację nakładki wykorzystuje zapisany paragon.

1. Użyj Tekstur do edycji tekstur; Wygląd włosów ma także dedykowane przekazanie do edycji DDS.
1. Użyj **Utwórz** nowy przedmiot do utworzenia nowej tożsamości wyposażenia oraz Rozmieszczenie & Animacje do rozmieszczania wyposażenia.

Edytor siatki używa wybranego języka interfejsu.

> [!NOTE]
> Dostępność narzędzi nadal zależy od formatu źródłowego, wybranego LOD i ścieżki wyjściowej.

<a id="mesh_editor-14"></a>

### Skróty klawiszowe

- Najpierw kliknij rzutnię, aby edytor odbierał klawisze.
- Skróty czekają, gdy piszesz w polu tekstowym, a klawisz nic nie robi tam, gdzie jego przycisk jest niedostępny.

- Narzędzia: Q Wybierz, G **Przesuń**, R **Obróć**, S **Skala**, Shift+G Chwyć, Shift+S Wygładź, I Nadmuchaj, P Ściśnij, Shift+W Zagiąć.
- Zaznaczanie: 1, 2 i 3 wybierają Wierzchołek, Krawędź i Ścianę. B wybiera Prostokąt, a C Pędzel. A zaznacza wszystko, Alt+A czyści zaznaczenie, Ctrl+I je odwraca, a L zaznacza połączone elementy. Ctrl z plusem lub minusem na klawiaturze numerycznej powiększa lub zmniejsza zaznaczenie. Shift+Z przełącza między Widoczne a **Prześwietlenie**.
- Przytrzymaj Shift podczas zaznaczania, aby dodawać; Shift+kliknięcie przełącza jeden element. Przytrzymaj Ctrl, aby odejmować. Ustawienie Operacja pozostaje bez zmian.
- **Widok**: F lub kropka na klawiaturze numerycznej kadruje zaznaczenie, a Home dopasowuje siatkę. Klawisze 1, 3 i 7 na klawiaturze numerycznej pokazują przód, prawo i górę; dodaj Ctrl, aby zobaczyć tył, lewo i dół.
- Historia: Ctrl+Z cofa; Ctrl+Shift+Z lub Ctrl+Y ponawia. Delete usuwa zaznaczenie lub zaznaczone włosy w Narzędziach do włosów.
- Esc anuluje gest, potem zamyka pierwszy pływający panel, a potem wraca do Orbitowania.

- Aby zmienić klawisz, wybierz Skróty klawiszowe... w Rzutni lub w Narzędziach do włosów.
- Kliknij skrót i naciśnij nowe klawisze; Esc anuluje, a Backspace usuwa skrót.
- Klawisz, który jest już używany, przechodzi do nowego polecenia.
- **Zresetuj** wszystko przywraca ustawienia domyślne.
- Strony, pozostałe kształty zaznaczania, opcje Operacji i narzędzia do włosów początkowo nie mają klawiszy.
- Zmiany są zachowywane na kolejne sesje.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Zawartość](#contents)

---

<a id="guide-placement-and-animations"></a>

## Rozmieszczanie i animacje

<a id="placement_studio"></a>

**Rozmieszczanie i animacje** to skoncentrowany obszar roboczy do zmiany położenia broni lub elementu pancerza oraz sposobu, w jaki zachowuje się ścieżka animacji wyciągania/chowania.

- Sprawdź cel w oknie widoku, dostosuj obsługiwane wartości rozmieszczenia i skieruj go do innego zgodnego gniazda.
- Zmiana celu obsługiwanych odniesień animacji rysowania/składowania bez prezentowania nieobsługiwanego pełnego tworzenia animacji jako bezpiecznego.
- Wybierz opcję Przygotuj podgląd, porównaj Przed i Po oraz sprawdź Szczegóły i dokładne pliki. Kontrole rozróżniają Passed, Warning, Unverified i Blocked; nieobsługiwane zachowanie środowiska wykonawczego pozostaje niezweryfikowane.
- Zmiany w pakiecie dla CDUMM, DMM lub JMM zostały sprawdzone; nieobsługiwane zamiany grafów lub edycje binarne o zmiennej długości pozostają poza ograniczonym przepływem pracy.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#placement--animations)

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
- **Profil planisty**: opcjonalne zastąpienie profilu przetwarzania, które zmienia założenia planisty, takie jak preferowana kompresja, przestrzeń kolorów i zachowanie zachowania. Zobacz [Profile planisty](https://github.com/Ratty123/CDMW-Full/wiki/Polski#workflow_planner_profiles).
- **Przestrzeń kolorów**: opcjonalne zastąpienie przestrzeni kolorów na poziomie reguły.
- **Polityka alfa**: opcjonalne zastąpienie obsługi alfa na poziomie reguły.
- **Ścieżka Planisty**: opcjonalne zastąpienie ścieżki, które informuje planistę, którą trasę pośrednią wybrać. Zobacz [Ścieżki planisty](https://github.com/Ratty123/CDMW-Full/wiki/Polski#workflow_planner_paths).

#### Notatki autorskie

- Umieść ogólne reguły rodzinne na górze, a jednorazowe poprawki dokładnej ścieżki na dole.
- Otwórz [Dopasowane pliki](https://github.com/Ratty123/CDMW-Full/wiki/Polski#workflow_matched_files) tabela, jeśli chcesz szybko zamienić wybrane wiersze w reguły przypisywania dokładnej ścieżki.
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

1. Otwórz **Narzędzia > Zarządzanie modami** bez tworzenia przedmiotu lub przeglądania archiwów narzędzia **Utwórz** nowy przedmiot.

- **Przegląd** pokazuje stan instalacji, brakujące foldery archiwów i skróty. **Zainstalowane mody** wyświetla instalacje CDMW wraz z podglądem modeli. **Niezależne przedmioty** instaluje eksperymentalne pakiety .cditem.
- **Przepakuj** konwertuje foldery modów lub pliki ZIP dla obsługiwanego menedżera i pokazuje wyniki na tej samej stronie.
- **Połącz mody** łączy kompatybilne foldery modów w oddzielny pakiet. **Sprawdź mody po aktualizacji gry** porównuje zapisane dane źródłowe z bieżącą grą.
- **Odzyskiwanie** udostępnia odbudowę, ponowne zastosowanie i rozpoczęcie od nowa oraz sprawdza zmiany w oryginalnych archiwach przed przeniesieniem ich do nakładki.
- Usunięcie i odtworzenie wymaga przeglądu i potwierdzenia, a następnie zachowania istniejącego przepływu pracy tworzenia kopii zapasowych i przywracania zmian. Podgląd nie zapisuje danych do archiwów gier.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

1. Otwórz **Narzędzia > Zarządzanie modami > Przepakuj** aby sprawdzić i przekonwertować istniejące foldery modów lub pliki ZIP dla obsługiwanego menedżera.

- Otwórz istniejący mod, przejrzyj wykryte pliki i metadane, a następnie wybierz docelowy układ.
- Zapisz ponownie spakowany wynik jako osobne wyjście, zamiast modyfikować dostarczone archiwa gry.
- Użyj wygenerowanych metadanych menedżera i raportu folderów, aby przejrzeć wynik przed instalacją.

<a id="mod_packaging"></a>

### Pakowanie modów i zapis wyników

Aplikacja oddziela normalne wyniki przepływu pracy i opakowania gotowe do modów, dzięki czemu można przeglądać wyniki przed umieszczeniem ich w menedżerze modów.

- **Katalog główny wyjścia** to normalny folder wyników DDS dla przepływu pracy z teksturą.
- **Eksport gotowy do użycia w modzie** zapisuje luźne drzewo z prefiksem pakietu za pomocą `manifest.json` oraz opcjonalne metadane menedżera, gdy włączony jest ten tryb eksportu.
- **Docelowe menedżery modów**: wybierz profil obsługiwany przez narzędzie tworzące pakiet. Pakiety siatek, tekstur i nowych przedmiotów mają różne struktury oraz ograniczenia zgodności. Zachowaj wygenerowaną strukturę folderów i pliki opisowe; nie przenoś reguł metadanych z innego procesu.
- **Zamiennik tekstur** jest zazwyczaj najczystszą ścieżką do jednorazowego wyjścia tekstury gotowej jako mod, ponieważ zaczyna się od edytowanego pliku i dopasowanego do niego oryginału.
- **Przeglądarka archiwów** Przepływ pracy z łatkami to jawne, potwierdzone operacje z obsługą tworzenia kopii zapasowych/przywracania, jeśli zostały wdrożone. Nie są częścią zwykłego przeglądania.

Zalecana praktyka: wbuduj w folder z recenzjami, sprawdź w Compare lub zewnętrznej przeglądarce, a następnie skopiuj lub wskaż swojemu menedżerowi modów ostateczny folder z gotowymi modami.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Zawartość](#contents)

---

<a id="guide-independent-item-packages"></a>

## Niezależne przedmioty

1. Nazwa i opis widoczne dla gracza określają to, co zobaczy.

- Automatyczne identyfikatory techniczne unikają znanych kolizji; Instrukcja to opcja zaawansowana.
- Zmiana nazwy folderu moda zmienia metadane pakietu, a nie tożsamość przedmiotu.
- Aktualizacja istniejącego niezależnego pakietu wymaga jawnego zachowania tożsamości wybranego pakietu.

1. **Dodaj do istniejącego moda** celowo rozszerza wybrany pakiet.

- **Dołącz zamontowane przedmioty do nowego moda** kopiuje obsługiwane przedmioty z zainstalowanych nakładek do osobnego pakietu.

1. Sprawdź wszystkie dołączone przedmioty i archiwa oraz postępuj zgodnie z wygenerowanymi instrukcjami zastępowania i wycofywania zmian, zamiast jednocześnie włączać pakiety źródłowe i połączony.

Pakiet niezależnego przedmiotu zapisuje przenośny pakiet autorski .cditem, a nie archiwum gry.

> [!WARNING]
> Dodaj go w Zarządzanie modami, sprawdź **Zastosuj zmiany** i użyj udokumentowanej eksperymentalnej metody uruchamiania.

Instalacja fizyczna jest osobnym działaniem zaawansowanym.

> [!NOTE]
> Nierozstrzygnięte konflikty własności, brakujące zależności i nieobsługiwane moduły pozostają blokowane.

#### Referencje

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
- [VIRTUAL_LOADER.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/VIRTUAL_LOADER.md)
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
- Eksport zapisuje edytowany język jako mod dla wybranego obsługiwanego menedżera. Dostarczona tabela archiwum nie jest zmieniana podczas normalnej edycji.

<a id="text_search"></a>

### Wyszukiwanie tekstowe

**Wyszukiwanie tekstowe** służy do wyszukiwania w archiwach lub luźnych plikach wśród zasobów tekstowych, takich jak `.xml`, `.json`, `.cfg`, `.lua`i podobne formaty.

- Wyszukiwanie z podglądem i kontekstem dopasowania kolorem składni.
- Praca z danymi archiwum lub luźnymi folderami.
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

**Badania** to powierzchnia analityczna do przeglądu rodzin tekstur zgrupowanych i przeglądania dużej ilości metadanych.

- Sprawdź pogrupowane rodziny DDS i ich wywnioskowane role semantyczne.
- Użyj **Nieznany narzędzie do rozpoznawania nazw** aby przejrzeć i przypisać niepewne klasyfikacje.
- Otwórz analizy DDS, raporty, referencje i notatki lokalne.
- Przejrzyj podsumowania planisty/ścieżki/profilu i kontekst na poziomie rodziny, zanim podejmiesz ryzykowne zmiany w toku pracy.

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

</details>

<a id="profile_settings"></a>

### Profil i ustawienia

- **Profil > Eksportuj profil** zapisuje zarówno konfigurację przepływu pracy, jak i pełną migawkę ustawień.
- Bieżące profile obejmują ścieżki, reguły/profile przepływu pracy, metadane pakietu modów, bieżące elementy sterujące narzędzia Przeglądarka archiwów, wygląd, język, przywracanie po uruchomieniu, wydajność, preferencje pamięci podręcznej archiwum/indeksowania, elementy sterujące grafiką podglądu 3D, opcje zastępowania tekstur, preferencje pędzli/narzędzi Edytora tekstur, monity dotyczące bezpieczeństwa i zapisaną geometrię okna.

- Profil aplikacji to jedna migawka całej aplikacji, a nie oddzielny profil na każdą kartę. Zawiera preferencje poszczególnych narzędzi i odłączony układ okien w jednym pliku profilu.
- **Importuj profil** najpierw przywraca konfigurację przepływu pracy, a następnie ponownie ładuje zapisane ustawienia aplikacji do aktywnych elementów sterujących **Ustawienia**, Zamiennik tekstur i Edytor tekstur.
- **Import** odrzuca plik, który nie zawiera pól konfiguracyjnych ani migawki ustawień, zamiast go zaakceptować i po cichu zresetować konfigurację do ustawień domyślnych. Profil, którego migawka ustawień jest pusta, pozostawia zapisane ustawienia w spokoju, zamiast je usuwać.
- Profile nie zapisują otwartych archiwów, aktywnych dokumentów ani sesji projektów w poszczególnych zakładkach.
- **Eksportuj diagnostykę** zawiera ten sam ładunek profilu oraz logi, podsumowania pamięci podręcznej, analizę łańcucha, kontekst awarii, jeśli jest dostępny, podsumowanie problemu gotowe do wklejenia, plik README, licencję i uwagi stron trzecich. Raporty pozostają lokalne, dopóki ich nie wyeksportujesz i nie udostępnisz.

**Ustawienia** mają pięć stron na liście po lewej: **Konfiguracja**, **Ogólne**, **Ścieżki**, **Wydajność**, i **Wygląd**.

- **Ustawienia / Konfiguracja** zawiera inicjalizację obszaru roboczego, wykrywanie narzędzi zewnętrznych oraz stan pomocników tworzenia zasobów.
- **Ustawienia / Ogólne** łączy automatyczne ładowanie archiwów, preferencje pamięci podręcznej, przywracanie ostatniej karty, potwierdzenia czyszczenia, kontekst diagnostyczny, szczegółowe dzienniki narzędzia Przeglądarka archiwów oraz bezpośredni import i eksport profili. Po uruchomieniu filtry archiwum są neutralne.
- **Ustawienia / Ścieżki** zawiera foldery główne przepływów pracy, lokalizacje archiwów, foldery główne gry lub pakietów oraz foldery wyodrębniania.
- **Ustawienia / Wydajność** kontroluje wstępne ustawienia obciążenia, grupowanie list archiwów/natywne użycie pomocy, opcjonalne indeksowanie plików powiązanych DDS, buforowanie podglądu i buforowanie pakietów podglądu.
- **Ustawienia / Wygląd** steruje układem, wspólnym motywem, zapamiętywaniem rozmiarów paneli, wszystkimi 14 wbudowanymi językami aplikacji i importowanymi plikami językowymi, czcionkami, gęstością, kolorami dziennika i podglądu oraz domyślnymi ustawieniami grafiki 3D. **Ustawienia podglądu...** otwiera istniejące pełne okno ustawień podglądu i używa tych samych aktywnych elementów sterujących oraz zapisanych wartości.

- Eksport języka zapisuje plik JSON z angielskimi kluczami i przetłumaczonymi wartościami.

1. Zachowaj klucze bez zmian, edytuj tylko wartości, a następnie zaimportuj plik z **Ustawienia** / Wygląd.

<a id="window_layout"></a>

### Okno i układ

1. Wybierz układ kompaktowy lub klasyczny w **Ustawienia** > Wygląd > Układ, a następnie uruchom ponownie.

Domyślny jest układ kompaktowy; zapisany wybór układu zostaje zachowany.

[↑ Zawartość](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Rozwiązywanie problemów i ograniczenia

<a id="troubleshooting"></a>

- **Brak natywnego pomocnika DDS**: Podgląd DDS i zatrzymanie przebudowy z wyraźnym błędem zaplecza natywnego. Sprawdź, czy `cd-texture-dx.exe` został spakowany obok aplikacji.
- **Brakujące modele NCNN**: bezpośredni NCNN wymaga prawidłowego pliku wykonywalnego i dopasowania `.param` / `.bin` modele.
- **Brak pasujących wyników PNG**: jeśli wybrany backend nie wygeneruje użytecznego wyjścia w formacie PNG, przebudowa DDS nie będzie miała czego konwertować.
- **Nieprawidłowe ścieżki chaiNNera**: zakodowane na stałe ścieżki łańcucha mogą spowodować, że łańcuch będzie odczytywany lub zapisywany w niewłaściwym katalogu.
- **Dryf jasności lub szczegółów**: dokładnie porównaj wyniki, przetestuj inny model lub zmień korekcję końcową bezpośrednio w NCNN.
- **Limity podglądu archiwum**: nietypowe układy DDS i bardzo duże skany archiwów są nadal najlepszymi przypadkami.
- **Tekstury techniczne**: obsługa najpierw zachowania jest nadal bezpieczniejszym ustawieniem domyślnym dla normalnych, masek, kanałów upakowanych, wektorów i innych elementów wrażliwych na precyzję mapy.

### Zgłoś problem

- **Report a Problem** znajduje się pod Wesprzyj mnie na pasku bocznym i także w Pomoc.
- Podaj zainstalowaną wersję, dokładną czynność, kroki odtworzenia, oczekiwany i rzeczywisty wynik oraz istotną konfigurację gry lub menedżera.
- Przygotuj i sprawdź szkic diagnostyczny oraz zrzuty przed wysłaniem.
- Raporty trafiają do osobnej prywatnej skrzynki; zachowaj prywatność odnośników do materiałów dowodowych.

#### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Zawartość](#contents)

---

<a id="guide-contributing"></a>

## Współtworzenie

<a id="contributing"></a>

1. Wymagania programistyczne i zasady zgłaszania opisuje przewodnik współtworzenia w repozytorium.

- Opisz zadanie, oczekiwany wynik i odtwarzalny przykład.

1. Ogranicz zmiany kodu do tematu i uruchom kontrole dotyczące zmienionego zachowania.

- Osobno raportuj kontrole źródeł, pakietu, podglądu i gry.

- Aktualizuj Wiki GitHub i dokumentację Pomocy przy zmianach procesów, elementów sterowania, obsługiwanych wyników lub ograniczeń.

1. Utrzymuj zgodność wszystkich 14 języków interfejsu.

- Wspólne źródło dokumentacji i katalogi tłumaczeń zasilają obie wersje; wyeksportuj i sprawdź Wiki przed publikacją.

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

CDMW `0.11.0-alpha.27` · `435a6497b614`
