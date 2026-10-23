# Utwórz nowy przedmiot

[⌂ Strona główna](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [☰ Indeks dokumentacji](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pl) · [🌐 Język](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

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

**Utwórz nowy przedmiot** tworzy oddzielną tożsamość sprzętu na podstawie dostarczonego szablonu.

1. **Szablon**: wyszukiwanie nazw wewnętrznych, kluczy przedmiotów, typów wyposażenia lub dowolnej dostępnej nazwy języka gry. W tabeli wyświetlane są angielskie nazwy, jeśli są dostępne.
1. **Tożsamość**: zachowaj przydzielone identyfikatory lub wybierz opcję Ręcznie. Wymagane są nazwy angielskie; brakujące wpisy dotyczące języka pozycji wracają do języka angielskiego.
1. **Model i rozmieszczenie**: zachowaj szablon lub zaimportuj glTF, GLB, OBJ, DAE, FBX lub ZIP. FBX wymaga skonfigurowanego konwertera. Przejrzyj rozmieszczenie, materiały, warianty, barwniki i ikonę.
1. **Statystyki i ceny**: porównaj surowe wartości gry z szablonem. Zaawansowane zmiany statystyk pozostają w fazie eksperymentalnej.
1. **Efekty i korzyści**: wybieraj zalety rozgrywki niezależnie od efektów wizualnych. Domyślny limit to cztery atuty; od pięciu do ośmiu wymaga trybu eksperymentalnego. Przed planowaniem zastosuj etapowe rozmieszczenie efektów.
1. **Dystrybucja**: sprawdź sklepy, przepisy wytwarzania, obsługiwane źródła nagród i grupy przedmiotów. Zapisane sposoby dystrybucji zostaną uwzględnione w końcowym planie.
1. **Wyjście**: Utwórz plan działa tylko do odczytu. Wyeksportuj pakiet moda albo przejrzyj i potwierdź instalację nakładki. Utwórz nowy przedmiot nie instaluje w oryginalnych archiwach gry.

Prawidłowe punkty mocowania szablonu są zachowywane. Przenoszenie wag pancerza wymaga zgodnego szablonu lub zweryfikowanego ciała źródłowego; wyłącz fizykę szablonu i przejrzyj ostrzeżenia w Utwórz plan. Każda sekcja siatki jest ograniczona do 65,535 wierzchołków. Barwniki importowanego modelu są domyślnie wyłączone.

Zainstalowane nakładki usuwa wybraną instalację CDMW, zachowując pozostałe. Konflikty współdzielonych plików i zależności receptur mogą zablokować usunięcie.

Scal mody zapisuje osobny pakiet DMM ze zgodnych folderów modów. Konflikty blokują eksport. Używaj scalonego pakietu zamiast jego pakietów źródłowych.

Sprawdź mody po aktualizacji gry porównuje zapisane oryginały z obecną grą. Przejrzyj konflikty przed zapisaniem osobnego, zaktualizowanego pakietu DMM; mody źródłowe i pliki gry pozostają bez zmian.

Efekty są przybliżonym podglądem i nie dodają obrażeń od żywiołów. Pomyślne zbudowanie moda lub uruchomienie gry nie potwierdza możliwości założenia przedmiotu ani jego wyglądu, statystyk czy działania w zapisanej rozgrywce.

<a id="new_item_studio-1"></a>

## Szablon

Zacznij od szablonu z tej samej rodziny wyposażenia. Do pierwszej próby zachowaj jego oryginalny model, nadaj nazwę, wybierz jeden obsługiwany sklep i utwórz osobny pakiet. W ten sposób sprawdzisz tożsamość i dystrybucję przed dodaniem importowanej geometrii, materiałów lub efektów.

<a id="new_item_studio-2"></a>

## Tożsamość

Nazwa i opis widoczne dla gracza określają to, co zobaczy. Automatyczne identyfikatory techniczne unikają znanych kolizji; Instrukcja to opcja zaawansowana. Zmiana nazwy folderu moda zmienia metadane pakietu, a nie tożsamość przedmiotu. Aktualizacja istniejącego niezależnego pakietu wymaga jawnego zachowania tożsamości wybranego pakietu.

<a id="new_item_studio-3"></a>

## Model i rozmieszczenie

Importuj model wraz z teksturami, do których się odwołuje. FBX korzysta ze skonfigurowanego programu Blender. Sprawdź każdą część i wariant; zbroje wymagają zgodnych wag deformacji oraz obsługiwanego szablonu lub ciała dawcy. Sekcja nie może przekraczać 65 535 wierzchołków. Działający podgląd sam w sobie nie potwierdza zgodności eksportu.

Przesuń, Obróć i Skala wybierają uchwyty podglądu. Pola liczbowe umożliwiają dokładne wartości; Jednolita skala zachowuje proporcje przy zmianie osi. Obejrzyj postać referencyjną, rozmiar i mocowanie z kilku stron. Wybierz Zastosuj rozmieszczenie przed Zbuduj plan i zastosuj ponownie po zmianie importowanego modelu lub jego położenia.

Wygląd należy do wybranego wariantu modelu. Osobno sprawdź materiały, tekstury, poświatę, przezroczystość i ikonę. Barwniki importowanych modeli są początkowo wyłączone. Płynna przezroczystość i malowane wycięcia mają różne wymagania shaderów; nakładające się przezroczyste powierzchnie i nieobsługiwana transmisja mogą wyglądać inaczej w grze. Sprawdź ostrzeżenia materiałów w planie.

<a id="new_item_studio-4"></a>

## Statystyki i ceny

Przed zmianą porównaj surowe wartości z szablonem. Ceny i dane ulepszeń są oddzielne od wyglądu. Zaawansowane statystyki, dodatkowe poziomy i premie są eksperymentalne; zaakceptowanie liczby przez edytor nie dowodzi, że gra odczytuje ją zgodnie z zamiarem.

Ranga, Wymagany poziom i Maks. wytrzymałość dziedziczą wartości szablonu do czasu zmiany. Resetowanie przywraca dziedziczenie. Są to surowe wartości gry; nieznane struktury są wyłączone, a efekty w grze pozostają niezweryfikowane. Jawne zmiany używają .cditem v2 i wymagają czytnika obsługującego item.properties; receptury bez tych zmian zachowują zgodność z v1.

<a id="new_item_studio-5"></a>

## Efekty i korzyści

Przeglądaj efekty, filtruj według kategorii lub zachowania w czasie i obejrzyj wybrany efekt w podglądzie po umieszczeniu. Sprawdź warstwy, emitery i punkty mocowania, a następnie zastosuj oczekujące zmiany przed planowaniem. Efekty wizualne i korzyści rozgrywki są oddzielne. Zachowaj domyślny limit czterech korzyści, chyba że świadomie testujesz wyższy limit eksperymentalny.

<a id="new_item_studio-6"></a>

## Dystrybucja

Wybierz sposób uzyskania przedmiotu przez gracza: obsługiwany sklep, recepturę, nagrodę lub grupę przedmiotów. Sprawdź ilości, ceny, składniki i zależności. Zmiany receptur i nagród pozostają eksperymentalne. Poprawny rekord przedmiotu bez działającej ścieżki dystrybucji może nigdy nie stać się dostępny podczas zwykłej gry.

<a id="new_item_studio-7"></a>

## Wyjście

Wybierz menedżer, miejsce docelowe i ewentualny istniejący mod bazowy przed Zbuduj plan. Przeczytaj planowane dodatki, zależności, ostrzeżenia i błędy blokujące. Zmiana tych danych unieważnia plan. Zbuduj plan tylko odczytuje; eksport folderu, zapis pakietu i instalacja nakładki to osobne działania.

> [!WARNING]
> Folder moda obsługuje CDUMM, JMM oraz DMM zależnie od kompilacji, z opcjonalnym ZIP-em. DMM ponownie włączono do testów z nowszym menedżerem; zachowanie nowych przedmiotów i tekstur wymaga jeszcze sprawdzenia w grze. Starsze kompilacje blokują tę ścieżkę. Przed wyborem sprawdź zainstalowane wersje i informacje o wydaniu.

Dodaj do istniejącego moda celowo rozszerza wybrany pakiet. Dołącz zamontowane przedmioty do nowego moda kopiuje obsługiwane przedmioty z zainstalowanych nakładek do osobnego pakietu. Sprawdź wszystkie dołączone przedmioty i archiwa oraz postępuj zgodnie z wygenerowanymi instrukcjami zastępowania i wycofywania zmian, zamiast jednocześnie włączać pakiety źródłowe i połączony.

Independent item package zapisuje przenośny pakiet autorski .cditem, a nie archiwum gry. Dodaj go w Zarządzanie modami, sprawdź Zastosuj zmiany i użyj udokumentowanej eksperymentalnej metody uruchamiania. Instalacja fizyczna jest osobnym działaniem zaawansowanym. Nierozstrzygnięte konflikty własności, brakujące zależności i nieobsługiwane moduły pozostają blokowane.

<a id="new_item_studio-8"></a>

## Rozwiązywanie problemów

Jeśli Zbuduj plan zgłasza niezastosowane zmiany, wróć do kroku modelu lub efektu i zastosuj je. Przy brakujących teksturach sprawdź zależności importu. Przy niedostępnych formatach wyjściowych przeczytaj wymagania wybranego menedżera. Rozróżniaj oryginalny model, pliki robocze, wyeksportowany pakiet i potwierdzenie instalacji, aby odzyskiwanie nie zależało od sesji podglądu.

### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant)
