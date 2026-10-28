# Crimson Desert Mod Workbench · Documentación

**Español (Latinoamérica)** · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="contents"></a>

<details>
<summary>Contenido</summary>

**Empieza aquí**

- [Inicio](#guide-home)
- [Lista de verificación de la primera ejecución](#guide-getting-started)
- [Índice de documentación](#guide-tools-and-navigation)
- [Preguntas frecuentes](#guide-faq)

**Recursos**

- [Explorador de archivos](#guide-archive-browser)
- [Crear nuevo objeto](#guide-create-new-item)
- [Biblioteca de modelos](#guide-model-library)
- [Creador de iconos](#guide-item-icons)

**Creación**

- [Editor de malla](#guide-mesh-editor)
- [Colocación y animaciones](#guide-placement-and-animations)
- [Texturas](#guide-textures)

**Utilidades**

- [Gestión de mods](#guide-mod-management)
- [Objetos independientes](#guide-independent-item-packages)
- [Traducciones / Búsqueda de texto](#guide-translations-and-text-search)
- [Explorador de formatos / Investigación](#guide-formats-and-research)

**Ayuda**

- [Perfil y configuración](#guide-settings-and-profiles)
- [Solución de problemas y límites](#guide-troubleshooting-and-reporting)
- [Contribuir](#guide-contributing)

</details>

---

<a id="guide-home"></a>

## Inicio

[⬇ Download](https://github.com/Ratty123/CDMW-Full/releases) · [Fuente](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

<a id="start-here"></a>

### Empieza aquí

[Lista de verificación de la primera ejecución](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-getting-started) · [Crear nuevo objeto](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-create-new-item) · [Editor de malla](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-mesh-editor)

<a id="overview"></a>

### Descripción general

| Área | Herramientas |
| --- | --- |
| Recursos | [Crear nuevo objeto](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#new_item_studio), [Explorador de archivos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#archive_browser), [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#model_library), y [Creador de iconos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#icon_creator) |
| Creación | [Editor de malla](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#mesh_editor), [Colocación y animaciones](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#placement_studio), y [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#workflow_overview) |
| Utilidades | [Gestión de mods](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#mod_management) (incluido [Reempaquetar](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#mod_package_retrofit)), [Explorador de formatos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#format_explorer), [Traducciones](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#translation_studio), [Investigación](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#research), y [Búsqueda de texto](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#text_search) |

- En la primera ejecución, siga las instrucciones: [Lista de verificación de la primera ejecución](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#first_run_checklist).
- El Espacio de trabajo compacto es el diseño del primer inicio; una opción guardada de Compacto o Clásico sigue teniendo prioridad.

> [!NOTE]
> - La documentación sigue la compilación de origen que describe.
> - Las versiones publicadas y las de desarrollo pueden diferir; consulta las notas de versión si los controles o las salidas no coinciden con tu versión instalada.

<a id="safety"></a>

### Modelo de seguridad

- La aplicación es conservadora porque muchos archivos DDS son texturas de datos, no imágenes comunes.
- Una textura que parece aburrida, plana, ruidosa o repleta de canales puede contener normales, máscaras, vectores, altura o datos de respuesta del material.

- **Política de textura** y las reglas automáticas intentan mantener los mapas técnicos riesgosos lejos del procesamiento PNG/exclusivo visible genérico.
- **Perfiles del planificador** y **rutas del planificador** son controles avanzados para cambiar esas suposiciones cuando ya conoces la familia de archivos.
- **Vista previa de la política** es la vista de verificación previa por archivo. Úselo antes de ejecuciones grandes.
- **Simulación** y filtros de carpetas pequeñas son útiles para validar un plan sin comprometerse a una pasada de salida completa.
- La aplicación de parches de archivos requiere una acción explícita y utiliza copias de seguridad cuando sea compatible; la extracción y la vista previa son de solo lectura.

Si no estás seguro de qué es un archivo, clasifícalo o inspecciónalo en Investigación antes de asignarle un perfil de flujo de trabajo agresivo.

### Índice de documentación

- [Lista de verificación de la primera ejecución](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-getting-started)
- [Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-tools-and-navigation)
- [Explorador de archivos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-archive-browser)
- [Crear nuevo objeto](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-create-new-item)
- [Editor de malla](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-mesh-editor)
- [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-textures)
- [Colocación y animaciones](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-placement-and-animations)
- [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-model-library)
- [Creador de iconos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-item-icons)
- [Gestión de mods](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-mod-management)
- [Objetos independientes](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-independent-item-packages)
- [Traducciones / Búsqueda de texto](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-translations-and-text-search)
- [Explorador de formatos / Investigación](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-formats-and-research)
- [Perfil y configuración](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-settings-and-profiles)
- [Solución de problemas y límites](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-troubleshooting-and-reporting)
- [Preguntas frecuentes](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-faq)
- [Contribuir](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-contributing)

[↑ Contenido](#contents)

---

<a id="guide-getting-started"></a>

## Lista de verificación de la primera ejecución

<a id="first_run_checklist"></a>

1. En **Configuración > Apariencia**, elige el idioma, el tema compartido y el diseño Compacto o Clásico que prefieras. Compacto es el valor predeterminado en la primera ejecución; cualquier elección guardada sigue teniendo prioridad.
1. En **Configuración > Configuración inicial**, ejecuta **Iniciar espacio de trabajo** si quieres que la aplicación cree sus carpetas de trabajo habituales; después, revisa el estado de los componentes auxiliares incluidos y opcionales.
1. En **Configuración > Rutas > Ubicaciones de archivos**, establece **Juego / Paquete** en la carpeta de Crimson Desert o en la raíz de paquetes antes del primer análisis del Explorador de archivos.
1. Empieza en el **Explorador de archivos** con una exploración de solo lectura: analiza, filtra, previsualiza, inspecciona los enlaces de Familias de recursos y extrae una muestra pequeña antes de abrir una herramienta de autoría.
1. Usa el [Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-tools-and-navigation) o busca para elegir una herramienta.
1. En **Texturas > Aumentar resolución**, establece **Raíz DDS original**, **Raíz PNG**, y **Raíz de salida**. Usa primero **Desactivado** y después un **Real-ESRGAN NCNN** o **chaiNNer** configurado.
1. Mantén activadas la política de texturas que prioriza la conservación y las reglas automáticas, revisa el plan y prueba un lote pequeño y filtrado antes de ampliarlo.
1. Trata las acciones de parcheo e instalación de archivos como escrituras deliberadas: revisa el destino, la confirmación, la copia de seguridad y el modo de salida. La vista previa, la extracción y la creación normal de paquetes sueltos no parchean archivos.
1. Cuando la configuración sea estable, exporta desde **Configuración > General** un perfil de la aplicación para que las rutas, las preferencias, el idioma y el diseño puedan restaurarse juntos.

Si algo falla, abra [Solución de problemas y límites](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#troubleshooting) y verifique el registro en vivo antes de cambiar muchas configuraciones a la vez.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Contenido](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Índice de documentación

| Nombre | Camino |
|---|---|
| [Explorar archivos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-archive-browser) | Recursos > Explorar archivos |
| [Crear nuevo objeto](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-create-new-item) | Recursos > Crear nuevo objeto |
| [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-model-library) | Recursos > Biblioteca de modelos |
| [Íconos de objetos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-item-icons) | Recursos > Íconos de objetos |
| [Editor de malla](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-mesh-editor) | Creación > Editor de malla |
| [Borradores y mods](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-mesh-editor) | Creación > **Borradores y mods** |
| [Colocación y animaciones](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-placement-and-animations) | Creación > Colocación y animaciones |
| [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-textures) | Creación > Texturas |
| [Gestión de mods](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-mod-management) | Utilidades > Gestión de mods |
| [Inspeccionar formatos de archivo](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-formats-and-research) | Utilidades > Inspeccionar formatos de archivo |
| [Editar traducciones](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-translations-and-text-search) | Utilidades > **Editar** traducciones |
| [Investigación de recursos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-formats-and-research) | Utilidades > Investigación de recursos |
| [Buscar texto en archivos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-translations-and-text-search) | Utilidades > Buscar texto en archivos |

### Índice de documentación

- [Crimson Desert Mod Workbench · Documentación](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-home)
- [Lista de verificación de la primera ejecución](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-getting-started)
- [Explorador de archivos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-archive-browser)
- [Crear nuevo objeto](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-create-new-item)
- [Editor de malla](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-mesh-editor)
- [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-textures)
- [Colocación y animaciones](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-placement-and-animations)
- [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-model-library)
- [Creador de iconos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-item-icons)
- [Gestión de mods](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-mod-management)
- [Objetos independientes](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-independent-item-packages)
- [Traducciones / Búsqueda de texto](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-translations-and-text-search)
- [Explorador de formatos / Investigación](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-formats-and-research)
- [Perfil y configuración](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-settings-and-profiles)
- [Solución de problemas y límites](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-troubleshooting-and-reporting)
- [Preguntas frecuentes](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-faq)
- [Contribuir](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-contributing)

[↑ Contenido](#contents)

---

<a id="guide-faq"></a>

## Preguntas frecuentes

<a id="faq"></a>

##### ¿Necesito instalar un convertidor DDS?

- No.
- Paquetes CDMW **cd-texture-dx.exe** y usarlo para todos los flujos de trabajo de vista previa y reconstrucción de DDS.

##### ¿Debería mejorar cada textura?

- No.

1. Comience con colores visibles, UI o texturas emisivas.

- Normalmente, las normales, las máscaras empaquetadas, los vectores, los mapas de altura y los mapas de desplazamiento deben permanecer preservados primero a menos que conozcas la familia.

##### ¿Cuándo debo utilizar el Reemplazo de textura?

1. Úselo para reemplazos de PNG/DDS editados de una sola vez.
1. Utilice el flujo de trabajo de texturas para la reconstrucción o ampliación por lotes de un árbol DDS suelto.

##### ¿Cuál es el primer backend más seguro?

1. Uso **Desactivado** primero en probar rutas y comportamiento de reconstrucción de DDS.

- Luego prueba directamente **Real-ESRGAN NCNN** o un bien conocido **chaiNNer** cadena en un pequeño subconjunto.

##### ¿Por qué cambiaron el brillo o los detalles de la salida?

- Los modelos exclusivos y los modos de corrección pueden cambiar la luminancia, el contraste, el alfa o los detalles.

1. Compare con el original, pruebe un modelo diferente, reduzca la configuración agresiva o pruebe la corrección de coincidencia de origen para texturas visibles.

##### ¿Puede la aplicación parchear los archivos directamente?

Solo para flujos de trabajo compatibles.

> [!NOTE]
> La navegación, vista previa y extracción ordinarias son de sólo lectura; las acciones de parche requieren confirmación explícita y utilizan soporte de copia de seguridad/restauración cuando esté implementado.

##### ¿Dónde se almacenan las configuraciones?

- El archivo de configuración y el caché se almacenan junto al archivo ejecutable o de origen local.
- Consulte [Configuraciones, archivos y dependencias](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#profile_settings).

##### ¿Por qué la búsqueda no encuentra mi tema?

Pruebe nombres de funciones, nombres de pestañas, tipos de archivos, etiquetas de campos o síntomas como `DDS nativo`, `Brillo`, `normal`, `archive`, `perfil`, o `listo para mod`.

[↑ Contenido](#contents)

---

<a id="guide-archive-browser"></a>

## Explorador de archivos

<details>
<summary>Índice de documentación</summary>

- [Explorador de archivos](#archive_browser)
- [Guías del Explorador de archivos](#archive_guides)

</details>

<a id="archive_browser"></a>

### Explorador de archivos

- **Explorador de archivos** es la superficie de inspección en la aplicación para el paquete Crimson Desert datos.
- Puede explorar archivos en vista plana o de árbol, obtener una vista previa de muchos formatos compatibles directamente, extraer archivos y, para los flujos de trabajo compatibles, parchear los archivos del juego o escribir resultados sueltos listos para mods con soporte de confirmación y copia de seguridad.

> [!WARNING]
> - **Nota del primer escaneo:** conjunto **Configuración > Rutas > Ubicaciones de archivo > Juego/Paquete** primero.
> - La indexación de archivos complementarios global opcional puede llevar mucho tiempo porque lee muchos archivos complementarios de materiales para **crear** conexiones de textura inversa.
> - Si lo habilita, déjelo completar; El recuento de trabajadores y el comportamiento de la caché se configuran en **Configuración > Rendimiento**.

| Área | Para qué sirve | Acciones típicas |
| --- | --- | --- |
| Archivos empaquetados | Índice navegable de entradas de paquetes. | Filtrar, ordenar columnas, cambiar el tamaño de las columnas, cambiar Plano/Carpetas/Categorías, seleccionar archivos o carpetas y lea el **Estado** columna para estado de mod activo/original/duplicado sombreado. |
| **Vista** previa | **Vista** rápida del recurso seleccionado. | Ver imágenes, texto codificado por colores/resúmenes XML/HKX, resúmenes binarios, audio/video, modelos 3D y contexto de material derivado de archivo complementario. |
| Familia de recursos | Mapa de conexión bajo demanda para el recurso seleccionado. | Haga clic **Familia de recursos** para cargar u ocultar su lista de relaciones de texturas, archivos complementarios de materiales, esqueletos, animaciones, metadatos, paquetes, estado de resolución y recuentos de uso sin reducir el ancho de vista previa inicial. |
| Detalles | Metadatos y diagnósticos estructurados. | Verifique tamaños, compresión, etiquetas de paquetes, cadenas, resúmenes de importación, vista previa de diagnósticos y advertencias. |
| Buscador de elementos | Búsqueda visual de objetos respaldada por iteminfo, localización, íconos y relaciones de archivo. | Busca por nombre o categoría de objeto, explora íconos, vuelve a las entradas de los archivos y elige un origen de colocación entre los recursos de objetos resueltos. |
| Acciones de malla | Inspección, exportación y creación directa de malla. | Abre en Editor de malla, exporta OBJ/FBX y sus dependencias, inspecciona las referencias y mantén separados los flujos de trabajo de colocación/HKX no relacionados. |
| Colocación y animaciones | Revisión de animación y colocación de equipos. | Abra el espacio de trabajo dedicado desde Autoría. Las acciones HKX están temporalmente ausentes de los menús contextuales de archivos y herramientas; La inspección de solo lectura permanece disponible. |

- Escanear las raíces de los paquetes y almacenar en caché el índice del archivo descubierto localmente.
- Filtrar por ruta, paquete, carpeta, función probable, tamaño y capacidad de vista previa, luego cambie entre navegación plana y en árbol según sea necesario.
- Usa el **Estado** columna para comprender duplicados de administradores de mods como DMM: las filas de mods activos anulan los originales, las filas sombreadas están presentes pero no la carga útil activa, y las filas de mods agregados no tienen contraparte original.
- **Vista** previa de DDS/imágenes admitidas, archivos tipo texto y recursos estructurados como `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, resúmenes de HKX/Havok, audio/video y recursos de modelos como `.pam`, `.pamlod`, y `.pac`.
- Extraer contenido seleccionado o filtrado a carpetas sueltas.
- Uso **Buscador de elementos** cuando un nombre/categoría/icono es mejor punto de partida que un camino crudo; Las categorías de armaduras y equipo para caballos se infieren a partir de nombres de objetos, ID y metadatos del juego cuando es posible.
- Uso **Buscador de cuerpos y rostros** para explorar modelos y variantes de apariencia, incluidas criaturas y monturas, con miniaturas y una vista previa interactiva independiente.
- Inspecciona las texturas de los modelos referenciados, exporta las mallas compatibles como OBJ/FBX con dependencias, o abre una directamente en Editor de malla. Las operaciones de reemplazo/importación-vista previa, intercambio, edición de materiales y transferencia de herramientas de textura no son acciones de malla del Explorador de archivos.
- Uso [Colocación y animaciones](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#placement_studio) para revisar la ubicación de los equipos admitidos, los zócalos y los reemplazos de animaciones.
- Inspecciona y extrae las entradas DDS sin editarlas aquí, parchea las entradas de audio compatibles y restaura las copias de seguridad creadas por las operaciones de parcheo sin textura compatibles.
- Usa Texturas para editar, recolorear, ampliar resolución y revisar sustituciones.

- No todos los formatos de archivo son editables.
- La compatibilidad con navegación y vista previa es más amplia que la compatibilidad con parches, así que utilice las acciones visibles junto a la vista previa para ver qué está disponible actualmente para la entrada seleccionada.

<a id="archive_guides"></a>

### Guías del Explorador de archivos

#### Escanear paquetes

1. Establezca la raíz del paquete en **Configuración > Rutas > Ubicaciones de archivos**. Esta debe ser la carpeta de Crimson Desert o la raíz de paquetes que contiene los archivos del juego.
1. Haga clic **Escanear**. Use el resultado en caché en los análisis repetidos cuando no hayan cambiado los archivos del paquete.
1. Utilice la vista plana cuando realice búsquedas amplias y la vista de árbol cuando siga carpetas.

> [!NOTE]
> - **Encontrar cosas rápidamente:** la búsqueda principal verifica rutas, nombres base y alias de objetos/localizaciones vinculados cuando el índice de nombres de objetos está disponible.
> - **Nombre del objeto** muestra un nombre hash directo de ItemInfo/localización al modelo cuando está disponible; de lo contrario, muestra el nombre de familia de modelos, ícono, textura o archivo complementario mejor relacionado.
> - Pase el cursor sobre la celda para ver si el nombre es exacto o inferido; un nombre inferido es evidencia de navegación, no prueba de que el archivo seleccionado sea ese objeto.

#### Encontrar archivos útiles

- Filtrar por fragmentos de ruta, paquete, extensión de archivo, función, tamaño y capacidad de vista previa.
- Utilice filtros de inclusión para lo que desee y filtros de exclusión para familias ruidosas.
- Para mallas y archivos complementarios, haga clic **Familia de recursos** para cargar texturas relacionadas, XML, archivos complementarios de materiales, esqueletos y metadatos solo cuando sea necesario.
- Uso **Buscador de elementos** para búsquedas basadas en nombre/icono/categoría cuando se desconoce la ruta del archivo.

#### Buscar cuerpos y rostros

- Después de escanear, abre **Buscador de cuerpos y rostros**.

1. Elige **Cuerpos** o **Caras**, luego **Recursos únicos** o **Variantes de apariencia**.

- Busca nombres, ID o rutas y filtra los resultados por componente, familia y estado de resolución.

- **Usado por / Componentes** conecta mallas compartidas y apariencias.
- **Mostrar archivos exactos** o **Mostrar archivos relacionados** devuelve la selección al explorador de archivos para extraerla o exportarla.
- Las miniaturas se cargan al explorar.

- **Apariencia base** aplica el contexto compatible; no reproduce toda la personalización.
- **Texturas no disponibles** indica una vista previa solo de geometría.
- Los rostros integrados usan su cuerpo y los modelos sin resolver conservan sus pruebas de origen.

> [!NOTE]
> Al actualizar los archivos, hay que reabrir el buscador.

- **Exportar FBX…** exporta los modelos seleccionados como archivos FBX, cada uno con la forma de cara que le da la apariencia seleccionada.

1. Elige una carpeta de salida; la siguiente exportación empieza allí.

- **Aspecto de Kliff de Character Creator…** exporta el aspecto que el mod Character Creator de Khione95 le da a Kliff como un FBX por parte (cuerpo, cabeza, cabello y barba), cada uno con la forma de rostro que le da su prefab del juego.
- Lee los archivos del mod en `bin64\CharacterCreator` y no cambia nada allí ni en tus partidas guardadas.
- El botón está disponible cuando el mod está instalado; elige una carpeta de salida y el resultado mostrará los archivos de cada parte.

La altura, la escala de la cabeza, los colores y los controles deslizantes se informan, pero no se aplican a los archivos FBX.

> [!NOTE]
> - Solo se lee el aspecto de Kliff, porque los perfiles de Damiane y Oongka no llegan a esos personajes en el juego.
> - CDMW lee Character Creator 9.1.16 y rechaza otras versiones.

| Objetivo | Uso | Notas |
| --- | --- | --- |
| Buscar un modelo de personaje u objeto | Busca por raíz de archivo, carpeta o nombre del juego; utilice la **Nombre del objeto** columna cuando esté disponible. | La información sobre herramientas identifica nombres directos y evidencia de navegación inferida sin gastar una segunda columna de la tabla en confianza. |
| Indique qué duplicado está activo | Lea la **Estado** columna. | **Mod activo** es la carga útil de reemplazo que actualmente gana a una original; **Original sombreado** o **Mod oculto por otro** significa que otra fila con la misma ruta virtual tiene prioridad. |
| Buscar texturas utilizadas por un modelo | Seleccione el modelo y haga clic **Familia de recursos**. | Resuelto significa que la aplicación encontró una entrada de archivo; parcial significa que existen metadatos pero algunos datos de archivo o decodificación de texturas están incompletos. |
| Revisar la ubicación del equipo | Abierto **Colocación y animaciones**. | Prepare el objetivo y el reemplazo, compare su ubicación y animación y luego revise los archivos exactos antes de exportarlos. |
| Buscar valores de materiales | Buscar `.pac_xml`, `.pam_xml`, `.pamlod_xml`, o `.pami` archivos complementarios. | Inspecciona el archivo complementario y su familia de recursos como contexto de solo lectura. El editor de malla ofrece **Brillo**, Translucidez y **Experimentos de sombreado** experimentales para partes compatibles con dependencias de materiales capturadas. |
| Comprender un archivo seleccionado | Abierto **Detalles**. | Los detalles incluyen paquete, tamaño sin procesar/almacenado, compresión, vista previa diagnósticos, cadenas legibles y resúmenes de importación. |

#### Duplicados modificados y filas activas

- Cuando los paquetes originales y modificados contienen la misma ruta virtual, el navegador mantiene ambas filas visibles para que pueda inspeccionar exactamente lo que existe.
- **Mod activo** y **Original activo** marca la fila que actualmente gana para esa ruta virtual. **Sombreado** las filas tienen menor prioridad. **Añadido por mod** significa que el archivo existe solo en un paquete mod.
- Utiliza esto antes de extraer o reemplazar archivos para saber si estás viendo datos originales del juego o un reemplazo de DMM/mod-manager.

#### Extraer o entregar

- **Exportar seleccionado** es la ruta más segura para una pequeña cantidad de archivos.
- **Exportar todo** o una extracción filtrada es útil después de verificar que el filtro coincida exactamente con lo que espera.
- Extraiga las imágenes DDS compatibles cuando sea necesario y, a continuación, abra directamente la herramienta de texturas dedicada. Explorador de archivos mantiene el procesamiento de texturas fuera de su superficie de acción normal.

- El parche de archivo está intencionalmente separado de la navegación normal.
- Las acciones de parche solo aparecen para formatos compatibles y utilizan confirmación explícita más copia de seguridad/restauración cuando esté disponible.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

[↑ Contenido](#contents)

---

<a id="guide-create-new-item"></a>

## Crear nuevo objeto

<details>
<summary>Índice de documentación</summary>

- [Plantilla](#new_item_studio-1)
- [Identidad](#new_item_studio-2)
- [Modelo y ubicación](#new_item_studio-3)
- [Estadísticas y precios](#new_item_studio-4)
- [Efectos y ventajas](#new_item_studio-5)
- [Distribución](#new_item_studio-6)
- [Salida](#new_item_studio-7)
- [Solución de problemas](#new_item_studio-8)

</details>

<a id="new_item_studio"></a>

**Crear nuevo objeto** crea un nuevo objeto de equipo o utilizable a partir de una plantilla de juego compatible.

1. **Plantilla**: busca nombres internos, claves de objetos, tipos de equipos o cualquier nombre de idioma de juego disponible. La tabla muestra nombres en inglés cuando están disponibles.
1. **Identidad**: mantenga las ID asignadas o elija Manual. Se requieren nombres en inglés; las entradas de idioma de objetos que faltan vuelven al inglés.
1. **Modelo y ubicación**: conserva la plantilla o importa glTF, GLB, OBJ, DAE, FBX o ZIP. FBX necesita el convertidor configurado. Revise la ubicación, los materiales, las variantes, los tintes y el ícono.
1. **Estadísticas y precios**compara los valores sin procesar del juego con la plantilla. Las ediciones avanzadas de estadísticas siguen siendo experimentales.
1. **Efectos y ventajas**elige las ventajas del juego por separado de los efectos visuales. Cuatro ventajas es el límite predeterminado; de cinco a ocho requiere modo experimental. Aplique la colocación del efecto por etapas antes de planificar.
1. **Distribución**: revisa las tiendas, las recetas de fabricación, las fuentes de recompensas compatibles y los grupos de objetos. Las vías de distribución guardadas se incluyen en el plan final.
1. **Salida**: **Construir plan** solo lee datos. Exporta un paquete de mod o revisa y confirma una instalación como superposición. Crear nuevo objeto no instala en los archivos originales del juego.

Se conservan los zócalos válidos de la plantilla.

> [!NOTE]
> La transferencia de pesos de armadura requiere una plantilla compatible o un cuerpo donante verificado; desactiva la física de la plantilla y revisa las advertencias de **Construir plan**.

- Cada sección de malla está limitada a 65,535 vértices.
- Los tintes de modelos importados están desactivados de forma predeterminada.

Superposiciones instaladas elimina una instalación de CDMW seleccionada y conserva las demás.

> [!NOTE]
> Los conflictos en archivos compartidos y las dependencias de recetas pueden impedir la eliminación.

- Combinar mods escribe un paquete DMM independiente a partir de carpetas de mods compatibles.

> [!NOTE]
> Los conflictos bloquean la exportación.

1. Usa el paquete combinado en lugar de sus paquetes de origen.

- Comprobar mods tras actualizaciones del juego compara los originales registrados con el juego actual.

1. Revisa los conflictos antes de escribir un paquete DMM actualizado independiente; los mods de origen y los archivos del juego no cambian.

> [!NOTE]
> Los efectos son vistas previas aproximadas y no añaden daño elemental.

> [!WARNING]
> Generar el mod o iniciar el juego correctamente no confirma que se pueda equipar el objeto, ni su apariencia, atributos o comportamiento en una partida guardada.

<a id="new_item_studio-1"></a>

### Plantilla

1. Empieza con una plantilla de la misma familia de equipo.
1. Conserva su modelo original para una primera prueba, asigna un nombre, elige una vía de tienda compatible y construye un paquete independiente.

- Así compruebas identidad y distribución antes de añadir geometría importada, materiales o efectos.

<a id="new_item_studio-2"></a>

### Identidad

1. Usa el nombre y la descripción visibles para lo que verá el jugador.

- Los identificadores técnicos automáticos evitan colisiones conocidas; manuales es una opción avanzada.
- Cambiar el nombre de la carpeta del mod cambia los metadatos del paquete, no la identidad del objeto.
- Al actualizar un paquete independiente existente debes conservar expresamente la identidad del paquete seleccionado.

<a id="new_item_studio-3"></a>

### Modelo y ubicación

1. Importa el modelo con sus texturas referenciadas.

- FBX utiliza el ejecutable de Blender configurado.

1. Revisa cada parte y variante; las armaduras necesitan pesos de skinning compatibles y una plantilla o cuerpo donante admitido.

> [!NOTE]
> Una sección no puede superar los 65.535 vértices.

> [!WARNING]
> Que la vista previa funcione no demuestra por sí solo que la exportación sea compatible.

1. **Mover**, **rotar** y **Escala** seleccionan los manipuladores de la vista previa.

- Los campos numéricos permiten valores exactos; **Escala uniforme** mantiene las proporciones al cambiar un eje.

1. Revisa el personaje de referencia, el tamaño y el anclaje desde varios ángulos.
1. Elige **Aplicar colocación** antes de **Construir plan** y aplícalo de nuevo tras modificar el modelo importado o su colocación.

- La apariencia pertenece a la variante de modelo seleccionada.

1. Revisa por separado sus materiales, texturas, brillo, transparencia e icono.

- Los tintes de modelos importados empiezan desactivados.

> [!NOTE]
> - La transparencia mezclada y los recortes pintados tienen requisitos de sombreado distintos; las superficies transparentes superpuestas y la transmisión no admitida pueden verse diferentes en el juego.
> - El juego no muestra el brillo en las partes translúcidas.

1. Consulta las advertencias de materiales del plan.

<a id="new_item_studio-4"></a>

### Estadísticas y precios

1. Compara los valores sin procesar con la plantilla antes de cambiarlos.

- Los precios y datos de mejora son independientes de la apariencia.

> [!WARNING]
> Las estadísticas avanzadas, niveles adicionales y bonificaciones son experimentales; que el editor acepte un número no demuestra que el juego lo interprete como esperas.

- Rango, Nivel requerido y Durabilidad máxima heredan la plantilla hasta que se cambian.
- Restablecer recupera la herencia.

> [!WARNING]
> Son valores internos del juego; las estructuras no disponibles están desactivadas y los efectos en el juego no están verificados.

> [!NOTE]
> Las recetas de equipo sin cambios conservan la compatibilidad v1; los ajustes ampliados requieren el lector v2 correspondiente.

- Ajustes del objeto agrega materiales de reparación, reglas de objetos, recompensas de extracción, acciones de uso, tiempos de reutilización, cargas y cantidades de ancho completo.

1. Carga las referencias de objetos antes de elegir recursos.

- Los valores vacíos heredan la plantilla; las listas vacías borran su contenido.

1. Elige Objetos utilizables en **Plantilla** para las plantillas de uso desde el inventario compatibles; conservan su apariencia original.

> [!NOTE]
> Los ajustes ampliados requieren item.properties versión 2.

> [!WARNING]
> Se rechazan las dependencias faltantes y las estructuras desconocidas; el comportamiento en el juego y en las partidas guardadas no está verificado.

- Atributos y habilidades pasivas permite editar contadores de regeneración y parámetros internos dependientes del nivel dentro de los niveles de mejora existentes.

1. Carga las referencias de objetos, agrega o elimina entradas de atributos y edita las habilidades pasivas del equipo y sus niveles.

- Los valores vacíos heredan la plantilla; Restablecer recupera la herencia.
- Las listas de habilidades pasivas pueden heredarse o vaciarse explícitamente.

> [!NOTE]
> - Estos ajustes requieren item.stats versión 1.
> - Se rechazan las referencias de estado o habilidad faltantes.

> [!WARNING]
> Los parámetros dependientes del nivel son bytes internos, no bonificaciones fijas; su significado en el juego no está verificado.

- Inventario y consumibles permite editar opciones de consumo, ID sin interpretar de tipos y etiquetas, espacios de reserva y aptitud de materiales.
- Marca Sobrescribir para reemplazar una lista; una lista marcada y vacía la borra.
- Separa las entradas con punto y coma.
- Los espacios usan espacio:condición; los grupos, grupo:valor bruto.
- Pila máxima admite enteros exactos hasta 18.446.744.073.709.551.615; en blanco hereda.

> [!NOTE]
> - Las pilas mayores y los cambios de inventario requieren item.inventory versión 1.
> - Se rechazan las referencias de materiales o espacios ausentes.

> [!WARNING]
> Los ID, enumeraciones, parámetros de grupo y efectos en el juego y las partidas siguen sin verificarse.

- Definición ampliada de objeto agrupa texto y conocimiento, objetos vinculados y lotes, indicadores, equipo y filo, presentación y campos de mundo y economía.

1. Carga referencias de definición, selecciona un campo y marca Sobrescribir campo seleccionado.

- Edita Valor; selecciona listas para añadir entradas o filas para eliminarlas.
- Desmarca para heredar; una lista sobrescrita vacía borra su contenido.

> [!NOTE]
> - Las descripciones secundarias necesitan un objeto de origen con una descripción secundaria existente; los idiomas sin sobrescritura usan inglés o el texto de origen.
> - Estos ajustes requieren item.definition versión 1 y conservan los paquetes anteriores.
> - Se rechazan las referencias ausentes o ambiguas.

> [!WARNING]
> Los selectores sin interpretar, identificadores de moneda, asignación, unidades de reaparición y efectos en el juego y las partidas siguen sin verificar.

- Comportamiento adicional del objeto incluye clasificación, enlaces, metadatos, valores de botín, páginas e inspección, eventos de inventario, acoplamiento, moneda e íconos y prefabs condicionales.

1. Carga las referencias de comportamiento, selecciona un campo y marca Sobrescribir campo seleccionado.

- Edita Valor; agrega o elimina entradas de listas.
- Activar sección crea datos opcionales; eliminar su raíz los borra.
- Desmarca para heredar.

> [!NOTE]
> Estos ajustes requieren item.behavior versión 1.

- Se comprueban las referencias anidadas de objetos y recursos.

> [!WARNING]
> Los significados de los selectores, hashes, bits de desplazamiento al descartar, unidades monetarias y efectos en el juego o las partidas siguen sin verificar.

- Escribir paquete para objeto existente exporta los ajustes actuales de combate y objeto de la plantilla seleccionada sin construir un plan de objeto nuevo.
- Conserva la identidad existente y no asigna ID de objeto nuevos.
- La apariencia, los nombres nuevos y la colocación en tiendas usan la exportación normal de objetos nuevos.

> [!NOTE]
> - Las ediciones de objetos existentes requieren item.overrides versión 1 y fuentes coincidentes.
> - Los campos compatibles se combinan; se rechazan sustituciones contradictorias y cambios en registros prestados.
> - Selecciona referencias de traducción existentes; el texto traducido nuevo requiere un objeto nuevo.

Los datos auxiliares opacos y las búsquedas en ejecución siguen siendo dependencias de origen.

<a id="new_item_studio-5"></a>

### Efectos y ventajas

1. Explora los efectos, filtra por categoría o comportamiento temporal e inspecciona el efecto seleccionado en la vista previa colocada.
1. Revisa capas, emisores y puntos de anclaje y aplica los cambios pendientes antes de planificar.

- Los efectos visuales y las ventajas de jugabilidad son independientes.

> [!WARNING]
> Mantén el límite predeterminado de cuatro ventajas salvo que quieras probar expresamente el límite superior experimental.

> [!NOTE]
> Las partículas de tipo sprite ignoran las referencias a mallas que no se usan, de modo que los archivos de malla faltantes no las ocultan.

- Las partículas de malla conservan su geometría.
- Las estelas de cinta y las trayectorias de emisores en movimiento no se simulan por completo.
- Las partículas que dependen de un emisor principal no aparecen si su cantidad de generación es cero.
- Las partículas de vida infinita, como la llama de Torch 4, permanecen en la vista previa donde termina su vida definida y siguen reproduciendo su animación; no se ha descifrado cómo las mueve el juego después.
- Bucle, activado de forma predeterminada, vuelve a reproducir los efectos que se reproducen una sola vez.

<a id="new_item_studio-6"></a>

### Distribución

1. Elige cómo obtiene el jugador el objeto: una tienda, receta, recompensa o grupo de objetos compatible.
1. Revisa cantidades, precios, ingredientes y dependencias.

> [!WARNING]
> Los cambios de recetas y recompensas siguen siendo experimentales.

- Un registro de objeto válido sin una vía de distribución funcional puede no llegar a estar disponible durante una partida normal.

<a id="new_item_studio-7"></a>

### Salida

1. Elige el tipo de salida y cualquier mod existente usado como base, y luego selecciona **Construir plan** bajo el estado del plan en Destino.
1. Lee las incorporaciones previstas, dependencias, advertencias y errores que bloquean la operación.

- Los cambios en el objeto, en el mod existente usado como base o en la elección del paquete de objeto descartan el plan, y el estado indica el motivo.
- La carpeta de salida, el gestor, el nombre del mod y el número de carpeta de superposición se aplican al escribir y conservan el plan.

> [!NOTE]
> **Construir plan** solo lee; exportar una carpeta, escribir un paquete e instalar una superposición son acciones independientes.

> [!WARNING]
> - **Carpeta del mod** admite CDUMM, JMM y, según la compilación, DMM, con un ZIP opcional.
> - DMM se ha vuelto a habilitar para pruebas con un administrador actualizado; aún falta comprobar en el juego la conservación de objetos nuevos y texturas.
> - Las compilaciones antiguas desactivan esta ruta.
> - Revisa las versiones instaladas y las notas de versión antes de elegirla.

1. **Añadir a un mod existente** amplía deliberadamente un paquete seleccionado.

- **Incluir objetos montados en un mod nuevo** copia objetos compatibles de las superposiciones instaladas a un paquete independiente.

1. Revisa todos los objetos y archivos incluidos y sigue las instrucciones generadas de sustitución y recuperación, en lugar de activar a la vez los paquetes originales y el combinado.

Paquete de objeto independiente escribe un paquete de autoría portátil .cditem, no un archivo del juego.

> [!WARNING]
> Añádelo en Gestión de mods, revisa **Aplicar cambios** y utiliza la ruta experimental de inicio documentada.

La instalación física es una acción avanzada independiente.

> [!NOTE]
> Los conflictos de propiedad sin resolver, las dependencias ausentes y los módulos no admitidos siguen bloqueados.

> [!WARNING]
> En Archivos compartidos, analiza los objetos independientes instalados en archivos, activa JSON de campos DMM V3 (experimental) y elige Exportar objetos instalados.

- Combinar mods ofrece la misma opción para exportaciones semánticas conservadas.
- La opción comienza desactivada.

> [!NOTE]
> Solo se admiten modelos e íconos existentes; los cambios no compatibles se rechazan.

- Las nuevas existencias se agregan al final.

1. Importa o vuelve a exportar cdmw-source/cdmw-semantic.cditem mediante CDMW para conservar las identidades originales, los ID asignados y las pruebas de dependencias.

Activa el paquete DMM en lugar de sus contribuciones originales.

> [!NOTE]
> DMM no exige los hashes de origen al montar: vuelve a exportar después de actualizar el juego y revisa su registro.

> [!WARNING]
> El montaje en DMM, el comportamiento en el juego y la compatibilidad de partidas siguen sin verificar.

<a id="new_item_studio-8"></a>

### Solución de problemas

- La primera lectura de los archivos después de que el juego o un mod los cambie comprueba el catálogo de archivos en caché con los archivos de índice del juego.
- Puede tardar hasta un minuto en una unidad lenta; las lecturas posteriores reutilizan el resultado hasta que los archivos vuelvan a cambiar.

- Si **Construir plan** indica cambios sin aplicar, vuelve al paso del modelo o efecto y aplícalos.
- Si faltan texturas, revisa las dependencias de importación.
- Si falta una salida, consulta los requisitos del gestor elegido.

> [!NOTE]
> Distingue el modelo original, los archivos de trabajo, el paquete exportado y el recibo de instalación para que la recuperación no dependa de la sesión de vista previa.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

[↑ Contenido](#contents)

---

<a id="guide-model-library"></a>

## Biblioteca de modelos

<a id="model_library"></a>

- **Biblioteca de modelos** mantiene el descubrimiento de modelos reutilizables separado de la inspección de archivos.
- Escanee las ubicaciones configuradas, inspeccione la vista previa y los metadatos disponibles, luego elija.
- **Usar en Crear nuevo objeto** para llevar el modelo resuelto al flujo de trabajo de autoría guiada.

- **Reflejar** y **Local** alternan entre el catálogo del espejo y sus propias carpetas de modelos. **Fuentes** muestra la configuración del catálogo o las carpetas de la vista actual, y **Filtros** agrega filtros de licencia, creador, formato y por columna. Ambos paneles se pueden ocultar.
- Utilice filtros y previsualice antes de seleccionar un origen; la biblioteca no sobrescribe silenciosamente un recurso ya distribuido.
- Los modelos que requieren descarga o importación se resuelven antes de que Crear nuevo objeto abra su paso de Modelo.
- La ubicación, la revisión de materiales, la planificación de salida y cualquier decisión que modifique el archivo permanecen en Crear nuevo objeto.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ Contenido](#contents)

---

<a id="guide-item-icons"></a>

## Creador de iconos

<a id="icon_creator"></a>

**Creador de iconos** convierte una imagen de origen en un recurso de icono de objeto utilizando un destino de archivo compatible como autoridad de formato y ruta.

- Seleccione o envíe una imagen, revise su ajuste y utilice las dimensiones del ícono de destino y el contrato DDS.
- Genere un paquete de reemplazo para un ícono existente o permita que Crear nuevo objeto utilice el resultado para una nueva identidad de equipo.
- Editor de texturas puede enviar un resultado aplanado directamente a Creador de iconos desde su **Enviar a** menú.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/item_icons/README.md)

[↑ Contenido](#contents)

---

<a id="guide-mesh-editor"></a>

## Editor de malla

<details>
<summary>Índice de documentación</summary>

- [Abrir y editar una malla](#mesh_editor-1)
- [Partes](#mesh_editor-2)
- [Importar reemplazos](#mesh_editor-3)
- [Experimentos de materiales](#mesh_editor-4)
- [Parámetros de vértices](#mesh_editor-5)
- [Perfiles de tela creados](#mesh_editor-6)
- [Herramientas de cabello (experimentales)](#mesh_editor-7)
- [Esqueleto y pesos](#mesh_editor-8)
- [Deformación y ajuste](#mesh_editor-9)
- [Finalizar edición de malla](#mesh_editor-10)
- [Borradores guardados y mods construidos](#mesh_editor-11)
- [Exportar archivo de malla](#mesh_editor-12)
- [Construir mod](#mesh_editor-13)
- [Atajos de teclado](#mesh_editor-14)

</details>

<a id="mesh_editor"></a>

**Editor de malla** abre archivos compatibles o mallas locales en el editor integrado Rust/D3D12.

> [!NOTE]
> Un asistente faltante o incompatible bloquea la edición y ofrece Reintentar.

<a id="mesh_editor-1"></a>

### Abrir y editar una malla

- elija Abrir en Editor de malla para un PAC, PAM o PAMLOD compatible. La geometría importada utiliza la ruta **Free Edit** disponible.
- Usa selección, transformaciones, pinceles, topología, limpieza, normales, UV, capas y Deformación y ajuste cuando estén habilitados. Cada control deshabilitado explica su limitación.
- Recurso exacto del juego conserva registros de origen protegidos. **Free Edit** permite cambios de geometría admitidos para una nueva salida validada.
- Las Capas de geometría también funcionan en Exacto para archivos PAC: Copiar selección y Pegar Nueva Capa; al finalizar, cada copia se escribe en la Parte del juego de la que proviene, solo en el máximo nivel de detalle. Una copia debe quedar dentro de los límites de esa Parte; PAM, PAMLOD y Archive Refit necesitan **Edición libre** para geometría nueva.
- **Salida**, junto a **Finalizar edición de malla** y en la parte superior de Herramientas, muestra la ruta que sigue la finalización. Ábrala para cambiar entre Exact y **Free Edit**, elegir una carpeta de paquete de **Free Edit** o abrir un paquete en CDMW.
- Las ediciones y Deshacer/Rehacer permanecen en una sesión aislada hasta que **Finalizar edición de malla** valide y publique el resultado. Ejecute la validación nuevamente antes de exportar la revisión modificada.

1. Usa **Orbitar** para navegar sin editar: arrastra con el botón derecho para orbitar, con el central para desplazar y usa la rueda para acercar o alejar.

- **Ajuste** encuadra toda la malla; **Encuadrar selección** encuadra la selección.
- **Sólido (texturizado)** requiere materiales resueltos.
- Sólido + Alámbrico, **Rayos X**, **Normales**, **Límites** y **huesos** ofrecen vistas de inspección.

<a id="mesh_editor-2"></a>

### Partes

1. Abre **Partes** para encontrar **Colores por parte** y **Colores por isla** sobre ambas listas.

- También están en Ventana gráfica > Pantalla y funcionan fuera de Deformación y ajuste.
- Las muestras de color identifican partes e islas; desactiva la opción de color activa para volver a la vista normal.

- **Colores por isla** se aplica en la vista de edición y mantiene intactos la selección, los ajustes pendientes, las texturas y las exportaciones.
- La nueva geometría local permanece gris hasta que se actualizan sus datos de islas.

- **Abrir Partes al pasar el cursor** está debajo de las opciones de color en **Partes** y viene desactivado.
- Actívalo para abrir la lista al pasar el cursor sobre una superficie visible; se conservan las preferencias guardadas.

1. Las listas abiertas siguen resaltando y mostrando los nombres correspondientes y conservan la pestaña **Partes** o **Islas de malla** elegida.

- La selección y los ajustes pendientes no cambian.

- Pasa el cursor sobre el nombre de una isla en **Islas de malla** o Deformación y ajuste > Elegir islas de malla para resaltar solo esa isla en la vista.
- Pasa el cursor sobre una isla visible en la vista para resaltar y mostrar su nombre en las listas abiertas.

1. Retira el cursor para quitar el resaltado.

- La selección y los ajustes pendientes no cambian; la geometría oculta permanece oculta.

- **Vista** oculta geometría solo en la vista previa; **Mod** o **Incluir** controlan su inclusión en la salida.

1. Usa **Vista previa de salida** para inspeccionar el resultado preparado.

- **Islas de malla** trabaja con piezas desconectadas dentro de una parte.

> [!NOTE]
> Si no se admite la correspondencia de LOD inferiores, se bloquea la exclusión en lugar de adivinar qué triángulos deben desaparecer.

<a id="mesh_editor-3"></a>

### Importar reemplazos

1. Usa **Import Replacement...** para una malla de archivo completa o partes seleccionadas.

- Asigna cada parte importada y elige los materiales originales o los materiales y texturas importados.

- Los modelos conservan su tamaño y posición decodificados.
- **Fit** to Original es opcional; **Reset** Placement restaura la colocación importada.
- **Mod** controla qué se exporta, independientemente de la visibilidad.

> [!WARNING]
> - Las mallas de apariencia neutra muestran una advertencia Experimental; las importaciones y la inclusión en el mod están disponibles sin un botón adicional de activación.
> - La posición, la escala o la animación pueden ser incorrectas en el juego.

Los modelos importados conservan su colocación; al exportar se invierte la transformación de visualización neutra usando los pesos de skinning transferidos.

> [!NOTE]
> La geometría no válida y las dependencias ausentes siguen bloqueando la salida.

- **Vista previa de salida** muestra el resultado preparado.
- Finaliza, valida y usa **Construir mod** para incluir los archivos complementarios necesarios.
- Los borradores conservan la geometría, las partes incluidas, los materiales y la colocación.

El reemplazo admite un archivo PAC, PAM o PAMLOD compatible a la vez.

> [!NOTE]
> Elimina primero los vínculos activos de Deformación y ajuste; las estructuras incompatibles o dependencias faltantes bloquean **Apply**.

<a id="mesh_editor-4"></a>

<details>
<summary><strong>Experimentos de materiales</strong></summary>

1. Abre **Partes** en la parte superior del inspector y selecciona ahí las partes.
1. Elige **Volver al inspector** y luego despliega **Brillo**, Translucidez o **Experimentos de sombreado** en sus propios apartados del inspector.

- La página **Partes** reemplaza al inspector, por lo que estos apartados se ocultan mientras está abierta.
- **Islas de malla** es una pestaña aparte en la página **Partes**.
- Las opciones compatibles dependen del sombreador de origen capturado y de las dependencias de materiales.

> **ℹ️ Información**
>
> El juego no muestra el brillo en las partes translúcidas.

1. **Aplicar** prepara la edición; Restaurar y Deshacer/Rehacer recuperan ajustes anteriores.

- Finaliza, valida y utiliza **Construir mod** para incluir los archivos complementarios de materiales.

- Las partes que comparten un contenedor de material necesitan ajustes iguales.
- Restaura las anulaciones incompatibles antes de elegir otro experimento.
- Las vistas previas aproximan los shaders del juego; la refracción, la iluminación y la animación pueden diferir en el juego.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Parámetros de vértices</strong></summary>

1. Abre **Datos de malla** > **Parámetros de vértices** y selecciona vértices, aristas, caras o partes.
1. Inspecciona **Posición**, **Coordenadas UV**, **Normales** y **Pesos de skinning**, ingresa cambios compatibles y elige **Aplicar** para confirmar el lote como un solo paso de Deshacer.

- Descartar borra las entradas pendientes.

> **ℹ️ Información**
>
> - La edición depende del formato, el LOD, la asignación de origen y la compatibilidad de salida.
> - Los canales no compatibles son de solo lectura; un lote rechazado no cambia ningún vértice.
> - UV1 y los colores de vértice no se pueden editar.
> - **Editar** pesos requiere una estructura PAC LOD0 Exacta compatible y una paleta ósea resuelta; la herramienta independiente Esqueleto y pesos sigue oculta.

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Perfiles de tela creados</strong></summary>

**Vista previa**

1. Abre **Datos de malla** > Tela > Perfil de tela creado y elige una variante capturada.

> **ℹ️ Información**
>
> **Usar perfil en vista previa** carga los valores iniciales compatibles; los deslizadores de vista previa no cambian el mod.

**Editar**

1. En **Editar perfil para mod**, elige el grupo de asignación compartido y el perfil de origen; luego selecciona los valores brutos que quieres sobrescribir.

- **Aplicar edición de perfil** y **Restaurar asignación de perfil** admiten Deshacer/Rehacer.

> **ℹ️ Información**
>
> Finalizar y **Construir mod** incluyen el perfil clonado, el catálogo y la asignación del archivo complementario; una exportación PAC individual no puede contener estos archivos.

> **ℹ️ Información**
>
> No se deduce la variante activa del juego.

> **⚠️ Advertencia**
>
> **Editar** perfiles no crea guías de tela ni vínculos óseos, y el movimiento de vista previa no demuestra el comportamiento en el juego.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Herramientas de cabello (experimentales)</strong></summary>

> **⚠️ Advertencia**
>
> Las herramientas de cabello para Kliff, Damiane y Oongka son experimentales.

Crear comienza con un cuero cabelludo vacío de referencia; **Editar** carga un peinado existente.

> **⚠️ Advertencia**
>
> El cabello y el movimiento no se han probado en el juego y podrían no funcionar correctamente.

- **Draw** ofrece **Freehand**, **Straight**, **Arc** y **Circle**.

1. Usa **Stroke smoothing**, **Bend**, **Follow scalp** y **Move reach** para controlar la forma.

- Ctrl permite dibujar temporalmente fuera del cuero cabelludo mientras las colisiones siguen activas.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Esqueleto y pesos</strong></summary>

> **ℹ️ Información**
>
> Esqueleto y pesos está oculto temporalmente en la barra de herramientas.

Su implementación se conserva.

</details>

<a id="mesh_editor-9"></a>

### Deformación y ajuste

1. Para un objeto existente, empieza con **Abrir en el Editor de malla**.
1. Carga o asigna el cuerpo controlador, carga las prendas, selecciona sus partes y vincúlalas.
1. Inspecciona el ajuste en puños, axilas, cinturones y adornos finos.
1. **Reiniciar** descarta la vista previa; **Hornear** la conserva.

- Refit cambia la geometría, no el esqueleto ni la animación.

- **Hornear** es el último paso de Deformación y ajuste, no la exportación.
- Después de **Hornear**, el panel indica los pasos siguientes: elige **Finalizar edición de malla** arriba a la derecha y luego **Construir mod** en la página que se abre.
- Con la salida **Edición libre**, **Finalizar edición de malla** guarda el paquete por sí solo.

- Ajustar todas las prendas activadas inicia las configuraciones nuevas con un 100 % de ajuste y conserva las opciones explícitas de partes e islas de malla.
- Las capas de tela permanecen separadas; los accesorios sólidos reconocidos y los moños unidos conservan su forma.

1. Usa Componente rígido para los detalles duros no reconocidos.

> [!NOTE]
> - Los nombres de materiales no determinan por sí solos la rigidez.
> - Las superficies excluidas no afectan el ajuste.

1. **Reiniciar** descarta la vista previa; **Hornear** la conserva.

- En las prendas cargadas desde el archivo del juego, el ajuste también usa el cuerpo para el que se crearon, encontrado por su esqueleto.
- Lleva ese cuerpo al actual y aplica la diferencia a todas las capas a la vez, así se conservan las caídas sueltas, el orden de las capas y las piezas rígidas.
- El panel indica qué cuerpo se usó.

1. Desactiva «**Usar el cuerpo original**» para ajustar solo al cuerpo actual.

> [!NOTE]
> Mientras se usa el cuerpo original, el ajuste no cambia cuánto se ciñe la tela al cuerpo.

- Muchos conjuntos dejan espacio para la ropa que se lleva debajo.
- Acercar a la piel cierra esa parte del hueco propio del conjunto hasta el cuerpo, hasta la holgura, mientras se usa el cuerpo original.
- Las capas superiores se acercan con él y la tela que cuelga bien separada del cuerpo conserva su caída.
- Con 0 %, el valor predeterminado, el conjunto queda como se creó.

> [!NOTE]
> Si el ajuste no puede usar el cuerpo original, una línea bajo Ajustar todas las prendas activadas indica el motivo; ese ajuste usó solo el cuerpo actual.

- Ese ajuste también da a la tela cercana a la piel los pesos de skinning del cuerpo actual, para que se mueva con este cuerpo y no con aquel para el que se creó.

> [!NOTE]
> - La tela hecha para colgar separada de la piel, como una capa junto al brazo, conserva sus propios pesos, y cada parte rígida o pequeña y cerrada recibe un solo conjunto, así que no se dobla.
> - Las partes cuyo archivo del juego no puede guardar pesos nuevos conservan los suyos, y el ajuste indica cuáles.

1. Desactiva “**Tomar los pesos del cuerpo**” para conservar los pesos del conjunto.

- Con el ajuste al máximo, la tela de la cintura sigue el contorno del cuerpo y los cinturones flexibles se ajustan sobre ella.
- Configura las dagas y otras piezas duras como Componente rígido para que sigan la superficie ajustada que las sostiene sin doblarse.

- Los bordes doblados conservan su ancho original mientras la tela se ajusta al cuerpo y a otras capas.
- Las costuras coincidentes entre materiales permanecen unidas.
- Revisa todos los lados antes de **Hornear**; las fijaciones incompatibles pueden impedir un ajuste seguro.

El reajuste conserva el sombreado suave a través de las uniones de texturas y materiales sin redondear los aristas duras intencionales.

> [!NOTE]
> No agrega polígonos: los contornos poco detallados y los pliegues originales pueden seguir siendo angulosos.

Las formas incompatibles pueden requerir ajustes manuales de la malla.

- Las tapas pequeñas pueden permanecer unidas a un accesorio rígido más grande dentro de la misma parte si sus ajustes de isla coinciden.
- Los ajustes, regiones del cuerpo o máscaras de protección diferentes mantienen las islas independientes.

- Los ajustes grandes y los cambios de deslizadores corporales pueden tardar hasta 90 segundos.

1. Revisa puños, axilas, cinturones y adornos finos antes de aplicar **Bake**; los pliegues complejos aún pueden necesitar ajustes manuales.

- Deshaz una aplicación incorrecta o vuelve a cargar las mallas originales antes de ajustar de nuevo.

1. Al ajustar y eliminar partes, una secuencia fiable es ajustar, inspeccionar, **Hornear**, **Finalizar edición de malla** y después **Iniciar siguiente ronda de edición**.

- Excluye las partes no deseadas en esa siguiente ronda y construye el mod.

> [!NOTE]
> La topología no admitida sigue sin ser compatible después de reabrir.

- Las salidas del cuerpo y las prendas conservan sus rutas originales de archivo por separado.

<a id="mesh_editor-10"></a>

### Finalizar edición de malla

> [!IMPORTANT]
> - Finalizar acepta una revisión validada en CDMW.
> - No escribe una carpeta de mod ni instala una superposición.
> - Para una malla abierta desde el Explorador de archivos, también guarda un borrador que puedes continuar después de cerrar y volver a abrir CDMW.
> - **Construir mod** puede reutilizar esa validación hasta que otra edición cambie la revisión.
> - **Edición libre** utiliza su propia ruta de exportación de paquetes.

- **Reanudar edición actual** continúa la sesión aceptada con el origen original como referencia.

1. **Iniciar siguiente ronda de edición** reconstruye los datos de juego aceptados como una nueva base.

> [!NOTE]
> «**Agregar a Explorador de archivos**» prepara **Resultados editados** para la sesión actual de la aplicación; esas entradas no sobreviven al reinicio de CDMW.

<a id="mesh_editor-11"></a>

### Borradores guardados y mods construidos

- Una malla abierta desde el Explorador de archivos guarda un borrador cada vez que eliges **Finalizar edición de malla**, así que puedes cerrar CDMW y continuar más tarde.
- Los cambios que sigan abiertos en el editor se guardan cuando los terminas.
- **Construir mod** también guarda el estado de edición junto con el mod.

- Abre **Borradores y mods** desde la lista de herramientas. **Continuar trabajo anterior...**, en el Editor de malla o en el menú de clic derecho de una malla en el Explorador de archivos, también abre esta página.
- Cada fila muestra cuándo se guardó, su nombre, el archivo del juego, si es un borrador o un mod construido, su ronda de edición y si coincide con los archivos actuales del juego.
- Selecciona una fila y elige **Seguir editando**. CDMW selecciona el archivo del juego en el Explorador de archivos y luego restaura las partes eliminadas, la configuración de Deformación y ajuste y la forma ajustada.
- Elige **Nombrar borrador...** en el Editor de malla para ponerle nombre al borrador abierto y elegir su proyecto. En **Borradores y mods**, cambia un nombre, un proyecto o tus notas en Detalles y luego elige **Guardar cambios**.
- Elige **Nuevo proyecto...** para agrupar trabajo relacionado y luego **Mover a proyecto...** para poner en él los borradores y mods seleccionados. Al eliminar un proyecto, sus borradores y mods se conservan.
- Elige **Duplicar...** para copiar un borrador y probar una variante sin cambiar el original.
- Elige **Eliminar...** para eliminar un borrador. En un mod construido, **Quitar de la lista...** conserva la carpeta del mod; usa **Abrir carpeta** para eliminar sus archivos tú mismo.
- Elige **Agregar carpeta de mod...** para un mod construido con una versión anterior o por otra persona. **Seguir editando** abre su malla terminada como una nueva ronda de edición, con los materiales, el esqueleto y las texturas propios del juego.

- Al abrir un archivo del juego que ya tiene borradores, CDMW pregunta primero, antes de cargar nada.

1. Elige Reanudar para el borrador más reciente, Empezar de cero para editar el archivo del juego o **Elegir un borrador...** para escoger otro.

- Tus borradores se conservan en cualquier caso.

- Si el juego cambió el archivo desde que se guardó el trabajo, CDMW pregunta antes de continuar desde su copia guardada de la versión anterior del archivo.
- El historial de Deshacer/Rehacer no se guarda.
- Un guardado anterior recuperado puede no incluir la edición más reciente.

<a id="mesh_editor-12"></a>

### Exportar archivo de malla

1. Para editar en otra aplicación, conserva el GLB, FBX u OBJ exportado junto con sus archivos complementarios de CDMW.

- El retorno exacto requiere identidades estables de vértices y articulaciones; los modificadores que cambian la topología pueden invalidarlo.
- En Blender, conserva los atributos _CDMW_VERTEX_ID para GLB o la capa UV CDMW_VERTEX_ID para FBX, exporta las mallas y el esqueleto deseados e incluye todas las influencias de **huesos**.

1. Sigue la guía de intercambio editable para los ajustes específicos del formato.

<a id="mesh_editor-13"></a>

### Construir mod

**Construir mod** incluye los archivos complementarios generados necesarios.

> [!NOTE]
> La exportación de una única malla puede no estar disponible si esos archivos no pueden acompañarla.

- No se sobrescriben carpetas de salida ni ZIP existentes.
- Si el resultado es incierto, inspecciona la salida final antes de reintentar con otro destino.

- Tras un **Ajuste**, **Construir mod** deja fuera el cuerpo al que se ajustó el atuendo, también en una pasada de edición posterior, así el mod cambia solo el atuendo y otros mods de cuerpo siguen funcionando.
- Instalar como superposición también lo deja fuera.
- Para añadir también los cambios que hiciste en el cuerpo, activa **Incluir el cuerpo** en la ventana **Construir mod**.

1. Para verificar una exportación, vuelve a abrir la salida realmente terminada con sus dependencias y compara una edición conocida.

> [!NOTE]
> Abrir la entrada original del archivo o reanudar el editor activo no vuelve a leer los bytes exportados.

- La apariencia de la vista previa y la validación del paquete son independientes de las pruebas en el juego.

- **Exportar archivo de malla** escribe un recurso reconstruido por separado. **Construir mod** escribe un paquete suelto para administradores de mods o un paquete de grupo de archivos DMM.
- La instalación como Superposición requiere revisión, confirmación, un juego cerrado y recuperación verificada. Restaurar la última instalación de superposición utiliza el recibo guardado.

1. Usa Texturas para editar texturas; Apariencia del cabello también ofrece una transferencia dedicada para editar DDS.
1. Usa Crear nuevo objeto para una nueva identidad de equipo y Colocación y animaciones para colocar equipo.

Editor de malla sigue el idioma seleccionado para la interfaz.

> [!NOTE]
> Las herramientas disponibles siguen dependiendo del formato de origen, el LOD seleccionado y la ruta de salida.

<a id="mesh_editor-14"></a>

### Atajos de teclado

- Primero haz clic en la ventana gráfica para que el editor reciba las teclas.
- Los atajos esperan mientras escribes en un campo de texto, y una tecla no hace nada donde su botón no está disponible.

- Herramientas: Q Seleccionar, G **Mover**, R Rotar, S **Escala**, Shift+G Agarrar, Shift+S Suavizar, I Inflar, P Pellizcar, Shift+W **Doblar**.
- Selección: 1, 2 y 3 eligen Vértice, Borde y Cara. B elige Rectángulo y C elige Pincel. A selecciona todo, Alt+A borra la selección, Ctrl+I la invierte y L selecciona elementos vinculados. Ctrl con más o menos del teclado numérico amplía o reduce la selección. Shift+Z alterna entre Visibles y **Rayos X**.
- Mantén Shift al seleccionar para agregar; un Shift+clic alterna un elemento. Mantén Ctrl para restar. El ajuste Operación no cambia.
- **Vista**: F o el punto del teclado numérico encuadra la selección y Home ajusta la malla. Las teclas 1, 3 y 7 del teclado numérico muestran el frente, la derecha y arriba; agrega Ctrl para atrás, izquierda y abajo.
- Historial: Ctrl+Z deshace; Ctrl+Shift+Z o Ctrl+Y rehace. Delete elimina la selección, o el cabello seleccionado en Herramientas de cabello.
- Escape cancela un gesto, luego cierra el panel flotante del frente y luego vuelve a **Orbitar**.

- Para cambiar una tecla, elige Atajos de teclado... en Ventana gráfica o en Herramientas de cabello.
- Haz clic en un atajo y presiona las teclas nuevas; Escape cancela y Retroceso lo quita.
- Una tecla que ya está en uso pasa al nuevo comando.
- Restablecer todo recupera los valores predeterminados.
- Las páginas, las demás formas de selección, las opciones de Operación y las herramientas de cabello empiezan sin teclas.
- Los cambios se conservan para sesiones futuras.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Contenido](#contents)

---

<a id="guide-placement-and-animations"></a>

## Colocación y animaciones

<a id="placement_studio"></a>

**Colocación y animaciones** es el espacio de trabajo enfocado para cambiar la posición de un arma o pieza de armadura y cómo se comporta su ruta de animación de desenfunde/enfunde.

- Revisa el objetivo en la ventana gráfica, ajusta los valores de posicionamiento compatibles y dirígelo a otro zócalo compatible.
- Reorientar las referencias de animación de dibujo/almacenamiento compatibles sin presentar la creación de animación completa no compatible como segura.
- Elija Preparar vista previa, compare Antes y Después e inspeccione Detalles y archivos exactos. Las comprobaciones distinguen Aprobado, Advertencia, No verificado y Bloqueado; El comportamiento en tiempo de ejecución no admitido permanece sin verificar.
- El paquete revisó los cambios para CDUMM, DMM o JMM; los intercambios de gráficos no compatibles o las ediciones binarias de longitud variable quedan fuera del flujo de trabajo delimitado.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#placement--animations)

[↑ Contenido](#contents)

---

<a id="guide-textures"></a>

## Texturas

<details>
<summary>Índice de documentación</summary>

- [Texturas](#workflow_overview)
- [Guías del Flujo de trabajo de texturas](#texture_workflow_guides)
- [Texturas: Editar](#texture_editor)
- [Texturas: Reemplazar](#replace_assistant)
- [Texturas: Recolorear](#texture_recolor)
- [Revisar y exportar](#compare_review)
- [Perfiles de flujo de trabajo](#workflow_profiles)
- [Reglas ordenadas](#workflow_rules)
- [Archivos coincidentes](#workflow_matched_files)
- [Salida y preparación de DDS](#dds_output)
- [Mejora y backends](#upscaling_backends)
- [Perfiles del planificador](#workflow_planner_profiles)
- [Rutas del planificador](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

### Texturas

**Texturas** conserva los mismos documentos, capas, historial, selección y vínculos a los DDS originales en **Editar**, Reemplazar, Recolorear y Aumentar resolución.

- **Editar**: añade imágenes o abre un proyecto existente y usa el editor por capas.
- **Reemplazar**: abre una carpeta de archivos PNG/DDS editados externamente, busca sus originales automáticamente y construye un mod. **Recargar carpeta** actualiza el lote; Eliminar seleccionado y Borrar todo lo administran sin editar cada archivo.
- **Recolorear**: añade una carpeta de mod o ZIP, selecciona texturas o colores de material compatibles y revisa una plantilla.
- **Aumentar resolución**: escanea la raíz de DDS originales configurada o usa los recursos actuales, configura rutas de salida, perfiles, reglas y un motor, y previsualiza la política.
- **Revisar y exportar**: elige exportación de imágenes editadas, coincidencias de sustitución, paquetes de recoloración o salida ampliada. Los originales ambiguos requieren una asociación explícita.

- Los trabajos por lotes preparan la salida y solo la publican al completarse correctamente.
- Si se cancelan o fallan, conservan la salida anterior.
- Estas rutas de exportación no modifican los mods de origen ni los archivos del juego.

<a id="texture_workflow_guides"></a>

### Guías del Flujo de trabajo de texturas

#### Reconstruir DDS sin escalar

1. Establecer **Raíz DDS original**, **Raíz PNG**, y **Raíz de salida**. El asistente DDS nativo incluido se selecciona automáticamente.
1. Establece el motor en **Desactivado**.
1. Coloque los archivos PNG editados en **Raíz PNG** usando rutas relativas coincidentes.
1. Uso **Escanear**, luego **Vista previa de la política**, luego **Empezar**.

#### Prueba de escalamiento NCNN directo

1. Configurar el ejecutable NCNN y la carpeta del modelo.
1. Comience solo con color/UI/contenido emisivo, o asigne reglas de ruta exacta para los archivos que desea probar.
1. Utilizar un valor de mosaico modesto si la VRAM es limitada. Si el backend falla, reduzca el tamaño del mosaico antes de cambiar los modelos.
1. Revisar en Comparar y solo luego expandir el filtro.

#### Utilice perfiles para una carpeta mixta

1. Cree o duplique perfiles de flujo de trabajo para colores visibles, mapas técnicos de solo conservación y cualquier necesidad especial de salida DDS.
1. Agregue reglas globales amplias para familias de sufijos comunes cerca de la parte superior.
1. Uso **Archivos coincidentes** para **crear** reglas de ruta exacta para excepciones cerca de la parte inferior.
1. Abierto **Vista previa de la política** y confirme la columna de acción final antes de ejecutar.

<a id="texture_editor"></a>

### Texturas: Editar

**Texturas > Editar** ofrece capas, máscaras, selecciones, bloqueo de canales, pinceles, clonado/reparación, difuminado, enfoque y suavizado.

- Al cambiar a Recolorear o Ampliar resolución se conservan las sesiones, el historial, los DDS originales y las asociaciones de destino.

1. Usa **Revisar y exportar** para exportar DDS, PNG, proyectos o paquetes de sustitución.

- Se mantiene el envío a Creador de iconos.
- Siguen aplicándose las restricciones de mapas técnicos.

<a id="replace_assistant"></a>

### Texturas: Reemplazar

1. Abierto **Texturas > Reemplazar**.

- **Abrir carpeta** reemplaza el trabajo compartido de texturas con archivos PNG/DDS de una carpeta y sus subcarpetas.
- **Recargar carpeta** vuelve a leer esa carpeta después de cambios externos; **Agregar archivos** agrega archivos.
- Las cargas de carpetas canceladas, fallidas o vacías conservan el lote actual.

1. Selecciona filas para **Eliminar seleccionado**, o usa **Borrar todo**.

- Las casillas controlan qué se incluye en la exportación.
- Se pide confirmación una sola vez antes de cerrar los documentos del editor; los archivos fuente y los paquetes anteriores se conservan.

1. En **Originales para coincidencia automática**, selecciona **Archivos del juego** para buscar coincidencias en el archivo cargado, o **Carpeta DDS local** y **Elegir carpeta...** para buscar coincidencias en una carpeta y sus subcarpetas.

- Haz clic en **Coincidencia automática** otra vez después de agregar originales.
- La **Archivo seleccionado** fila ofrece **Elegir DDS local...** y **Elegir DDS del archivo...** para asignar un original a un reemplazo.

Resuelve los originales faltantes o ambiguos, elige un perfil de paquete y construye un paquete de reemplazo suelto.

> [!NOTE]
> Los archivos importados no se abren en el editor.

**Abrir en el editor** abre una textura de forma explícita y sus cambios actuales siguen disponibles para **crear** paquetes.

<a id="texture_recolor"></a>

### Texturas: Recolorear

- **Texturas > Recolorear** acepta una carpeta de mod sin empaquetar o un ZIP.
- Sus destinos aparecen en la lista de recursos compartida.

1. Elige una plantilla y los destinos, previsualiza el color en el lienzo compartido y abre las texturas editables en **Editar** cuando sea necesario.

- Las ediciones actuales se usan en las vistas previas y exportaciones de recoloración.
- Los colores de material conservan la identidad de su archivo complementario.

1. Uso **Revisar y exportar > Paquete de cambio de color** para elegir perfiles de gestor y salida.

- Los archivos de origen no cambian; los trabajos fallidos conservan la salida anterior.

<a id="compare_review"></a>

### Revisar y exportar

**Revisar y exportar** usa los recursos seleccionados y el estado actual del documento.

- **Textura editada**: exporta DDS o PNG, o guarda el proyecto por capas.
- **Coincidencias de reemplazo**: abre la pestaña Reemplazar para importar carpetas, buscar originales y construir paquetes. Elige explícitamente las coincidencias ambiguas.
- **Paquete de cambio de color**: elige un perfil de gestor y una ubicación de salida para la plantilla de recoloración actual.
- **Paquete de resolución aumentada**: revisa el progreso del lote y los ajustes de salida.

- El lienzo compartido ofrece vistas del original y divididas.

1. Los resultados de exportación siguen disponibles al cambiar de modo; los lotes fallidos o cancelados conservan la salida útil anterior.

<a id="workflow_profiles"></a>

### Perfiles de flujo de trabajo

<details>
<summary>Perfiles de flujo de trabajo</summary>

- **Perfiles de flujo de trabajo** son conjuntos de anulación con nombre reutilizables.
- Se asignan mediante reglas ordenadas y solo anulan los campos que usted completa.
- Los campos en blanco heredan la configuración actual del flujo de trabajo global.

#### Campos de perfil seleccionados

- **Nombre**: nombre para mostrar usado en la tabla de reglas y tabla de archivos coincidentes.
- **acción**: forzar un modo de acción para archivos coincidentes. `Heredar planificador` permite que el planificador decida; `Mejorar y luego reconstruir`, `Reconstruir desde PNG`, `Conservar original`, y `Saltar` forzar ese resultado.
- **Formato DDS / Tamaño DDS / Mipmaps**: anulaciones de salida DDS opcionales aplicadas después de que el archivo coincida.
- **Modelo NCNN directo/escala/mosaico/argumentos adicionales/corrección posterior**: anulaciones opcionales de NCNN directa por archivo. Estos sólo importan cuando el backend seleccionado es directo **Real-ESRGAN NCNN**.

#### Perfiles de inicio

- **Color inicial/Albedo**: línea de base mejorada por lotes para texturas de estilo de color visibles.
- **Mapa de normales inicial**: preservar la primera línea de base para mapas de normales.
- **Altura/desplazamiento inicial**: preservar la primera línea de base para mapas escalares de altura/desplazamiento.
- **Iniciador especular**: preservar la primera línea de base para máscaras escalares de tipo especular.

- Los elementos iniciales deben ser valores predeterminados sensatos, no las “mejores” respuestas universales.
- Si una familia de archivos realmente necesita ser reconstruida o NCNN directa, duplique el inicio y cree una variante más agresiva.

</details>

<a id="workflow_rules"></a>

### Reglas ordenadas

<details>
<summary>Reglas ordenadas</summary>

- **Reglas ordenadas** se evalúan de arriba a abajo con **la última coincidencia gana**.
- Las reglas de ruta exacta y las reglas glob comparten una misma lista.

#### Campos de reglas seleccionados

- **Habilitado**: las reglas deshabilitadas permanecen en la lista pero se ignoran.
- **Coincidencia**: `Patrón glob` coincide con el nombre base o los patrones de ruta relativos; `Ruta exacta` se dirige a un relativo exacto ruta.
- **Patrón**: la ruta global o relativa exacta a coincidir.
- **Perfil de flujo de trabajo**: asigna uno de los perfiles de flujo de trabajo reutilizables anteriores.
- **semántico**: semántica manual opcional anulación como `normal:normal` o `height:displacement`.
- **Perfil del planificador**: anulación opcional del perfil de procesamiento que cambia las suposiciones del planificador, como la compresión preferida, el espacio de color y el comportamiento de conservación. Consulte [Perfiles del planificador](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#workflow_planner_profiles).
- **Espacio de color**: anulación opcional del espacio de color a nivel de regla.
- **Política alfa**: anulación opcional del manejo alfa a nivel de regla.
- **Ruta del planificador**: anulación de ruta opcional que le indica al planificador qué ruta intermedia preferir. Consulte [Rutas del planificador](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#workflow_planner_paths).

#### Notas de autoría

- Coloque reglas de familia amplias cerca de la parte superior y correcciones únicas de ruta exacta cerca de la parte inferior.
- Usa el [Archivos coincidentes](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#workflow_matched_files) tabla cuando desea convertir filas seleccionadas en reglas de asignación de ruta exacta rápidamente.
- Si no estás seguro, inspecciona el resultado en **Vista previa de la política** antes de ejecutar **Empezar**.

</details>

<a id="workflow_matched_files"></a>

### Archivos coincidentes

<details>
<summary>Archivos coincidentes</summary>

**Archivos coincidentes** es una tabla en vivo para el conjunto de coincidencias de flujo de trabajo actual: los archivos DDS en **Raíz DDS original** que también coinciden con el filtro de carpeta/archivo actual.

#### columnas

- **Camino**: ruta relativa dentro de la raíz DDS original actual.
- **semántico**: tipo/subtipo semántico actual inferido o anulado.
- **regla**: la última regla ordenada coincidente.
- **Flujo de trabajo**: el perfil de flujo de trabajo asignado, si corresponde.
- **Salida DDS**: resumen de anulación de salida DDS efectiva.
- **NCNN**: resumen NCNN directo efectivo para ese archivo.
- **acción**: acción planificada final después de combinar el planificador, la regla, el perfil, el backend y la lógica de seguridad.

- **Asignar perfil** crea nuevas reglas de ruta exacta para las filas seleccionadas.
- Dado que las reglas ordenadas son las que ganan en la última coincidencia, estas reglas de asignación única se agregan al final de la lista de reglas actual.

</details>

<a id="dds_output"></a>

### Salida y preparación de DDS

<details>
<summary>Salida y preparación de DDS</summary>

> **ℹ️ Información**
>
> **Salida DDS** define los valores predeterminados de reconstrucción global para archivos que no reciben un perfil de flujo de trabajo override.

- **Formato**: haga coincidir el DDS original o fuerce un formato DDS nativo compatible.
- **Tamaño**: reconstruir al tamaño PNG, tamaño DDS original o un tamaño personalizado.
- **mapas mip**: mantiene el recuento original, genera una cadena completa, utiliza un solo MIP o fuerza un recuento personalizado.
- **Estadificación DDS**: cuando se habilita con un backend escalable, la aplicación primero convierte los archivos DDS coincidentes en una raíz PNG provisional antes de que se ejecute el backend.

- Los perfiles de flujo de trabajo pueden anularlos por archivo.
- Es por eso que la salida DDS debe considerarse como la capa predeterminada global, no siempre como el resultado final.

</details>

<a id="upscaling_backends"></a>

### Mejora y backends

<details>
<summary>Mejora y backends</summary>

La aplicación admite tres modos de alto nivel en **Ampliación**.

- **Desactivado**: sin backend exclusivo. El flujo de trabajo aún puede reconstruir DDS a partir de entradas PNG existentes.
- **Real-ESRGAN NCNN**: backend directo en la aplicación con modelo global, escala, mosaico, argumentos adicionales, comportamiento de reintento/retroceso y corrección posterior opcional.
- **chaiNNer**: backend externo basado en cadena. La cadena sigue siendo la fuente de verdad de lo que realmente sucede.

#### Notas importantes

- Las anulaciones NCNN directas por archivo solo se aplican cuando el backend seleccionado es directo **Real-ESRGAN NCNN**.
- Las reglas de textura automáticas y el comportamiento del planificador siguen siendo importantes incluso cuando se habilita un backend exclusivo.
- **Resumen de ejecución** es la vista de verificación previa de solo lectura para fuentes actuales, backend, ajustes preestablecidos de textura y comportamiento de exportación.
- **Vista previa de la política** es la vista del plan por archivo para el conjunto de coincidencias de flujo de trabajo actual.

</details>

<a id="workflow_planner_profiles"></a>

### Perfiles del planificador

<details>
<summary>Perfiles del planificador</summary>

- **Perfil del planificador** es un perfil de procesamiento de bajo nivel utilizado por el planificador.
- Influye en el formato de textura preferido, el espacio de color, la política alfa, la sugerencia MIP, los tipos de ruta permitidos y el comportamiento de preservar primero.

- `color_default`: texturas de color visibles. Prefiere el manejo del color compatible con sRGB y el tratamiento Mip de estilo de color.
- `color_cutout_alpha`: texturas visibles con corte alfa donde la cobertura alfa debe conservarse con más cuidado.
- `ui_alpha`: texturas visibles estilo UI con alfa.
- `normal_bc5`: mapas de normales. Lineal, orientado a BC5, preservar primero.
- `scalar_bc4`: datos escalares/máscara genéricos de un solo canal. Lineal, orientado a BC4, preservar primero.
- `scalar_high_precision_bc4`: mapas técnicos escalares elegibles que pueden usar la ruta técnica de alta precisión en lugar de la ruta PNG visible genérica.
- `packed_mask_preserve_layout`: máscaras de canales empaquetados y mapas de respuesta. Preservar primero para evitar la deriva del canal.
- `premultiplied_alpha_review_required`: contenido alfa premultiplicado que debe revisarse manualmente.
- `float_or_vector_preserve_only`: datos flotantes, vectoriales u otros datos técnicos sensibles a la precisión que deben conservarse únicamente.

En la práctica, utilice perfiles de flujo de trabajo para el comportamiento por lotes de cara al usuario y utilice perfiles del planificador solo cuando necesite cambiar específicamente las suposiciones técnicas del planificador para un archivo o familia de archivos coincidentes.

</details>

<a id="workflow_planner_paths"></a>

### Rutas del planificador

<details>
<summary>Rutas del planificador</summary>

**Ruta del planificador** elige la ruta intermedia que el planificador debería preferir para un archivo coincidente.

- `visible_color_png_path`: Ruta PNG de color visible: imágenes intermedias genéricas de 8 bits para texturas de color.
- `technical_preserve_path`: Ruta técnica de conservación: mantiene el DDS original sin cambios porque el flujo actual no se considera fiable para esta textura.
- `technical_high_precision_path`: Ruta técnica de alta precisión: usa PNG intermedios de alta profundidad de bits para texturas técnicas escalares compatibles, en lugar de la ruta genérica de color visible.

#### Comportamiento del servidor

- **Backend deshabilitado**: la ruta de color visible se reconstruye a partir de las entradas PNG actuales. La ruta de alta precisión se puede reconstruir a partir de datos PNG válidos de alta profundidad de bits, si están presentes.
- **NCNN Real-ESRGAN directo**: se admite la ruta de color visible. La ruta técnica de alta precisión no es compatible con el tramo actual, por lo que se conserva el comportamiento cuando se elige esa ruta.
- **chaiNNer**: solo se confía en la ruta de color visible en el tramo actual. Las rutas de preservación técnica/alta precisión se mantienen en primer lugar.

1. Utilice las anulaciones de ruta del planificador con cuidado.

- Forzar texturas técnicas en `visible_color_png_path` se trata intencionalmente como una opción de mayor riesgo.

</details>

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

[↑ Contenido](#contents)

---

<a id="guide-mod-management"></a>

## Gestión de mods

<details>
<summary>Índice de documentación</summary>

- [Gestión de mods](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Empaquetado y salida de mods](#mod_packaging)

</details>

<a id="mod_management"></a>

### Gestión de mods

1. Abierto **Utilidades > Gestión de mods** sin **crear** un objeto o leer primero los archivos de Crear nuevo objeto.

- **Descripción general** muestra el estado de las instalaciones, las carpetas de archivos que faltan y los accesos directos. **Mods instalados** enumera las instalaciones de CDMW con vistas previas de los modelos. **Objetos independientes** instala paquetes experimentales .cditem.
- **Reempaquetar** convierte carpetas o ZIP de mods para un administrador compatible y muestra los resultados en la misma página.
- **Combinar mods** combina carpetas de mods compatibles en un paquete separado. **Comprobar mods tras actualizaciones del juego** compara los datos de origen grabados con el juego actual.
- **Recuperación** ofrece acciones para reconstruir, volver a aplicar y empezar de nuevo, y revisa los cambios en archivos originales antes de trasladarlos a una superposición.
- La eliminación y recuperación requieren revisión y confirmación, luego preservar el flujo de trabajo de copia de seguridad y reversión existente. La vista previa no escribe en los archivos del juego.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

1. Abierto **Utilidades > Administración de mods > Reempaquetar** para inspeccionar y convertir carpetas o ZIP de mods existentes para un administrador compatible.

- Abre el mod existente, revisa los archivos y metadatos detectados y elige el diseño de destino deseado.
- Escribir el resultado reempaquetado como una salida independiente en lugar de modificar los archivos del juego distribuidos.
- Utilice los metadatos del administrador y el informe de carpetas generados para revisar el resultado antes de la instalación.

<a id="mod_packaging"></a>

### Empaquetado y salida de mods

La aplicación mantiene la salida del flujo de trabajo normal y el empaquetado listo para mods separados para que puedas revisar los resultados antes de colocarlos en un administrador de mods.

- **Raíz de salida** es la carpeta de resultados DDS normal para Flujo de trabajo de texturas.
- **Exportación lista para mods** escribe un árbol suelto con prefijo de paquete `manifest.json` y metadatos de administrador opcionales cuando ese modo de exportación está habilitado.
- **Administradores de mods de destino**: elige un perfil compatible con la herramienta que genera el paquete. Los paquetes de mallas, texturas y objetos nuevos tienen estructuras y límites de compatibilidad distintos. Conserva la estructura de carpetas y los descriptores generados; no copies reglas de metadatos de otro flujo de trabajo.
- **Reemplazo de textura** suele ser la ruta más limpia para una salida de textura única lista para mod porque comienza desde el archivo editado y su coincidencia. original.
- **Explorador de archivos** los flujos de trabajo de parches son operaciones explícitas y confirmadas con soporte de copia de seguridad/restauración cuando se implementen. No forman parte de la navegación normal.

Práctica recomendada: construir en una carpeta de revisión, inspeccionar en Comparar o en un visor externo, luego copiar o apuntar su administrador de mods a la carpeta final lista para mods.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Contenido](#contents)

---

<a id="guide-independent-item-packages"></a>

## Objetos independientes

1. Usa el nombre y la descripción visibles para lo que verá el jugador.

- Los identificadores técnicos automáticos evitan colisiones conocidas; manuales es una opción avanzada.
- Cambiar el nombre de la carpeta del mod cambia los metadatos del paquete, no la identidad del objeto.
- Al actualizar un paquete independiente existente debes conservar expresamente la identidad del paquete seleccionado.

1. **Añadir a un mod existente** amplía deliberadamente un paquete seleccionado.

- **Incluir objetos montados en un mod nuevo** copia objetos compatibles de las superposiciones instaladas a un paquete independiente.

1. Revisa todos los objetos y archivos incluidos y sigue las instrucciones generadas de sustitución y recuperación, en lugar de activar a la vez los paquetes originales y el combinado.

Paquete de objeto independiente escribe un paquete de autoría portátil .cditem, no un archivo del juego.

> [!WARNING]
> Añádelo en Gestión de mods, revisa **Aplicar cambios** y utiliza la ruta experimental de inicio documentada.

La instalación física es una acción avanzada independiente.

> [!NOTE]
> Los conflictos de propiedad sin resolver, las dependencias ausentes y los módulos no admitidos siguen bloqueados.

#### Referencias

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
- [VIRTUAL_LOADER.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/VIRTUAL_LOADER.md)
- [INDEPENDENT_TEXTURES.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/INDEPENDENT_TEXTURES.md)

[↑ Contenido](#contents)

---

<a id="guide-translations-and-text-search"></a>

## Traducciones / Búsqueda de texto

<details>
<summary>Índice de documentación</summary>

- [Traducciones](#translation_studio)
- [Búsqueda de texto](#text_search)

</details>

<a id="translation_studio"></a>

### Traducciones

- **Traducciones** es el espacio de trabajo de texto del juego para búsquedas.
- `.paloc` tablas.
- Mantiene un idioma de trabajo y un idioma de referencia opcional visibles, mientras que las ediciones permanecen separadas hasta la exportación.

1. Abre archivos .paloc existentes sin instalar el juego, o usa la carpeta del juego configurada para cargar las tablas de idioma actuales.

- La exportación conserva la ruta original de cada tabla en el archivo y mantiene el paquete existente si falla.

- Seleccione un idioma y una referencia opcional, cárguelos y luego busque palabras clave y texto o filtre por grupo.
- Haga doble clic en la columna Texto para editar. Resaltado, información sobre herramientas de texto original, **Revertir línea**, **Solo editado**, y **Restablecer todo** para mantener explícito el conjunto de cambios.
- La traducción automática con clave propia está disponible opcionalmente en su configuración; la edición manual ordinaria no la requiere.
- La exportación escribe el idioma editado como un mod para el gestor compatible seleccionado. La tabla de archivos enviada no se modifica con la edición normal.

<a id="text_search"></a>

### Búsqueda de texto

**Búsqueda de texto** es para archivar o buscar archivos sueltos en recursos similares a texto, como `.xml`, `.json`, `.cfg`, `.lua`, y formatos similares.

- Buscar con vista previa y contexto de coincidencia de color de sintaxis.
- Trabajar con datos de archivo o carpetas sueltas.
- Exporta los resultados coincidentes conservando la estructura de la carpeta.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/text_search/README.md)

[↑ Contenido](#contents)

---

<a id="guide-formats-and-research"></a>

## Explorador de formatos / Investigación

<details>
<summary>Índice de documentación</summary>

- [Explorador de formatos](#format_explorer)
- [Investigación](#research)

</details>

<a id="format_explorer"></a>

### Explorador de formatos

**Explorador de formatos** responde qué es un formato de juego, hasta qué punto la compilación actual puede leerlo o escribirlo, y qué herramienta de Workbench posee la ruta de edición compatible.

- Busca o filtra por extensión y área, o muestra solo los formatos que se pueden editar actualmente.
- Selecciona una fila para leer su evidencia y las limitaciones restantes, en lugar de usar el color de estado como prueba.
- Los enlaces de herramientas se dirigen directamente al espacio de trabajo propietario. Los datos provienen del mismo manifiesto de capacidades que el informe de decodificación del proyecto, por lo que ambas superficies comparten una única fuente de información.

<a id="research"></a>

### Investigación

**Investigación** es la superficie de análisis para familias de texturas agrupadas y revisión con muchos metadatos.

- Inspeccionar familias DDS agrupadas y sus roles semánticos inferidos.
- Uso **Resolución desconocida** para revisar y asignar clasificaciones inciertas.
- Abra análisis, informes, referencias y notas locales de DDS.
- Revise los resúmenes del planificador/ruta/perfil y el contexto a nivel familiar antes de comprometerse con anulaciones riesgosas del flujo de trabajo.

#### Referencias

- [crimson-desert-research.md](https://github.com/Ratty123/CDMW-Full/blob/main/docs/crimson-desert-research.md)
- [archive_content_capabilities.v1.json](https://github.com/Ratty123/CDMW-Full/blob/main/schemas/archive_content_capabilities.v1.json)

[↑ Contenido](#contents)

---

<a id="guide-settings-and-profiles"></a>

## Perfil y configuración

<details>
<summary>Índice de documentación</summary>

- [Perfil y configuración](#profile_settings)
- [Ventana y diseño](#window_layout)

</details>

<a id="profile_settings"></a>

### Perfil y configuración

- **Perfil > Exportar perfil** escribe tanto la configuración del flujo de trabajo como una instantánea de la configuración completa.
- Los perfiles actuales incluyen rutas, reglas/perfiles de flujo de trabajo, metadatos de paquetes de mods, controles actuales del Explorador de archivos, apariencia, idioma, restauración de inicio, rendimiento, caché de archivos/preferencias de indexación, controles de gráficos de vista previa 3D, opciones de Reemplazo de textura, preferencias de herramientas/pinceles del Editor de texturas, indicaciones de seguridad y geometría de ventana guardada.

- El perfil de una aplicación es una instantánea de toda la aplicación, no un perfil separado por pestaña. Incluye preferencias por herramienta y diseño de ventana separada dentro de ese archivo de perfil.
- **Importar perfil** restaura la configuración del flujo de trabajo primero, luego recarga la configuración guardada de la aplicación en los controles en vivo de **Configuración**, Reemplazo de textura y Editor de texturas.
- La importación rechaza un archivo que no contiene campos de configuración ni una instantánea de configuración, en lugar de aceptándolo y restableciendo silenciosamente su configuración a los valores predeterminados. Un perfil cuya instantánea de configuración está vacía deja las configuraciones almacenadas intactas en lugar de borrarlas.
- Los perfiles no guardan archivos abiertos, documentos activos ni sesiones de proyecto por pestaña.
- **Exportar diagnóstico** incluye la misma carga útil del perfil más registros, resúmenes de caché, análisis de cadena, contexto de falla cuando esté disponible, un resumen de problemas listo para pegar, README, licencia y avisos de terceros. Los informes permanecen locales hasta que los exporte y comparta.

**Configuración** contiene cinco páginas en la lista de la izquierda: **Configuración inicial**, **General**, **Rutas**, **Rendimiento**, y **Apariencia**.

- **Configuración / Preparación** contiene la inicialización del espacio de trabajo, la detección de herramientas externas y el estado de los asistentes de creación de recursos.
- **Configuración / General** reúne la carga automática de archivos, la preferencia de caché, la restauración de la última pestaña, las confirmaciones de limpieza, el contexto de diagnóstico, el registro detallado del Explorador de archivos y la importación o exportación directa de perfiles. Los filtros de archivo se inician sin restricciones al abrir la aplicación.
- **Configuración / Rutas** contiene las carpetas raíz de los flujos de trabajo, las ubicaciones de archivos, las carpetas raíz del juego o los paquetes y las carpetas de extracción.
- **Configuración / Rendimiento** controla los ajustes preestablecidos de carga de trabajo, el procesamiento por lotes de listas de archivos/el uso de ayuda nativa, la indexación opcional de archivos relacionados con DDS, las cachés de vista previa y el almacenamiento en caché de vista previa de paquetes.
- **Configuración / Apariencia** controla el diseño, el tema compartido, la memoria del tamaño de los paneles, los 14 idiomas integrados de la aplicación y los archivos de idioma personalizados importados, las fuentes, la densidad, los colores del registro y de la vista previa y los valores predeterminados de gráficos 3D. **Configuración de vista previa...** abre la ventana completa existente de configuración de vista previa y reutiliza los mismos controles activos y valores guardados.

- La exportación de idioma escribe un archivo JSON con claves en inglés y valores traducidos.

1. Mantenga las claves sin cambios, edite solo los valores y luego importe el archivo desde **Configuración**/Apariencia.

<a id="window_layout"></a>

### Ventana y diseño

1. Elige Compacto o Clásico en **Configuración** > Apariencia > Diseño y reinicia.

Compacto es el valor predeterminado; se conserva el diseño que hayas guardado.

[↑ Contenido](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Solución de problemas y límites

<a id="troubleshooting"></a>

- **Falta el asistente DDS nativo**: vista previa de DDS y parada de reconstrucción con una error de backend nativo. Comprueba que `cd-texture-dx.exe` fue empaquetado al lado de la aplicación.
- **Falta NCNN modelos**: NCNN directo requiere un ejecutable válido y coincidente `.param` / `.bin` .
- **No hay salidas PNG coincidentes**: si el backend seleccionado no produce resultados PNG utilizables, la reconstrucción DDS no tiene nada que convertir.
- **Rutas de cadena incorrectas**: las rutas de cadena codificadas pueden hacer que la cadena lea o escriba en el directorio incorrecto.
- **Deriva de brillo o detalle**: compare resultados cuidadosamente, pruebe otro modelo o cambie la corrección posterior directa NCNN.
- **Límites de vista previa de archivo**: diseños DDS inusuales y escaneos de archivos muy grandes siguen siendo los mejores casos.
- **Texturas técnicas**: el manejo de preservar primero sigue siendo el valor predeterminado más seguro para normales, máscaras, canales empaquetados, vectores y otros mapas sensibles a la precisión.

### Informar de un problema

- **Report a Problem** está debajo de Apóyame en la barra lateral y también en Ayuda.
- Incluye la versión instalada, la acción exacta, los pasos para reproducir el fallo, el resultado esperado y real y la configuración relevante del juego o gestor.
- Prepara y revisa el borrador de diagnóstico y las capturas antes de enviarlos.
- Los informes llegan a un buzón privado independiente; mantén privados sus enlaces de evidencias.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Contenido](#contents)

---

<a id="guide-contributing"></a>

## Contribuir

<a id="contributing"></a>

1. Consulta la guía de contribución del repositorio para los requisitos de desarrollo y las normas de informes.

- Describe la tarea, el resultado esperado y un ejemplo reproducible.

1. Limita los cambios de código al tema y ejecuta las comprobaciones del comportamiento afectado.

- Distingue las comprobaciones del código fuente, paquete, vista previa y juego.

- Actualiza el Wiki de GitHub y la documentación de Ayuda cuando cambien los flujos, controles, salidas compatibles o limitaciones.

1. Mantén alineadas las 14 variantes de idioma de la interfaz.

- La fuente compartida de documentación y los catálogos de traducción alimentan ambas versiones; exporta y comprueba el Wiki antes de publicarlo.

1. Conserva los hallazgos detallados sobre formatos en la referencia pública de investigación y los contratos exactos en la documentación de la función responsable.

> [!NOTE]
> No incluyas recursos del juego, archivos extraídos, diagnósticos privados ni resultados de compilación en las contribuciones.

- Los informes sensibles siguen la política de seguridad.

- [Contribuir](https://github.com/Ratty123/CDMW-Full/blob/main/CONTRIBUTING.md)
- [Compilar desde el código fuente](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#build-from-source)
- [Pruebas](https://github.com/Ratty123/CDMW-Full/blob/main/tests/README.md)
- [Seguridad](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Contenido](#contents)

---

CDMW `0.11.0-alpha.27` · `435a6497b614`
