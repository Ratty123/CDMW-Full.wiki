# Przeglądarka archiwów

[⌂ Strona główna](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [☰ Indeks dokumentacji](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pl) · [🌐 Język](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Indeks dokumentacji</summary>

- [Przeglądarka archiwów](#archive_browser)
- [Przewodniki przeglądarki archiwum](#archive_guides)

</details>

<a id="archive_browser"></a>

## Przeglądarka archiwów

**Przeglądarka archiwów** to w aplikacji miejsce do sprawdzania danych pakietu Crimson Desert. Może przeglądać archiwa w widoku płaskim lub drzewiastym, bezpośrednio wyświetlać podgląd wielu obsługiwanych formatów, wyodrębniać pliki, a w przypadku obsługiwanych przepływów pracy albo łatać archiwa gier, albo zapisywać luźne dane wyjściowe gotowe do modyfikacji z potwierdzeniem i obsługą kopii zapasowych.

> [!WARNING]
> **Uwaga dotycząca pierwszego skanowania:** ustaw **Ustawienia > Ścieżki > Lokalizacje archiwizacji > Gra/pakiet** najpierw. Opcjonalne globalne indeksowanie przyczepek może zająć dużo czasu, ponieważ odczytuje wiele materialnych przyczepek w celu zbudowania połączeń z odwrotną teksturą. Jeśli to włączysz, poczekaj, aż się zakończy; liczba procesów roboczych i zachowanie pamięci podręcznej są konfigurowane w **Ustawienia > Wydajność**.

| Obszar | Do czego służy | Typowe działania |
| --- | --- | --- |
| Archiwizuj pliki | Indeks wpisów pakietów z możliwością przeglądania. | Filtruj, sortuj kolumny, zmieniaj rozmiar kolumn, przełączaj płaskie/foldery/kategorie, wybierz pliki lub foldery i przeczytaj **Stan** kolumna stanu aktywnego moda/oryginalnego/cieniowanego duplikatu. |
| Podgląd | Szybkie spojrzenie na wybrany zasób. | Wyświetlaj obrazy, kodowany kolorami tekst/podsumowania XML/HKX, podsumowania binarne, audio/wideo, modele 3D i kontekst materiałowy pochodzący z przyczepki. |
| Rodzina aktywów | Mapa połączeń na żądanie dla wybranego zasobu. | Kliknij **Rodzina aktywów** aby załadować lub ukryć listę powiązań tekstur, materiałów pomocniczych, szkieletów, animacji, metadanych, pakietów, stanu rozdzielczości i liczników użycia bez zmniejszania początkowej szerokości podglądu. |
| Szczegóły | Uporządkowane metadane i diagnostyka. | Sprawdź rozmiary, kompresję, etykiety pakietów, ciągi znaków, podsumowania importu, podgląd diagnostyki i ostrzeżenia. |
| Wyszukiwarka przedmiotów | Wizualne wyszukiwanie elementów w oparciu o informacje o elemencie, lokalizację, ikony i powiązania archiwalne. | Wyszukaj według nazwy/kategorii elementu, przeglądaj ikony, wróć do wpisów archiwalnych i wybierz źródło umieszczenia spośród rozwiązanych zasobów elementów. |
| Akcje siatki | Inspekcja, eksport i bezpośrednie tworzenie siatki. | Otwórz w Edytor siatki, wyeksportuj OBJ/FBX i zależności, sprawdź referencje i oddziel niepowiązane przepływy pracy HKX/umieszczania. |
| Rozmieszczanie i animacje | Przegląd rozmieszczenia sprzętu i animacji. | Otwórz dedykowany obszar roboczy z poziomu tworzenia. Akcje HKX są chwilowo nieobecne w menu kontekstowym Narzędzia i plików; kontrola w trybie tylko do odczytu pozostaje dostępna. |

- Skanuj katalogi główne pakietów i lokalnie buforuj wykryty indeks archiwum.
- Filtruj według ścieżki, pakietu, folderu, prawdopodobnej roli, rozmiaru i możliwości podglądu, a następnie w razie potrzeby przełączaj między przeglądaniem płaskim i drzewiastym.
- Otwórz **Stan** kolumna opisująca duplikaty od menedżerów modów, takich jak DMM: aktywny mod wiersze zastępują oryginały, występują zacienione wiersze, ale nie jest to aktywny ładunek, a wiersze dodane przez mod nie mają oryginalnego odpowiednika.
- Przeglądaj obsługiwane DDS/obrazy, pliki tekstowe, zasoby strukturalne, takie jak `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, podsumowania HKX/Havok, audio/wideo i zasoby modeli, takie jak `.pam`, `.pamlod`, i `.pac`.
- Wyodrębnij wybraną lub przefiltrowaną zawartość do luźnych folderów.
- Użyj **Wyszukiwarka przedmiotów** kiedy nazwa/kategoria/ikona jest lepszym punktem wyjścia niż nieprzetworzona ścieżka; jeśli to możliwe, kategorie zbroi i sprzętu dla koni są ustalane na podstawie nazw przedmiotów, identyfikatorów i metadanych gry.
- Użyj **Wyszukiwarka ciał i twarzy** do przeglądania modeli i wariantów wyglądu, w tym stworzeń i wierzchowców, z miniaturami i niezależnym interaktywnym podglądem.
- Inspekcja referencyjnych tekstur modelu, eksport obsługiwanych siatek jako OBJ/FBX z zależnościami lub otwarcie ich bezpośrednio w Edytor siatki. Zastępowanie/podgląd importu, zamiana, edycja materiałów i przekazywanie narzędzi tekstur nie są akcjami siatki Przeglądarka archiwum.
- Użyj [Rozmieszczanie i animacje](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-pl#placement_studio) aby przejrzeć rozmieszczenie obsługiwanego sprzętu, gniazda i wymianę animacji.
- Sprawdź i wyodrębnij wpisy DDS bez ich edycji, popraw obsługiwane wpisy audio i przywróć kopie zapasowe utworzone przez obsługiwane operacje łatania tekstur.
- Użyj sekcji Tekstury do edycji, zmiany koloru, zwiększania rozdzielczości i przeglądu zamienników.

Nie każdy format archiwum można edytować. Obsługa przeglądania i podglądu jest szersza niż obsługa łatek, więc użyj widocznych akcji obok podglądu, aby zobaczyć, co jest aktualnie dostępne dla wybranego wpisu.

<a id="archive_guides"></a>

## Przewodniki przeglądarki archiwum

### Skanuj pakiety

1. Ustaw katalog główny pakietu **Ustawienia > Ścieżki > Lokalizacje archiwów**. Powinien to być folder Crimson Desert lub katalog główny pakietu zawierający pliki archiwów gry.
1. Kliknij **Skanuj**. Przy ponownym skanowaniu użyj wyniku z pamięci podręcznej, jeśli pliki pakietu się nie zmieniły.
1. Używaj widoku płaskiego podczas szerokiego wyszukiwania i widoku drzewa podczas przeglądania folderów.

> [!NOTE]
> **Szybkie znajdowanie rzeczy:** główne wyszukiwanie sprawdza ścieżki, nazwy bazowe i powiązane aliasy elementów/lokalizacji, gdy dostępny jest indeks nazw elementów. **Nazwa przedmiotu** pokazuje bezpośrednią nazwę skrótu Informacje o elemencie/lokalizacji do modelu, jeśli jest dostępna, w przeciwnym razie pokazuje najlepiej powiązaną nazwę rodziny modeli, ikony, tekstury lub przyczepki bocznej. Najedź kursorem na komórkę, aby sprawdzić, czy nazwa jest dokładna, czy wywnioskowana; wywnioskowana nazwa jest dowodem nawigacyjnym, a nie dowodem, że wybrany plik jest tym elementem.

### Znajdź przydatne pliki

- Filtruj według fragmentów ścieżki, pakietu, rozszerzenia pliku, roli, rozmiaru i możliwości podglądu.
- Użyj filtrów włączających do tego, czego chcesz, i filtrów wykluczających w przypadku hałaśliwych rodzin.
- W przypadku siatek i wózków bocznych kliknij **Rodzina aktywów** aby wczytać powiązane tekstury, XML, materiały boczne, szkielety i metadane tylko wtedy, gdy są potrzebne.
- Użyj **Wyszukiwarka przedmiotów** dla wyszukiwania na podstawie nazwy/ikony/kategorii, gdy ścieżka do archiwum jest nieznana.

### Znajdowanie ciał i twarzy

Po skanowaniu otwórz **Wyszukiwarka ciał i twarzy**. Wybierz **Ciała** lub **Ściany**, następnie **Unikatowe zasoby** lub **Warianty wyglądu**. Szukaj nazw, ID lub ścieżek, a wyniki zawężaj według komponentu, rodziny i stanu rozpoznania.

**Używane przez / Komponenty** łączy współdzielone siatki z wyglądami. **Pokaż dokładne pliki** lub **Pokaż powiązane pliki** przenosi wybór do przeglądarki archiwów w celu wypakowania lub eksportu. Miniatury ładują się podczas przeglądania.

**Wygląd podstawowy** stosuje obsługiwany kontekst; pełna personalizacja nie jest odtwarzana. **Tekstury niedostępne** oznacza podgląd samej geometrii. Wbudowane twarze używają swojego ciała, a nierozpoznane modele pozostają na liście z dowodami źródłowymi. Po odświeżeniu archiwów otwórz wyszukiwarkę ponownie.

| Cel | Użyj | Notatki |
| --- | --- | --- |
| Znajdź model postaci lub przedmiotu | Wyszukiwanie według rdzenia pliku, folderu lub nazwy w grze; użyj **Nazwa przedmiotu** kolumna, jeśli jest dostępna. | Etykietka narzędzia identyfikuje bezpośrednie nazwy i wywnioskowane dowody nawigacji bez konieczności poświęcania drugiej kolumny tabeli na pewność. |
| Powiedz, który duplikat jest aktywny | Przeczytaj **Stan** kolumna. | **Aktywny mod** to ładunek zastępczy aktualnie wygrywający z oryginałem; **Przyciemniony oryginał** lub **Mod cieniowany** oznacza, że priorytet ma inny wiersz z tą samą ścieżką wirtualną. |
| Znajdź tekstury używane przez model | Wybierz model i kliknij **Rodzina aktywów**. | Rozwiązany oznacza, że aplikacja znalazła wpis w archiwum; częściowe oznaczają, że metadane istnieją, ale niektóre dekodowane tekstury lub dane archiwalne są niekompletne. |
| Przejrzyj rozmieszczenie sprzętu | Otwórz **Rozmieszczanie i animacje**. | Przygotuj element docelowy i zamiennik, porównaj ich rozmieszczenie i animację, a następnie przejrzyj dokładne pliki przed eksportem. |
| Znajdź wartości materiałów | Spójrz dla `.pac_xml`, `.pam_xml`, `.pamlod_xml`lub `.pami` wózki boczne. | Sprawdź plik towarzyszący i jego rodzinę zasobów jako kontekst tylko do odczytu. Edytor siatki oferuje eksperymentalną poświatę, półprzezroczystość i eksperymenty z shaderami dla obsługiwanych części z przechwyconymi zależnościami materiałów. |
| Zrozumienie wybranego plik | Otwórz **Szczegóły**. | Szczegóły obejmują pakiet, rozmiar nieprzetworzony/przechowywany, kompresję, podgląd diagnostyki, czytelne ciągi znaków i podsumowania importu. |

### Zmodyfikowane duplikaty i aktywne wiersze

- Gdy oryginalne i zmodyfikowane pakiety zawierają tę samą ścieżkę wirtualną, przeglądarka udostępnia oba wiersze, dzięki czemu możesz dokładnie sprawdzić, co istnieje.
- **Aktywny mod** i **Aktywny oryginał** zaznacz wiersz, który aktualnie wygrywa dla tej ścieżki wirtualnej. **Zacienione** wiersze mają niższy priorytet. **Dodano mod** oznacza, że plik istnieje tylko w pakiecie mod.
- Użyj tego przed wyodrębnieniem lub zamianą plików, aby wiedzieć, czy szukasz oryginalnych danych gry, czy zamiennika DMM/menedżera modów.

### Wyodrębnij lub przekaż

- **Eksportuj wybrane** to najbezpieczniejsza ścieżka dla małej liczby plików.
- **Eksportuj wszystko** lub ekstrakcja filtrowana jest przydatna po sprawdzeniu, czy filtr pasuje dokładnie do oczekiwań.
- Wyodrębnij obsługiwany plik DDS/images w razie potrzeby, a następnie otwórz bezpośrednio dedykowane narzędzie do teksturowania. Przeglądarka archiwum utrzymuje przetwarzanie tekstur poza normalną powierzchnią działania.

Poprawka archiwalna jest celowo oddzielona od normalnego przeglądania. Działania poprawek pojawiają się tylko w przypadku obsługiwanych formatów i wymagają wyraźnego potwierdzenia oraz tworzenia kopii zapasowych/przywracania, jeśli jest to możliwe.

### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hant)
