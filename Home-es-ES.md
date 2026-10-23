# Crimson Desert Mod Workbench · Documentación

[⌂ Inicio](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [☰ Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-ES) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ Descargar](https://github.com/Ratty123/CDMW-Full/releases) · [Origen](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## Empieza aquí

[Lista de primera ejecucion](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-es-ES) · [Crear objeto nuevo](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES) · [Editor de mallas](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES)

<a id="overview"></a>

## Vista general

| Área | Herramientas |
| --- | --- |
| Activos | [Crear objeto nuevo](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES#new_item_studio), [Explorador de archivos](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-ES#archive_browser), [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-es-ES#model_library), y [Creador de iconos](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-es-ES#icon_creator) |
| Creación | [Editor de mallas](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES#mesh_editor), [Colocación y animaciones](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-es-ES#placement_studio), y [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-ES#workflow_overview) |
| Utilidades | [Gestión de mods](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES#mod_management) (incluido [Reempaquetar](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES#mod_package_retrofit)), [Explorador de formatos](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-es-ES#format_explorer), [Traducciones](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-es-ES#translation_studio), [Investigación](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-es-ES#research), y [Busqueda de texto](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-es-ES#text_search) |

En la primera ejecución, siga las instrucciones: [Lista de primera ejecucion](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-es-ES#first_run_checklist). El Espacio de trabajo compacto es el diseño del primer inicio; una opción guardada de Compacto o Clásico sigue teniendo prioridad.

> [!NOTE]
> La documentación sigue la compilación de origen que describe. Las versiones publicadas y las de desarrollo pueden diferir; consulta las notas de versión si los controles o las salidas no coinciden con tu versión instalada.

<a id="safety"></a>

## Modelo de seguridad

La aplicación es conservadora porque muchos archivos DDS son texturas de datos, no imágenes comunes. Una textura que parece aburrida, plana, ruidosa o repleta de canales puede contener normales, máscaras, vectores, altura o datos de respuesta del material.

- **Politica de texturas** y las reglas automáticas intentan mantener los mapas técnicos riesgosos lejos del procesamiento PNG/exclusivo visible genérico.
- **Perfiles del planificador** y **rutas del planificador** son controles avanzados para cambiar esas suposiciones cuando conoces la familia de archivos.
- **Vista previa Policy** es la vista de verificación previa por archivo. Úselo antes de ejecuciones grandes.
- **Simulacion** y filtros de carpetas pequeñas son útiles para validar un plan sin comprometerse con un pase de salida completo.
- La aplicación de parches de archivos requiere una acción explícita y utiliza copias de seguridad cuando sea compatible; la extracción y la vista previa son de solo lectura.

Si no estás seguro de qué es un archivo, clasifíquelo o inspecciónelo en Investigación antes de asignarle un perfil de flujo de trabajo agresivo.

## Índice de documentación

- [Lista de primera ejecucion](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-es-ES)
- [Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-ES)
- [Explorador de archivos](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-ES)
- [Crear objeto nuevo](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES)
- [Editor de mallas](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES)
- [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-ES)
- [Colocación y animaciones](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-es-ES)
- [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-es-ES)
- [Creador de iconos](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-es-ES)
- [Gestión de mods](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES)
- [Objetos independientes](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-es-ES)
- [Traducciones / Busqueda de texto](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-es-ES)
- [Explorador de formatos / Investigación](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-es-ES)
- [Perfil y configuración](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-ES)
- [Solucion de problemas y limites](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES)
- [Preguntas frecuentes](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-ES)
- [Contribuir](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-es-ES)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
