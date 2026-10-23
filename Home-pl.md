# Crimson Desert Mod Workbench · Dokumentacja

[⌂ Strona główna](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [☰ Indeks dokumentacji](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pl) · [🌐 Język](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ Pobierz](https://github.com/Ratty123/CDMW-Full/releases) · [Źródło](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## Zacznij tutaj

[Lista kontrolna pierwszego uruchomienia](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-pl) · [Utwórz nowy przedmiot](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl) · [Edytor siatki](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl)

<a id="overview"></a>

## Przegląd

| Obszar | Narzędzia |
| --- | --- |
| Aktywa | [Utwórz nowy przedmiot](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl#new_item_studio), [Przeglądarka archiwów](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pl#archive_browser), [Biblioteka modeli](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-pl#model_library), i [Twórca Ikon](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-pl#icon_creator) |
| Tworzenie | [Edytor siatki](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl#mesh_editor), [Rozmieszczanie i animacje](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-pl#placement_studio), i [Tekstury](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl#workflow_overview) |
| Narzędzia | [Zarządzanie modami](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl#mod_management) (w tym [Przepakuj](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl#mod_package_retrofit)), [Eksplorator formatów](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-pl#format_explorer), [Tłumaczenia](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-pl#translation_studio), [Badania](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-pl#research), i [Wyszukiwanie tekstowe](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-pl#text_search) |

Podczas pierwszego uruchomienia wykonaj czynności opisane w sekcji [Lista kontrolna pierwszego uruchomienia](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-pl#first_run_checklist). Kompaktowy obszar roboczy jest układem pierwszego uruchomienia; zapisany wybór układu Kompaktowego lub Klasycznego pozostaje nadrzędny.

> [!NOTE]
> Dokumentacja opisuje określoną kompilację źródłową. Wydania opublikowane i rozwojowe mogą się różnić; sprawdź informacje o wydaniu, jeśli elementy sterowania lub opcje wyjściowe nie odpowiadają zainstalowanej wersji.

<a id="safety"></a>

## Model bezpieczeństwa

Aplikacja jest konserwatywna, ponieważ wiele plików DDS to tekstury danych, a nie zwykłe obrazy. Tekstura, która wygląda na matową, płaską, zaszumioną lub wypełnioną kanałami, może zawierać dane dotyczące normalnych, masek, wektorów, wysokości lub reakcji materiału.

- **Polityka dotycząca tekstur** i automatyczne reguły starają się trzymać ryzykowne mapy techniczne z dala od ogólnego przetwarzania widocznego obrazu PNG/upscale.
- **Profile planisty** i **ścieżki planisty** to zaawansowane elementy sterujące umożliwiające zmianę tych założeń, gdy znasz rodzinę plików.
- **Podgląd zasad** to widok wstępnej inspekcji każdego pliku. Używaj go przed dużymi seriami.
- **Praca na sucho** filtrów małych folderów, które są przydatne do sprawdzania poprawności planu bez konieczności wykonywania pełnego przebiegu wyjściowego.
- Łatanie archiwów wymaga wyraźnych działań i wykorzystuje kopie zapasowe, jeśli jest to możliwe; wyodrębnianie i podgląd są tylko do odczytu.

Jeśli nie masz pewności, czym jest plik, zaklasyfikuj go lub sprawdź w sekcji Badania przed przypisaniem agresywnego profilu przepływu pracy.

## Indeks dokumentacji

- [Lista kontrolna pierwszego uruchomienia](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-pl)
- [Indeks dokumentacji](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pl)
- [Przeglądarka archiwów](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pl)
- [Utwórz nowy przedmiot](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl)
- [Edytor siatki](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl)
- [Tekstury](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl)
- [Rozmieszczanie i animacje](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-pl)
- [Biblioteka modeli](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-pl)
- [Twórca Ikon](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-pl)
- [Zarządzanie modami](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl)
- [Niezależne przedmioty](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-pl)
- [Tłumaczenia / Wyszukiwanie tekstowe](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-pl)
- [Eksplorator formatów / Badania](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-pl)
- [Profil i ustawienia](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pl)
- [Rozwiązywanie problemów i ograniczenia](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl)
- [Często zadawane pytania](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pl)
- [Współtworzenie](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-pl)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
