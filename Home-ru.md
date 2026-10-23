# Crimson Desert Mod Workbench · Документация

[⌂ Главная](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [☰ Указатель документации](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ru) · [🌐 Язык](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ Скачать](https://github.com/Ratty123/CDMW-Full/releases) · [Источник](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## Начните здесь

[Контрольный список первого запуска](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-ru) · [Создать новый предмет](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru) · [Редактор сеток](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru)

<a id="overview"></a>

## Обзор

| Площадь | Инструменты |
| --- | --- |
| Активы | [Создать новый предмет](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru#new_item_studio), [Браузер архивов](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ru#archive_browser), [Библиотека моделей](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-ru#model_library), и [Создатель иконок](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-ru#icon_creator) |
| Создание | [Редактор сеток](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru#mesh_editor), [Размещение и анимации](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-ru#placement_studio), и [Текстуры](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ru#workflow_overview) |
| Утилиты | [Управление модами](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru#mod_management) (включая [Перепаковка](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru#mod_package_retrofit)), [Проводник форматов](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-ru#format_explorer), [Переводы](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-ru#translation_studio), [Исследования](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-ru#research), и [Текстовый поиск](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-ru#text_search) |

При первом запуске следуйте инструкциям [Контрольный список первого запуска](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-ru#first_run_checklist). Компактное рабочее пространство используется при первом запуске; сохранённый выбор Компактного или Классического режима остаётся приоритетным.

> [!NOTE]
> Документация относится к описываемой сборке исходников. Выпущенные и разрабатываемые версии могут различаться; проверьте примечания к выпуску, если элементы управления или варианты вывода отличаются от установленной версии.

<a id="safety"></a>

## Модель безопасности

Приложение консервативно, поскольку многие файлы DDS представляют собой текстуры данных, а не обычные изображения. Текстура, которая выглядит тусклой, плоской, шумной или перегруженной каналами, может содержать нормали, маски, векторы, высоту или данные отклика материала.

- **Политика текстур** и автоматические правила пытаются оградить рискованные технические карты от обычной видимой обработки PNG/высокого разрешения.
- **Профили планировщика** и **Пути планировщика** это расширенные элементы управления для изменения этих предположений, когда вы знаете семейство файлов.
- **Политика предварительного просмотра** — представление предварительной проверки каждого файла. Используйте его перед большими запусками.
- **Сухой пробег** и небольших папок для проверки плана без выполнения полного выходного прохода.
- Внесение исправлений в архив требует явных действий и использует резервные копии, где это поддерживается; извлечение и предварительный просмотр доступны только для чтения.

Если вы не уверены, что это за файл есть, классифицируйте или проверьте его в разделе «Исследования», прежде чем назначать агрессивный профиль рабочего процесса.

## Указатель документации

- [Контрольный список первого запуска](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-ru)
- [Указатель документации](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-ru)
- [Браузер архивов](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ru)
- [Создать новый предмет](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru)
- [Редактор сеток](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru)
- [Текстуры](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ru)
- [Размещение и анимации](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-ru)
- [Библиотека моделей](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-ru)
- [Создатель иконок](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-ru)
- [Управление модами](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru)
- [Независимые предметы](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-ru)
- [Переводы / Текстовый поиск](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-ru)
- [Проводник форматов / Исследования](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-ru)
- [Профиль и настройки](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ru)
- [Устранение неполадок и ограничения](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru)
- [Часто задаваемые вопросы](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ru)
- [Участие в разработке](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-ru)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
