# Zarządzanie modami

[⌂ Strona główna](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [☰ Indeks dokumentacji](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pl) · [🌐 Język](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Indeks dokumentacji</summary>

- [Zarządzanie modami](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Pakowanie i produkcja modów](#mod_packaging)

</details>

<a id="mod_management"></a>

## Zarządzanie modami

Otwórz **Narzędzia > Zarządzanie modami** bez tworzenia elementu lub przeglądania archiwów Utwórz nowy element.

- **Przegląd** pokazuje stan instalacji, brakujące foldery archiwów i skróty. **Zainstalowane mody** wyświetla instalacje CDMW wraz z podglądem modeli. **Niezależne przedmioty** instaluje eksperymentalne pakiety .cditem.
- **Przepakuj** konwertuje foldery modów lub pliki ZIP dla obsługiwanego menedżera i pokazuje wyniki na tej samej stronie.
- **Połącz mody** łączy kompatybilne foldery modów w oddzielny pakiet. **Sprawdź mody po aktualizacji gry** porównuje zapisane dane źródłowe z bieżącą grą.
- **Odzyskiwanie** udostępnia odbudowę, ponowne zastosowanie i rozpoczęcie od nowa oraz sprawdza zmiany w oryginalnych archiwach przed przeniesieniem ich do nakładki.
- Usunięcie i odtworzenie wymaga przeglądu i potwierdzenia, a następnie zachowania istniejącego przepływu pracy tworzenia kopii zapasowych i przywracania zmian. Podgląd nie zapisuje danych do archiwów gier.

<a id="mod_package_retrofit"></a>

## Retrofit/Repackage

Otwórz **Narzędzia > Zarządzanie modami > Przepakuj** aby sprawdzić i przekonwertować istniejące foldery modów lub pliki ZIP dla obsługiwanego menedżera.

- Otwórz istniejący mod, przejrzyj wykryte pliki i metadane, a następnie wybierz docelowy układ.
- Zapisz ponownie spakowany wynik jako osobne wyjście, zamiast modyfikować dostarczone archiwa gry.
- Użyj wygenerowanych metadanych menedżera i raportu folderów, aby przejrzeć wynik przed instalacją.

<a id="mod_packaging"></a>

## Pakowanie i produkcja modów

Aplikacja oddziela normalne wyniki przepływu pracy i opakowania gotowe do modów, dzięki czemu można przeglądać wyniki przed umieszczeniem ich w menedżerze modów.

- **Katalog główny wyjścia** to normalny folder wyników DDS dla przepływu pracy z teksturą.
- **Eksport gotowy do modyfikacji** zapisuje luźne drzewo z prefiksem pakietu za pomocą `manifest.json` oraz opcjonalne metadane menedżera, gdy włączony jest ten tryb eksportu.
- **Celuj w menedżerów modów**: wybierz profil obsługiwany przez narzędzie tworzące pakiet. Pakiety siatek, tekstur i nowych przedmiotów mają różne struktury oraz ograniczenia zgodności. Zachowaj wygenerowaną strukturę folderów i pliki opisowe; nie przenoś reguł metadanych z innego procesu.
- **Zamiennik tekstur** jest zazwyczaj najczystszą ścieżką do jednorazowego wyjścia tekstury gotowej do modyfikacji, ponieważ zaczyna się od edytowanego pliku i dopasowanego do niego oryginału.
- **Przeglądarka archiwów** Przepływ pracy z łatkami to jawne, potwierdzone operacje z obsługą tworzenia kopii zapasowych/przywracania, jeśli zostały wdrożone. Nie są częścią zwykłego przeglądania.

Zalecana praktyka: wbuduj w folder z recenzjami, sprawdź w Compare lub zewnętrznej przeglądarce, a następnie skopiuj lub wskaż swojemu menedżerowi modów ostateczny folder z gotowymi modami.

### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
