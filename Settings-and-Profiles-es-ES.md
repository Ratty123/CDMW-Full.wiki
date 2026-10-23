# Perfil y configuración

[⌂ Inicio](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [☰ Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-ES) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Índice de documentación</summary>

- [Perfil y configuración](#profile_settings)
- [Ventana y diseño](#window_layout)

</details>

<a id="profile_settings"></a>

## Perfil y configuración

**Perfil > Exportar perfil** escribe tanto la configuración del flujo de trabajo como una instantánea de la configuración completa. Los perfiles actuales incluyen rutas, reglas/perfiles de flujo de trabajo, metadatos de paquetes de modificaciones, controles actuales del Explorador de archivos, apariencia, idioma, restauración de inicio, rendimiento, caché de archivos/preferencias de indexación, controles de gráficos de vista previa 3D, opciones de Reemplazo de texturas, preferencias de herramientas/pinceles del Editor de texturas, indicaciones de seguridad y geometría de ventana guardada.

- El perfil de una aplicación es una instantánea de toda la aplicación, no un perfil separado por pestaña. Incluye preferencias por herramienta y diseño de ventana separada dentro de ese archivo de perfil.
- **Importar Profile** restaura la configuración del flujo de trabajo primero, luego recarga la configuración guardada de la aplicación en los controles de Configuración activa, Reemplazo de texturas y Editor de texturas.
- La importación rechaza un archivo que no contiene campos de configuración ni una instantánea de la configuración, en lugar de aceptarlo y restablecer silenciosamente su configuración a los valores predeterminados. Un perfil cuya instantánea de configuración está vacía deja las configuraciones almacenadas intactas en lugar de borrarlas.
- Los perfiles no guardan archivos abiertos, documentos activos ni sesiones de proyecto por pestaña.
- **Exportar diagnóstico** incluye la misma carga útil del perfil más registros, resúmenes de caché, análisis de cadena, contexto de falla cuando esté disponible, un resumen de problemas listo para pegar, README, licencia y avisos de terceros. Los informes permanecen locales hasta que los exportes y los compartas.

Configuración contiene cinco páginas en la lista de la izquierda: **Configuracion inicial**, **General**, **Rutas**, **Rendimiento**, y **Apariencia**.

- **Configuración / Preparación** contiene la inicialización del espacio de trabajo, la detección de herramientas externas y el estado de los asistentes de creación de recursos.
- **Configuración / General** reúne la carga automática de archivos, la preferencia de caché, la restauración de la última pestaña, las confirmaciones de limpieza, el contexto de diagnóstico, el registro detallado del Explorador de archivos y la importación o exportación directa de perfiles. Los filtros de archivo se inician sin restricciones al abrir la aplicación.
- **Configuración / Rutas** contiene las carpetas raíz de los flujos de trabajo, las ubicaciones de archivos, las carpetas raíz del juego o los paquetes y las carpetas de extracción.
- **Configuración / Rendimiento** controla los ajustes preestablecidos de carga de trabajo, el procesamiento por lotes de listas de archivos/el uso de ayuda nativa, la indexación opcional de archivos relacionados con DDS, las cachés de vista previa y el almacenamiento en caché de vista previa de paquetes.
- **Configuración / Apariencia** controla el diseño, el tema compartido, la memoria del tamaño de los paneles, los 14 idiomas integrados de la aplicación y los archivos de idioma personalizados importados, las fuentes, la densidad, los colores del registro y de la vista previa y los valores predeterminados de gráficos 3D. **Configuración de vista previa...** abre la ventana completa existente de configuración de vista previa y reutiliza los mismos controles activos y valores guardados.

La exportación de idioma escribe un archivo JSON con claves en inglés y valores traducidos. Mantenga las claves sin cambios, edite solo los valores y luego importe el archivo desde Configuración/Apariencia.

<a id="window_layout"></a>

## Ventana y diseño

Elige Compacto o Clásico en Configuración > Apariencia > Diseno y reinicia.

Compacto es el valor predeterminado; se conserva el diseño que hayas guardado.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hant)
