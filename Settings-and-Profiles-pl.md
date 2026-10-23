# Profil i ustawienia

[⌂ Strona główna](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [☰ Indeks dokumentacji](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pl) · [🌐 Język](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Indeks dokumentacji</summary>

- [Profil i ustawienia](#profile_settings)
- [Okno i układ](#window_layout)

</details>

<a id="profile_settings"></a>

## Profil i ustawienia

**Profil > Eksportuj profil** zapisuje zarówno konfigurację przepływu pracy, jak i pełną migawkę ustawień. Bieżące profile obejmują ścieżki, reguły/profile przepływu pracy, metadane pakietu modów, bieżące elementy sterujące przeglądarki archiwum, wygląd, język, przywracanie po uruchomieniu, wydajność, preferencje pamięci podręcznej archiwum/indeksowania, elementy sterujące grafiką podglądu 3D, opcje zastępowania tekstur, preferencje pędzli/narzędzi Edytora tekstur, monity dotyczące bezpieczeństwa i zapisaną geometrię okna.

- Profil aplikacji to jedna migawka całej aplikacji, a nie oddzielny profil na każdą kartę. Zawiera preferencje poszczególnych narzędzi i odłączony układ okien w jednym pliku profilu.
- **Importuj profil** najpierw przywraca konfigurację przepływu pracy, a następnie ponownie ładuje zapisane ustawienia aplikacji do aktywnych elementów sterujących Ustawienia, Zamiennik tekstur i Edytor tekstur.
- Import odrzuca plik, który nie zawiera pól konfiguracyjnych ani migawki ustawień, zamiast go zaakceptować i po cichu zresetować konfigurację do ustawień domyślnych. Profil, którego migawka ustawień jest pusta, pozostawia zapisane ustawienia w spokoju, zamiast je usuwać.
- Profile nie zapisują otwartych archiwów, aktywnych dokumentów ani sesji projektów w poszczególnych zakładkach.
- **Eksportuj diagnostykę** zawiera ten sam ładunek profilu oraz logi, podsumowania pamięci podręcznej, analizę łańcucha, kontekst awarii, jeśli jest dostępny, podsumowanie problemu gotowe do wklejenia, plik README, licencję i uwagi stron trzecich. Raporty pozostają lokalne, dopóki ich nie wyeksportujesz i nie udostępnisz.

Ustawienia mają pięć stron na liście po lewej: **Konfiguracja**, **Ogólne**, **Ścieżki**, **Wydajność**, i **Wygląd**.

- **Ustawienia / Konfiguracja** zawiera inicjalizację obszaru roboczego, wykrywanie narzędzi zewnętrznych oraz stan pomocników tworzenia zasobów.
- **Ustawienia / Ogólne** łączy automatyczne ładowanie archiwów, preferencje pamięci podręcznej, przywracanie ostatniej karty, potwierdzenia czyszczenia, kontekst diagnostyczny, szczegółowe dzienniki Przeglądarki archiwum oraz bezpośredni import i eksport profili. Po uruchomieniu filtry archiwum są neutralne.
- **Ustawienia / Ścieżki** zawiera foldery główne przepływów pracy, lokalizacje archiwów, foldery główne gry lub pakietów oraz foldery wyodrębniania.
- **Ustawienia / Wydajność** kontroluje wstępne ustawienia obciążenia, grupowanie list archiwów/natywne użycie pomocy, opcjonalne indeksowanie plików powiązanych DDS, buforowanie podglądu i buforowanie pakietów podglądu.
- **Ustawienia / Wygląd** steruje układem, wspólnym motywem, zapamiętywaniem rozmiarów paneli, wszystkimi 14 wbudowanymi językami aplikacji i importowanymi plikami językowymi, czcionkami, gęstością, kolorami dziennika i podglądu oraz domyślnymi ustawieniami grafiki 3D. **Ustawienia podglądu...** otwiera istniejące pełne okno ustawień podglądu i używa tych samych aktywnych elementów sterujących oraz zapisanych wartości.

Eksport języka zapisuje plik JSON z angielskimi kluczami i przetłumaczonymi wartościami. Zachowaj klucze bez zmian, edytuj tylko wartości, a następnie zaimportuj plik z Ustawienia / Wygląd.

<a id="window_layout"></a>

## Okno i układ

Wybierz układ kompaktowy lub klasyczny w Ustawienia > Wygląd > Układ, a następnie uruchom ponownie.

Domyślny jest układ kompaktowy; zapisany wybór układu zostaje zachowany.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hant)
