# Crimson Desert Mod Workbench · Documentación

[⌂ Inicio](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [☰ Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-419) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ Descargar](https://github.com/Ratty123/CDMW-Full/releases) · [Fuente](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## Empieza aquí

[Lista de verificación de la primera ejecución](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-es-419) · [Crear artículo nuevo](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419) · [Editor de malla](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419)

<a id="overview"></a>

## Descripción general

| Área | Herramientas |
| --- | --- |
| Activos | [Crear artículo nuevo](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419#new_item_studio), [Explorador de archivos](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-419#archive_browser), [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-es-419#model_library), y [Creador de iconos](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-es-419#icon_creator) |
| Creación | [Editor de malla](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419#mesh_editor), [Colocación y animaciones](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-es-419#placement_studio), y [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419#workflow_overview) |
| Utilidades | [Gestión de mods](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419#mod_management) (incluido [Reempaquetar](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419#mod_package_retrofit)), [Explorador de formatos](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-es-419#format_explorer), [Traducciones](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-es-419#translation_studio), [Investigación](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-es-419#research), y [Búsqueda de texto](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-es-419#text_search) |

En la primera ejecución, siga las instrucciones: [Lista de verificación de la primera ejecución](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-es-419#first_run_checklist). El Espacio de trabajo compacto es el diseño del primer inicio; una opción guardada de Compacto o Clásico sigue teniendo prioridad.

> [!NOTE]
> La documentación sigue la compilación de origen que describe. Las versiones publicadas y las de desarrollo pueden diferir; consulta las notas de versión si los controles o las salidas no coinciden con tu versión instalada.

<a id="safety"></a>

## Modelo de seguridad

La aplicación es conservadora porque muchos archivos DDS son texturas de datos, no imágenes comunes. Una textura que parece aburrida, plana, ruidosa o repleta de canales puede contener normales, máscaras, vectores, altura o datos de respuesta del material.

- **Política de textura** y las reglas automáticas intentan mantener los mapas técnicos riesgosos lejos del procesamiento PNG/exclusivo visible genérico.
- **Perfiles del planificador** y **rutas del planificador** son controles avanzados para cambiar esas suposiciones cuando ya conoces la familia de archivos.
- **Vista previa de la política** es la vista de verificación previa por archivo. Úselo antes de ejecuciones grandes.
- **Ejecución en seco** y filtros de carpetas pequeñas son útiles para validar un plan sin comprometerse a una pasada de salida completa.
- La aplicación de parches de archivos requiere una acción explícita y utiliza copias de seguridad cuando sea compatible; la extracción y la vista previa son de solo lectura.

Si no estás seguro de qué es un archivo, clasifícalo o inspecciónalo en Investigación antes de asignarle un perfil de flujo de trabajo agresivo.

## Índice de documentación

- [Lista de verificación de la primera ejecución](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-es-419)
- [Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-419)
- [Explorador de archivos](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-419)
- [Crear artículo nuevo](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419)
- [Editor de malla](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419)
- [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419)
- [Colocación y animaciones](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-es-419)
- [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-es-419)
- [Creador de iconos](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-es-419)
- [Gestión de mods](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419)
- [Objetos independientes](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-es-419)
- [Traducciones / Búsqueda de texto](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-es-419)
- [Explorador de formatos / Investigación](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-es-419)
- [Perfil y configuración](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-419)
- [Solución de problemas y límites](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419)
- [Preguntas frecuentes](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-419)
- [Contribuir](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-es-419)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
