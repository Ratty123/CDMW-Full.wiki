# Rozwiązywanie problemów i ograniczenia

[⌂ Strona główna](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [☰ Indeks dokumentacji](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pl) · [🌐 Język](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="troubleshooting"></a>

- **Brak natywnego pomocnika DDS**: Podgląd DDS i zatrzymanie przebudowy z wyraźnym błędem zaplecza natywnego. Sprawdź, czy `cd-texture-dx.exe` został spakowany obok aplikacji.
- **Brakujące modele NCNN**: bezpośredni NCNN wymaga prawidłowego pliku wykonywalnego i dopasowania `.param` / `.bin` modele.
- **Brak pasujących wyników PNG**: jeśli wybrany backend nie wygeneruje użytecznego wyjścia w formacie PNG, przebudowa DDS nie będzie miała czego konwertować.
- **Nieprawidłowe ścieżki chaiNNera**: zakodowane na stałe ścieżki łańcucha mogą spowodować, że łańcuch będzie odczytywany lub zapisywany w niewłaściwym katalogu.
- **Dryf jasności lub szczegółów**: dokładnie porównaj wyniki, przetestuj inny model lub zmień korekcję końcową bezpośrednio w NCNN.
- **Limity podglądu archiwum**: nietypowe układy DDS i bardzo duże skany archiwów są nadal najlepszymi przypadkami.
- **Tekstury techniczne**: obsługa najpierw zachowania jest nadal bezpieczniejszym ustawieniem domyślnym dla normalnych, masek, kanałów upakowanych, wektorów i innych elementów wrażliwych na precyzję mapy.

## Report a Problem

Report a Problem znajduje się pod Wesprzyj mnie na pasku bocznym i także w Pomoc. Podaj zainstalowaną wersję, dokładną czynność, kroki odtworzenia, oczekiwany i rzeczywisty wynik oraz istotną konfigurację gry lub menedżera. Przygotuj i sprawdź szkic diagnostyczny oraz zrzuty przed wysłaniem. Raporty trafiają do osobnej prywatnej skrzynki; zachowaj prywatność odnośników do materiałów dowodowych.

### Referencje

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
