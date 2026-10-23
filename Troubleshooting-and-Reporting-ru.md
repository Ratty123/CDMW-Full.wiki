# Устранение неполадок и ограничения

[⌂ Главная](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [☰ Указатель документации](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ru) · [🌐 Язык](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="troubleshooting"></a>

- **Отсутствует встроенный помощник DDS**: предварительный просмотр и перестройка DDS остановитесь из-за явной ошибки встроенного бэкэнда. Убедитесь, что `cd-texture-dx.exe` был упакован рядом с приложением.
- **Отсутствуют модели NCNN**: для прямого NCNN требуется действительный исполняемый файл и соответствие. `.param` / `.bin` модели.
- **Нет совпадающих выходных файлов PNG**: если выбранный серверный компонент не выдает пригодных для использования выходных данных PNG, при перестроении DDS нечего преобразовывать.
- **Неправильные пути цепочки**: жестко закодированные пути цепочки могут привести к тому, что цепочка будет читать или записывать не в тот каталог.
- **Яркость или дрейф деталей**: тщательное сравнение результатов, тестирование другой модели или изменение пост-коррекции с помощью прямой NCNN.
- **Ограничения предварительного просмотра архива**: необычные макеты DDS и сканирование очень больших архивов по-прежнему являются лучшими вариантами.
- **Технические текстуры**: обработка с приоритетом сохранения по-прежнему является более безопасным вариантом по умолчанию для нормалей, масок, упакованных каналов, векторов и других чувствительных к точности данных. карты.

## Report a Problem

Report a Problem находится под Поддержи меня на боковой панели, а также в Помощь. Укажите установленную версию, точное действие, шаги воспроизведения, ожидаемый и фактический результат и относящиеся к проблеме настройки игры или менеджера. Подготовьте и проверьте диагностический черновик и снимки экрана перед отправкой. Отчёты поступают в отдельный закрытый ящик; сохраняйте конфиденциальность ссылок на материалы.

### Ссылки

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
