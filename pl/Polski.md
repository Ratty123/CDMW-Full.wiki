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
- [Biblioteka kodów błędów](#guide-error-code-library)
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
| Narzędzia | [Zarządzanie modami](https://github.com/Ratty123/CDMW-Full/wiki/Polski#mod_management), [Eksplorator formatów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#format_explorer), [Tłumaczenia](https://github.com/Ratty123/CDMW-Full/wiki/Polski#translation_studio), [Badania](https://github.com/Ratty123/CDMW-Full/wiki/Polski#research), i [Wyszukiwanie tekstowe](https://github.com/Ratty123/CDMW-Full/wiki/Polski#text_search) |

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
- [Biblioteka kodów błędów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-error-code-library)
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
| [Utwórz nowy przedmiot](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-create-new-item) | Aktywa > Utwórz nowy przedmiot |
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
- [Biblioteka kodów błędów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#guide-error-code-library)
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
- Zobacz [Ustawienia, pliki i zależności](https://github.com/Ratty123/CDMW-Full/wiki/Polski#settings_files).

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

- **Przeglądarka archiwów** to w aplikacji miejsce do sprawdzania danych pakietu Crimson Desert.
- Może przeglądać archiwa w widoku płaskim lub drzewiastym, bezpośrednio wyświetlać podgląd wielu obsługiwanych formatów, wyodrębniać pliki, a w przypadku obsługiwanych przepływów pracy albo łatać archiwa gier, albo zapisywać luźne dane wyjściowe gotowego moda z potwierdzeniem i obsługą kopii zapasowych.

> [!WARNING]
> - **Uwaga dotycząca pierwszego skanowania:** ustaw **Ustawienia > Ścieżki > Lokalizacje archiwów > Gra/pakiet** najpierw.
> - Opcjonalne globalne indeksowanie plików towarzyszących może zająć dużo czasu, ponieważ odczytuje wiele plików materiałów w celu zbudowania połączeń z odwrotną teksturą.
> - Jeśli to włączysz, poczekaj, aż się zakończy; liczba procesów roboczych i zachowanie pamięci podręcznej są konfigurowane w **Ustawienia > Wydajność**.

- Skanowanie folderu gry domyślnie pomija .CrimsonModsCache i bin64/.CrimsonModsCache.
- Zapisane niestandardowe listy wykluczeń pozostają bez zmian.
- Aby ręcznie wykluczyć pamięć podręczną, dodaj bin64/.CrimsonModsCache w **Ustawienia** > Ścieżki > Pomijane foldery, a następnie ponownie wczytaj lub odśwież archiwa.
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
| Rozmieszczanie i animacje | Przegląd rozmieszczenia sprzętu i animacji. | Otwórz osobny obszar roboczy z sekcji Tworzenie. Pliki fizyki HKX otwierają się w Edytorze fizyki HKX z menu Narzędzia lub z menu kontekstowego pliku. |

- Skanuj katalogi główne pakietów i lokalnie buforuj wykryty indeks archiwum.
- Filtruj według ścieżki, pakietu, folderu, prawdopodobnej roli, rozmiaru i możliwości podglądu, a następnie w razie potrzeby przełączaj między przeglądaniem płaskim i drzewiastym.
- Otwórz **Stan** kolumna opisująca duplikaty od menedżerów modów, takich jak DMM: aktywny mod wiersze zastępują oryginały, występują zacienione wiersze, ale nie jest to aktywny ładunek, a wiersze dodane przez mod nie mają oryginalnego odpowiednika.
- Przeglądaj obsługiwane DDS/obrazy, pliki tekstowe, zasoby strukturalne, takie jak `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, podsumowania HKX/Havok, audio/wideo i zasoby modeli, takie jak `.pam`, `.pamlod`, i `.pac`.
- Wyodrębnij wybraną lub przefiltrowaną zawartość do luźnych folderów.
- Użyj **Wyszukiwarka przedmiotów** kiedy nazwa/kategoria/ikona jest lepszym punktem wyjścia niż nieprzetworzona ścieżka; jeśli to możliwe, kategorie zbroi i sprzętu dla koni są ustalane na podstawie nazw przedmiotów, identyfikatorów i metadanych gry.
- W wyszukiwarce przedmiotów wybierz Statki, aby przeglądać wyposażenie, projekty i materiały do statków. Zaznacz Tylko przedmioty z DLC, aby w każdej kategorii wyświetlać nowe przedmioty; przedmioty z podstawowej gry zmienione przez DLC są wykluczone. Liczniki kategorii uwzględniają to pole, a filtr jest zapamiętywany po ponownym otwarciu wyszukiwarki. Wyczyść go resetuje.
- Przekładnie Otchłani do osadzania w gniazdach znajdziesz w Progression / Reward, w grupach Skill lub Stat. Wskazówki dotyczące miejsca wyposażenia nie przypisują tych przedmiotów do kategorii pancerza.
- Użyj **Wyszukiwarka ciał i twarzy** do przeglądania modeli i wariantów wyglądu, w tym stworzeń i wierzchowców, z miniaturami i niezależnym interaktywnym podglądem.
- Inspekcja referencyjnych tekstur modelu, eksport obsługiwanych siatek jako OBJ/FBX z zależnościami lub otwarcie ich bezpośrednio w narzędziu Edytor siatki. Zastępowanie/podgląd importu, zamiana, edycja materiałów i przekazywanie narzędzi tekstur nie są akcjami siatki narzędzia Przeglądarka archiwów.
- Użyj [Rozmieszczanie i animacje](https://github.com/Ratty123/CDMW-Full/wiki/Polski#placement_studio) aby przejrzeć rozmieszczenie obsługiwanego sprzętu, gniazda i wymianę animacji.
- Użyj [Inspektor prefabrykatów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#prefab_inspector) aby zmienić, z czego składa się prefabrykat, i zapisać go jako mod.
- Sprawdź i wyodrębnij wpisy DDS bez ich edycji oraz przywróć kopie zapasowe utworzone przez obsługiwane operacje łatania inne niż tekstury.
- Zastępuj dźwięki i edytuj banki dźwięków jako luźne mody DMM: **Importuj WAV jako luźny mod** dla pliku `.wem`, i **Wymień osadzony dźwięk jako luźny mod** lub **Edytuj bank dźwięków jako luźny mod** dla pliku `.bnk`. Zainstalowane archiwa gry nie są zmieniane. Zobacz [Przeglądarka archiwów — przewodniki](https://github.com/Ratty123/CDMW-Full/wiki/Polski#archive_guides).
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

- Wyszukiwarka przedmiotów pokazuje odczytane ikony statków i odnośniki do modeli; niedostępne ikony pozostają kafelkami z literą.
- Wyszukiwarka ciał i twarzy odczytuje nazwy postaci zarówno z gry podstawowej, jak i z DLC.

- DLC zawiera własne kopie około 13 500 plików podstawowych, głównie tekstur, danych poziomów i modeli.
- Przeglądarka archiwów, podglądy i edytory otwierają kopię z DLC, którą gra powinna wczytywać zamiast pliku podstawowego.
- Wyszukiwanie po nazwie przedmiotu znajduje też przedmioty z DLC.
- Pakiety tekstur mogą zastępować tekstury dostępne tylko w DLC; taki pakiet wymaga zainstalowanego DLC.
- Wpisy audio oferują **Importuj** WAV jako luźny mod, co zapisuje luźny mod dla DMM zamiast zmieniać archiwa gry.

Jeśli podgląd pliku DDS wyświetla surowe bajty, otwórz Szczegóły i dołącz do zgłoszenia ścieżkę pliku oraz wiersz zaczynający się od Decoded preview failed.

> [!NOTE]
> Same czytelne ciągi znaków nie pozwalają ustalić błędu dekodowania.

- Przygotowane pliki archiwów i pamięć podręczna podglądu DDS obsługują długie ścieżki Windows bez zmiany ustawień systemu.
- Jeśli dostęp nadal się nie udaje, Szczegóły zawierają błąd systemu operacyjnego i długość ścieżki.

- Otwórz ponownie wpis DDS lub wybierz Odśwież, aby ponowić nieudany podgląd.
- Zastępczy widok surowych bajtów nie jest zapisywany jako prawidłowy podgląd.

- Nie każdy format archiwum można edytować.
- Obsługa przeglądania i podglądu jest szersza niż obsługa łatek, więc użyj widocznych akcji obok podglądu, aby zobaczyć, co jest aktualnie dostępne dla wybranego wpisu.

- Jeśli tekstury wskazane przez model są niedostępne, podgląd pokazuje jego geometrię z ostrzeżeniem o niedostępnych teksturach.
- Domyślne tekstury innego materiału nie są używane.

#### Eksport GLB / FBX / OBJ

1. Wybierz Eksportuj GLB... dla pojedynczego modelu PAC, PAM lub PAMLOD.

- GLB jest pierwszą opcją do edycji modeli ze szkieletem; FBX i OBJ są nadal dostępne.
- GLB zawiera metadane towarzyszące i odnalezione tekstury oraz wagi, gdy uda się ustalić szkielet i przypisanie kości.

1. Zachowaj pliki towarzyszące razem do edycji z ponownym importem.
1. Sprawdź ostrzeżenia: brak szkieletu lub ustalonego przypisania oznacza brak użytecznych wag w eksporcie.

- OBJ zawiera tylko geometrię.

Eksport OBJ obsługuje chińskie i inne znaki spoza alfabetu angielskiego w nazwach folderów i plików wyjściowych, niezależnie od języka interfejsu.

1. Zaznacz wiersze plików PAC, PAM lub PAMLOD za pomocą Ctrl lub Shift. Foldery i inne typy plików są pomijane.
1. Otwórz Eksport i wybierz Eksportuj zaznaczone jako GLB..., Eksportuj zaznaczone jako FBX... lub Eksportuj zaznaczone jako OBJ..., a następnie folder docelowy.
1. Każdy model otrzymuje nowy folder z odnalezionymi plikami referencyjnymi. Istniejące foldery zostają zachowane. OBJ zachowuje współrzędne źródłowe. Eksport PAC do GLB lub FBX nie powiedzie się bez użytecznego szkieletu, chyba że włączono Zezwól na eksport bez szkieletu.
1. Modele są eksportowane pojedynczo. Anuluj zachowuje ukończone eksporty i zatrzymuje pozostałą pracę. Sprawdź wyniki końcowe każdego modelu i użyj Kopiuj raport, aby udostępnić błędy lub ostrzeżenia.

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

1. W oknie Przeglądarka archiwów kliknij **Schematy działań** i wybierz **Znajdź schemat działań według postaci...**, zaznacz slot broni postaci i kliknij **Edytuj schemat**. Możesz też kliknąć prawym przyciskiem schemat działań (.paac) i wybrać **Edytuj schemat działań...**.
1. Pod każdym slotem wyszukiwarka wymienia schematy dołączane przez schemat tego slotu. To, który schemat jest odtwarzany, zależy od wyposażonej broni, więc sprawdź slot dla tego zestawu i jego dołączone schematy: postawa spoczynkowa Kliffa z dwiema broniami pochodzi z dualweapon_upper, który dołącza jego schemat SubWeapon.
1. Na karcie Animacje zaznacz animację. Zmień jej klip lub przestrzeń mieszania i kliknij **Ustaw dla tej animacji**; inne animacje odtwarzające ten sam klip zachowują swój.
1. **Użyj długości klipu** ustawia Koniec klipu animacji na długość klipu z pola Klip. **Pokaż w Przeglądarce archiwów** odnajduje ten klip, aby można go było podejrzeć, gdy edytor pozostaje otwarty.
1. Kliknij **Inne schematy z tym klipem...**, aby zobaczyć, które inne schematy odtwarzają zaznaczony klip i które postacie ich używają. Gra wybiera schemat według postaci i broni w ręce, więc zaznacz każdy schemat, który ma się zmienić, i kliknij **Zmień w zaznaczonych schematach**; przy eksporcie otrzymają tę samą zmianę klipu w tym samym modzie.
1. Wpisz nowe wartości czasu w kolumnie Nowa w sekcji Czas. Szybkość schematu nad kartami skaluje cały schemat.
1. Niektóre ruchy, takie jak uniki i przewroty, mogą być odtwarzane ze schematu dolnej części ciała postaci (u Kliffa basic_lower). Jeśli zmiana czasu nie jest widoczna w grze, sprawdź także ten schemat.
1. W sekcji Zdarzenia klatek zaznacz zdarzenie, aby zmienić jego gniazdo, część wyposażenia, efekt, prefabrykat lub sekwencer albo tryb i czas przejścia zdarzenia gniazda. Wybierz Tylko ta animacja lub Każda animacja używająca tego zdarzenia, a potem kliknij **Ustaw pola zdarzenia**.
1. Na karcie Nazwy i ścieżki wybierz tabelę, zaznacz wpis i kliknij **Zastąp wszędzie**, aby zmienić każde jego użycie w schemacie.
1. Kliknij **Zastosuj i odczytaj ponownie**. Tabele i lista zmian pokazują teraz, co zawiera edytowany schemat.
1. Kliknij **Eksportuj mod DMM...**, nadaj modowi nazwę i kliknij **Wyślij do DMM**, a potem włącz go w DMM i kliknij Mount. **Zapisz folder moda...** zapisuje ten sam folder moda w innym miejscu.
1. Aby udostępnić kilka schematów jako jeden mod, wyeksportuj każdy schemat pod tą samą nazwą moda z zaznaczoną opcją Zachowaj inne schematy z moda o tej nazwie. Aby później kontynuować mod, kliknij **Schematy działań**, wybierz **Otwórz mod schematów działań...** i zaznacz jego folder.

Zmienić można tylko pola wymienione powyżej.

> [!NOTE]
> - Rozgałęzienia, warunki i pozostała zawartość zdarzeń klatek pozostają oryginalne, a wspólnych tabel commonactioninfo nie można edytować.
> - CDMW ostrzega, gdy klipu, przestrzeni mieszania lub sekwencera nie ma w archiwach gry albo gdy nazwy gniazda, części lub efektu nie ma w schemacie; gniazdo lub część, której postać nie ma, nic nie robi.

Jeśli nowy klip jest dłuższy lub krótszy, dostosuj czas początku i końca animacji.

> [!WARNING]
> Zmiany klipów (gdy zmieniono każdy schemat odtwarzający dany klip), szybkość schematu i okna prędkości zadziałały w grze; pozostałych wartości czasu i zmian zdarzeń jeszcze nie przetestowano w grze.

- Rodzina aktywów pokazuje metadane zdarzeń klipu, jego LOD odległości i kopie w innych językach dubbingu jako Układ ścieżki.
- Klip synchronizacji ust i kwestia głosowa o tej samej nazwie i w tym samym języku są łączone jako Nazwa kwestii; żaden z tych plików nie wskazuje drugiego.
- Szczegóły dźwięków Wwise pokazują kodek, długość, punkty pętli i znaczniki.

> [!NOTE]
> Wyszukiwanie tylko odczytuje dane i można je anulować.

Pliki większe niż 32 MiB są pomijane; wyszukiwanie trwa w ograniczonych partiach bez stałego limitu łącznej liczby odczytanych bajtów, do 2 000 wyników.

> [!NOTE]
> Sprawdź liczniki plików pominiętych, nieczytelnych i nieobsługiwanych; brak wyników nie oznacza, że zasób nie jest używany.

#### Edycja wartości tabel gry

1. W Przeglądarce archiwów kliknij prawym przyciskiem tabelę danych gry (`.staticinfoheader` lub `.staticinfobody`), np. inventory lub dropsetinfo, i wybierz **Edytuj wartości tabel gry...**.
1. Wybierz tabelę i kliknij **Wczytaj tabelę**, a następnie zaznacz wiersz. Wpisz fragment nazwy lub klucza, aby przefiltrować wiersze.
1. Zaznacz wartość, wpisz nową wartość i kliknij **Ustaw wartość**. Lista zmian zbiera wszystkie zmiany tego moda ze wszystkich tabel.
1. Nadaj modowi nazwę i kliknij **Zapisz mod DMM…**, a następnie włącz go w DMM i kliknij Mount.

- Dostępne wartości to rozmiary toreb, szanse wypadnięcia i liczby w zestawach łupów, szansa, że NPC upuści swój ekwipunek, doświadczenie dla każdego poziomu, poziomy i czasy odnowienia umiejętności, wzrost nagrody za głowę, limity najemników i przełączniki rozgrywki.
- Szanse wypadnięcia są podawane w milionowych częściach: 1 000 000 oznacza za każdym razem.

> [!NOTE]
> - Wiersze zmieniane przez DLC zachowują pozostałe wartości z DLC, a wierszy istniejących tylko w DLC nie można zmienić, ponieważ DMM nie przyjmuje kopii tabeli DLC z moda.
> - Aby dołączyć zmiany tabel do nowego przedmiotu, użyj **Zmiany w tabelach gry…** w kroku Statystyki Tworzenia nowego przedmiotu; pakiety przedmiotów (.cdmw) ich nie zawierają.

Żadna z tych zmian nie została przetestowana w grze.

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

- **Używane przez / Komponenty** łączy współdzielone siatki z wyglądami.
- **Pokaż dokładne pliki** lub **Pokaż powiązane pliki** przenosi wybór do przeglądarki archiwów w celu wypakowania lub eksportu.
- Miniatury ładują się podczas przeglądania.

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
- [Tożsamość](#new_item_studio-2)
- [Kontynuuj pakiet](#new_item_studio-3)
- [Model i rozmieszczenie](#new_item_studio-4)
- [Statystyki i ceny](#new_item_studio-5)
- [Efekty i korzyści](#new_item_studio-6)
- [Dystrybucja](#new_item_studio-7)
- [Wyjście](#new_item_studio-8)
- [Rozwiązywanie problemów](#new_item_studio-9)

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
1. **Statystyki i ceny**: porównaj surowe wartości gry z szablonem. Zaawansowane zmiany statystyk pozostają w fazie eksperymentalnej.
1. **Efekty i korzyści**: wybieraj zalety rozgrywki niezależnie od efektów wizualnych. Domyślny limit to cztery atuty; od pięciu do ośmiu wymaga trybu eksperymentalnego. Przed planowaniem zastosuj etapowe rozmieszczenie efektów.
1. **Dystrybucja**: sprawdź sklepy, przepisy wytwarzania, obsługiwane źródła nagród i grupy przedmiotów. Zapisane sposoby dystrybucji zostaną uwzględnione w końcowym planie.
1. **Wyjście**: **Zbuduj plan** działa tylko do odczytu. Wyeksportuj folder moda dla DMM lub pakiet przedmiotu .cdmw.

Prawidłowe punkty mocowania szablonu są zachowywane.

> [!NOTE]
> Przenoszenie wag pancerza wymaga zgodnego szablonu lub zweryfikowanego ciała źródłowego; wyłącz fizykę szablonu i przejrzyj ostrzeżenia w Utwórz plan.

- Każda sekcja siatki jest ograniczona do 65,535 wierzchołków.
- Barwniki importowanego modelu są domyślnie wyłączone.

Nakładki archiwów są wyłączone, ponieważ są niezgodne z aktualizacją DLC.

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

### Kontynuuj pakiet

- Strona **Szkice i mody** wyświetla każdy pakiet przedmiotu .cdmw, który tu zapiszesz.

1. Wybierz tam **Kontynuuj edycję**, aby ponownie otworzyć przedmiot z ustawieniami, z których został zapisany.

- Zbuduj plan, a następnie wybierz Aktualizuj kontynuowany pakiet w kroku **Wyjście**, aby zapisać go z powrotem z tą samą tożsamością.

- Kontynuowany przedmiot zachowuje gotowy model z pakietu wraz z rozmieszczeniem i materiałami w zapisanej postaci.
- Aby zmienić jego rozmieszczenie, przezroczystość, powierzchnię lub ustawienia shadera, ponownie zaimportuj model źródłowy.
- Własna ikona, której obraz został przeniesiony, zachowuje ikonę z pakietu, dopóki nie wybierzesz innego obrazu.

<a id="new_item_studio-4"></a>

### Model i rozmieszczenie

1. **Importuj** model wraz z teksturami, do których się odwołuje.

- FBX korzysta ze skonfigurowanego programu Blender.

1. Sprawdź każdą część i wariant; zbroje wymagają zgodnych wag deformacji oraz obsługiwanego szablonu lub ciała dawcy.

> [!NOTE]
> Sekcja nie może przekraczać 65 535 wierzchołków.

> [!WARNING]
> Działający podgląd sam w sobie nie potwierdza zgodności eksportu.

- Dla modelu z rigiem wybierz **Wagi przy następnym imporcie** przed importem.
- **Przenieś z szablonu** zastępuje wagi modelu wagami szablonu; użyj tej opcji dla modelu, który nie był ważony do szkieletu tej gry.

> [!NOTE]
> - Jeśli jego armatura nie pasuje do szkieletu szablonu, model jest używany w postaci, w jakiej go utworzono, więc sprawdź jego położenie.
> - **Zachowaj zaimportowane wagi** zachowuje Twoje wagi, ale tylko na własnym szkielecie szablonu: wybierz **Eksportuj szkielet GLB…** w wierszu Szkielet, zważ model do tego szkieletu w Blenderze i nie przesuwaj, nie obracaj ani nie skaluj jego kości ani nie stosuj pozy jako pozy spoczynkowej.

Inny szkielet zostanie odrzucony, a komunikat wskaże najbardziej przesuniętą kość.

- Zbroja i ubrania są umieszczane tak, jak zostały wyeksportowane, bez automatycznego obrotu ani skalowania, więc eksportuj je w pozycji stojącej w układzie ciała gry.
- **Dopasuj do szablonu** zamiast tego skaluje, obraca i przesuwa model na szablon; wynik widać w wartościach umieszczenia, a **Resetuj obrót** cofa obrót.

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

<a id="new_item_studio-5"></a>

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

<a id="new_item_studio-6"></a>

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

<a id="new_item_studio-7"></a>

### Dystrybucja

1. Wybierz sposób uzyskania przedmiotu przez gracza: obsługiwany sklep, recepturę, nagrodę lub grupę przedmiotów.
1. Sprawdź ilości, ceny, składniki i zależności.

> [!WARNING]
> Zmiany receptur i nagród pozostają eksperymentalne.

- Poprawny rekord przedmiotu bez działającej ścieżki dystrybucji może nigdy nie stać się dostępny podczas zwykłej gry.

<a id="new_item_studio-8"></a>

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

1. **Dodaj do istniejącego moda** rozszerza wybrany pakiet.
1. Przed eksportem sprawdź dołączone przedmioty i pliki.

- Pakiet przedmiotu · .cdmw zapisuje przenośny pakiet zachowujący tożsamość przedmiotu.

1. Dodaj go na stronie Mody w Zarządzaniu modami i wybierz **Wyślij do DMM**; DMM wczyta go do gry.

<a id="new_item_studio-9"></a>

### Rozwiązywanie problemów

- Pierwszy odczyt archiwów po tym, jak gra lub mod je zmieni, sprawdza buforowany katalog archiwów względem plików indeksu gry.
- Na wolnym dysku może to potrwać do minuty; kolejne odczyty używają tego wyniku, dopóki archiwa ponownie się nie zmienią.

> [!NOTE]
> Błąd układu ItemInfo może wystąpić po aktualizacji gry zmieniającej rekordy przedmiotów; drobne poprawki nie zawsze wymagają aktualizacji CDMW.

- Sprawdź aktualizacje CDMW i modów przedmiotów.
- Kopiuj raport błędu zawiera tabelę źródłową i szczegóły odczytu.
- Nieznany układ może też oznaczać nieaktualny mod lub uszkodzone dane.

> [!NOTE]
> Jeśli import zgłasza, że pozycje kości w pozie spoczynkowej nie pasują do szkieletu gry, armatura modelu nie jest szkieletem szablonu.

1. Wybierz **Przenieś z szablonu** w **Wagi przy następnym imporcie** albo zważ model do szkieletu z **Eksportuj szkielet GLB…** i zaimportuj go ponownie.

- Wersje sprzed 0.11.0-alpha.25 ignorowały armaturę, więc model, który wtedy się importował, może teraz zostać odrzucony.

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
- Warstwy geometrii działają też w trybie Dokładny dla plików PAC: Kopiuj zaznaczenie i Wklej nową warstwę, a po zakończeniu każda kopia jest zapisywana w Części gry, z której pochodzi, tylko na najwyższym poziomie szczegółów. Kopia musi pozostać w granicach tej Części; PAM, PAMLOD i Archive Refit wymagają Edycji swobodnej dla nowej geometrii.
- **Wyjście**, obok **Zakończ edycję siatki** i na górze Narzędzi, pokazuje ścieżkę, którą podąża zakończenie edycji. Otwórz je, aby przełączać między Exact i **Free Edit**, wybrać folder pakietu **Free Edit** lub otworzyć pakiet w CDMW.
- Edycje i cofanie/ponawianie pozostają w izolowanej sesji do czasu, aż **Zakończ edycję siatki** zatwierdzi i opublikuje wynik. Uruchom ponownie weryfikację przed eksportowaniem zmienionej wersji.

1. Użyj **Orbitowanie**, aby poruszać widokiem bez edycji: przeciąganie prawym przyciskiem obraca widok, środkowym przesuwa, a kółko przybliża lub oddala.

- **Dopasowanie** kadruje całą siatkę, a **Kadruj zaznaczenie** zaznaczenie.
- **Bryła (z teksturą)** wymaga odnalezionych materiałów.
- Bryła + siatka, **Prześwietlenie**, **Normalne**, **Granice** i **Kości** udostępniają widoki do kontroli.

- Bardzo duże modele z wieloma materiałami składają materiały tylko, dopóki mieszczą się w limicie tekstur 768 MiB.
- Pozostałe części pokazują zwykłe tekstury z gry, a pasek stanu podaje, ile części używa uproszczonych materiałów.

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

- Import zachowuje odkodowany rozmiar i położenie.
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

1. W sekcji Edytuj profil dla moda wybierz wspólną grupę przypisań i profil źródłowy, a następnie surowe wartości do nadpisania.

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

<a id="mesh_editor-10"></a>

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
- Narzędzie Utwórz nowy przedmiot wyświetla każdy zapisany przez siebie pakiet przedmiotu .cdmw wraz z ustawieniami, z których został zapisany. Zaznacz pakiet i wybierz **Kontynuuj edycję**, aby otworzyć go w narzędziu Utwórz nowy przedmiot.
- Wybierz Dodaj pakiet przedmiotu... dla pliku .cdmw zapisanego przez wcześniejszą wersję lub przez kogoś innego. Przycisk **Kontynuuj edycję** odtworzy wtedy jego ustawienia z pakietu. Pakiety utworzone przez inne narzędzia, na przykład pakiety prefabów lub tekstur, są widoczne na liście, ale nie można ich kontynuować.
- W przypadku pakietu przedmiotu **Usuń z listy...** zachowuje plik .cdmw i usuwa tylko jego zapisane ustawienia.

- Gdy otworzysz plik gry, który ma już szkice, CDMW najpierw zapyta, co zrobić, zanim cokolwiek wczyta.

1. Wybierz „Wznów”, aby wrócić do najnowszego szkicu, „Rozpocznij od nowa”, aby edytować plik gry, lub „**Wybierz szkic...**”, aby wybrać inny.

- Twoje szkice zostają zachowane w każdym przypadku.

- Jeśli gra zmieniła plik od czasu zapisania pracy, CDMW zapyta, zanim będzie kontynuować z zapisanej kopii wcześniejszego pliku.
- Historia Cofnij/Powtórz nie jest zapisywana.
- Odzyskany starszy zapis może nie zawierać najnowszej edycji.

<a id="mesh_editor-12"></a>

### Eksportuj plik siatki

1. Otwórz **Wyjście** i wybierz Eksportuj….
1. Wybierz GLB (.glb), FBX (.fbx) lub OBJ (.obj), a następnie nazwę pliku.

- GLB jest pierwszy na liście dla edycji modeli ze szkieletem; OBJ nie zawiera szkieletu ani wag.

1. Eksport zapisuje bieżące zmiany i pliki towarzyszące CDMW bez kończenia edycji.
1. Przechowuj te pliki razem.

- Aby ponownie zaimportować edytowany plik z plikiem towarzyszącym, wybierz Otwórz pakiet w CDMW... i wskaż jego folder.
- Oddzielny eksport .gltf jest niedostępny.

1. Do edycji w zewnętrznym programie zachowaj wyeksportowany GLB, FBX lub OBJ wraz z plikami towarzyszącymi CDMW.

- Dokładny powrót wymaga stabilnej tożsamości wierzchołków i stawów; modyfikatory zmieniające topologię mogą go uniemożliwić.
- W Blenderze zachowaj atrybuty _CDMW_VERTEX_ID dla GLB lub warstwę UV CDMW_VERTEX_ID dla FBX, eksportuj właściwe siatki i armaturę oraz uwzględnij wszystkie wpływy kości.

1. Ustawienia dla poszczególnych formatów opisuje przewodnik wymiany edytowalnej.

<a id="mesh_editor-13"></a>

### Zbuduj mod

- **Zbuduj mod** zapisuje pakiety luźnych plików dla DMM (Definitive Mod Manager).
- Po aktualizacji DLC z października 2026 inne menedżery modów nie są obsługiwane.

**Zbuduj mod** dołącza wymagane wygenerowane pliki towarzyszące.

> [!NOTE]
> Eksport pojedynczej siatki może być niedostępny, jeśli tych plików nie da się dołączyć.

- Istniejące foldery wyjściowe i pliki ZIP nie są nadpisywane.
- Przy niepewnym wyniku sprawdź gotowe pliki przed ponowną próbą z nowym miejscem docelowym.

- Po Dopasowaniu **Zbuduj mod** pomija ciało, do którego dopasowano strój, również w późniejszym przebiegu edycji, dzięki czemu mod zmienia tylko strój, a inne mody ciała nadal działają.
- Aby dołączyć również zmiany wprowadzone w ciele, włącz **Dołącz ciało** w oknie **Zbuduj mod**.

1. Aby zweryfikować eksport, otwórz rzeczywiście ukończone pliki wyjściowe z ich zależnościami i porównaj znaną zmianę.

> [!NOTE]
> Otwarcie oryginalnego wpisu archiwum lub wznowienie działającego edytora nie odczytuje wyeksportowanych bajtów.

- Wygląd podglądu i weryfikacja pakietu pozostają oddzielne od testów w grze.

- **Eksportuj plik siatki** zapisuje osobny przebudowany zasób.
- Nakładki archiwów są wyłączone, ponieważ są niezgodne z aktualizacją DLC.
- Grupa archiwum DMM zapisuje siatkę jako grupę archiwów w folderze pakietu, który DMM udostępnia według ścieżki; w grze nic nie jest instalowane. Fryzury są zawsze tworzone w ten sposób, razem z wyborem u fryzjera.

1. Użyj Tekstur do edycji tekstur; Wygląd włosów ma także dedykowane przekazanie do edycji DDS.
1. Użyj Utwórz nowy przedmiot do utworzenia nowej tożsamości wyposażenia oraz Rozmieszczenie & Animacje do rozmieszczania wyposażenia.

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

- **Rozmieszczanie i animacje** zmienia miejsce noszenia broni przez postać i jej animacje, a potem zapisuje wynik jako mod dla DMM.
- Widok 3D jest po lewej; karty po prawej to **Pozycja**, **Animacje**, **Edytuj animację**, **Zbroja**, **Twój mod**, **Zaawansowane** i **Pomoc**.

**Przenieś broń w inne miejsce na ciele**

1. Wybierz **Znak** i **Broń** u góry. Pasujące gniazdo zostanie wybrane automatycznie.
1. Włączone **Pozycja**, wybierz miejsce w **Noszona przy**. Broń przenosi się tam po schowaniu i otrzymuje własny punkt mocowania, aby nic innego nie poruszało się razem z nią.
1. Ustaw **Pokaż broń** do **Odłóż na miejsce**, przymierz zbroję na karcie **Zbroja** i naciśnij **Sprawdź przenikanie**.
1. Opcjonalnie: na karcie **Animacje**, wybierz **Użyj animacji innej broni…** aby nadać jej wyciąganie sięgające do nowego miejsca. Zobaczysz każdy plik, który uległby zmianie, i obejrzysz wynik, zanim cokolwiek się zmieni.

**Dostosuj pozycję lub kąt**

- **Pozycja > Dostosowanie** już pokazuje punkt mocowania utrzymujący przedmiot tak jak na ekranie. Użyj przycisków **Przesuń** oraz **Krok**, wpisz **Kąt**, albo wybierz **Przesuń**, **Obróć** lub **Nachylenie** i przeciągnij w widoku.
- Notatka pod nazwą punktu wskazuje, co jeszcze się z nim porusza. Punktu mocowania współdzielonego przez kilka gniazd nie można zapisać po zmianie, bo poruszyłby je wszystkie; przesuń przedmiot za pomocą **Noszona przy** zamiast tego.

**Zmień animację lub utwórz nową**

1. Odtwórz animację na karcie **Animacje**, otwórz **Edytuj animację** i wybierz **Edytuj odtwarzaną animację**. **Utwórz nową animację z tej pozy** zamiast tego tworzy nową animację z pozy widocznej na ekranie.
1. Wybierz **Kość**, albo kliknij jej staw w widoku, przesuń głowicę odtwarzania na osi czasu u góry karty i **Obróć** lub **Przesuń** kość. Każda zmiana ustawia dla tej kości klatkę kluczową w danej chwili, dodaną do animacji; między klatkami kluczowymi kość płynnie przechodzi z jednej do następnej. Przeciągnij klatkę kluczową na osi czasu, aby przenieść ją do innej chwili, lub kliknij ją prawym przyciskiem myszy, aby ją usunąć.
1. Aby ustawić rękę lub stopę, użyj **Sięganie ręką lub stopą**: **Przesuń** rękę lub stopę, a kończyna zegnie się, aby dosięgnąć tego miejsca. **Unieruchom tutaj** utrzymuje rękę lub stopę w miejscu, jak stopę na ziemi lub dłoń na rękojeści, dopóki nie użyjesz **Zwolnij tutaj**. Jeśli ciało oddali się poza zasięg ręki lub nogi, kończyna wyprostuje się w kierunku tego punktu.
1. Zmiana **Prędkość** lub używany fragment animacji, odtwarzaj ją od tyłu, utrzymuj końcową pozę, zmień parametr **Przebyta odległość**, **Odbij lewą i prawą stronę**, lub przejmij część ciała, na przykład ramiona, z animacji wybranej na karcie **Animacje**. Postać pokazuje każdą zmianę w miarę jej wprowadzania.
1. **Dołącz kolejną animację po tej** odtwarza animację wybraną na karcie **Animacje** bezpośrednio po tej. Obie płynnie przechodzą jedna w drugą przez czas ustawiony w polu **Przenikanie**, a postać kontynuuje ruch od miejsca zakończenia pierwszej animacji, zwrócona w tym samym kierunku.
1. Aby animować w programie Blender, wybierz **Eksportuj do programu Blender…**, zaimportuj .glb do programu Blender, animuj stawy, wyeksportuj glTF 2.0 z animacją i wybierz **Importuj z programu Blender…**. **Kości** są dopasowywane według nazw.
1. Sprawdź **Zastępuje**, gdzie podana jest animacja gry do zastąpienia, a następnie wybierz **Dodaj do „Twój mod”**. Gra nadal odczytuje ten plik i otrzymuje nowy ruch; kopie dla dalszych odległości (LOD) nie są edytowane.

**Zapisz mod**

1. Otwórz **Twój mod**. Każda zmiana jest opisana prostymi słowami; odznacz te, które chcesz pominąć, albo je usuń.
1. Nadaj modowi nazwę i wybierz **Prosto do folderu modów DMM** lub **Wybrany przeze mnie folder**, a następnie naciśnij **Zapisz jako mod**.
1. W DMM zaznacz mod i naciśnij Mount. Plik README.txt moda wskazuje, co sprawdzić w grze.

> [!WARNING]
> **Zaawansowane** zawiera pełną listę punktów mocowania i ich wpływu, tworzenie nowych punktów, Napędzane kości (eksperymentalne: gra może nie odczytywać tych plików), Zachowanie szkieletu, przekierowanie wykresów akcji i dokładne zmiany w plikach.

> [!WARNING]
> - **Eksperymentalne:** edytowane i nowe animacje, Sięganie, Unieruchom, łączenia i zmiany czasu oraz mody zapisane z **Twój mod** nie zostały jeszcze przetestowane w grze.
> - Sprawdź wynik w grze, zanim zaczniesz na nim polegać.

Przy każdym otwarciu karta porównuje kopie plików z zainstalowaną grą i odświeża je po aktualizacji.

> [!NOTE]
> - Zmian sprzed aktualizacji nie można zapisać.
> - Podglądy i testy w tym narzędziu nie potwierdzają działania w grze; przetestuj mod w grze.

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

- DMM (Definitive Mod Manager) wczytuje przedmioty CDMW do gry.
- Zarządzanie modami prowadzi listę pakietów przedmiotów .cdmw i wysyła je do DMM jako jeden mod.

1. W Mody wybierz Dodaj pakiety przedmiotów i zaznacz pliki .cdmw.
1. Zaznacz pakiety do wysłania albo nie zaznaczaj żadnego, aby wysłać wszystkie, i wybierz **Wyślij do DMM**. Za pierwszym razem wybierz folder DMM, ten z plikiem DMM.exe, jeśli CDMW go nie znajdzie.
1. W DMM włącz mod o nazwie CDMW items, kliknij Mount i uruchom grę z DMM.

- Pakiety zapisane przed wprowadzeniem rozszerzenia .cdmw mają rozszerzenie .cditem.
- Nadal się wczytują i nie wymagają konwersji.

- Ponowne wysłanie zastępuje CDMW items.

1. Trzymaj wszystkie przedmioty CDMW w tym jednym modzie: mod DMM zawiera pełne tabele przedmiotów i sklepów, więc dwa takie mody zastępują sobie nawzajem przedmioty.

- Każdy przedmiot zachowuje swój identyfikator między wysłaniami, dzięki czemu zapisy gry ponownie odnajdują swoje przedmioty; CDMW zapisuje identyfikatory w folderze .cdmw w folderze gry.

Po aktualizacji gry wyślij przedmioty ponownie.

> [!NOTE]
> Pakiet odrzucony z powodu niezgodnej zależności gry trzeba najpierw zaktualizować w Tworzeniu nowego przedmiotu.

Mod DMM, który zastępuje tabele przedmiotów lub sklepów, może ukryć przedmioty CDMW.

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

1. **Dodaj do istniejącego moda** rozszerza wybrany pakiet.
1. Przed eksportem sprawdź dołączone przedmioty i pliki.

- Pakiet przedmiotu · .cdmw zapisuje przenośny pakiet zachowujący tożsamość przedmiotu.

1. Dodaj go na stronie Mody w Zarządzaniu modami i wybierz **Wyślij do DMM**; DMM wczyta go do gry.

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

W układzie „Kompaktowy” wybierz Discord nad pozycją „Pomoc” na pasku bocznym, aby otworzyć zaproszenie do społeczności w domyślnej przeglądarce.

<a id="settings_files"></a>

### Ustawienia, pliki i zależności

Aplikacja przechowuje swoje ustawienia lokalne i pamięć podręczną archiwum obok pliku wykonywalnego lub źródła lokalnego.

- Przenośny plik wykonywalny dla systemu Windows nosi nazwę CDMW.exe.
- Wersję można sprawdzić w oknie O programie lub we właściwościach pliku w systemie Windows; plik ustawień nadal nosi nazwę CrimsonDesertModWorkbench.cfg.

- **Plik konfiguracyjny**: `CrimsonDesertModWorkbench.cfg`
- **Pamięć podręczna archiwum**: `workspace/cache`
- **README**: `README.md`
- **Licencja**: `LICENSE`
- **Uwagi od osób trzecich**: `THIRD_PARTY_NOTICES.md`

#### Wymagania zewnętrzne

- **cd-texture-dx.exe** jest dołączony i wymagany do podglądu DDS, konwersji DDS do PNG, porównaj podgląd i przebudowa DDS.
- **Real-ESRGAN NCNN** i **chaiNNer** są opcjonalnymi backendami.

#### Referencje

- [Projekt Microsoft DirectXTex](https://github.com/microsoft/DirectXTex)
- [strona pobierania chaiNNer](https://chainner.app/download/)
- [Prawdziwy-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Rozpakowywanie Crimson Desert](https://www.nexusmods.com/crimsondesert/mods/62)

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

Nazwane błędy i ostrzeżenia znajdziesz w [Biblioteka kodów błędów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_code_library).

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

[Pełny indeks komunikatów (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pl/index.json#sha256=9017920a02a4bcce4afb673f27ee47ca09b51a4161d2737a9575ea266c1ab62c)

Wyszukaj dokładny kod z komunikatu, dziennika na żywo lub raportu diagnostycznego. Wielkość liter ma znaczenie. Ten sam kod może mieć różne szczegóły; zachowaj pełny komunikat i czynność, która go wywołała.

Biblioteka obejmuje nazwane błędy CDMW, wyniki walidacji i rodziny kodów diagnostycznych w opisanym stanie źródeł. Niektóre zarejestrowane kody są zarezerwowane i nie występują w każdym wydaniu. Nie przypisuje znaczenia CDMW dowolnym błędom Windows, kodom zakończenia procesów ani błędom innych menedżerów modów.

Treść diagnostyki jest cytowana bez zmian, także po angielsku, aby można ją było wyszukać. Nawiasy klamrowe oznaczają wartości uzupełniane podczas działania lub rodzinę kodów. Otaczające wskazówki są przetłumaczone. Łącza do źródeł wskazują komponent odpowiedzialny za kontrolę; zainstalowana wersja może różnić się od aktualnego kodu online.

Sprawdź poziom w rzeczywistym raporcie: error, fatal i blocker zwykle zatrzymują operację; warning wymaga sprawdzenia; info i udane przechwycenia nie są błędami. Nieaktualny wynik jest zwykle odrzucany, by chronić nowszą pracę. Udana kontrola nie potwierdza wyglądu, działania w grze ani zgodności zapisów.

Przed ponownym zapisem sprawdź miejsce docelowe i raport odzyskiwania. Zachowaj oryginalne dane i kopie zapasowe. Nie omijaj blokad bezpieczeństwa, nie usuwaj plików odzyskiwania ani nie instaluj modów wielokrotnie, aby usunąć kod. Jeśli przyczyna pozostaje nieznana, użyj Zgłoś problem, podając kod, pełne szczegóły, wersję CDMW, wybrany menedżer i kroki odtworzenia.

Indeks zawiera błędy bez kodów, odmowy walidacji, ostrzeżenia oraz komunikaty natywne i programów pomocniczych. Wyszukuj charakterystyczną część komunikatu oraz kod. Nawiasy klamrowe i znaczniki procentowe oznaczają wartości z czasu wykonania, np. ścieżkę, liczbę lub wcześniejszy błąd; nie trzeba ich wpisywać.

Każda grupa podaje możliwe przyczyny i sposoby naprawy, a następnie komunikaty i odpowiedzialne pliki źródłowe. Przyczyna jest wskazówką, a nie diagnozą potwierdzoną samym tekstem. Stosuj dokładniejsze instrukcje z rzeczywistego błędu. Ten sam komunikat może pochodzić z różnych narzędzi.

Audyt obejmuje kod Python aplikacji, narzędzia funkcji i własne programy Rust, C++ oraz .NET. Nie obejmuje testów jednostkowych, środowisk testowych programistów, plików generowanych ani dołączonych bibliotek zewnętrznych. Wpis może dotyczyć opcjonalnego programu lub chronionej ścieżki, której zainstalowana wersja nie używa.

Niektóre awarie zawierają wyłącznie wyjątek, komunikat systemowy, odpowiedź dostawcy lub wyjście podprocesu otrzymane podczas działania. Ich możliwe teksty nie tworzą skończonej listy CDMW. Poradnik błędów zewnętrznych wyjaśnia, jak rozpoznać źródło i zachować szczegóły potrzebne do diagnozy.

- [Komunikaty błędów archiwów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_archive)
- [Komunikaty błędów formatów plików](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_formats)
- [Komunikaty błędów siatki i edycji](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_mesh)
- [Komunikaty błędów materiałów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_materials)
- [Komunikaty błędów tekstur](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_textures)
- [Komunikaty błędów tworzenia przedmiotów](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_items)
- [Komunikaty błędów rozmieszczania i animacji](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_placement)
- [Komunikaty błędów pakietów i odzyskiwania](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_packages)
- [Komunikaty błędów niezależnych przedmiotów i programu ładującego](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_independent)
- [Komunikaty błędów tłumaczenia i dostawców](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_translations)
- [Komunikaty błędów ustawień i uruchamiania](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_settings)
- [Komunikaty błędów przechwytywania i badań](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_capture)
- [Pozostałe komunikaty błędów aplikacji](https://github.com/Ratty123/CDMW-Full/wiki/Polski#error_messages_other)
- [Błędy Windows i narzędzi zewnętrznych](https://github.com/Ratty123/CDMW-Full/wiki/Polski#external_errors)

<a id="errors-native_tools"></a>

<details>
<summary><strong>Identyfikatory programów natywnych i narzędzi funkcji</strong></summary>

Te identyfikatory pochodzą z programów natywnych, zadań tekstur i walidacji narzędzi. Nazwa wyliczenia lub liczbowy status natywny identyfikuje zgłaszający komponent; nie jest numerem błędu Windows. Przyczyn i rozwiązań szukaj w komunikacie i odpowiedniej sekcji. Przy braku raportu lub nieudanej publikacji sprawdź wyjście programu i końcowe miejsce docelowe przed ponowieniem.

**`ArchiveError::Cancelled`**

- [Anulowane operacje](#errors-recovery-cancelled)
- `operation cancelled`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::CountOverflow`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `archive table count is not representable`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::DecodedSize`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `decoded entry size mismatch: expected {expected}, actual {actual}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EmptyPath`**

- [Brak danych do przetworzenia](#errors-recovery-empty)
- `virtual path is empty for entry {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EntryTooLarge`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `archive entry exceeds configured limit ({actual} > {limit} bytes)`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::IndexTooLarge`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `archive index exceeds configured limit ({actual} > {limit} bytes)`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidArchiveRoot`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `invalid archive root: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPathOffset`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `invalid virtual path record at offset {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPayloadIndex`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `payload index {payload_index} is outside the PAZ table`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Io`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `I/O error: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Lz4`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `LZ4 block failed: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PartialDds`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `Partial DDS reconstruction failed: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathCycle`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `virtual path parent cycle at offset {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathLimit`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `virtual path exceeds configured depth or byte limit`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PayloadRange`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `payload range is outside {path}: offset={offset}, size={size}, file={file_size}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SourceChanged`**

- [Zmieniony lub nieaktualny stan](#errors-recovery-stale)
- `source file changed during read: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SparseDds`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `Sparse DDS reconstruction failed: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::TooManyEntries`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `archive contains {actual} entries, exceeding configured limit {limit}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Truncated`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `archive index is truncated while reading {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedCompression`**

- [Nieobsługiwane operacje](#errors-recovery-unsupported)
- `unsupported archive compression type {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedEncryption`**

- [Nieobsługiwane operacje](#errors-recovery-unsupported)
- `unsupported archive encryption type {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`CDMW_ARCHIVE_BUFFER_TOO_SMALL`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `CDMW_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Źródło**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_FORMAT_ERROR`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `CDMW_ARCHIVE_FORMAT_ERROR = 3`

**Źródło**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_INVALID_ARGUMENT`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `CDMW_ARCHIVE_INVALID_ARGUMENT = 1`

**Źródło**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_IO_ERROR`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `CDMW_ARCHIVE_IO_ERROR = 2`

**Źródło**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_UNSUPPORTED`**

- [Nieobsługiwane operacje](#errors-recovery-unsupported)
- `CDMW_ARCHIVE_UNSUPPORTED = 4`

**Źródło**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Źródło**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_FORMAT_ERROR`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_FORMAT_ERROR = 3`

**Źródło**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT = 1`

**Źródło**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_IO_ERROR`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_IO_ERROR = 2`

**Źródło**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_UNSUPPORTED`**

- [Nieobsługiwane operacje](#errors-recovery-unsupported)
- `CDMW_FULL_ARCHIVE_UNSUPPORTED = 4`

**Źródło**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_MESH_AUTHORITY_REJECTED`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `CDMW_MESH_AUTHORITY_REJECTED = 2`

**Źródło**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL = 9`

**Źródło**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUSY`**

- [Pliki w użyciu](#errors-recovery-locked)
- `CDMW_MESH_INTERACTION_BUSY = 7`

**Źródło**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INTERNAL_ERROR`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_INTERNAL_ERROR = 11`

**Źródło**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_ARGUMENT`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_ARGUMENT = 1`

**Źródło**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_SIZE`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_SIZE = 2`

**Źródło**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_STATE`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_STATE = 8`

**Źródło**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REJECTED`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_REJECTED = 10`

**Źródło**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REVISION_MISMATCH`**

- [Zmieniony lub nieaktualny stan](#errors-recovery-stale)
- `CDMW_MESH_INTERACTION_REVISION_MISMATCH = 6`

**Źródło**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_EXISTS`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_SESSION_EXISTS = 5`

**Źródło**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`**

- [Brakujące pliki lub zasoby](#errors-recovery-missing)
- `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND = 4`

**Źródło**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`**

- [Ustawienia, schematy i wersje](#errors-recovery-configuration)
- `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION = 3`

**Źródło**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`EmbeddedWindowError::InvalidParentHandle`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `embedded parent HWND is invalid`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnexpectedWindowHandle`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `the created window is not a Win32 window`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnsupportedPlatform`**

- [Nieobsługiwane operacje](#errors-recovery-unsupported)
- `embedded child windows are supported on Windows only`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::WindowHandleUnavailable`**

- [Brakujące pliki lub zasoby](#errors-recovery-missing)
- `the created window has no native HWND`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EvidenceError::DestinationExists`**

- [Istniejący lub kolidujący wynik](#errors-recovery-conflict)
- `destination already exists; refusing non-atomic replacement: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::InvalidDestination`**

- [Brak danych do przetworzenia](#errors-recovery-empty)
- `destination has no usable file name: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Io`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `I/O error: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Json`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `JSON error: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`FormatError::EmptyGeometry`**

- [Brak danych do przetworzenia](#errors-recovery-empty)
- `no validated renderable geometry was found`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidHeader`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `mesh header is invalid`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidIndex`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `mesh contains an out-of-range triangle index`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidMagic`**

- [Nieobsługiwane operacje](#errors-recovery-unsupported)
- `mesh container magic is unsupported`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidSkeleton`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `PAB skeleton hierarchy is invalid: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::NonFiniteGeometry`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `mesh contains non-finite decoded geometry`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ParDecompression`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `compressed PAR section failed to decompress: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ResourceLimit`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `mesh table exceeds configured resource limits`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::Truncated`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `{0} input is too small or truncated`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedExtension`**

- [Nieobsługiwane operacje](#errors-recovery-unsupported)
- `unsupported mesh extension`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedLayout`**

- [Nieobsługiwane operacje](#errors-recovery-unsupported)
- `unsupported or ambiguous mesh layout: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`HairError::Cancelled`**

- [Anulowane operacje](#errors-recovery-cancelled)
- `Hair preparation cancelled`

**Źródło**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`HairError::Invalid`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `Invalid hair authoring state: {0}`

**Źródło**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`InteractionError::Busy`**

- [Pliki w użyciu](#errors-recovery-locked)
- `another modal operator already owns pointer input`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidShape`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `selection shape contains invalid coordinates`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidTransition`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `operator transition is invalid`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::Mesh`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::ShapeLimit`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `selection shape exceeds the retained-point limit`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::StaleSnapshot`**

- [Zmieniony lub nieaktualny stan](#errors-recovery-stale)
- `interaction snapshot is stale`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`LoaderError::Busy`**

- [Pliki w użyciu](#errors-recovery-locked)
- `the bounded loader queue is busy`

**Źródło**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`LoaderError::Disconnected`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `the loader worker is no longer available`

**Źródło**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`MaterialSidecarError::InvalidEncoding`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `material sidecar is not valid UTF-8`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MaterialSidecarError::ResourceLimit`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `material sidecar exceeds the {MATERIAL_SIDECAR_MAX_BYTES}-byte resource limit`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MeshError::EmptyOperation`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `operation has no eligible elements`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::InvalidSource`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `source document contains an invalid vertex or face`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::Invariant`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `topology invariant failed: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::MissingLod`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `source document has no editable LOD`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::ResourceLimit`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `resource limit exceeded`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::StaleHandle`**

- [Zmieniony lub nieaktualny stan](#errors-recovery-stale)
- `stale or missing element handle`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`OracleError::Cancelled`**

- [Anulowane operacje](#errors-recovery-cancelled)
- `export cancelled`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::CountOverflow`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `resource count is not representable`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::DestinationExists`**

- [Istniejący lub kolidujący wynik](#errors-recovery-conflict)
- `output already exists: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Evidence`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `evidence error: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Io`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `I/O error: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Json`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `JSON error: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`RenderError::Device`**

- [Błędy grafiki i renderowania](#errors-recovery-gpu)
- `wgpu device request failed: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::GpuFault`**

- [Błędy grafiki i renderowania](#errors-recovery-gpu)
- `GPU rendering stopped: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidOverlay`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `overlay line geometry is invalid: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidSnapshot`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `draw snapshot material ownership is invalid: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::NoAdapter`**

- [Błędy grafiki i renderowania](#errors-recovery-gpu)
- `no Direct3D 12 adapter is available`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::ResourceLimit`**

- [Błędy grafiki i renderowania](#errors-recovery-gpu)
- `draw snapshot exceeds GPU index limits`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Surface`**

- [Błędy grafiki i renderowania](#errors-recovery-gpu)
- `window surface creation failed: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFormat`**

- [Brak danych do przetworzenia](#errors-recovery-empty)
- `window surface has no supported format`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFrame`**

- [Błędy grafiki i renderowania](#errors-recovery-gpu)
- `surface frame failed: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Texture`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `DDS texture upload failed: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`ReplayError::Interaction`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `interaction failed: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::InvalidOrdinal`**

- [Brakujące pliki lub zasoby](#errors-recovery-missing)
- `replay references an element ordinal that does not exist`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::Mesh`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`SessionError::InvalidManifest`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `CDMW session manifest is invalid: {0}`

**Źródło**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::InvalidPayload`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `CDMW session payload is invalid: {0}`

**Źródło**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Io`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `CDMW session IO failed: {0}`

**Źródło**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Json`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `CDMW session JSON failed: {0}`

**Źródło**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Protocol`**

- [Ustawienia, schematy i wersje](#errors-recovery-configuration)
- `CDMW session protocol failed: {0}`

**Źródło**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`TextureError::InvalidDimensions`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `DDS dimensions or mip count are invalid`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidHeader`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `DDS magic or header size is invalid`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidPixelPayload`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `RGBA8 pixel payload length does not match the requested DDS dimensions`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::ResourceLimit`**

- [Limity zasobów i formatów](#errors-recovery-limits)
- `DDS payload exceeds the {DDS_MAX_PAYLOAD_BYTES}-byte resource limit`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::Truncated`**

- [Brakujące pliki lub zasoby](#errors-recovery-missing)
- `DDS header is missing or truncated`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::TruncatedPayload`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `DDS mip payload is truncated`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedDecode`**

- [Nieobsługiwane operacje](#errors-recovery-unsupported)
- `DDS format is not supported for CPU material composition`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedUpload`**

- [Błędy grafiki i renderowania](#errors-recovery-gpu)
- `DDS format or resource kind is not supported for direct 2D GPU upload`

**Źródło**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`accepted`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`access_denied`**

- [Odmowa dostępu](#errors-recovery-permission)

**Źródło**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`animation_family_mismatch`**

- [Błędy zapisu i publikacji wyników](#errors-recovery-write)
- `{operation.operation_id} would write {command.game_path}, which is in the {family} family — not one of this equipment unit's target families ({', '.join(scope.allowed_animation_families)})`
- `{path} belongs to the {family} family, which is not one of the selected equipment unit's target families ({', '.join(sorted(allowed_families))})`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`animation_out_of_scope`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `{operation.operation_id} would replace {command.game_path}, which its own animation target allowlist does not name`
- `{path} would be replaced but is not in the operation's animation target allowlist`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`atomic_publication_failed`**

- [Błędy zapisu i publikacji wyników](#errors-recovery-write)

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`case_left_behind`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `{link.part_name} ({link.role}) stays on its old socket while {unit.primary_part} moves; the two may separate or snap`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`case_not_handled`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `{unit.primary_part} moves but its {link.role} {link.part_name} was not, and no exception was confirmed`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_file_out_of_scope`**

- [Błędy zapisu i publikacji wyników](#errors-recovery-write)
- `{path} changed but is not a descriptor file the selected operation may write`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_out_of_scope`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `{operation.operation_id} changed {command.target}, which its own allowlist does not name ({', '.join(scope.allowed_descriptor_parts) or 'nothing'})`
- `{part} changed but is not part of the selected operation (allowed: {', '.join(sorted(allowed_parts)) or 'none'})`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`destination_unrecorded`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `This placement operation did not record its destination socket, so the orientation zone check could not run`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`donor_risk`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`foreign_command`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `{operation.operation_id} carries commands from {', '.join(sorted(stray))}`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`invalid_decode_request`**

- [Nieobsługiwane operacje](#errors-recovery-unsupported)
- `unsupported output pixel type: {output_pixel_type}`

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_encode_request`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_path`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)

**Źródło**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`invalid_png_input`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_report_json`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`io_error`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)

**Źródło**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`large_replacement`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `{len(changed.animation_paths)} animation files would be replaced`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`locked`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)

**Źródło**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing`**

- [Brakujące pliki lub zasoby](#errors-recovery-missing)

**Źródło**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing_input`**

- [Brakujące pliki lub zasoby](#errors-recovery-missing)
- `PNG input does not exist: {request.input_path}`

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`missing_job_results`**

- [Brakujące pliki lub zasoby](#errors-recovery-missing)
- `native report omitted {len(missing_jobs)} requested job(s)`

**Źródło**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report`**

- [Brakujące pliki lub zasoby](#errors-recovery-missing)

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report_items`**

- [Brakujące pliki lub zasoby](#errors-recovery-missing)

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`model_mismatch`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `The selected operations belong to different characters: {', '.join(sorted(models))}`
- `{operation.operation_id} is scoped to {operation.scope.model} but its equipment unit belongs to {unit.model}`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`native_decode_failed`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `native texture decode item failed`

**Źródło**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`native_helper_missing`**

- [Brakujące lub niezgodne programy pomocnicze](#errors-recovery-helper)

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`native_item_failed`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`nonzero_returncode`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`operation_conflict`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_unreviewed`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `The aim for {', '.join(sorted(borrowed_aims))} was borrowed or authored by hand and has not been marked reviewed`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_zone_mismatch`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `{command.target} hangs on {destination} ({want_zone}) but is aimed by {child}, which belongs to the {have_zone}`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`overwrite_rejected`**

- [Istniejący lub kolidujący wynik](#errors-recovery-conflict)
- `output exists and overwrite=false: {request.output_path}`

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`path_too_long`**

- [Limity zasobów i formatów](#errors-recovery-limits)

**Źródło**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`placement_missing`**

- [Brakujące pliki lub zasoby](#errors-recovery-missing)
- `{operation.operation_id} is a placement operation but records no route change, so nothing would move`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_blocked`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `The operation contains blocked preparation checks`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_invalid`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `The operation preparation record is invalid`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_mismatch`**

- [Nieprawidłowe lub niekompletne dane pliku](#errors-recovery-format)
- `The operation payload differs from its reviewed preparation`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_source_changed`**

- [Zmieniony lub nieaktualny stan](#errors-recovery-stale)
- `Preparation source changed; refresh and prepare the operation again: {path}`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preview_deferred_by_environment`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`shared_socket_modified`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `{socket_name} is used by {', '.join(users)} and was changed in place; clone it and reroute only this operation's rows`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`socket_file_out_of_scope`**

- [Błędy zapisu i publikacji wyników](#errors-recovery-write)
- `{operation.operation_id} changed {command.game_path}, which its own allowlist does not name`
- `{path} changed but is not a socket file the selected operation may write`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`undefined_socket`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)
- `{command.target}.{command.field_name} points at {command.text}, which no packaged file defines`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unknown_operation`**

- [Nieprawidłowe wartości lub zaznaczenia](#errors-recovery-input)
- `Operation {oid} is not in the session history, so it cannot be packaged`

**Źródło**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unsafe_dds_input`**

- [Nieoczekiwane lub przekazane błędy](#errors-recovery-internal)

**Źródło**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Operacje na archiwach</strong></summary>

Kody pochodzą z procesu archiwów, połączenia z CDMW lub odzyskiwania katalogu. Odczyt, zapytanie lub eksport zatrzymuje się; sam błąd nie oznacza uszkodzenia archiwum. Sprawdź wskazaną ścieżkę i etap. Zamknij konkurujące operacje, sprawdź dostęp i wolne miejsce, po czym ponów. Po aktualizacji gry lub modów przeskanuj aktualne źródła. Przy brakujących lub niezgodnych programach pomocniczych użyj kompletnej, zgodnej dystrybucji CDMW. Powtarzalne awarie, błędy protokołu i przekroczenia czasu wymagają skopiowanego raportu.

**`backend_incompatible`**

- Program lub biblioteka archiwów nie działa z tą wersją lub architekturą. Użyj zgodnych komponentów.

**Źródło**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`backend_unavailable`**

- `The standalone archive backend is unavailable.`

**Źródło**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/controller.py), [`filter_workers.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/filter_workers.py), [`scan_lifecycle.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/scan_lifecycle.py)

**`client_shutdown`**

- `Archive backend request stopped during application shutdown.`

**Źródło**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`dispatch_failed`**

- CDMW nie wysłał żądania archiwum. Sprawdź wyjątek i ponów po przywróceniu połączenia.

**Źródło**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`duplicate_request`**

- `The request id is already active.`

**Źródło**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`file_sharing`**

- [Pliki w użyciu](#errors-recovery-locked)

**Źródło**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_archive`**

- Natywny czytnik odrzucił format archiwum. Sprawdź zgodność plików indeksu i danych; sam kod nie dowodzi uszkodzenia.

**Źródło**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_data`**

- Proces znalazł dane o nieoczekiwanej strukturze. Zachowaj wejście i dołącz szczegóły do raportu.

**Źródło**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_result`**

- `Archive backend returned an invalid result.`

**Źródło**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`invalid_stream_payload`**

- `Archive backend returned an invalid {kind} payload.`

**Źródło**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`item_names_unavailable`**

- Nie przygotowano katalogu nazw przedmiotów. Sprawdź źródło lub ostrzeżenie indeksowania i ponów skanowanie.
- `Item-name indexing did not produce an available catalogue.`

**Źródło**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`remote_finder_warmup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/remote_finder_warmup.py)

**`operation_timeout`**

- [Przekroczone limity czasu](#errors-recovery-timeout)

**Źródło**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`permission_denied`**

- [Odmowa dostępu](#errors-recovery-permission)

**Źródło**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`process_start_failed`**

- `Archive backend process failed to start: {detail}`

**Źródło**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`protocol_failure`**

- Komunikacja z procesem archiwów była nieprawidłowa lub niepełna. Uruchom ponownie ze zgodnymi komponentami i zgłoś powtarzające się błędy.

**Źródło**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`protocol_mismatch`**

- `Unsupported worker protocol version.`

**Źródło**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`query_recovery_failed`**

- `Archive query could not be retried after worker restart.`
- `Recovered query could not be dispatched.`
- `Recovered query target has an unsupported payload.`

**Źródło**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_fingerprint_changed`**

- `Archive sources changed while the worker was restarting; stale queries were not retried.`

**Źródło**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_open_failed`**

- `Archive session reopen could not be dispatched.`

**Źródło**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_session_missing`**

- `Archive session could not be reopened after worker restart.`

**Źródło**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`request_stalled`**

- `Archive operation stopped making progress for five minutes.`

**Źródło**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`source_missing`**

- [Brakujące pliki lub zasoby](#errors-recovery-missing)

**Źródło**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`stale_generation`**

- `Archive backend request was superseded before dispatch.`
- `Archive backend response was invalidated by a newer UI generation.`

**Źródło**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`stale_response`**

- `Archive backend response correlation failed.`

**Źródło**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`startup_timeout`**

- Program obsługi archiwów nie uruchomił się w wyznaczonym czasie. Sprawdź brakujące pliki, blokady zabezpieczeń i końcówkę diagnostyki.
- `Archive backend did not become ready within 10 seconds.`

**Źródło**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unknown_error`**

- Komponent nie podał rozpoznanego kodu. Zachowaj pełny komunikat i raport.

**Źródło**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`unsupported_ignored_folders`**

- `The archive backend does not support custom ignored folders. Update or rebuild CDMW before scanning with these exclusions.`

**Źródło**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unsupported_operation`**

- [Nieobsługiwane operacje](#errors-recovery-unsupported)
- `Unsupported worker operation '{request.Operation}'.`

**Źródło**: [`WorkerRuntime.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerRuntime.cs), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_crashed`**

- `Archive backend stopped unexpectedly.`
- `The archive worker exited before this operation could start.`
- `Unresponsive archive worker is being stopped.`

**Źródło**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`worker_failure`**

- Proces pomocniczy zgłosił niesklasyfikowany wyjątek. Do diagnozy potrzebne są pełne szczegóły.
- `Archive backend request failed.`

**Źródło**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_missing`**

- Brakuje programu obsługi archiwów lub wymaganej biblioteki. Przywróć kompletną instalację CDMW ze zgodnymi komponentami.

**Źródło**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`write_failed`**

- `Archive backend request could not be written.`

**Źródło**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Działanie Edytora siatki</strong></summary>

Stałe kody dotyczą przekazywania materiałów, zmian widoku, sesji edycji, zapisu i publikacji pakietów. Przy brakujących teksturach rozwiąż importowane zależności. Przy awarii renderera zachowaj zakończony szkic i otwórz edytor ponownie. Poczekaj na zaległe edycje; cofnij odrzuconą zmianę lub wróć do ostatniej zaakceptowanej siatki. Sprawdź wynik przed ponowieniem nieudanego budowania. Kody starej generacji zwykle odrzucają nieaktualną odpowiedź i nie wymagają działań, o ile bieżąca operacja również się nie zawiesiła.

**`EDIT_FINISH_PENDING_COMMANDS`**

- Zakończenie czeka na niezakończone polecenia edycji. Poczekaj na ich wykonanie.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_REQUEST_STALE`**

- Odpowiedź edycji dotyczy starszego żądania i nie może zmienić bieżącej siatki.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SELECTION_GENERATION_MISMATCH`**

- Zaznaczenie pochodzi z innej generacji siatki. Zaznacz ponownie właściwą geometrię.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SESSION_RECOVERY_REQUIRED`**

- Sesja edycji nie może być bezpiecznie kontynuowana. Wróć do ostatniej zaakceptowanej siatki lub zapisanego szkicu.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_COMPILE_FAILED`**

- Kompilacja materiału nie powiodła się. Sprawdź szczegóły kompilatora i ponów dla tego materiału.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_IMPORT_MANIFEST_MISSING`**

- Brakuje metadanych importowanych tekstur. Rozwiąż tekstury lub importuj je ponownie z manifestem.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_NO_TEXTURE_RESOURCES`**

- Nie rozwiązano użytecznych zasobów tekstur. Sprawdź import i ścieżki tekstur.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_SEND_FAILED`**

- Aktualizacja materiału nie dotarła do renderera. Otwórz edytor ponownie i ponów.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_STALE`**

- Nowszy wynik materiału zastąpił ten wynik; nieaktualny wynik jest ignorowany.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_REQUIRED_TEXTURE_MISSING`**

- Wymagana tekstura jest niedostępna. Przywróć plik lub ponownie rozwiąż zależność.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_ACK_TIMEOUT`**

- Renderer nie potwierdził aktualizacji materiału na czas. Ponów dla tego materiału i zgłoś powtarzające się przekroczenia czasu.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_UPDATE_REJECTED`**

- Renderer odrzucił aktualizację materiału. Przed ponowieniem sprawdź przyczynę.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_ATOMIC_COMMIT_FAILED`**

- Nie opublikowano przygotowanego pakietu. Sprawdź miejsce docelowe, uprawnienia i pełny błąd przed ponowieniem.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_RESOURCE_REFERENCE_MISSING`**

- Pakiet odwołuje się do brakującego zasobu. Przywróć zależność przed ponownym zbudowaniem.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_GENERATION_RETIRED`**

- Odpowiedź pochodzi z wycofanej instancji renderera i jest ignorowana.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_PROCESS_UNAVAILABLE`**

- Renderer nie działa lub jest nieosiągalny. Zachowaj zaakceptowaną pracę i otwórz edytor ponownie.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_SEND_FAILED`**

- Żądanie trybu widoku nie dotarło do renderera. Otwórz edytor ponownie.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_STALE_UPDATE`**

- Odpowiedź trybu widoku dotyczy wcześniejszego stanu i jest ignorowana.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_EXACT_WRITER_REQUIRED`**

- Wymagany moduł dokładnego zapisu jest niedostępny. Użyj obsługiwanej ścieżki wyjściowej; nie wymuszaj zapisu.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`**

- Przebudowany wynik nie odpowiada oczekiwanej sygnaturze formatu. Przerwij i zgłoś błąd kontroli wyniku.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_PROVENANCE_MISSING`**

- Zapis nie może potwierdzić pochodzenia zmienionej geometrii. Wróć do zaakceptowanej siatki i pasującego pakietu edytowalnego.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_TOPOLOGY_UNSUPPORTED`**

- Ta metoda wyjściowa nie zapisze bezpiecznie zmiany topologii. Cofnij ją lub użyj Free Edit.

**Źródło**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topologia i pochodzenie</strong></summary>

Dokładna przebudowa wymaga potwierdzonego powiązania zmienionej geometrii z oryginalną siatką. Blokady odmawiają zapisu przy błędzie tego powiązania, obsługiwanego układu lub zachowania bajtów. Cofnij nieobsługiwaną zmianę albo wróć do oryginalnego pakietu edytowalnego; gdy dokładny wynik dla gry jest niedostępny, użyj Free Edit do przygotowania pakietu do edycji zewnętrznej. Nie wymyślaj tożsamości wierzchołków ani nie usuwaj kontroli pochodzenia. Sekcja PAC mieści do 65 535 wierzchołków, a obsługiwany wiersz wag — sześć dodatnich wpływów.

**`TOPOLOGY_BOUNDS_EXCEED_SOURCE`**

- Przebudowana geometria przekracza obsługiwane granice układu źródłowego.

**Źródło**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_CONTRACT_UNSUPPORTED`**

- Wersja lub struktura kontraktu topologii nie jest obsługiwana.
- `Topology {label} {parsed} is negative.`

**Źródło**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`**

- Zmiana pozostawiłaby pustą podsiatkę, której ta metoda przebudowy nie zapisuje.
- `A topology result must keep at least one triangle.`
- `An empty topology result cannot retain triangles.`

**Źródło**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_FACE_ORIGIN_INVALID`**

- Ściana wynikowa nie ma poprawnego odwzorowania na ścianę źródłową.
- `Output triangle {position} names pre-operation face {face_index} outside [0, {previous.output_face_count}).`

**Źródło**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_OPERATION_NOT_REBUILDABLE`**

- Ta operacja topologii nie należy do zbioru obsługiwanego przez dokładny zapis.
- `Topology provenance was submitted without an authorized topology change.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py), [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`**

- Sekcja przekracza pojemność wierzchołków lub indeksów PAC.

**Źródło**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROTECTED_BYTES_DIVERGE`**

- Bajty wymagające zachowania przy dokładnym zapisie nieoczekiwanie się zmieniły.

**Źródło**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROVENANCE_REQUIRED`**

- Zmiana nie ma użytecznych danych pochodzenia z oryginalnej geometrii.

**Źródło**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_REVISION_DISCONTINUOUS`**

- Łańcuch zmian topologii nie tworzy ciągłej historii rewizji.

**Źródło**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`**

- Wierzchołek pochodny wymaga więcej wpływów kości, niż mieści obsługiwany wiersz.

**Źródło**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_VERTEX_ORIGIN_INVALID`**

- Wierzchołek wynikowy ma nieprawidłowe indeksy źródłowe lub wagi mieszania.
- `Output vertex {index} has more than one blend derivation.`
- `Output vertex {output_index} copies pre-operation vertex {copy_index} outside [0, {previous_count}).`
- `Output vertex {output_index} has neither a copy source nor a blend derivation.`
- `Output vertex {output_index} is both a copy and a blend derivation.`
- `Topology weight {value} is not a real number.`
- `Topology weight {value} must be finite and strictly positive.`
- `Vertex blend factor {parsed_factor} must lie strictly between 0 and 1.`
- `Vertex blend for output vertex {index} references a pre-operation vertex outside [0, {previous_count}).`
- `Vertex blend must carry index, left, right, and factor; got {len(values)} value(s).`
- `Vertex blend names output vertex {index} outside [0, {output_vertex_count}).`
- `Vertex blend(s) {missing} do not correspond to a derived output vertex.`
- `Vertex origin has no parents.`
- `Vertex origin has {len(raw_parents)} parent(s) but {len(raw_weights)} weight(s).`
- `Vertex origin merged to a non-positive parent weight.`
- `Vertex origin normalization produced a non-positive weight.`
- `Vertex origin parent {parent} is outside the original vertex range [0, {original_vertex_count}).`
- `Vertex origin weights do not sum to a positive total.`
- `Vertex origin weights sum to {math.fsum(normalized)} after normalization.`

**Źródło**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Walidacja i import siatek</strong></summary>

Wyniki pochodzą z odczytu siatki, kontroli importu, walidacji operacji i eksportu. Blokada uniemożliwia daną przebudowę; ostrzeżenia i różnice wymagają sprawdzenia. Popraw wskazaną część, ścianę, wierzchołek, materiał lub plik towarzyszący i ponów walidację. Zachowaj pasujące oryginały i dane tożsamości. Przywróć usunięte pliki towarzyszące lub wybierz obsługiwaną edycję zamiast wymuszać niezgodny zamiennik. Zgłoś również awarię poprawnego, niezmienionego wejścia.

**`BONE_DATA_CHANGED`**

- `A direct topology vertex did not preserve its original bone indices or weights.`
- `Bone indices or weights changed.`
- `Topology output does not carry one skin row per output vertex.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`EMPTY_MESH_ASSET`**

- `MeshAsset has no LODs.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`FALLBACK_SCAN_REBUILD_BLOCKED`**

- `Fallback-scan mesh layouts are preview-only until explicitly overridden.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_INDEX_RANGE`**

- `Index buffer references a missing vertex.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_VERTEX_POSITION`**

- `Vertex position is NaN, infinite, or malformed.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`LOD_COUNT_CHANGED`**

- `LOD count changed.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`MATERIAL_SLOT_COUNT_CHANGED`**

- `Material slot count changed.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`NORMAL_DATA_MISSING`**

- `Original normals are not preserved.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`RAW_VERTEX_RECORDS_CHANGED`**

- `A derived topology vertex must not carry a synthesized raw record.`
- `A direct topology vertex did not preserve its original raw record.`
- `Original raw vertex records were not preserved.`
- `Topology output does not carry one raw vertex record entry per output vertex.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_COUNT_CHANGED`**

- `A topology-changed submesh must retain the original source index count.`
- `Submesh source index count changed.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_MAP_MISSING`**

- `A topology-changed submesh must leave the same-count source index map empty.`
- `Each edited index must map back to an original source index.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_MAP_MISSING`**

- `Each edited vertex must map back to an original source vertex.`
- `Topology source vertex map does not match the validated vertex origins.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_OFFSET_CHANGED`**

- `A derived topology vertex must report no original record offset.`
- `A direct topology vertex did not preserve its original record offset.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_COUNT_CHANGED`**

- `Submesh count changed.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_INDEX_COUNT_CHANGED`**

- `Submesh index count changed.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_VERTEX_COUNT_CHANGED`**

- `Submesh vertex count changed.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`TANGENT_DATA_MISSING`**

- `Original tangent data is not preserved.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_FIELDS_CHANGED`**

- `Unknown submesh fields were not preserved.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_SECTIONS_CHANGED`**

- `Unknown binary sections were not preserved.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UV_DATA_MISSING`**

- `Original UV channel is not preserved.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`VERTEX_STRIDE_CHANGED`**

- `Original vertex stride changed.`

**Źródło**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`blocked_edit_operation`**

- `Edit operation is blocked by default: {name}.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`bone_weight_row_mismatch`**

- `Bone index and weight row lengths differ.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`bounds_mismatch`**

- `Geometry extends outside stored mesh bounds; update bounds before export.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`capture_file_collected`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`capture_file_timeout`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`degenerate_face`**

- `Face uses the same vertex more than once.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`disallowed_edit_operation`**

- `Edit operation is not allowed by sidecar rules: {name}.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`duplicate_face`**

- `Duplicate triangle found.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_mesh`**

- `Mesh has no parts to export.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_part`**

- `Mesh part has no vertices.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`existing_game_window_running`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`hair_output`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`import_failed`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`mesh_pipeline.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/mesh_pipeline.py)

**`inferred_parse_confidence`**

- `Parser confidence is inferred; verify the no-op round-trip before final rebuild.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_index`**

- `Vertex references an invalid or missing bone.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_weight`**

- `Vertex has an invalid bone weight.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face`**

- `Face is not a valid triangle.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face_index`**

- `Face references a missing vertex.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_operation_submesh`**

- `Edit operation targets a missing submesh.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`invalid_safe_skin_weight_row`**

- `Safe PAC skin-weight rows must contain one to six unique slots from the original palette and finite, nonnegative normalized weights.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_vertex_position`**

- `Vertex position is missing or non-finite.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`large_scale_bounds`**

- `Mesh bounds are very large; verify scale before export.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_count_changed`**

- `LOD count changed; LOD replacement is blocked by default.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_identity_changed`**

- `LOD identity metadata was not preserved.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_submesh_count_changed`**

- `LOD submesh count changed; topology replacement is blocked by default.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_changed`**

- `Material slot changes are blocked by default; preserve the original material unless an explicit safe material operation exists.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_changed`**

- `Material slot count changed; material replacement is blocked by default.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_mismatch`**

- `Edited part count differs from original material slot count.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`mesh_edit_dotnet_save_failed`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`tab_dotnet_launch.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_dotnet_launch.py)

**`missing-sidecars`**

- `Material sidecars were not resolved. Import can continue, but texture bindings may be incomplete.`

**Źródło**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing-uvs`**

- `Missing UVs can make textures invisible or incorrect in-game.`

**Źródło**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing_edit_operation`**

- `Edit operation is missing.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`missing_edit_operations`**

- `Imported OBJ sidecar rebuild requires explicit Mesh Editor v2 edit operations.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_material_slot`**

- `Mesh part has no material slot.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_normals`**

- `Normal count does not match vertex count.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_referenced_texture`**

- `Referenced texture is not available: {texture}.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_skeleton_metadata`**

- `Skinned mesh export needs linked skeleton metadata before export.{detail}`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_tangents`**

- `Tangents/bitangents are missing; generate them before final export if the target shader needs them.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_texture_reference`**

- `Mesh part has no referenced texture.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_not_passed`**

- `No-op round-trip status is {status}; rebuild is blocked.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_tolerant_differences`**

- `No-op round-trip passed with documented non-identical bytes.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_unexpected_differences`**

- `No-op round-trip has unexpected byte differences.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`operation_source_map_invalid`**

- `Same-count edit operation source vertex map contains invalid entries.`
- `Topology edit operation source vertex map contains invalid entries.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_source_map_missing`**

- `Safe edit operation requires a source vertex map for every edited vertex.`
- `Topology edit operation requires one source vertex map entry per output vertex.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_vertex_count_mismatch`**

- `Edit operation expected {operation.vertex_count} vertices but {target_description}.`
- `Topology edit operation expected {operation.vertex_count} vertices but submesh has {actual}.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`original-sidecar-baseline-missing`**

- `The tool could not recover the original archive sidecar bindings for one or more selected targets, so binding-level compatibility checks are incomplete.`

**Źródło**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`paired-pamlod-restored`**

- `Paired PAMLOD rebuild is prepared for {paired_lod_path}.`

**Źródło**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`part_has_no_faces`**

- `Mesh part has no faces and will not render.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`pasted_copy_not_exact`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`mesh_pac_paste_fold.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_pac_paste_fold.py)

**`pose_completed`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_failed`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_skipped`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_unknown`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`preserved_unnormalized_bone_weights`**

- `Bone weights are not normalized, but they match the original asset and will be preserved.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`renderdoc_capture_launch_requested`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`replacement_mapping`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`mesh_replacement_output.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_replacement_output.py)

**`replacement_writer`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`selected-sidecar-no-bindings`**

- `The selected material sidecar file(s) were loaded, but no supported material/texture bindings were detected. Import can continue, but compatibility checks are limited.`

**Źródło**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`shutdown_failed`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_requested`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_skipped`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`sidecar-binding-targets-changed`**

- `{len(changed)} sidecar binding locator(s) now point to different texture target(s). This can change how the model shades or make parts render incorrectly.`

**Źródło**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-added`**

- `{len(added)} extra sidecar binding locator(s) were added compared with the original archive sidecar. This is allowed, but it should be reviewed if the model is expected to remain game-compatible.`

**Źródło**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-missing`**

- `{len(missing)} original sidecar binding locator(s) are missing from the selected local sidecar set. Missing bindings can leave textures, masks, or support maps unassigned.`

**Źródło**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar_material_name_changed`**

- `OBJ sidecar material changed for submesh {submesh_index}: expected {expected_material}, got {actual_material}.`

**Źródło**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_texture_path_changed`**

- `OBJ sidecar texture changed for submesh {submesh_index}: expected {expected_texture}, got {actual_texture}.`

**Źródło**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_warning`**

- `Sidecar import warning.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_layout_unproven`**

- `Safe skin-weight replacement requires the proven 40-byte pac_slot_u10x6 layout.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_operation_requires_exact_pac`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_palette_changed`**

- `Safe PAC skin-weight replacement requires the original submesh palette metadata.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_protected_influences_present`**

- `This PAC uses protected extra influence lanes, so its skin weights cannot be edited safely.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_map_changed`**

- `Safe PAC skin-weight replacement requires the original one-to-one LOD 0 source map.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_offsets_changed`**

- `Safe PAC skin-weight replacement requires every original vertex-record offset.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_topology_changed`**

- `Safe PAC skin-weight replacement requires unchanged vertex and face topology.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_count_mismatch`**

- `An explicit skin-weight edit must retain complete bone index/weight rows.`
- `Bone index/weight rows must match vertex count.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_data_changed`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_index_count_changed`**

- `Source index count was not preserved.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_invalid`**

- `Changed geometry source vertex map contains invalid entries.`
- `Changed geometry source vertex map disagrees with the validated topology origins.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_missing`**

- `Changed geometry requires a source vertex map for every edited vertex.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_offsets_changed`**

- `Source vertex offsets were not preserved.`
- `Topology source vertex offsets disagree with the validated vertex origins.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh-count-drift`**

- `Static replacement changed the parsed output submesh count after mapped or empty draw sections were rebuilt. This is expected when replacing a mesh with a different part layout; review the static mapping summary if parts are missing.`
- `Submesh count changed compared with the original mesh. This can break bindings or make parts invisible.`

**Źródło**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`submesh_index_count_changed`**

- `Submesh index count changed; topology replacement is blocked by default.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh_vertex_count_changed`**

- `Submesh vertex count changed; topology replacement is blocked by default.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`supplemental-targets-restored`**

- `Recovered {len(mapped)} selected supplemental target path(s).`

**Źródło**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`tangent_count_mismatch`**

- `Tangent count does not match vertex count.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`texture_reference_changed`**

- `Texture reference changes are blocked by default; preserve the original texture unless an explicit safe material operation exists.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`too_many_bone_influences`**

- `Vertex has more than {influence_limit} bone influences.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`topology_operation_contract_unsupported`**

- `Topology edit operation names an unsupported provenance contract.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_metadata_missing`**

- `Topology edit operation is missing metadata: {', '.join(missing)}.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_provenance_missing`**

- `Topology edit operation requires validated topology provenance on its submesh.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unknown_fields_changed`**

- `Unknown submesh fields were not preserved.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_parse_confidence`**

- `Parser confidence is unknown: {confidence}.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_sections_changed`**

- `Unknown binary sections were not preserved.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unmapped-sidecar-targets`**

- `{len(unmapped)} selected sidecar file(s) could not be mapped back to archive targets. Examples: {_summarize_import_values(names)}.`

**Źródło**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`unnormalized_bone_weights`**

- `Vertex bone weights are not normalized.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsafe_parse_confidence`**

- `Parser confidence is {confidence}; rebuild is blocked until the layout is exact or inferred.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_edit_operation`**

- `Edit operation is not supported for safe rebuild: {name}.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_mesh_format`**

- `Unsupported game mesh format for export: {mesh_format or 'unknown'}.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_operation_lod`**

- `Only LOD 0 edit operations are supported by the current rebuild path.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_pose_action`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`unsupported_{mesh_format}_topology_change`**

- `{mesh_format.upper()} export cannot use this topology change safely yet.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`untracked_edit_channel`**

- `Mesh channel changed without a matching safe edit operation: {channel}.`
- `Mesh submesh count changed without a matching safe edit operation.`

**Źródło**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`uv_count_mismatch`**

- `UV count does not match vertex count.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`vertex_stride_changed`**

- `Original vertex stride was not preserved.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`zero_scale_bounds`**

- `Mesh bounds are effectively zero-sized.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`{code}_blocks_rebuild`**

- `{message} Rebuild is blocked until the sidecar metadata is restored or an explicit safe material operation exists.`

**Źródło**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Podsumowania siatki i odzyskiwanie</strong></summary>

Panel nie może dostarczyć bieżącego podsumowania lub walidacji. Nie wolno przedstawiać starego stanu Python jako aktualnej natywnej siatki. Poczekaj na zakończenie edycji, wybierz siatkę ponownie i odśwież raport. Jeśli problem trwa, otwórz ostatni zaakceptowany szkic i zgłoś błąd. Brak podsumowania nie oznacza udanej walidacji.

**`mesh_editor_ui_state_invariant_failed`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`ui_state_reducer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/ui_state_reducer.py)

**`native_compare_snapshot_unavailable`**

- `native mesh editor compare summary unavailable; Python mesh state is stale`

**Źródło**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_skeleton_snapshot_unavailable`**

- `native mesh editor skeleton summary unavailable; Python mesh state is stale`

**Źródło**: [`mesh_service_rigging.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rigging.py)

**`native_uv_snapshot_unavailable`**

- `native mesh editor UV summary unavailable; Python mesh state is stale`

**Źródło**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_workspace_snapshot_unavailable`**

- `native mesh editor workspace summary failed; Python mesh state is stale`

**Źródło**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`rebuild_cancelled`**

- `Rebuild report cancelled.`

**Źródło**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`rebuild_worker_failed`**

- `Rebuild report failed.`

**Źródło**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`unexpected_{panel_name.value}_summary_failure`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

**`validation_worker_failed`**

- `Validation failed: {message}`

**Źródło**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`{panel_name.value}_provider_unavailable`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Walidacja tworzenia nowego przedmiotu</strong></summary>

Kody pochodzą ze specyfikacji przedmiotu i reguł edycji. Pole lub etap wskazuje, co poprawić; błędy blokują plan lub wynik, a ostrzeżenia opisują eksperymentalne lub nietypowe wybory. Popraw zakresy, identyfikatory i wymagane nazwy, wczytaj odniesienia do przedmiotów, wybierz zgodne rekordy i zastosuj oczekujące położenie lub efekty przed ponownym planem. Brak odniesienia może wynikać ze zmiany szablonu lub danych gry. Nie podstawiaj zgadywanych surowych identyfikatorów.

**`authoring.invalid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`body_visibility.invalid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`bonuses.levels`**

- `Choose each enhancement level at most once.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`bonuses.range`**

- `Bonuses require a valid BuffInfo key and signed parameter level.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`buy_price.duplicate`**

- `Level {edit.level} prices item {edit.item_key} twice.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.level`**

- `Enchant level {edit.level} is negative.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no buy price in item {edit.item_key}.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.needed`**

- `The template has a description; the clone needs a description key too (leave both keys unset to allocate them together).`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.same_as_name`**

- `The description key must differ from the name key.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.emitters.invalid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layer.invalid`**

- `Invalid layer name or visibility.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layers.limit`**

- `An item supports at most 16 effect layers.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.color`**

- `The effect look's colour is three components between 0 and 1.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.unproven`**

- `A look edits the cloned effect's named colours, brightness, particle scale, spawn counts and lifetimes in place; which of them the game honours is unproven until the first in-game look.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.{name}`**

- `The effect look's {name} is a factor between 0.05 and 20 (1 = as shipped).`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.offset`**

- `The effect position is three metre-scale numbers within 5 of the item's origin.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.rotation`**

- `The effect rotation is three Euler degrees about the item's axes (x, then y, then z), each within 180.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.scale`**

- `The effect scale is a factor between 0.01 and 10.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.shape`**

- ``An effect is named `<stem>.<kind>.effect`, with a shipped level, action, gimmick, system or sequencer reference.``

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unknown`**

- `No shipped effect is named {stem}.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unproven`**

- `The visual effect is grafted into every compatible prefab the item owns as an EffectComponent. Compatibility is checked structurally; verify the final placement and fit in game.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.own_unproven`**

- `Cloned enhancement rows are unproven in game; sharing the template's rows is the verified form.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.shared`**

- `The item enhances through the template's own transition rows, which name the template.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`glow.invalid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`icon.generated_for_template_model`**

- `A generated icon on the template's model will look like the template's icon; that is allowed, but check it is what you want.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.empty`**

- `Give the item an internal name.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.same_as_template`**

- `The clone needs its own internal name.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.shape`**

- `Internal names are ASCII letters, digits and underscores, starting with a letter, at most 64 characters.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.taken`**

- `An item named {name} already exists.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_behavior.invalid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_definition.invalid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.ignored`**

- `The listed item groups are ignored while the template's groups are selected.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.unknown`**

- `Unknown item group key(s): {', '.join((str(k) for k in unknown))}.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_inventory.invalid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.range`**

- `Item keys are positive 32-bit integers.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.taken`**

- `Item key {spec.item_key} is already used.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_property.range`**

- `{name} must be an integer in 0..{maximum}.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.invalid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.use_model`**

- `Inventory-use templates keep their source appearance; equipment model and effect authoring require an equipment template.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_stats.invalid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`max_stack.range`**

- `Max stack count is a positive 32-bit integer.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`model_placement_not_applied`**

- `{self.model_import.label} is imported but its placement is not applied yet: step 3, Apply the placement.`

**Źródło**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`names.empty`**

- `The {code} display name is empty; leave the language out to fall back to English.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.english_missing`**

- `An English display name is required; other languages default to it.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.language_unknown`**

- `{code} is not one of the shipped language tables.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.insert_unsupported`**

- `Adding a stock entry is not available in this build; swap an existing entry instead.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.none`**

- `No shop placement: the item will exist but nothing in the game hands it out.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_missing`**

- `Choose which stock entry the new item replaces.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_not_in_store`**

- `{store} does not stock {placement.old_item_name}.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price`**

- `A placement price is a non-negative 32-bit integer.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_ignored`**

- `StoreInfo entries carry no price of their own; the shop prices the item from its buy-price list, so this price is not written.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_missing`**

- `No shop price is set. Add one before placing the item in a shop.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.stock_count`**

- `A stock count is 1 or more (0xFFFFFFFF for unlimited).`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_missing`**

- `Choose a store.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_unknown`**

- `There is no store named {store}.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.swap_not_for_dmm`**

- `DMM can only add stock lines, so a Swap placement cannot be sent to DMM or written as a DMM mod folder. Choose Add to shop for an item that goes to DMM.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.duplicate`**

- `Item {edit.item_key} is priced twice.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.not_in_template`**

- `{template.internal_name} has no price in item {edit.item_key}.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`recipes.inputs`**

- `Recipe inputs need a supported item or group and a positive quantity.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.keys`**

- `Choose each valid source recipe once.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.outputs`**

- `Recipe outputs require valid quantities and enhancement levels.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`rewards.route`**

- `Choose a supported reward consumer, entry and quantity range.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`shader_controls.invalid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.capacity`**

- `The selected perks need more slots. Increase capacity or explicitly remove perks.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py), [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.experimental`**

- `More than five slots is experimental.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.no_stat_block`**

- `The template's socket boundary has not been decoded.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.range`**

- `Each slot needs an item key and positive unlock amount; values must fit u32.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.too_many`**

- `At most eight socket slots fit the supported row.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.unknown_material`**

- `A socket unlock material is missing from the active item table.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.no_stat_block`**

- `{template.internal_name}'s stat block did not decode, so its socket items cannot be replaced.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.not_gear`**

- `Not Abyss Gear socket items (nothing shipped embeds them): {', '.join((str(k) for k in odd))}.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.range`**

- `Socket items are positive 32-bit item keys.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.too_many`**

- `At most {MAX_SOCKET_ITEMS} socket items fit the row.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unknown_item`**

- `Not item keys: {', '.join((str(k) for k in unknown))}.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unproven`**

- `No shipped item carries more than {MAX_SHIPPED_SOCKET_ITEMS} socket items; more is unproven in game.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.duplicate`**

- `Level {edit.level} sets stat {edit.status_key} twice.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.level`**

- `Enchant level {edit.level} is negative.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no {edit.status_key} entry; adding stats needs the stat-block rebuild, which this build does not have.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.range`**

- `Stat values are signed 32-bit; {edit.value} is not.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.unknown_status`**

- `{edit.status_key} is not a StatusInfo key.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.same_as_template`**

- `The new model family needs its own stem.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.shape`**

- `Model stems are lowercase letters, digits and underscores, at most 64 characters, no path separators.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.taken`**

- `Stem {stem} cannot be used: {reason}.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.unused`**

- `A stem was given but the item keeps the template's model and icon, so it is not used.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`surface_settings.invalid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.mismatch`**

- `The snapshot describes a different template than the spec names.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.missing`**

- `Choose a template item.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_owned_stems`**

- `{template.internal_name} owns no prefab stems to clone (all of its parts are borrowed).`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_stat_block`**

- `{template.internal_name}'s stat block did not decode; stats and prices cannot be edited on this template.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.not_equipment`**

- `{template.internal_name} has no equip type; only equipment can be cloned into a new item.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.placement`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`template.unknown`**

- `Item {template.key} is not in the table.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`translucency.invalid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`variant.dye`**

- `Dye assignments need exact names and three supported slot indices.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.glow`**

- `Variant glow needs three color components and a supported intensity.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.material`**

- `Choose a supported variant material route.`

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.placement`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.translucency`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant_placement_not_applied`**

- `Apply the imported placement for {state.appearance.model_path} in step 3.`

**Źródło**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`{field_name}.shape`**

- `Localisation keys are short ASCII identifiers.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.taken`**

- `Localisation key {value} already exists.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.unconventional`**

- `The game derives this key from the item key; a different key is carried in the row but the name stays blank in game. Leave it unset to allocate the derived one.`

**Źródło**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Kontrola tekstur DDS</strong></summary>

Kontrole sprawdzają nagłówek DDS, format, wymiary, mipmapy i dane przed użyciem lub eksportem. Błędy fatal odrzucają niebezpieczne dane. Eksportuj z oryginalnej tekstury w obsługiwanym formacie z pełnym łańcuchem mipmap; sprawdź ucięte pliki i miejsce na dysku. Zachowuj mapy techniczne. Poprawne dane lub wymagana rejestracja PATHC są informacjami o formacie, nie zgłoszeniami uszkodzenia.

**`bad_dimensions`**

- `DDS dimensions are invalid: {width}x{height}.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_header_size`**

- `DDS header size is {header_size}, expected 124.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_magic`**

- `DDS magic is missing.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_pixel_format_size`**

- `DDS pixel format size is {pf_size}, expected 32.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`depth_zero`**

- `DDS depth field is 0; preserve the target template/PATHC context for Crimson replacements.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`dx10_header_too_short`**

- `DDS declares a DX10 header, but the 20-byte DX10 payload is missing.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`effective_last4`**

- `Effective Crimson last4 class is 0x{effective_last4}.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`header_too_short`**

- `DDS header is too short: {len(blob)} bytes.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`last4_mismatch`**

- `DDS header last4 is 0x{crimson_last4_header}; expected 0x{effective_last4} for this path/format.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`mip_count_zero`**

- `DDS mip count field is 0; treating it as 1.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`missing_mips`**

- `DDS mip chain has {mip_count} level(s); {expected_mips} would be a full chain for {width}x{height}.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`non_power_of_two_dims`**

- `DDS dimensions are not powers of two: {width}x{height}.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`overlay_patched`**

- `DDS header last4 already matches 0x{effective_last4}.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_size_valid`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_truncated`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`requires_pathc`**

- `DDS format {dds_format or dxgi_format} uses DX10 metadata and should be registered through PATHC/manifest metadata.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_alpha_layout`**

- `DDS uses an unsupported alpha-only layout: bits={rgb_bit_count}.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_dxgi_format`**

- `DDS uses an unknown DXGI format id: {dxgi_format}.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_fourcc`**

- `DDS uses an unknown legacy FOURCC: {pretty_fourcc}.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_luminance_layout`**

- `DDS uses an unsupported luminance layout: bits={rgb_bit_count}.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_pixel_format_flags`**

- `DDS uses unsupported pixel format flags: 0x{pf_flags}.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_rgb_layout`**

- `DDS uses an unsupported RGB layout: bits={rgb_bit_count}.`

**Źródło**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materiały i powiązania tekstur</strong></summary>

Diagnostyka pochodzi z kontroli importowanych materiałów, syntezy podglądu i kontroli materiałów pakietu. Przyczyną mogą być brakujące pliki, złe role tekstur, nieobsługiwane funkcje shaderów lub zmienione pliki towarzyszące. Podłącz właściwe tekstury i sprawdź alfę, przestrzeń barw, mapy normalnych i spakowane kanały. Informacje o syntezie lub zastępstwie opisują decyzje podglądu, nie dowodzą uszkodzenia moda. Sprawdź materiał i eksportowane zależności; udany podgląd nie potwierdza zgodności z grą.

**`base_texture_used_as_emissive`**

- `Same DDS is bound to both base/color and emissive parameters; source emissive authority is ambiguous.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`compiler_failed`**

- `{type(exc).__name__}: {exc}`

**Źródło**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_fallback`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_manifest_invalid`**

- `canonical material compiler exceeded the generated-channel limit`
- `canonical material compiler returned an invalid generated-channel list`
- `canonical material compiler returned an invalid submesh list`
- `canonical material compiler returned an invalid submesh row`
- `canonical material compiler returned invalid channel metadata`

**Źródło**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_owner_conservation_failed`**

- `generated PAC channels were rejected because their exact material owner was not conserved`

**Źródło**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_base_luminance_capped`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_encode_failed`**

- `{encode_channel}: {type(exc).__name__}: {exc}`

**Źródło**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_missing`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_outside_owned_root`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`inspection_failed`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`material_synthesis_budget_exceeded`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`material_synthesis_fallback`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`missing_payload`**

- `DDS payload bytes and source file are unavailable.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`multi_role_texture_binding`**

- `DDS has multiple material binding roles; verify routing is intentional.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`neutral_metal_base_synthesized`**

- `weapon/armor metal had no reliable full base albedo; neutral base seeded from vertex/material/category hints`

**Źródło**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`no_reliable_full_base_albedo`**

- `Crimson texturelayer diffuse inputs were retained as masked layer contribution, not whole-surface albedo`

**Źródło**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`normal_format_not_bc5`**

- `Normal texture is not BC5; verify tangent-space XY packing and normal Y policy.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_srgb_format`**

- `Normal texture uses an sRGB format; normals should be linear.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy`**

- `Normal Y policy is recorded for preview/export review.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy_unconfirmed`**

- `Normal source filename did not declare green_up/directx; verify Y was not flipped incorrectly.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_from_texture_channel`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_intent_without_opacity_evidence`**

- `Material name/class implies glass or translucent response, but no alpha/opacity source channel was found.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_alpha_without_opacity_texture`**

- `Source material declares alpha but no opacity/alpha texture slot is present.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_base_texture_bound_as_emissive`**

- `Texture name/path looks like a base color texture but is routed through an emissive slot.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_base_texture_bound_as_normal`**

- `Texture name/path looks like a base color texture but is routed through a normal slot.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_emissive_scalar_no_texture`**

- `Source material has emissive scalar/color data but no emissive texture.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_legacy_fixed_function_workflow`**

- `Source material uses legacy fixed-function/scalar channels rather than glTF PBR workflow.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_material_response_texture_bound_as_base`**

- `Texture name/path looks like packed material response data but is routed through a base color slot.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_base_color`**

- `Source material has no base-color texture in the package preview model.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_emissive`**

- `Source material has no emissive texture or scalar hint.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_metalness`**

- `Source material has no metalness texture or scalar hint; preview/export must use defaults or target response.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness`**

- `Source material has no roughness texture or scalar hint; preview/export must use defaults or target response.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness_metalness`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_{channel}`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_packed_a_channel_technical`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_derived_material_channels`**

- `Specular/glossiness source channels will derive roughness/metalness for Crimson material masks.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_as_base_color`**

- `Specular/gloss texture appears to be used as base color; verify source workflow routing.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_bound_as_base`**

- `Texture name/path looks like specular-glossiness data but is routed through a base color slot.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_vertex_alpha_opacity`**

- `Source material has vertex alpha opacity data.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_vertex_color_present`**

- `Source material has vertex color data that can tint or replace base color.`

**Źródło**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`technical_slot_srgb_format`**

- `Technical/material slot uses sRGB format; packed scalar channels should be linear.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texture_bound_to_visible_and_technical_roles`**

- `Same DDS is bound to visible color/emissive and technical material roles.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texturelayer_kept_masked`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`uncompressed_channel_order`**

- `Uncompressed DDS channel order detected: {channel_order.upper()}. Verify RGBA/BGRA expectations.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_linear_format_review`**

- `Visible color DDS is not marked sRGB; verify intended color space.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_technical_format`**

- `Visible color slot uses a scalar/vector technical DDS format.`

**Źródło**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Niezależne przedmioty i dowody dotyczące zapisów gry</strong></summary>

To diagnostyka izolacji i dowodów dla eksperymentalnych niezależnych przedmiotów. Opisuje współdzielone pliki, zależności oraz zmienione lub niepełne dowody sesji; nie potwierdza bezpieczeństwa zapisów gry. Przywróć spójny zestaw pakietów i odpowiadające potwierdzenie, zachowaj zweryfikowane kopie i użyj udokumentowanego odzyskiwania. Nie zmieniaj potwierdzenia, by ukryć rozbieżność, ani nie usuwaj przedmiotu z zapisu tylko na podstawie informacji diagnostycznej.

**`:bindings`**

- `Retained provider bindings have not changed.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:environment`**

- `Executable, recorded runtime files, compiler and physical underlay remain the same.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:other-packages`**

- `Other selected package content and bindings remain the same.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:provider`**

- `Provider presence follows the intended experiment stage.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:restored-context`**

- `Restored package content, bindings, source contracts and prepared output match the baseline.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:same-absent-context`**

- `The prepared absent-provider context stayed the same.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:selected-files`**

- `Every explicitly selected save file exists in this copy.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-input`**

- `The absent-provider load starts with the original selected save bytes.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-no-save`**

- `The selected save bytes did not change during the reported load-only case.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`added-proposed-provider`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`baseline-provider`**

- `The baseline selects the provider virtually.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`borrowed-contribution-resources`**

- `Decoded contribution references still reach borrowed source resources.`

**Źródło**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`changed-proposed-context`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`changed-proposed-provider`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`existing-content-edits`**

- `The package intentionally owns assignments to existing game content.`

**Źródło**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`missing-proposed-provider`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`new-absent-save`**

- `The reported absent-provider save has different selected bytes; this alone does not prove a game write.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`no-new-item`**

- `The package does not define a new inventory item.`

**Źródło**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`package-dependency`**

- `The contribution depends on other packages with exact installation pins.`

**Źródło**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`restore-new-save-input`**

- `The restored-provider load starts with the newly written copy, not the original recovery save.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restore-save-attempt-input`**

- `The restored-provider case retains the attempted-save bytes. A failed or unknown attempt does not establish a committed save.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restored-load-no-save`**

- `The selected save bytes stayed unchanged during the restored-provider load-only case. Different bytes, including possible autosaves, leave this sequence inconsistent and unverified.`

**Źródło**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`shared-file-composition`**

- `This backend composes shared game files. Native independent registration and resource discovery are not proven.`

**Źródło**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`shared-integration`**

- `Acquisition changes add membership to existing shop or item-group records.`

**Źródło**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unknown-proposed-context`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`unverified-resource-assessment`**

- `No final resource ownership assessment was captured.`

**Źródło**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unverified-resource-boundaries`**

- `The resource graph lists unverified boundaries or a partial edge inventory.`

**Źródło**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Diagnostyka przechwytywania i porównywania</strong></summary>

Identyfikatory pochodzą z narzędzi przechwytywania i porównywania. Niektóre oznaczają sukces, inne niedostępne lub odmienne od wzorca okno, obraz albo porównanie. Sprawdź okno docelowe, fokus, uprawnienia przechwytywania i zgodne warunki odniesienia. Różnice koloru i jasności to wskazówki do przeglądu, nie automatyczne poprawki ani dowód zgodności wyglądu z grą. Zachowaj oryginalny obraz i szczegóły.

**`capture_blocked`**

- `Start/load the game, then rerun capture or pass --launch-game when launch is intended.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`client_to_screen_failed`**

- `Could not map game client point to screen.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`comparison_unavailable`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`focus_failed`**

- `Game window did not have focus after prompt interaction.`
- `Game window did not have focus; skipped key {key_label}.`
- `Game window did not have focus; skipped window capture.`
- `Game window did not have focus; skipped {button_key} mouse click.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_exe_missing`**

- `Crimson Desert executable is missing: {exe}`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_failed`**

- `Could not launch Crimson Desert: {exc}`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_requested`**

- `Launched Crimson Desert process.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_window_not_found`**

- `No running Crimson Desert game window was found.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`increase_masked_detail_contrast`**

- `Preview has weaker masked detail contrast than the reference; increase masked detail contrast before brightness hacks.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_gold_strength`**

- `Reference contains gold that preview under-represents; raise masked gold strength or mask contrast.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_green_strength`**

- `Reference contains green that preview under-represents; raise masked green strength or mask visibility.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_silver_strength`**

- `Reference contains silver that preview under-represents; raise masked silver strength or neutral metal base visibility.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_preview_luma_or_source_brightness`**

- `Preview is darker than the reference; raise source brightness slightly or lift the neutral metal base/tone response.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_red_gem_or_emissive_strength`**

- `Reference contains red that preview under-represents; check gem base/emissive color and red channel handling.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_tint_or_mask_saturation`**

- `Preview is less saturated than the reference; increase tint strength or masked green/gold/silver layer visibility.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`key_send_failed`**

- `Could not send key {key_label} to game window.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`key_sent`**

- `Sent key {key_label} to game window.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`lower_roughness_or_raise_reflection`**

- `Preview lacks highlights; lower roughness or raise specular/environment reflection.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`missing_masked_details`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`mouse_click_sent`**

- `Sent {button_key} mouse click to game window.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`mouse_move_failed`**

- `Could not move cursor inside game window.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`raise_roughness_or_reduce_reflection`**

- `Preview has too many highlights; raise roughness or reduce specular/environment reflection.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_blue_gem_or_check_channel_swizzle`**

- `Preview has more blue than the reference; check gem base/emissive color and possible red/blue channel swizzle.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_preview_luma_or_source_brightness`**

- `Preview is brighter than the reference; lower source brightness or compress the metal base tone response.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_tint_or_mask_saturation`**

- `Preview is more saturated than the reference; reduce tint strength or masked layer saturation.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`source_missing`**

- [Brakujące pliki lub zasoby](#errors-recovery-missing)
- `Source mod directory is missing: {source}`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`too_bright`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dark`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dull`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_glossy`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_matte`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_saturated`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_blue`**

- Szczegóły wskazują wadliwą wartość lub zależność. Postępuj zgodnie ze wskazówkami odzyskiwania w tej sekcji.

**Źródło**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_mod_name`**

- `Refusing to sync anything except TestRunSword.`

**Źródło**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`unsupported_mouse_button`**

- `Unsupported mouse button: {button}`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`unsupported_platform`**

- `In-game window capture is only available on Windows.`
- `Key send is only available on Windows.`
- `Mouse input is only available on Windows.`
- `Window capture is only available on Windows.`
- `Window interaction is only available on Windows.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_capture_failed`**

- `Could not capture game window: {exc}`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_captured`**

- `Captured game client area.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_interacted_for_keyboard_prompts`**

- `Focused game window and clicked inside client area.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_empty`**

- `Game client bounds were empty.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_failed`**

- `Could not read game client bounds.`

**Źródło**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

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

<a id="errors-recovery-preview"></a>

#### Zastępczy podgląd surowych bajtów

Otwórz Szczegóły i skopiuj cały wiersz Decoded preview failed, wybraną ścieżkę archiwum oraz pakiet. W zgłoszeniu podaj wersję CDMW i wykonaną czynność. Ciągi znaków z zapisanych bajtów nie wskazują przyczyny ani nie dowodzą uszkodzenia pliku. Limit 128 KB dotyczy wyszukiwania tekstu, a nie pliku. Przed wyborem rozwiązania sprawdź właściwy błąd.

</details>

<a id="errors-recovery-missing"></a>

<details>
<summary><strong>Brakujące pliki lub zasoby</strong></summary>

Plik lub katalog źródłowy już nie istnieje. Sprawdź ustawioną ścieżkę i ponów skanowanie.

</details>

<a id="errors-recovery-helper"></a>

<details>
<summary><strong>Brakujące lub niezgodne programy pomocnicze</strong></summary>

Brakuje programu pomocniczego, biblioteki lub wymaganego środowiska, element jest zablokowany albo pochodzi z innej kompilacji. Użyj kompletnej, pasującej dystrybucji CDMW i sprawdź podaną ścieżkę programu. Zachowaj jego wyjście błędów; nie pobieraj pojedynczych bibliotek DLL z obcych stron.

</details>

<a id="errors-recovery-permission"></a>

<details>
<summary><strong>Odmowa dostępu</strong></summary>

System operacyjny odmówił dostępu do pliku. Sprawdź uprawnienia folderu i ochronę pliku.

</details>

<a id="errors-recovery-locked"></a>

<details>
<summary><strong>Pliki w użyciu</strong></summary>

Inny proces blokuje plik w sposób powodujący konflikt. Zakończ konkurującą operację i spróbuj ponownie.

</details>

<a id="errors-recovery-space"></a>

<details>
<summary><strong>Miejsce na dysku i pamięć</strong></summary>

Operacja nie uzyskała wystarczającej ilości miejsca na dysku lub pamięci. Sprawdź dyski wyjściowe i tymczasowe, zamknij zbędne zadania i zmniejsz dane wejściowe. Zachowaj pliki odzyskiwania; podniesienie limitu bezpieczeństwa nie usuwa przyczyny.

</details>

<a id="errors-recovery-timeout"></a>

<details>
<summary><strong>Przekroczone limity czasu</strong></summary>

Operacja przekroczyła limit czasu. Sprawdź ostatni etap i ponów po usunięciu przyczyny.

</details>

<a id="errors-recovery-cancelled"></a>

<details>
<summary><strong>Anulowane operacje</strong></summary>

Operację anulowano lub zamknięto jej właściciela. Anulowanie nie dowodzi uszkodzenia danych. Zachowaj ostatnią zaakceptowaną pracę i sprawdź wynik lub raport odzyskiwania przed kolejną próbą.

</details>

<a id="errors-recovery-unsupported"></a>

<details>
<summary><strong>Nieobsługiwane operacje</strong></summary>

Moduł wykonawczy nie obsługuje żądanej operacji lub danych. Użyj obsługiwanej metody.

</details>

<a id="errors-recovery-format"></a>

<details>
<summary><strong>Nieprawidłowe lub niekompletne dane pliku</strong></summary>

Czytnik znalazł nieoczekiwany nagłówek, kodowanie lub układ albo niepełne dane. Potwierdź typ pliku i odpowiednie pliki towarzyszące, a potem spróbuj niezmienionego oryginału lub wyeksportuj z obsługiwanymi ustawieniami. Sam błąd analizy nie dowodzi uszkodzenia instalacji gry.

</details>

<a id="errors-recovery-input"></a>

<details>
<summary><strong>Nieprawidłowe wartości lub zaznaczenia</strong></summary>

Wymagana wartość, zaznaczenie lub relacja nie spełnia reguł narzędzia. Popraw wskazane pole, zakres, przedmiot lub zależność i ponownie utwórz plan albo raport walidacji. Używaj identyfikatorów z odpowiednich danych źródłowych zamiast zgadywać zamienniki.

</details>

<a id="errors-recovery-limits"></a>

<details>
<summary><strong>Limity zasobów i formatów</strong></summary>

Dane przekraczają limit rozmiaru, liczby, indeksu lub zasobów. Zmniejsz zaznaczenie albo eksportuj w obsługiwanych częściach. Limit formatu może wymagać innego sposobu pracy; nie usuwaj zabezpieczenia i nie wymuszaj uciętego wyniku.

</details>

<a id="errors-recovery-empty"></a>

<details>
<summary><strong>Brak danych do przetworzenia</strong></summary>

Operacja nie ma użytecznych danych wejściowych, zaznaczenia, pasującego wyniku ani oczekującej zmiany. Sprawdź filtry i ścieżki, wczytaj wymagane dane i wybierz właściwą zawartość. Puste wyjście nie potwierdza udanego eksportu lub instalacji.

</details>

<a id="errors-recovery-conflict"></a>

<details>
<summary><strong>Istniejący lub kolidujący wynik</strong></summary>

Miejsce docelowe już istnieje lub koliduje z innym pakietem albo operacją. Sprawdź je i wybierz osobną nazwę wyjścia lub jawny tryb zastępowania narzędzia. Nie usuwaj nieznanych plików ani nie łącz nakładających się modów, aby ukryć ostrzeżenie.

</details>

<a id="errors-recovery-stale"></a>

<details>
<summary><strong>Zmieniony lub nieaktualny stan</strong></summary>

Źródło, zaznaczenie, rewizja lub wynik nie pasuje już do aktywnej operacji. Odśwież z bieżącego źródła i powtórz zaznaczenie lub walidację. Zachowaj zaakceptowaną pracę; starsza odpowiedź może być celowo pominięta, aby nie nadpisać nowszych zmian.

</details>

<a id="errors-recovery-integrity"></a>

<details>
<summary><strong>Kontrole integralności i tożsamości</strong></summary>

Bajty, skrót, sygnatura lub tożsamość źródła nie pasują do oczekiwanego wejścia albo wyjścia. Zachowaj oryginały i raport błędu, przywróć odpowiednie pliki towarzyszące i przerwij kolejne zapisy. Nie zmieniaj manifestu ani potwierdzenia, aby ukryć niezgodność.

</details>

<a id="errors-recovery-recovery"></a>

<details>
<summary><strong>Odmowy związane z bezpieczeństwem i odzyskiwaniem</strong></summary>

Operacja nie może potwierdzić bezpieczeństwa zapisu, wycofania lub przywracania. Zachowaj kopie i potwierdzenia, sprawdź raport odzyskiwania i wykonaj udokumentowaną procedurę dla tego konkretnego celu. Nie omijaj potwierdzenia i nie usuwaj danych odzyskiwania.

</details>

<a id="errors-recovery-gpu"></a>

<details>
<summary><strong>Błędy grafiki i renderowania</strong></summary>

Renderer nie mógł utworzyć lub użyć urządzenia, powierzchni, shadera albo tekstury. Zachowaj zaakceptowaną pracę, sprawdź wskazany silnik graficzny i obsługiwany sterownik, a następnie otwórz podgląd ponownie. Zgłaszaj powtarzające się utraty urządzenia i awarie wraz z dziennikiem natywnym; pusty podgląd nie dowodzi pustego zasobu.

</details>

<a id="errors-recovery-network"></a>

<details>
<summary><strong>Błędy sieci i dostawców</strong></summary>

Nie udało się połączyć z usługą zdalną lub zwróciła ona błąd. Sprawdź połączenie, skonfigurowaną usługę i jej stan; przed ponowieniem odczekaj wskazany czas. Zachowaj status HTTP i szczegóły odpowiedzi, lecz usuń dane uwierzytelniające przed udostępnieniem.

</details>

<a id="errors-recovery-authentication"></a>

<details>
<summary><strong>Dane logowania, uprawnienia i limity</strong></summary>

Usługa zewnętrzna odrzuciła dane logowania, dostęp lub limity użycia. Sprawdź dostawcę, uprawnienia konta i dostępny limit. Nigdy nie dodawaj kluczy API, nagłówków autoryzacji ani prywatnych tokenów do raportu.

</details>

<a id="errors-recovery-configuration"></a>

<details>
<summary><strong>Ustawienia, schematy i wersje</strong></summary>

Ustawienia, schemat dokumentu lub protokół nie odpowiadają tej kompilacji. Użyj pasujących wersji aplikacji i programów pomocniczych, sprawdź wskazane ustawienie i ponownie otwórz lub wyeksportuj obsługiwany format. Przed zmianami zachowaj oryginalną konfigurację.

</details>

<a id="errors-recovery-write"></a>

<details>
<summary><strong>Błędy zapisu i publikacji wyników</strong></summary>

Zapis, sprawdzanie lub publikacja wyniku nie powiodły się. Sprawdź miejsce docelowe, wolne miejsce, uprawnienia i pełny raport. Plik przygotowany nie musi być ukończonym wynikiem; sprawdź końcową ścieżkę przed ponowieniem, zastąpieniem lub instalacją.

</details>

<a id="errors-recovery-internal"></a>

<details>
<summary><strong>Nieoczekiwane lub przekazane błędy</strong></summary>

Komponent zatrzymał się lub przekazał błąd, którego dokładna przyczyna jest w szczegółach. Zapisz działanie, pełny komunikat, wersję aplikacji/programu pomocniczego i dane pozwalające odtworzyć problem. Otwórz ostatnią zaakceptowaną pracę; zgłaszaj powtarzające się błędy zamiast wymuszać operację.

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

1. Utrzymuj zgodność Pomocy i Wiki na GitHubie we wszystkich 14 językach po każdej zmianie którejkolwiek z nich.

- Przed eksportem porównaj najnowszą opublikowaną Wiki ze wspólnym źródłem dokumentacji i przenieś poprawki dostępne tylko na GitHubie do Pomocy oraz jej tłumaczeń.
- Wygeneruj ponownie i sprawdź wszystkie poradniki oraz materiały diagnostyczne, a po autoryzowanej aktualizacji zweryfikuj opublikowaną Wiki.
- Istniejące pliki wykonywalne zachowują Pomoc dołączoną podczas kompilacji aż do ponownego skompilowania.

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

CDMW `0.12.0-alpha.2` · `00c35a61ef0c`
