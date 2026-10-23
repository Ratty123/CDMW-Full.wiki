# Edytor siatki

[⌂ Strona główna](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [☰ Indeks dokumentacji](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pl) · [🌐 Język](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Indeks dokumentacji</summary>

- [Otwórz i edytuj siatkę](#mesh_editor-1)
- [Części](#mesh_editor-2)
- [Importowanie zamienników](#mesh_editor-3)
- [Eksperymenty z materiałami](#mesh_editor-4)
- [Parametry wierzchołków](#mesh_editor-5)
- [Utworzone profile tkaniny](#mesh_editor-6)
- [Narzędzia do włosów (eksperymentalne)](#mesh_editor-7)
- [Zestaw i obciążniki](#mesh_editor-8)
- [Morfowanie i dopasowanie](#mesh_editor-9)
- [Zakończ edycję siatki](#mesh_editor-10)
- [Szkice](#mesh_editor-11)
- [Eksportuj plik siatki](#mesh_editor-12)
- [Zbuduj mod](#mesh_editor-13)

</details>

<a id="mesh_editor"></a>

**Edytor siatki** otwiera obsługiwane archiwum lub lokalne siatki we wbudowanym edytorze Rust/D3D12. Brakujący lub niezgodny pomocnik blokuje edycję i oferuje opcję Ponów próbę.

<a id="mesh_editor-1"></a>

## Otwórz i edytuj siatkę

- Wybierz opcję Otwórz w edytorze siatki dla obsługiwanego PAC, PAM lub PAMLOD. Zaimportowana geometria korzysta z dostępnej trasy Free Edit.
- Używaj zaznaczania, transformacji, pędzli, topologii, czyszczenia, normalnych, UV, warstw i Morph & Refit, gdy są dostępne. Każdy wyłączony element sterujący wyjaśnia swoje ograniczenie.
- Exact Game Asset zachowuje chronione rekordy źródłowe. Free Edit umożliwia obsługiwane zmiany geometrii dla nowego, zatwierdzonego wyniku.
- Edycje i cofanie/ponawianie pozostają w izolowanej sesji do czasu, aż Finish Edit Mesh zatwierdzi i opublikuje wynik. Uruchom ponownie weryfikację przed eksportowaniem zmienionej wersji.

Użyj Orbit, aby poruszać widokiem bez edycji: przeciąganie prawym przyciskiem obraca widok, środkowym przesuwa, a kółko przybliża lub oddala. Fit kadruje całą siatkę, a Frame Selected zaznaczenie. Solid (Textured) wymaga odnalezionych materiałów. Solid + Wire, X-Ray, Normals, Bounds i Bones udostępniają widoki do kontroli.

<a id="mesh_editor-2"></a>

## Części

Zobacz ukrywa geometrię tylko w podglądzie; Mod lub Uwzględnij sterują uwzględnianiem w wyniku. Użyj Podgląd wyjściowy do sprawdzenia przygotowanego rezultatu. Wyspy siatkowe obsługuje niepołączone fragmenty wewnątrz części. Nieobsługiwane mapowania niższych LOD blokują wykluczanie zamiast zgadywać, które trójkąty mają zniknąć.

<a id="mesh_editor-3"></a>

## Importowanie zamienników

Użyj Import Replacement..., aby zastąpić całą siatkę z archiwum lub wybrane części. Przypisz każdą importowaną część, a następnie wybierz materiały oryginalne albo importowane materiały i tekstury.

Import zachowuje odkodowany rozmiar i położenie. Fit to Original jest opcjonalne; Reset Placement przywraca położenie z importu. Mod określa zawartość eksportu niezależnie od widoczności w podglądzie.

Siatki o neutralnym wyglądzie wyświetlają ostrzeżenie o funkcji eksperymentalnej; import i uwzględnianie w modzie są dostępne bez dodatkowego przycisku aktywacji. Położenie, skala lub animacja mogą być nieprawidłowe w grze. Importowane modele zachowują położenie; eksport odwraca transformację neutralnego wyświetlania z użyciem przeniesionych wag przypisania do kości. Nieprawidłowa geometria i brakujące zależności nadal blokują zapis.

Output Preview pokazuje przygotowany wynik. Zakończ edycję, zweryfikuj i użyj Build Mod, aby dołączyć wymagane pliki towarzyszące. Szkice zachowują geometrię, uwzględnione części, materiały i położenie.

Można zastępować jeden obsługiwany plik PAC, PAM lub PAMLOD naraz. Najpierw usuń aktywne powiązania Morph & Refit; nieobsługiwany układ lub brakujące zależności blokują Apply.

<a id="mesh_editor-4"></a>

## Eksperymenty z materiałami

Wybierz części, a następnie rozwiń Poświata, Translucency lub Eksperymenty z modułem cieniującym pod osobnymi nagłówkami w Inspektor. Części może pozostać zwinięte podczas edycji materiałów. Wyspy siatkowe początkowo jest zwinięte w Części. Obsługiwane opcje zależą od przechwyconego shadera źródłowego i zależności materiałów. Apply przygotowuje edycję; Restore i Undo/Redo przywracają wcześniejsze ustawienia. Zakończ, zweryfikuj i użyj Zbuduj mod, aby dołączyć pliki towarzyszące materiałów.

Części współdzielące kontener materiału wymagają zgodnych ustawień. Przywróć niezgodne nadpisania przed wybraniem kolejnego eksperymentu. Podglądy przybliżają shadery gry; załamanie światła, oświetlenie i animacja mogą się w grze różnić.

<a id="mesh_editor-5"></a>

## Parametry wierzchołków

Otwórz Dane siatki > Parametry wierzchołków i wybierz wierzchołki, krawędzie, ściany lub części. Sprawdź pozycję, współrzędne UV, normalne i wagi skórowania, wprowadź obsługiwane zmiany, a następnie wybierz Zastosuj, aby zatwierdzić zestaw jako jeden krok cofania. Odrzuć usuwa oczekujące dane wejściowe.

Edycja zależy od formatu, LOD, mapowania źródłowego i obsługi wyjścia. Nieobsługiwane kanały pozostają tylko do odczytu; odrzucony zestaw zmian nie zmienia żadnych wierzchołków. UV1 i kolory wierzchołków nie są edytowalne. Edycja wag skórowania wymaga obsługiwanego dokładnego układu PAC LOD0 i rozwiązanej palety kości; osobne narzędzie Rig & Weights pozostaje ukryte.

<a id="mesh_editor-6"></a>

## Utworzone profile tkaniny

Otwórz Dane siatki > Tkanina > Utworzony profil tkaniny i wybierz przechwycony wariant. Użyj profilu w podglądzie wczytuje obsługiwane wartości początkowe; suwaki podglądu nie zmieniają moda.

W sekcji Edytuj profil dla moda wybierz wspólną grupę przypisań i profil źródłowy, a następnie surowe wartości do nadpisania. Zastosuj edycję profilu i Przywróć przypisanie profilu obsługują Cofnij/Ponów. Zakończ i Zbuduj mod uwzględniają sklonowany profil, katalog i przypisanie pliku towarzyszącego; eksport pojedynczego PAC nie może zawierać tych plików.

Aktywny wariant gry nie jest wnioskowany. Edycja profilu nie tworzy prowadnic tkaniny ani powiązań kości, a ruch w podglądzie nie potwierdza zachowania w grze.

<a id="mesh_editor-7"></a>

## Narzędzia do włosów (eksperymentalne)

Narzędzia włosów dla Kliffa, Damiane i Oongki są eksperymentalne. Tworzenie zaczyna się od pustej skóry głowy do dopasowania; edycja wczytuje istniejącą fryzurę. Włosy i ruch nie zostały przetestowane w grze i mogą działać nieprawidłowo.

Draw oferuje Freehand, Straight, Arc i Circle. Użyj Stroke smoothing, Bend, Follow scalp i Move reach, aby kontrolować kształt. Ctrl pozwala tymczasowo rysować z dala od skóry głowy, przy zachowaniu aktywnych kolizji.

<a id="mesh_editor-8"></a>

## Zestaw i obciążniki

Rig & Weights jest tymczasowo ukryte na pasku narzędzi. Jego implementacja została zachowana.

<a id="mesh_editor-9"></a>

## Morfowanie i dopasowanie

Dla istniejącego przedmiotu zacznij od Zmodyfikuj oryginał. Wczytaj lub przypisz ciało sterujące, wczytaj ubrania, wybierz ich części i powiąż je. Sprawdź dopasowanie przy mankietach, pachach, paskach i cienkich ozdobach. Zresetuj odrzuca podgląd; Piec go utrwala. Refit zmienia geometrię, a nie szkielet ani animację.

Fit to body pokazuje podgląd wszystkich powiązanych ubrań w trybie Surface z intensywnością 100% i odstępem co najmniej 0.1%. Suwak ciała nie jest wymagany. Reset odrzuca podgląd, a Bake go zachowuje.

Duże dopasowania i zmiany suwaków ciała mogą potrwać do 90 sekund. Przed Bake sprawdź mankiety, pachy, pasy i cienkie ozdoby; złożone fałdy mogą nadal wymagać ręcznej korekty. Cofnij nieudane zatwierdzenie lub wczytaj oryginalne siatki przed ponownym dopasowaniem.

Przy dopasowywaniu i usuwaniu części niezawodna kolejność to dopasowanie, sprawdzenie, Piec, Zakończ edycję siatki, a następnie Start next edit pass. Wyklucz niechciane części w tym kolejnym przebiegu i zbuduj mod. Nieobsługiwana topologia pozostaje nieobsługiwana po ponownym otwarciu. Ciało i ubrania zachowują oddzielnie swoje oryginalne ścieżki archiwum.

<a id="mesh_editor-10"></a>

## Zakończ edycję siatki

> [!IMPORTANT]
> Finish przyjmuje jedną zweryfikowaną rewizję do CDMW. Nie zapisuje folderu moda, nie instaluje nakładki ani nie gwarantuje zapisania odzyskiwalnego szkicu. Zbuduj mod może ponownie używać tej weryfikacji, dopóki kolejna edycja nie zmieni rewizji. Edycja bezpłatna korzysta z osobnej ścieżki eksportu pakietu.

Resume current edit kontynuuje zaakceptowaną sesję roboczą z oryginalnym źródłem jako odniesieniem. Start next edit pass odbudowuje zaakceptowane dane gry jako nową bazę. Add to Archive Browser przygotowuje Edited results dla bieżącej sesji aplikacji; te wpisy nie pozostają po ponownym uruchomieniu CDMW.

<a id="mesh_editor-11"></a>

## Szkice

Odzyskanie szkicu wymaga powiązanego projektu i zgodnych danych źródłowych. Przechowuj razem opis projektu, manifest obszaru roboczego i zapisane generacje. Niezgodność źródła blokuje odzyskiwanie. Odzyskanie starszej generacji nie dowodzi odzyskania najnowszej edycji ani wyeksportowanego pakietu.

<a id="mesh_editor-12"></a>

## Eksportuj plik siatki

Do edycji w zewnętrznym programie zachowaj wyeksportowany GLB, FBX lub OBJ wraz z plikami towarzyszącymi CDMW. Dokładny powrót wymaga stabilnej tożsamości wierzchołków i stawów; modyfikatory zmieniające topologię mogą go uniemożliwić. W Blenderze zachowaj atrybuty _CDMW_VERTEX_ID dla GLB lub warstwę UV CDMW_VERTEX_ID dla FBX, eksportuj właściwe siatki i armaturę oraz uwzględnij wszystkie wpływy kości. Ustawienia dla poszczególnych formatów opisuje przewodnik wymiany edytowalnej.

<a id="mesh_editor-13"></a>

## Zbuduj mod

Zbuduj mod dołącza wymagane wygenerowane pliki towarzyszące. Eksport pojedynczej siatki może być niedostępny, jeśli tych plików nie da się dołączyć. Istniejące foldery wyjściowe i pliki ZIP nie są nadpisywane. Przy niepewnym wyniku sprawdź gotowe pliki przed ponowną próbą z nowym miejscem docelowym.

Aby zweryfikować eksport, otwórz rzeczywiście ukończone pliki wyjściowe z ich zależnościami i porównaj znaną zmianę. Otwarcie oryginalnego wpisu archiwum lub wznowienie działającego edytora nie odczytuje wyeksportowanych bajtów. Wygląd podglądu i weryfikacja pakietu pozostają oddzielne od testów w grze.

- Eksportuj plik siatki zapisuje oddzielny, przebudowany zasób. Build Mod zapisuje luźny pakiet menedżera lub pakiet grupy archiwum DMM.
- Instalacja jako nakładka wymaga sprawdzenia, potwierdzenia, zamkniętej gry i zweryfikowanego odzyskiwania. Przywróć ostatnią instalację nakładki wykorzystuje zapisany paragon.

Użyj Tekstur do edycji tekstur; Wygląd włosów ma także dedykowane przekazanie do edycji DDS. Użyj Utwórz nowy przedmiot do utworzenia nowej tożsamości wyposażenia oraz Rozmieszczenie & Animacje do rozmieszczania wyposażenia.

Mesh Editor używa wybranego języka interfejsu. Dostępność narzędzi nadal zależy od formatu źródłowego, wybranego LOD i ścieżki wyjściowej.

### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)
