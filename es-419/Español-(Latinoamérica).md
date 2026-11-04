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
- [Biblioteca de códigos de error](#guide-error-code-library)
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
| Utilidades | [Gestión de mods](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#mod_management), [Explorador de formatos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#format_explorer), [Traducciones](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#translation_studio), [Investigación](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#research), y [Búsqueda de texto](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#text_search) |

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
- [Biblioteca de códigos de error](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-error-code-library)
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
- [Biblioteca de códigos de error](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#guide-error-code-library)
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
- Consulte [Configuraciones, archivos y dependencias](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#settings_files).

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
- [Inspector de prefabs](#prefab_inspector)
- [Editor de física HKX](#hkx_physics_editor)

</details>

<a id="archive_browser"></a>

### Explorador de archivos

- **Explorador de archivos** es la superficie de inspección en la aplicación para el paquete Crimson Desert datos.
- Puede explorar archivos en vista plana o de árbol, obtener una vista previa de muchos formatos compatibles directamente, extraer archivos y, para los flujos de trabajo compatibles, parchear los archivos del juego o escribir resultados sueltos listos para mods con soporte de confirmación y copia de seguridad.

> [!WARNING]
> - **Nota del primer escaneo:** conjunto **Configuración > Rutas > Ubicaciones de archivo > Juego/Paquete** primero.
> - La indexación de archivos complementarios global opcional puede llevar mucho tiempo porque lee muchos archivos complementarios de materiales para crear conexiones de textura inversa.
> - Si lo habilita, déjelo completar; El recuento de trabajadores y el comportamiento de la caché se configuran en **Configuración > Rendimiento**.

- Los análisis de la carpeta del juego ignoran .CrimsonModsCache y bin64/.CrimsonModsCache de forma predeterminada.
- Las listas de exclusión personalizadas guardadas no cambian.
- Para excluir la caché manualmente, agrega bin64/.CrimsonModsCache en **Configuración** > Rutas > Carpetas ignoradas y vuelve a cargar o actualiza los archivos del juego.
- No se elimina ningún archivo.

- Si falla un análisis, la ventana de error muestra la ruta del archivo afectado cuando el proceso en segundo plano la proporciona.
- Para una carpeta de mods o de copias de seguridad reconocida, Excluir carpeta y actualizar guarda esa carpeta en Carpetas ignoradas e inicia otro análisis.

> [!NOTE]
> - No se elimina ningún archivo.
> - Esta acción no se ofrece para archivos originales del juego ni para carpetas desconocidas; revisa Detalles y verifica la instalación si corresponde.

| Área | Para qué sirve | Acciones típicas |
| --- | --- | --- |
| Archivos empaquetados | Índice navegable de entradas de paquetes. | Filtrar, ordenar columnas, cambiar el tamaño de las columnas, cambiar Plano/Carpetas/Categorías, seleccionar archivos o carpetas y lea el **Estado** columna para estado de mod activo/original/duplicado sombreado. |
| Vista previa | Vista rápida del recurso seleccionado. | Ver imágenes, texto codificado por colores/resúmenes XML/HKX, resúmenes binarios, audio/video, modelos 3D y contexto de material derivado de archivo complementario. |
| Familia de recursos | Mapa de conexión bajo demanda para el recurso seleccionado. | Haga clic **Familia de recursos** para cargar u ocultar su lista de relaciones de texturas, archivos complementarios de materiales, esqueletos, animaciones, metadatos, paquetes, estado de resolución y recuentos de uso sin reducir el ancho de vista previa inicial. |
| Detalles | Metadatos y diagnósticos estructurados. | Verifique tamaños, compresión, etiquetas de paquetes, cadenas, resúmenes de importación, vista previa de diagnósticos y advertencias. |
| Buscador de elementos | Búsqueda visual de objetos respaldada por iteminfo, localización, íconos y relaciones de archivo. | Busca por nombre o categoría de objeto, explora íconos, vuelve a las entradas de los archivos y elige un origen de colocación entre los recursos de objetos resueltos. |
| Acciones de malla | Inspección, exportación y creación directa de malla. | Abre en Editor de malla, exporta OBJ/FBX y sus dependencias, inspecciona las referencias y mantén separados los flujos de trabajo de colocación/HKX no relacionados. |
| Colocación y animaciones | Revisión de animación y colocación de equipos. | Abre el espacio de trabajo dedicado desde Creación. Los archivos de física HKX se abren en el Editor de física HKX desde el menú Herramientas o el menú contextual del archivo. |

- Escanear las raíces de los paquetes y almacenar en caché el índice del archivo descubierto localmente.
- Filtrar por ruta, paquete, carpeta, función probable, tamaño y capacidad de vista previa, luego cambie entre navegación plana y en árbol según sea necesario.
- Usa el **Estado** columna para comprender duplicados de administradores de mods como DMM: las filas de mods activos anulan los originales, las filas sombreadas están presentes pero no la carga útil activa, y las filas de mods agregados no tienen contraparte original.
- Vista previa de DDS/imágenes admitidas, archivos tipo texto y recursos estructurados como `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, resúmenes de HKX/Havok, audio/video y recursos de modelos como `.pam`, `.pamlod`, y `.pac`.
- Extraer contenido seleccionado o filtrado a carpetas sueltas.
- Uso **Buscador de elementos** cuando un nombre/categoría/icono es mejor punto de partida que un camino crudo; Las categorías de armaduras y equipo para caballos se infieren a partir de nombres de objetos, ID y metadatos del juego cuando es posible.
- En el Buscador de elementos, selecciona Barcos para explorar equipo, planos y materiales de barcos. Marca Solo objetos del DLC para mostrar los objetos nuevos en cualquier categoría; se excluyen los objetos del juego base actualizados por el DLC. Los recuentos de las categorías reflejan la casilla y el filtro se recuerda al volver a abrir el buscador. Borrar lo restablece.
- Encontrarás los engranajes del Abismo que se insertan en ranuras en Progression / Reward, dentro de Skill o Stat. Las referencias a espacios de equipo no colocan estos objetos en categorías de armadura.
- Uso **Buscador de cuerpos y rostros** para explorar modelos y variantes de apariencia, incluidas criaturas y monturas, con miniaturas y una vista previa interactiva independiente.
- Inspecciona las texturas de los modelos referenciados, exporta las mallas compatibles como OBJ/FBX con dependencias, o abre una directamente en Editor de malla. Las operaciones de reemplazo/importación-vista previa, intercambio, edición de materiales y transferencia de herramientas de textura no son acciones de malla del Explorador de archivos.
- Uso [Colocación y animaciones](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#placement_studio) para revisar la ubicación de los equipos admitidos, los zócalos y los reemplazos de animaciones.
- Uso [Inspector de prefabs](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#prefab_inspector) para cambiar las piezas que forman un prefab y guardarlo como mod.
- Inspecciona y extrae las entradas DDS sin editarlas aquí, y restaura las copias de seguridad creadas por las operaciones de parcheo sin textura compatibles.
- Reemplaza sonidos y edita bancos de sonido como mods sueltos de DMM: **Importar WAV como mod suelto** en un `.wem`, y **Reemplazar sonido incrustado como mod suelto** o **Editar banco de sonido como mod suelto** en un `.bnk`. Los archivos del juego instalados no se modifican. Consulta [Guías del Explorador de archivos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#archive_guides).
- Usa Texturas para editar, recolorear, ampliar resolución y revisar sustituciones.

- DLC de octubre de 2026: escanea la carpeta completa del juego para incluir dlc/dlc_01.
- La exploración, la extracción y Crear objeto nuevo admiten las tablas compactas del juego base y del DLC.
- Las tablas vacías del DLC se omiten; las tablas incompletas con datos siguen impidiendo la carga.
- Crear objeto nuevo exporta carpetas de mod de DMM y paquetes de objeto .cdmw; otros administradores de mods no son compatibles desde la actualización.
- La modificación directa de archivos del juego y la instalación mediante superposiciones siguen sin estar disponibles.

> [!NOTE]
> Las comprobaciones de exportación no demuestran la compatibilidad dentro del juego.

Una tabla de extensiones PAMT compacta puede omitir el byte cero final si su tamaño declarado coincide exactamente.

> [!NOTE]
> Las tablas no válidas se siguen rechazando; la escritura en archivos de juego sigue sin estar admitida.

- El Buscador de elementos muestra los iconos y enlaces a modelos de barcos recuperados; si un icono no está disponible, conserva la ficha con una letra.
- El Buscador de cuerpos y rostros lee los nombres de personajes tanto del juego base como del DLC.

- El DLC incluye sus propias copias de unos 13.500 archivos base, sobre todo texturas, datos de niveles y modelos.
- El explorador de archivos, las vistas previas y los editores abren la copia del DLC, que se espera que el juego cargue en lugar del archivo base.
- La búsqueda por nombre de objeto también encuentra objetos del DLC.
- Los paquetes de texturas pueden reemplazar texturas que solo incluye el DLC; un paquete así requiere tener el DLC instalado.
- Las entradas de audio ofrecen **Importar** WAV como mod suelto, que escribe un mod suelto para DMM en lugar de modificar los archivos del juego.

Si la vista previa de un DDS muestra bytes sin procesar, abre Detalles e incluye en tu reporte la ruta del archivo y la línea que comienza con Decoded preview failed.

> [!NOTE]
> Las cadenas legibles por sí solas no identifican el error de decodificación.

- Los archivos preparados del archivo de juego y la caché de vistas previas DDS admiten rutas largas de Windows sin cambiar la configuración de Windows.
- Si el acceso sigue fallando, Detalles muestra el error del sistema operativo y la longitud de la ruta.

- Vuelve a abrir la entrada DDS o elige Actualizar para reintentar una vista previa fallida.
- La visualización de bytes sin procesar no se guarda como una vista previa correcta.

- No todos los formatos de archivo son editables.
- La compatibilidad con navegación y vista previa es más amplia que la compatibilidad con parches, así que utilice las acciones visibles junto a la vista previa para ver qué está disponible actualmente para la entrada seleccionada.

- Si las texturas referenciadas por un modelo no están disponibles, la vista previa muestra su geometría con el aviso Texturas no disponibles.
- No se reutilizan las texturas predeterminadas de otro material.

#### Exportación GLB / FBX / OBJ

1. Elige Exportar este modelo como GLB... para un modelo PAC, PAM o PAMLOD.

- GLB aparece primero para editar modelos con rig; FBX y OBJ siguen disponibles.
- GLB incluye los metadatos auxiliares y las texturas localizadas, además de los pesos cuando se resuelven el esqueleto y la correspondencia de huesos.

1. Mantén juntos los archivos auxiliares para la edición de ida y vuelta.
1. Revisa las advertencias: si falta el esqueleto o no se resuelve la correspondencia, la exportación no contiene pesos utilizables.

- OBJ solo contiene geometría.

La exportación OBJ admite caracteres chinos y otros caracteres no ingleses en los nombres de las carpetas y los archivos de salida, independientemente del idioma de la interfaz.

1. Seleccione filas de archivos PAC, PAM o PAMLOD con Ctrl o Shift. Se excluyen carpetas y otros tipos de archivo.
1. Para varios modelos, elige «Exportar por lotes los modelos seleccionados como GLB...» (o FBX u OBJ) en Exportar y luego una carpeta de salida.
1. Cada modelo recibe una carpeta nueva con sus archivos de referencia localizados. Las carpetas existentes se conservan. OBJ mantiene las coordenadas originales. La exportación PAC a GLB o FBX falla sin un esqueleto utilizable, salvo que Permitir exportar sin esqueleto esté activado.
1. Los modelos se exportan de uno en uno. Cancelar conserva las exportaciones completadas y detiene el trabajo restante. Revise los resultados finales de cada modelo y use Copiar informe para compartir fallos o advertencias.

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

#### Búsqueda inversa de referencias

1. Selecciona una textura, un sonido, un clip de animación, un espacio de mezcla, un gráfico de acciones o una secuencia, abre Familia de recursos y pulsa Buscar referencias para buscar en los archivos compatibles de los archivos del juego cargados.
1. Revisa Referencias confirmadas por separado de Coincidencias por nombre. Los archivos que hacen referencia aparecen en Utilizado por y Familia de recursos sin convertirse automáticamente en dependencias de exportación.

Referencias confirmadas identifica rutas explícitas o ID de medios de Wwise.

> [!NOTE]
> Un ID no identifica el idioma ni la sustitución de archivo utilizada en ejecución.

No se reconstruyen cadenas completas de eventos, música y activadores del juego.

Las búsquedas de sonidos revisan primero los bancos y los metadatos de texto.

> [!NOTE]
> Los ID de los bancos coinciden con nombres numéricos de archivos .wem; los sonidos con nombre necesitan una referencia a su ruta o nombre de archivo.

- Los gráficos de acciones, los espacios de mezcla y las secuencias guardan clips y subgráficos relativos a las carpetas desde las que el juego los lee.
- Esas rutas cuentan como referencias confirmadas, y la Familia de recursos de un gráfico de acciones muestra los clips, espacios de mezcla, subgráficos y prefabs que nombra.

#### Editar un gráfico de acciones

1. En Explorador de archivos, haz clic en **Gráficos de acciones** y elige **Buscar gráfico de acciones por personaje...**, selecciona la ranura de arma de un personaje y haz clic en **Editar gráfico**. También puedes hacer clic derecho en un gráfico de acciones (.paac) y elegir **Editar gráfico de acciones...**.
1. Debajo de cada ranura, el buscador muestra los gráficos que incluye el gráfico de esa ranura. El gráfico que se reproduce depende de las armas equipadas, así que revisa la ranura de ese equipamiento y sus gráficos incluidos: la pose de reposo de Kliff con dos armas viene de dualweapon_upper, que incluye su gráfico SubWeapon.
1. En la pestaña Animaciones, selecciona una animación. Cambia su clip o espacio de mezcla y haz clic en **Establecer para esta animación**; las otras animaciones que reproducen el mismo clip conservan el suyo.
1. **Usar duración del clip** ajusta el Fin del clip de la animación a la duración del clip del campo Clip. **Mostrar en el Explorador de archivos** busca ese clip para que puedas previsualizarlo mientras el editor sigue abierto.
1. Haz clic en **Otros gráficos que reproducen este clip...** para ver qué otros gráficos reproducen el clip seleccionado y qué personajes los usan. El juego elige un gráfico según el personaje y el arma en la mano, así que marca cada gráfico que deba cambiar y haz clic en **Cambiar en los gráficos marcados**; al exportar reciben el mismo cambio de clip en el mismo mod.
1. Escribe nuevos valores de tiempo en la columna Nuevo de Temporización. La velocidad del gráfico, encima de las pestañas, escala todo el gráfico.
1. Algunos movimientos, como esquivas y volteretas, pueden reproducirse desde el gráfico de la parte inferior del cuerpo del personaje (en Kliff, basic_lower). Si un cambio de tiempo no se ve en el juego, revisa también ese gráfico.
1. En Eventos de fotograma, selecciona un evento para cambiar su zócalo, parte de equipo, efecto, prefab o secuenciador, o el modo y el tiempo de transición de un evento de zócalo. Elige Solo esta animación o Todas las animaciones que usan este evento y luego haz clic en **Establecer campos del evento**.
1. En la pestaña Nombres y rutas, elige una tabla, selecciona una entrada y haz clic en **Reemplazar en todas partes** para cambiar cada uso en el gráfico.
1. Haz clic en **Aplicar y volver a leer**. Las tablas y la lista de cambios muestran ahora lo que contiene el gráfico editado.
1. Haz clic en **Exportar mod de DMM...**, ponle nombre al mod y haz clic en **Enviar a DMM**; luego actívalo en DMM y haz clic en Mount. **Guardar carpeta del mod...** escribe la misma carpeta del mod en otro lugar.
1. Para distribuir varios gráficos como un solo mod, exporta cada gráfico con el mismo nombre de mod y con Conservar los otros gráficos que ya tiene un mod con este nombre marcado. Para continuar un mod después, haz clic en **Gráficos de acciones**, elige **Abrir mod de gráficos de acciones...** y selecciona su carpeta.

Solo pueden cambiar los campos indicados arriba.

> [!NOTE]
> - Las ramas, las condiciones y el resto del contenido de los eventos de fotograma quedan como en el original, y las tablas compartidas commonactioninfo no se pueden editar.
> - CDMW avisa cuando un clip, espacio de mezcla o secuenciador no está en los archivos del juego, o cuando un nombre de zócalo, parte o efecto no está en el gráfico; un zócalo o una parte que el personaje no tiene no hace nada.

Si un clip nuevo es más largo o más corto, ajusta los tiempos de inicio y fin de la animación.

> [!WARNING]
> Los cambios de clip (al cambiar todos los gráficos que reproducen el clip), la velocidad del gráfico y las ventanas de velocidad funcionaron en el juego; los demás valores de tiempo y las ediciones de eventos aún no se han probado en el juego.

- Familia de recursos muestra los metadatos de eventos de un clip, su LOD de distancia y sus copias en otros idiomas de voz como Estructura de ruta.
- Un clip de sincronización labial y la línea de voz con el mismo nombre e idioma se emparejan como Nombre de la línea; ninguno de los dos archivos nombra al otro.
- Los detalles de los sonidos de Wwise muestran el códec, la duración, los puntos de bucle y los marcadores.

> [!NOTE]
> La búsqueda es de solo lectura y se puede cancelar.

Se omiten los archivos de más de 32 MiB; la búsqueda continúa en lotes acotados sin un límite fijo de bytes totales, hasta 2,000 resultados.

> [!NOTE]
> Revisa los recuentos de archivos omitidos, ilegibles y no compatibles; no encontrar coincidencias no significa que el recurso no se use.

#### Editar valores de tablas del juego

1. En el Explorador de archivos, haz clic derecho en una tabla de datos del juego (`.staticinfoheader` o `.staticinfobody`), como inventory o dropsetinfo, y elige **Editar valores de tablas del juego...**.
1. Elige una tabla y haz clic en **Cargar tabla**; luego selecciona una fila. Escribe parte de un nombre o una clave para filtrar las filas.
1. Selecciona un valor, escribe el nuevo valor y haz clic en **Establecer valor**. La lista de cambios reúne todos los cambios de este mod, en todas las tablas.
1. Asígnale un nombre al mod y haz clic en **Escribir mod de DMM…**, luego actívalo en DMM y haz clic en Mount.

- Los valores disponibles son el tamaño de las bolsas, la probabilidad de botín y las cantidades de los conjuntos de botín, la probabilidad de que un NPC suelte su equipo, la experiencia de cada nivel, el nivel y la reutilización de las habilidades, los aumentos de recompensa, los límites de mercenarios y las opciones de jugabilidad.
- La probabilidad de botín se expresa en millonésimas: 1,000,000 significa siempre.

> [!NOTE]
> - Las filas que cambia el DLC conservan los demás valores del DLC, y las filas que solo existen en el DLC no se pueden cambiar, porque DMM no acepta la copia de una tabla del DLC incluida en un mod.
> - Para distribuir cambios de tablas con un objeto nuevo, usa **Cambios en tablas del juego…** en el paso Estadísticas de Crear objeto nuevo; los paquetes de objetos (.cdmw) no los contienen.

Ninguno de estos cambios se probó en el juego.

#### Reemplazar sonidos y editar bancos de sonido

1. Para reemplazar un sonido, haz clic derecho en un `.wem` y elige **Importar WAV como mod suelto**, o haz clic derecho en un `.bnk` y elige **Reemplazar sonido incrustado como mod suelto** para elegir uno de los sonidos que contiene.
1. Elige el nuevo audio. Un `.wem` creado con tu propia instalación de Wwise se usa tal cual; el resto del audio se convierte en PCM sin comprimir con los canales y la frecuencia de muestreo del original, lo que ocupa varias veces más.
1. CDMW encuentra todos los bancos de sonido que reproducen ese sonido y los escribe junto con el nuevo archivo en un solo mod, para que los bancos describan el nuevo tamaño y formato. Esto puede tardar un minuto en el primer análisis de todos los bancos.
1. Para cambiar los valores guardados de un banco, haz clic derecho en un `.bnk` y elige **Editar banco de sonido como mod suelto**. Cambia el volumen, el tono, los filtros, los retardos, el número de bucles o los pesos de la lista de reproducción en la columna **Nuevo** o agrega o quita esas propiedades. También puedes agregar un sonido a un contenedor aleatorio (una copia de uno de sus sonidos que reproduce tu audio) o quitar uno.
1. Elige la carpeta de exportación, luego copia el mod en la carpeta de mods de DMM, actívalo y haz clic en Mount.

- En un bus, Volume solo afecta a los sonidos enviados directamente a ese bus; BusVolume es el volumen propio del bus.
- La música conserva la duración del clip del sonido original: un reemplazo más largo se corta y uno más corto va seguido de silencio. El mensaje de finalización lo indica.
- DMM trata los archivos de una carpeta de idioma (por ejemplo `sound\windows\english(us)\`) como una variante de idioma y solo los usa cuando ese idioma está seleccionado en DMM.

> [!WARNING]
> - **Límites:** CDMW no puede codificar Wwise Vorbis por sí mismo.
> - Una línea de voz con nombre (un `.wem` con un nombre en lugar de un número) solo acepta un archivo Wwise Vorbis `.wem`, porque el juego decide cómo se decodifica; reemplazar una todavía no se ha probado en el juego, ni tampoco quitar un sonido de un contenedor.
> - Se rechazan los sonidos que un banco solo transmite con un prefijo no reconocido o que se reproducen mediante las fuentes externas del juego.
> - Las ediciones de valores, las propiedades agregadas, los sonidos intercambiados, el PCM y los sonidos agregados a contenedores se probaron en el juego mediante DMM.

#### Agregar huesos a un esqueleto

1. Haz clic derecho en un archivo `.pab` de esqueleto y elige **Agregar huesos...**.
1. Elige el hueso del que colgarán los huesos nuevos, en el árbol o en las vistas frontal y lateral, y luego haz clic en **Agregar hueso hijo** o **Agregar cadena...** y define el desplazamiento de cada hueso nuevo.
1. Haga clic **Guardar como mod...** para escribir un paquete suelto listo para mod, o **Guardar borrador...** para continuar más tarde.
1. Para un objeto nuevo, elige en su lugar **Agregar huesos...** en la fila Esqueleto de Crear nuevo objeto, para que un modelo importado pueda ponderarse a los huesos nuevos y el objeto los incluya.

> [!WARNING]
> - **Experimental:** un esqueleto con huesos agregados no se ha probado en el juego.
> - Los huesos nuevos no tienen animación ni física propias, los huesos originales no se pueden renombrar, quitar ni reordenar, y otro mod que reemplace el mismo archivo de esqueleto anula los huesos agregados.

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

Las vistas previas conservan la forma facial seleccionada al compartir un esqueleto, y los rostros sin ajustes de forma conservan su geometría original.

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

#### Exportar rutas de archivos

- Elige Acciones > Exportar rutas de archivos... para guardar una referencia TXT o CSV sin extraer el contenido de los archivos.
- Elige Todos los archivos, Resultados filtrados, Archivos seleccionados (hasta 4,096) o Carpeta seleccionada (incluye subcarpetas). Las exportaciones filtradas y de carpetas usan la última búsqueda aplicada e incluyen las filas coincidentes fuera de la página visible.
- TXT escribe una ruta relativa al archivo contenedor por línea. CSV agrega las columnas filename, package y source_pamt. Se conservan las rutas duplicadas para distinguir las copias en distintos archivos contenedores.
- Todos los archivos incluye solo el catálogo cargado; las carpetas ignoradas siguen excluidas. Cancelar conserva el archivo de destino existente. La lista no agrega prefijos de instalación para administradores de mods.

#### Extraer o entregar

- Selecciona archivos de cualquier tipo con Ctrl o Mayús, haz clic derecho en una fila seleccionada y elige Extraer seleccionado. Se pueden combinar distintos formatos.
- Elige Extraer filtrados en Acciones o en el menú contextual de un archivo para extraer todos los resultados de la búsqueda aplicada, incluidas las páginas sin cargar. Aplica primero los filtros modificados con Buscar.
- Haz clic derecho en una carpeta y elige Exportar carpeta... para extraer su contenido coincidente y sus subcarpetas.
- Configura la carpeta de Extracto en **Ubicaciones de archivo** y revisa el destino y las opciones para archivos existentes. Los archivos conservan sus formatos y rutas de carpetas originales; la conversión OBJ/FBX es independiente.
- La selección de archivos individuales está limitada a 4096 filas. Para conjuntos más grandes, usa Extraer filtrados o Exportar carpeta....
- Las exportaciones esperan a que cada archivo esté en el disco antes de informar que terminaron. Desactiva **Configuración > Rendimiento > Seguridad de exportación** para exportar muchos archivos mucho más rápido; un corte de energía o un fallo del sistema justo después de una exportación así puede dejar algunos archivos exportados vacíos o incompletos.
- Extraiga las imágenes DDS compatibles cuando sea necesario y, a continuación, abra directamente la herramienta de texturas dedicada. Explorador de archivos mantiene el procesamiento de texturas fuera de su superficie de acción normal.

- El parche de archivo está intencionalmente separado de la navegación normal.
- Las acciones de parche solo aparecen para formatos compatibles y utilizan confirmación explícita más copia de seguridad/restauración cuando esté disponible.
- En su lugar, el audio se escribe como mods sueltos de DMM.

<a id="prefab_inspector"></a>

### Inspector de prefabs

- Un prefab enumera las piezas que forman un objeto o elemento del juego: su malla y otros archivos, sockets, efectos y la posición de cada pieza.
- El inspector de prefabs muestra esa lista y te permite cambiarla.
- Los archivos del juego nunca se modifican; el resultado se guarda como un mod.

#### Abrir un prefab

1. En el Explorador de archivos, haz clic derecho en un archivo .prefab y elige **Abrir el inspector de prefabs...** La barra de progreso muestra la lectura del archivo y la indexación de los archivos del juego.
1. Marca **Solo las filas que puedo cambiar** para ocultar todo lo que no puedes editar.

Cada objeto es un encabezado con sus archivos, textos y valores debajo.

#### Cambiarlo

- Haz doble clic en una ruta de archivo para escribir una nueva, o elige **Cambiar por otro archivo...** para elegir entre los archivos de ese tipo que hay en el juego. Se admite cualquier longitud.
- Haz doble clic en un texto, como el nombre de un socket, una etiqueta o un alias, para cambiarlo. Deja una fila vacía para borrarla.
- Haz doble clic en una posición para moverla, rotarla o cambiar su escala. Cada entrada de una lista de posiciones tiene su propia fila.
- Haz doble clic en un número, un interruptor o un vector para cambiarlo. Los valores cuyo formato no está confirmado, como los colores, se muestran pero no se pueden cambiar.
- Haz clic derecho en un objeto y elige **Duplicar este objeto** o **Eliminar este objeto**. Se aplican de inmediato, así que antes guarda o deshaz los cambios de las filas.
- Haz clic derecho en una fila y elige **Deshacer esta fila**, o haz clic en **Deshacer todos los cambios** para empezar de nuevo.

#### Guardarlo

1. Haz clic en **Guardar cambios...**, revisa la lista de cambios y las advertencias, y confirma.
1. Cierra la ventana y elige cómo guardar: **Paquete de objeto (.cdmw)...** crea un paquete de objeto nuevo para la página Mods, **Agregar a paquete de objeto...** agrega la edición a un paquete existente como su siguiente versión y **Carpeta de archivos sueltos...** crea una carpeta de mod para DMM.

Con **Agregar a paquete de objeto...**, el prefab puede usar una malla que agrega el objeto del propio paquete.

Para reutilizar ediciones, **Exportar JSON de edición de prefab...** las guarda como archivo de texto, e **Importar JSON de edición de prefab...** aplica uno al prefab seleccionado y ofrece las mismas tres formas de guardar.

> [!WARNING]
> - **Limitaciones:** La carga de prefabs editados en el juego no se ha probado.
> - Cerca del 0,5 % de los prefabs solo se leen en parte; en ellos, una ruta de archivo solo puede sustituirse por otra de la misma longitud exacta, y no se puede cambiar nada más.
> - Un paquete de objeto no se carga si una actualización del juego cambia el prefab original, si la edición se hizo sobre la versión de otro mod o si una ruta apunta a un archivo que no proporcionan ni el juego ni el paquete.
> - Los prefabs guardados con **Duplicar este objeto** o **Eliminar este objeto** en 0.11.0-alpha.31 o anterior están dañados; rehaz esas ediciones a partir de la copia del juego.

<a id="hkx_physics_editor"></a>

### Editor de física HKX

- El Editor de física HKX muestra un archivo de física de Havok de forma clara y guarda tus cambios como un mod de DMM.

1. Selecciona un archivo HKX en el Explorador de archivos y luego elige Herramientas > Física / HKX > Editar física HKX, o usa el menú contextual del archivo.

| Pestaña | Qué puedes cambiar |
| --- | --- |
| Descripción general | Qué es el archivo, cuántas articulaciones y nombres tiene, y los pasos para crear un mod. |
| Articulaciones | Cuánto se dobla, gira y oscila cada articulación del ragdoll o del sistema físico, en grados, y qué tan rígida es. La rigidez de todas las articulaciones se puede escalar a la vez. |
| Nombres | Nombres de cuerpos, huesos y articulaciones, de cualquier longitud. |
| Colisión | Un objeto puede tomar el archivo de colisión completo de otro del mismo tipo. |

#### Crear un mod de ragdoll

1. Selecciona un archivo en la carpeta character/bin__/havokphysics y abre el editor.
1. Elige una articulación en la pestaña Articulaciones y cambia sus valores. El valor original aparece junto a cada uno.
1. Haz clic en Guardar como mod de DMM, elige una carpeta y un nombre, luego activa el mod en DMM y haz clic en Mount.
1. Pruébalo en el juego y cambia una sola cosa cada vez.

> [!WARNING]
> - **Límites:** la física editada no se ha probado en el juego.
> - Las formas de colisión no se pueden redimensionar ni editar una por una, y no se pueden agregar cuerpos, articulaciones ni tela; ningún archivo HKX contiene tela.
> - Renombrar una sección del archivo, un esqueleto o un hueso puede hacer que un archivo deje de funcionar.
> - Guardar nunca modifica los archivos del juego.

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
- [Retomar un paquete](#new_item_studio-3)
- [Modelo y ubicación](#new_item_studio-4)
- [Estadísticas y precios](#new_item_studio-5)
- [Efectos y ventajas](#new_item_studio-6)
- [Distribución](#new_item_studio-7)
- [Salida](#new_item_studio-8)
- [Solución de problemas](#new_item_studio-9)

</details>

<a id="new_item_studio"></a>

**Crear nuevo objeto** crea un nuevo objeto de equipo o utilizable a partir de una plantilla de juego compatible.

- DLC de octubre de 2026: escanea la carpeta completa del juego para incluir dlc/dlc_01.
- La exploración, la extracción y Crear objeto nuevo admiten las tablas compactas del juego base y del DLC.
- Las tablas vacías del DLC se omiten; las tablas incompletas con datos siguen impidiendo la carga.
- Crear objeto nuevo exporta carpetas de mod de DMM y paquetes de objeto .cdmw; otros administradores de mods no son compatibles desde la actualización.
- La modificación directa de archivos del juego y la instalación mediante superposiciones siguen sin estar disponibles.

> [!NOTE]
> Las comprobaciones de exportación no demuestran la compatibilidad dentro del juego.

1. **Plantilla**: busca nombres internos, claves de objetos, tipos de equipos o cualquier nombre de idioma de juego disponible. La tabla muestra nombres en inglés cuando están disponibles.
1. **Identidad**: mantenga las ID asignadas o elija Manual. Se requieren nombres en inglés; las entradas de idioma de objetos que faltan vuelven al inglés.
1. **Modelo y ubicación**: conserva la plantilla o importa glTF, GLB, OBJ, DAE, FBX o ZIP. FBX necesita el convertidor configurado. Revise la ubicación, los materiales, las variantes, los tintes y el ícono.
1. **Estadísticas y precios**compara los valores sin procesar del juego con la plantilla. Las ediciones avanzadas de estadísticas siguen siendo experimentales.
1. **Efectos y ventajas**elige las ventajas del juego por separado de los efectos visuales. Cuatro ventajas es el límite predeterminado; de cinco a ocho requiere modo experimental. Aplique la colocación del efecto por etapas antes de planificar.
1. **Distribución**: revisa las tiendas, las recetas de fabricación, las fuentes de recompensas compatibles y los grupos de objetos. Las vías de distribución guardadas se incluyen en el plan final.
1. **Salida**: **Construir plan** es de solo lectura. Exporta una carpeta de mod de DMM o un paquete de objeto .cdmw.

Se conservan los zócalos válidos de la plantilla.

> [!NOTE]
> La transferencia de pesos de armadura requiere una plantilla compatible o un cuerpo donante verificado; desactiva la física de la plantilla y revisa las advertencias de **Construir plan**.

- Cada sección de malla está limitada a 65,535 vértices.
- Los tintes de modelos importados están desactivados de forma predeterminada.

Las superposiciones de archivos están desactivadas porque no son compatibles con la actualización del DLC.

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

### Retomar un paquete

- **Borradores y mods** muestra en la lista cada paquete de objeto .cdmw que guardas aquí.

1. Elige **Seguir editando** allí para volver a abrir el objeto con los ajustes con los que se guardó.

- Construye el plan y luego elige Actualizar el paquete retomado en el paso **Salida** para volver a guardarlo con la misma identidad.

- Un objeto retomado conserva el modelo terminado del paquete, con su colocación y sus materiales tal como se guardaron.
- Para cambiar su colocación, transparencia, superficie o ajustes de shader, vuelve a importar el modelo de origen.
- Un ícono personalizado cuya imagen se movió conserva el ícono del paquete hasta que elijas otra imagen.

<a id="new_item_studio-4"></a>

### Modelo y ubicación

1. Importa el modelo con sus texturas referenciadas.

- FBX utiliza el ejecutable de Blender configurado.

1. Revisa cada parte y variante; las armaduras necesitan pesos de skinning compatibles y una plantilla o cuerpo donante admitido.

> [!NOTE]
> Una sección no puede superar los 65.535 vértices.

> [!WARNING]
> Que la vista previa funcione no demuestra por sí solo que la exportación sea compatible.

- Para un modelo con esqueleto, elige **Pesos en la próxima importación** antes de importar.
- **Transferir desde plantilla** reemplaza los pesos del modelo por los de la plantilla; úsalo para un modelo que no se pesó con el esqueleto de este juego.

> [!NOTE]
> - Si su armadura no coincide con el esqueleto de la plantilla, el modelo se usa tal como se creó, así que revisa su colocación.
> - **Conservar pesos importados** mantiene tus pesos, pero solo sobre el propio esqueleto de la plantilla: elige **Exportar esqueleto GLB…** en la fila Esqueleto, pesa tu modelo con ese esqueleto en Blender y no muevas, gires ni reescales sus huesos ni apliques una pose como pose de reposo.

Un esqueleto distinto se rechaza, y el mensaje indica el hueso más desviado.

- La armadura y la ropa se colocan tal como se exportaron, sin giro ni escala automáticos, así que expórtalas de pie en el sistema de coordenadas del cuerpo del juego.
- **Ajustar a la plantilla** escala, gira y mueve el modelo sobre la plantilla; el resultado aparece en los valores de colocación, y **Restablecer rotación** deshace el giro.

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

<a id="new_item_studio-5"></a>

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

<a id="new_item_studio-6"></a>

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

<a id="new_item_studio-7"></a>

### Distribución

1. Elige cómo obtiene el jugador el objeto: una tienda, receta, recompensa o grupo de objetos compatible.
1. Revisa cantidades, precios, ingredientes y dependencias.

> [!WARNING]
> Los cambios de recetas y recompensas siguen siendo experimentales.

- Un registro de objeto válido sin una vía de distribución funcional puede no llegar a estar disponible durante una partida normal.

<a id="new_item_studio-8"></a>

### Salida

> [!NOTE]
> **Construir plan** es de solo lectura.

1. Revisa los archivos previstos, las advertencias y los errores antes de exportar.

> [!WARNING]
> - Carpeta del mod · DMM escribe una carpeta de mod para DMM (Definitive Mod Manager), con un ZIP opcional.
> - Agrega la carpeta en DMM y móntala allí.

- Las exportaciones para DMM incluyen los archivos de textura dentro del archivo del mod.
- Omiten meta/0.pathc porque DMM registra las texturas al montar el mod.

**Enviar a DMM** escribe el mismo mod directamente en la carpeta de mods de DMM.

> [!NOTE]
> La primera vez, elige la carpeta de DMM, la que contiene DMM.exe, si CDMW no la encuentra.

Luego activa el mod en DMM y haz clic en Mount.

1. Agregar a un mod existente amplía el paquete seleccionado.
1. Revisa los objetos y archivos incluidos antes de exportar.

- Paquete de objeto · .cdmw escribe un paquete portátil que conserva la identidad del objeto.

1. Agrégalo en la página Mods de Gestión de mods y elige **Enviar a DMM**; DMM lo carga en el juego.

<a id="new_item_studio-9"></a>

### Solución de problemas

- La primera lectura de los archivos después de que el juego o un mod los cambie comprueba el catálogo de archivos en caché con los archivos de índice del juego.
- Puede tardar hasta un minuto en una unidad lenta; las lecturas posteriores reutilizan el resultado hasta que los archivos vuelvan a cambiar.

> [!NOTE]
> Puede aparecer un error de estructura de ItemInfo después de un parche del juego que cambie los registros de objetos; los parches pequeños no siempre requieren una actualización de CDMW.

- Busca actualizaciones de CDMW y de los mods de objetos.
- Copiar informe de error incluye la tabla de origen y los detalles de lectura.
- Una estructura desconocida también puede indicar un mod desactualizado o datos dañados.

> [!NOTE]
> Si una importación indica que las posiciones de articulaciones en reposo no coinciden con el esqueleto del juego, la armadura del modelo no es el esqueleto de la plantilla.

1. Elige **Transferir desde plantilla** en **Pesos en la próxima importación**, o pesa el modelo con el esqueleto de **Exportar esqueleto GLB…** e impórtalo de nuevo.

- Las versiones anteriores a 0.11.0-alpha.25 ignoraban la armadura, así que un modelo que se importaba entonces puede rechazarse ahora.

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

- Los modelos muy grandes con muchos materiales componen sus materiales solo mientras quepan en el límite de texturas de 768 MiB.
- Las partes restantes muestran sus texturas simples del juego, y la línea de estado indica cuántas partes usan materiales simplificados.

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
> - Editar pesos requiere una estructura PAC LOD0 Exacta compatible y una paleta ósea resuelta; la herramienta independiente Esqueleto y pesos sigue oculta.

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
> Editar perfiles no crea guías de tela ni vínculos óseos, y el movimiento de vista previa no demuestra el comportamiento en el juego.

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
- Con la salida **Edición libre**, Finalizar edición de malla guarda el paquete por sí solo.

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

1. Revisa puños, axilas, cinturones y adornos finos antes de aplicar Bake; los pliegues complejos aún pueden necesitar ajustes manuales.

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
- Crear nuevo objeto muestra en la lista cada paquete de objeto .cdmw que guarda, con los ajustes con los que se guardó. Selecciona el paquete y elige **Seguir editando** para abrirlo en Crear nuevo objeto.
- Elige Agregar paquete de objeto... para un .cdmw guardado con una versión anterior o por otra persona. **Seguir editando** reconstruye entonces sus ajustes a partir del paquete. Los paquetes creados con otras herramientas, como los paquetes de prefab o de texturas, aparecen en la lista, pero no se pueden retomar.
- En un paquete de objeto, **Quitar de la lista...** conserva el archivo .cdmw y elimina solo sus ajustes guardados.

- Al abrir un archivo del juego que ya tiene borradores, CDMW pregunta primero, antes de cargar nada.

1. Elige Reanudar para el borrador más reciente, Empezar de cero para editar el archivo del juego o **Elegir un borrador...** para escoger otro.

- Tus borradores se conservan en cualquier caso.

- Si el juego cambió el archivo desde que se guardó el trabajo, CDMW pregunta antes de continuar desde su copia guardada de la versión anterior del archivo.
- El historial de Deshacer/Rehacer no se guarda.
- Un guardado anterior recuperado puede no incluir la edición más reciente.

<a id="mesh_editor-12"></a>

### Exportar archivo de malla

1. Abre **Salida** y elige Exportar….
1. Selecciona GLB (.glb), FBX (.fbx) u OBJ (.obj) y elige un nombre de archivo.

- GLB aparece primero para editar modelos con esqueleto; OBJ no incluye armadura ni pesos.

1. La exportación guarda los cambios actuales y sus archivos complementarios de CDMW sin finalizar la edición.
1. Mantén los archivos juntos.

- Para volver a importar un archivo editado con su archivo complementario, elige Abrir paquete en CDMW... y selecciona su carpeta.
- No está disponible la exportación separada a .gltf.

1. Para editar en otra aplicación, conserva el GLB, FBX u OBJ exportado junto con sus archivos complementarios de CDMW.

- El retorno exacto requiere identidades estables de vértices y articulaciones; los modificadores que cambian la topología pueden invalidarlo.
- En Blender, conserva los atributos _CDMW_VERTEX_ID para GLB o la capa UV CDMW_VERTEX_ID para FBX, exporta las mallas y el esqueleto deseados e incluye todas las influencias de huesos.

1. Sigue la guía de intercambio editable para los ajustes específicos del formato.

<a id="mesh_editor-13"></a>

### Construir mod

- **Construir mod** escribe paquetes de archivos sueltos para DMM (Definitive Mod Manager).
- Otros administradores de mods no son compatibles desde la actualización del DLC de octubre de 2026.

**Construir mod** incluye los archivos complementarios generados necesarios.

> [!NOTE]
> La exportación de una única malla puede no estar disponible si esos archivos no pueden acompañarla.

- No se sobrescriben carpetas de salida ni ZIP existentes.
- Si el resultado es incierto, inspecciona la salida final antes de reintentar con otro destino.

- Tras un **Ajuste**, **Construir mod** deja fuera el cuerpo al que se ajustó el atuendo, también en una pasada de edición posterior, así el mod cambia solo el atuendo y otros mods de cuerpo siguen funcionando.
- Para añadir también los cambios que hiciste en el cuerpo, activa **Incluir el cuerpo** en la ventana **Construir mod**.

1. Para verificar una exportación, vuelve a abrir la salida realmente terminada con sus dependencias y compara una edición conocida.

> [!NOTE]
> Abrir la entrada original del archivo o reanudar el editor activo no vuelve a leer los bytes exportados.

- La apariencia de la vista previa y la validación del paquete son independientes de las pruebas en el juego.

- **Exportar archivo de malla** escribe un recurso reconstruido por separado.
- Las superposiciones de archivos están desactivadas porque no son compatibles con la actualización del DLC.
- Grupo de archivo DMM escribe la malla como un grupo de archivos en una carpeta de paquete que DMM sirve por ruta; no se instala nada en el juego. Los peinados siempre se generan así, junto con su opción de barbería.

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

- **Colocación y animaciones** cambia dónde lleva un arma el personaje y sus animaciones, y guarda el resultado como mod para DMM.
- La vista 3D está a la izquierda; las pestañas de la derecha son **Posición**, **Animaciones**, **Editar animación**, **armadura**, **Tu mod**, **Avanzado** y **Ayuda**.

**Mover un arma a otro lugar del cuerpo**

1. Elige **Carácter** y **Arma** de arriba. Se selecciona la ranura correspondiente automáticamente.
1. encendido **Posición**, elige un lugar en **Se lleva en**. El arma se mueve allí al guardarla y recibe su propio punto de conexión para que nada más se mueva con ella.
1. Establecer **Mostrarlo** a **Guardar**, prueba armaduras en la pestaña **armadura** y pulsa **Comprobar intersecciones**.
1. Opcional: en **Animaciones**, selecciona **Usar las animaciones de otra arma…** para darle un desenvainado que llegue al lugar nuevo. Puedes ver cada archivo que se modificaría y observar el resultado antes de cambiar nada.

**Afinar la posición o el ángulo**

- **Posición > Ajuste fino** ya muestra el punto de conexión que sostiene el objeto tal como aparece en pantalla. Usa los botones **Mover** y **Paso**, escribe un **Ángulo**, o elige **Mover**, **rotar** o **Inclinación** y arrastra en la vista.
- La nota bajo el nombre del punto indica qué más se mueve con él. No se puede guardar un punto de conexión compartido por varias ranuras tras un cambio, porque las movería a todas; mueve el objeto con **Se lleva en** en su lugar.

**Cambiar una animación o crear una nueva**

1. Reproduce la animación en **Animaciones**, abre **Editar animación** y elige **Editar la animación en reproducción**. **Crear una nueva a partir de esta pose** crea en su lugar una nueva animación a partir de la pose en pantalla.
1. Elige un **Hueso**, o haz clic en su articulación en la vista, mueve el cabezal de reproducción en la línea de tiempo de la parte superior de la pestaña y **Girar** o **Mover** el hueso. Cada cambio crea un fotograma clave para ese hueso en ese instante, sumado a la animación; entre fotogramas clave, el hueso pasa suavemente de uno al siguiente. Arrastra un fotograma clave en la línea de tiempo para cambiarlo de instante o haz clic derecho en él para eliminarlo.
1. Para colocar una mano o un pie, usa **Alcanzar con una mano o un pie**: **Mover** la mano o el pie y el brazo o la pierna se doblará para llevarlo hasta ahí. **Fijar aquí** mantiene la mano o el pie en su lugar, como un pie en el suelo o una mano en una empuñadura, hasta que uses **Soltar aquí**. Si el cuerpo se aleja más de lo que alcanza el brazo o la pierna, la extremidad se estira hacia ese punto.
1. Cambio **Velocidad** o el tramo de la animación utilizado, reprodúcela al revés, mantén la pose final, cambia la **Distancia recorrida**, **Reflejar izquierda y derecha**, o toma una parte del cuerpo, como los brazos, de la animación seleccionada en **Animaciones**. El personaje muestra cada cambio en cuanto lo haces.
1. **Unir otra animación después de esta** reproduce la animación seleccionada en **Animaciones** justo después. Las dos se mezclan durante el **Fundido**, y el personaje continúa desde donde termina la primera, orientado en la misma dirección.
1. Para animar en Blender, elige **Exportar para Blender…**, importa el .glb en Blender, anima las articulaciones, exporta glTF 2.0 con la animación y elige **Importar de Blender…**. Los **huesos** se asocian por nombre.
1. comprobar **Reemplaza**, que indica la animación del juego que se reemplazará, y luego elige **Agregar a Tu mod**. El juego sigue solicitando ese archivo y recibe el nuevo movimiento; las copias para distancias lejanas (LOD) no se editan.

**Guardar el mod**

1. Abierto **Tu mod**. Cada cambio se explica con palabras sencillas; desmarca lo que quieras excluir o elimínalo.
1. Dale un nombre al mod y elige **Directamente en la carpeta de mods de DMM** o **Una carpeta que yo elija**, y luego pulsa **Guardar como mod**.
1. En DMM, marca el mod y pulsa Mount. El README.txt del mod indica qué comprobar en el juego.

> [!WARNING]
> **Avanzado** contiene la lista completa de puntos de conexión y lo que afecta cada uno, la creación de nuevos puntos, huesos impulsados (experimental: puede que el juego no lea estos archivos), Comportamiento del esqueleto, la redirección de gráficos de acción y los cambios exactos en archivos.

> [!WARNING]
> - **Experimental:** las animaciones editadas y nuevas, Alcanzar, Fijar, las uniones y los ajustes de tiempo, y los mods guardados desde **Tu mod** todavía no se han probado en el juego.
> - Comprueba el resultado en el juego antes de confiar en él.

Cada vez que se abre la pestaña, compara sus copias de los archivos del juego con el juego instalado y las renueva tras una actualización.

> [!NOTE]
> - Los cambios hechos antes de una actualización no se pueden guardar.
> - Las vistas previas y comprobaciones de esta herramienta no demuestran el comportamiento en el juego; prueba el mod en el juego.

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
1. Uso **Archivos coincidentes** para crear reglas de ruta exacta para excepciones cerca de la parte inferior.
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

**Abrir en el editor** abre una textura de forma explícita y sus cambios actuales siguen disponibles para crear paquetes.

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

- DMM (Definitive Mod Manager) carga los objetos de CDMW en el juego.
- Gestión de mods mantiene una lista de paquetes de objetos .cdmw y los envía a DMM como un solo mod.

1. En Mods, elige Agregar paquetes de objetos y selecciona los archivos .cdmw.
1. Selecciona los paquetes que quieres enviar, o no selecciones ninguno para enviarlos todos, y elige **Enviar a DMM**. La primera vez, elige la carpeta de DMM, la que contiene DMM.exe, si CDMW no la encuentra.
1. En DMM, activa el mod llamado CDMW items, haz clic en Mount e inicia el juego desde DMM.

- Los paquetes guardados antes de que se introdujera la extensión .cdmw terminan en .cditem.
- Se siguen cargando y no necesitan conversión.

- Al enviar de nuevo se reemplaza CDMW items.

1. Mantén todos tus objetos de CDMW en ese único mod: un mod de DMM incluye tablas completas de objetos y tiendas, así que dos mods de este tipo reemplazan los objetos del otro.

- Cada objeto conserva su ID de un envío al siguiente, así que las partidas guardadas vuelven a encontrar sus objetos; CDMW guarda los ID en la carpeta .cdmw dentro de la carpeta del juego.

Después de una actualización del juego, vuelve a enviar los objetos.

> [!NOTE]
> Un paquete que se rechaza por una dependencia del juego incompatible debe actualizarse primero en Crear objeto nuevo.

Un mod de DMM que reemplace las tablas de objetos o de tiendas puede ocultar los objetos de CDMW.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

- Ya no se ofrece la conversión de mods entre administradores de mods.
- Desde la actualización del DLC de octubre de 2026, CDMW escribe mods solo para DMM (Definitive Mod Manager), y los objetos nuevos también como paquetes .cdmw.

<a id="mod_packaging"></a>

### Empaquetado y salida de mods

- **Construir mod** escribe paquetes de archivos sueltos para DMM (Definitive Mod Manager).
- Otros administradores de mods no son compatibles desde la actualización del DLC de octubre de 2026.

La aplicación mantiene la salida del flujo de trabajo normal y el empaquetado listo para mods separados para que puedas revisar los resultados antes de colocarlos en un administrador de mods.

- **Raíz de salida** es la carpeta de resultados DDS normal para Flujo de trabajo de texturas.
- **Exportación lista para mods** escribe un árbol suelto con prefijo de paquete `manifest.json` y metadatos de administrador opcionales cuando ese modo de exportación está habilitado.
- **Administradores de mods de destino**: los paquetes se escriben para DMM. Los paquetes de mallas, texturas y objetos nuevos tienen estructuras y límites de compatibilidad distintos. Conserva la estructura de carpetas y los descriptores generados; no copies reglas de metadatos de otro flujo de trabajo.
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

1. Agregar a un mod existente amplía el paquete seleccionado.
1. Revisa los objetos y archivos incluidos antes de exportar.

- Paquete de objeto · .cdmw escribe un paquete portátil que conserva la identidad del objeto.

1. Agrégalo en la página Mods de Gestión de mods y elige **Enviar a DMM**; DMM lo carga en el juego.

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
- En Filtro de ruta, el texto normal coincide en cualquier parte de la ruta. Con \* o ? como comodines, \*.xml coincide con nombres de archivo y object/\* coincide con esa carpeta a cualquier profundidad.
- Con expresión regular activada, ^ y $ marcan el inicio y el final de cada línea.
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

Investigación de recursos estudia las texturas de la vista actual del Explorador de archivos: cómo se agrupan en conjuntos, qué tipo es cada textura, qué hace referencia a ellas y cómo se comparan tus texturas reconstruidas con las originales.

> [!NOTE]
> Solo lee los archivos y no cambia archivos del juego.

1. Carga los archivos en el Explorador de archivos y fíltralo a los archivos que quieras estudiar.
1. Abre Investigación de recursos en Utilidades y haz clic en **Actualizar investigación**. Conjuntos de texturas, Revisión de clasificación, Mapa de calor y Análisis de textura muestran esta captura hasta que vuelvas a actualizar; Referencias busca en el archivo empaquetado actual y Restricciones de UI tiene su propio escaneo.
1. Elige una página en la fila de pestañas. En la mayoría de las páginas, el panel Archivos empaquetados de la derecha muestra los mismos archivos; selecciona uno para verlo en vista previa. Revisión de clasificación y Análisis de textura muestran allí sus propios detalles.

| Página | Qué muestra | Qué hacer |
| --- | --- | --- |
| Conjuntos de texturas | Texturas relacionadas agrupadas en conjuntos y el tipo asignado a cada textura. | Selecciona un conjunto y haz clic en **Extraer conjunto seleccionado** para extraer juntas sus texturas y archivos sidecar. |
| Revisión de clasificación | Texturas que no se pudieron clasificar con certeza, con vista previa y los motivos de cada sugerencia. | Elige una etiqueta. En Guardar en, elige este archivo, los archivos desconocidos de esta familia o los archivos desconocidos de las familias seleccionadas. Quitar de borra de nuevo las etiquetas guardadas. |
| Referencias | Materiales, sidecars y archivos XML que apuntan a una textura, o las texturas que usa un material. | Haz clic en **Buscar referencias** en Archivos empaquetados o haz doble clic en un archivo. También puedes escribir una ruta del archivo y hacer clic en resolver. |
| Restricciones de UI | Texturas de UI cuyo tamaño en pantalla está fijado por un cuadro GetRect en el XML de UI del juego. | Haz clic en **Escanear referencias de UI Rect**. Escalar solo una textura así no la hace más grande en el juego. |
| Mapa de calor | Dónde se concentran las texturas, clasificadas por área del sistema, carpeta y paquete. | Pasa el cursor sobre una fila para ver rutas de ejemplo. |
| Análisis de textura | Cadenas de mip, mapas de normales y presupuesto de memoria de tus texturas reconstruidas comparadas con las originales. | En Texturas, configura las dos carpetas DDS, la de originales y la de tus texturas reconstruidas, y luego actualiza. Selecciona una fila para ver detalles o exporta el informe como CSV o JSON. |
| Notas | Tus propias notas y etiquetas sobre archivos empaquetados, resultados de Búsqueda de texto o archivos comparados. | Elige un destino, escribe la nota y haz clic en **Guardar nota**. Las notas se guardan junto al EXE. |

- Las etiquetas guardadas se quedan en esta PC.
- Los escaneos posteriores y las políticas de texturas usadas al compilar las reutilizan.

> [!WARNING]
> - Los tipos de textura y las referencias salen de nombres de archivo, rutas y archivos sidecar.
> - Trátalos como indicios para revisar, no como prueba de cómo el juego usa una textura.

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
- [Configuraciones, archivos y dependencias](#settings_files)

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

En el diseño «Compacto», selecciona Discord arriba de «Ayuda» en la barra lateral para abrir la invitación a la comunidad en tu navegador predeterminado.

<a id="settings_files"></a>

### Configuraciones, archivos y dependencias

La aplicación almacena su configuración local y el archivo caché junto al ejecutable. o pago de fuente local.

- El ejecutable portátil para Windows se llama CDMW.exe.
- Consulte la versión en Acerca de o en las propiedades del archivo en Windows; el archivo de configuración sigue llamándose CrimsonDesertModWorkbench.cfg.

- **Archivo de configuración**: `CrimsonDesertModWorkbench.cfg`
- **Caché de archivo**: `workspace/cache`
- **README**: `README.md`
- **Licencia**: `LICENSE`
- **Avisos de terceros**: `THIRD_PARTY_NOTICES.md`

#### Requisitos externos

- **cd-texture-dx.exe** se incluye y es necesario para la vista previa de DDS, la conversión de DDS a PNG, la vista previa de comparación y la reconstrucción de DDS.
- **Real-ESRGAN NCNN** y **chaiNNer** son servidores opcionales.

#### Referencias

- [Proyecto Microsoft DirectXTex](https://github.com/microsoft/DirectXTex)
- [página de descarga de chaiNNer](https://chainner.app/download/)
- [Real-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Desempaquetador Crimson Desert](https://www.nexusmods.com/crimsondesert/mods/62)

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

<a id="dds-raw-preview"></a>

### Bytes sin procesar en lugar de una vista previa DDS

`Showing raw stored bytes because the decoded preview path failed.`

- Esta advertencia puede aparecer para entradas DDS en el Explorador de archivos cuando falla la decodificación normal de la vista previa.
- CDMW muestra los bytes almacenados en el archivo en lugar de la imagen decodificada.

> [!NOTE]
> Es una advertencia sobre la vista alternativa, no un código de error numerado, y por sí sola no demuestra que el DDS esté dañado.

1. Abre Detalles para la entrada seleccionada.
1. Copia la línea completa del error, incluido el texto después de los dos puntos. `Decoded preview failed: ...`
1. Incluye en el reporte la ruta completa de la entrada del archivo, el paquete, la versión de CDMW y la acción que provocó la advertencia.

El error subyacente puede estar relacionado con la descompresión del archivo, la reconstrucción de un DDS parcial o el componente auxiliar DDS nativo.

> [!NOTE]
> Usa ese error para elegir el siguiente paso; esta advertencia sobre la vista alternativa no indica una solución universal.

`Readable strings from the first 128.0 KB of binary data:`

Son fragmentos imprimibles encontrados en datos binarios, no el error de decodificación.

> [!NOTE]
> Las cadenas ilegibles no identifican la causa.

`String scan truncated to keep the preview responsive.`

La búsqueda se detiene tras los primeros 128 KB para mantener la capacidad de respuesta de la vista previa.

> [!NOTE]
> Esto no significa que el propio archivo DDS esté truncado.

Consulta los errores y advertencias con código en la [Biblioteca de códigos de error](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_code_library).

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

<a id="guide-error-code-library"></a>

## Biblioteca de códigos de error

<details>
<summary>Índice de documentación</summary>

- [Biblioteca de códigos de error](#error_code_library)
- [Mensajes de error de archivos del juego](#error_messages_archive)
- [Mensajes de error de formatos de archivo](#error_messages_formats)
- [Mensajes de error de mallas y edición](#error_messages_mesh)
- [Mensajes de error de materiales](#error_messages_materials)
- [Mensajes de error de texturas](#error_messages_textures)
- [Mensajes de error de creación de objetos](#error_messages_items)
- [Mensajes de error de colocación y animación](#error_messages_placement)
- [Mensajes de error de paquetes y recuperación](#error_messages_packages)
- [Mensajes de error de objetos independientes y del cargador](#error_messages_independent)
- [Mensajes de error de traducción y proveedores](#error_messages_translations)
- [Mensajes de error de ajustes e inicio](#error_messages_settings)
- [Mensajes de error de capturas e investigación](#error_messages_capture)
- [Otros mensajes de error de la aplicación](#error_messages_other)
- [Errores de Windows y herramientas externas](#external_errors)

</details>

<a id="error_code_library"></a>

### Biblioteca de códigos de error

El índice completo de mensajes se guarda con este Wiki en los archivos siguientes porque GitHub limita el texto que puede mostrar una página. Incluyen todos los mensajes indexados, sus fuentes y grupos de resolución. El archivo JSON está destinado a herramientas de búsqueda y asistentes de IA.

[Índice completo de mensajes (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/index.json#sha256=1be1251eff56b3b8008bd32447c0c7856cf5212390932bb303d3c757d7a8de09)

Busca el código exacto del mensaje, del registro en directo o del informe de diagnóstico. Se distinguen mayúsculas y minúsculas. Un mismo código puede tener detalles diferentes; conserva el mensaje completo y la acción que lo provocó.

Esta biblioteca cubre los errores con nombre, resultados de validación y familias de códigos de CDMW en el código fuente documentado. Algunos códigos registrados están reservados y pueden no aparecer en todas las versiones. No atribuye significados de CDMW a errores arbitrarios de Windows, números de salida de procesos o errores de otros gestores.

Los diagnósticos se citan literalmente para facilitar la búsqueda, incluidos los mensajes en inglés. Las llaves indican valores que se rellenan al ejecutar o una familia de códigos. Las indicaciones que los rodean están traducidas. Los enlaces al código identifican el componente responsable; la versión instalada puede diferir del código publicado actualmente.

Lee la gravedad en el informe real: error, fatal y blocker suelen detener la operación afectada; warning requiere revisión; info y las capturas correctas no son fallos. Un resultado obsoleto suele descartarse para proteger el trabajo más reciente. Una comprobación correcta no demuestra apariencia, comportamiento en el juego ni compatibilidad de partidas guardadas.

Antes de reintentar una escritura, revisa el destino y el informe de recuperación. Conserva la entrada original y las copias de seguridad. No eludas un bloqueo de seguridad, borres archivos de recuperación ni reinstales mods repetidamente para quitar un código. Si la causa sigue sin estar clara, usa Informar de un problema e incluye el código, los detalles completos, la versión de CDMW, el gestor elegido y los pasos para reproducirlo.

El índice incluye errores sin código, rechazos de validación, advertencias y diagnósticos nativos o de programas auxiliares. Busca una parte distintiva del mensaje además de su código. Las llaves y los marcadores con porcentaje representan valores de ejecución, como rutas, números o errores previos; no son texto que debas escribir.

Cada grupo presenta posibles causas y soluciones, seguidas de los mensajes y los archivos de código que los generan. Una causa es una pista, no un diagnóstico demostrado por el texto. Sigue cualquier indicación más específica del error real. Un mismo mensaje puede proceder de distintas herramientas.

La auditoría incluye el Python de la aplicación, las herramientas de funciones y los programas Rust, C++ y .NET propios. Se excluyen pruebas unitarias, bancos de desarrollo, archivos generados y bibliotecas de terceros incorporadas. Una entrada puede pertenecer a un programa opcional o a una ruta protegida que tu versión instalada no utiliza.

Algunos fallos solo contienen una excepción, un mensaje del sistema, una respuesta del proveedor o una salida de subproceso recibidos durante la ejecución. Sus textos posibles no forman una lista finita de CDMW. La guía de errores externos explica cómo identificar el origen y conservar los detalles necesarios para el diagnóstico.

- [Mensajes de error de archivos del juego](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_archive)
- [Mensajes de error de formatos de archivo](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_formats)
- [Mensajes de error de mallas y edición](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_mesh)
- [Mensajes de error de materiales](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_materials)
- [Mensajes de error de texturas](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_textures)
- [Mensajes de error de creación de objetos](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_items)
- [Mensajes de error de colocación y animación](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_placement)
- [Mensajes de error de paquetes y recuperación](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_packages)
- [Mensajes de error de objetos independientes y del cargador](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_independent)
- [Mensajes de error de traducción y proveedores](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_translations)
- [Mensajes de error de ajustes e inicio](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_settings)
- [Mensajes de error de capturas e investigación](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_capture)
- [Otros mensajes de error de la aplicación](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#error_messages_other)
- [Errores de Windows y herramientas externas](https://github.com/Ratty123/CDMW-Full/wiki/Espa%C3%B1ol-%28Latinoam%C3%A9rica%29#external_errors)

<a id="errors-native_tools"></a>

<details>
<summary><strong>Identificadores de programas nativos y herramientas de funciones</strong></summary>

Estos identificadores proceden de programas nativos, tareas de texturas y validaciones de herramientas. Un nombre de enumeración o estado nativo numérico identifica al componente informante; no es un número de error de Windows. Consulta el mensaje y su sección de referencia para causas y soluciones. Si faltan informes o falla la publicación, revisa la salida del programa y el destino final antes de reintentar.

**`ArchiveError::Cancelled`**

- [Operaciones canceladas](#errors-recovery-cancelled)
- `operation cancelled`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::CountOverflow`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `archive table count is not representable`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::DecodedSize`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `decoded entry size mismatch: expected {expected}, actual {actual}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EmptyPath`**

- [No hay contenido para procesar](#errors-recovery-empty)
- `virtual path is empty for entry {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EntryTooLarge`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `archive entry exceeds configured limit ({actual} > {limit} bytes)`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::IndexTooLarge`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `archive index exceeds configured limit ({actual} > {limit} bytes)`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidArchiveRoot`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `invalid archive root: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPathOffset`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `invalid virtual path record at offset {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPayloadIndex`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `payload index {payload_index} is outside the PAZ table`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Io`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `I/O error: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Lz4`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `LZ4 block failed: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PartialDds`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `Partial DDS reconstruction failed: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathCycle`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `virtual path parent cycle at offset {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathLimit`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `virtual path exceeds configured depth or byte limit`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PayloadRange`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `payload range is outside {path}: offset={offset}, size={size}, file={file_size}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SourceChanged`**

- [Estado cambiado o desactualizado](#errors-recovery-stale)
- `source file changed during read: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SparseDds`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `Sparse DDS reconstruction failed: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::TooManyEntries`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `archive contains {actual} entries, exceeding configured limit {limit}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Truncated`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `archive index is truncated while reading {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedCompression`**

- [Operaciones no compatibles](#errors-recovery-unsupported)
- `unsupported archive compression type {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedEncryption`**

- [Operaciones no compatibles](#errors-recovery-unsupported)
- `unsupported archive encryption type {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`CDMW_ARCHIVE_BUFFER_TOO_SMALL`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `CDMW_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Fuente**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_FORMAT_ERROR`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `CDMW_ARCHIVE_FORMAT_ERROR = 3`

**Fuente**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_INVALID_ARGUMENT`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `CDMW_ARCHIVE_INVALID_ARGUMENT = 1`

**Fuente**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_IO_ERROR`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `CDMW_ARCHIVE_IO_ERROR = 2`

**Fuente**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_UNSUPPORTED`**

- [Operaciones no compatibles](#errors-recovery-unsupported)
- `CDMW_ARCHIVE_UNSUPPORTED = 4`

**Fuente**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Fuente**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_FORMAT_ERROR`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_FORMAT_ERROR = 3`

**Fuente**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT = 1`

**Fuente**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_IO_ERROR`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_IO_ERROR = 2`

**Fuente**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_UNSUPPORTED`**

- [Operaciones no compatibles](#errors-recovery-unsupported)
- `CDMW_FULL_ARCHIVE_UNSUPPORTED = 4`

**Fuente**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_MESH_AUTHORITY_REJECTED`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `CDMW_MESH_AUTHORITY_REJECTED = 2`

**Fuente**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL = 9`

**Fuente**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUSY`**

- [Archivos en uso](#errors-recovery-locked)
- `CDMW_MESH_INTERACTION_BUSY = 7`

**Fuente**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INTERNAL_ERROR`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_INTERNAL_ERROR = 11`

**Fuente**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_ARGUMENT`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_ARGUMENT = 1`

**Fuente**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_SIZE`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_SIZE = 2`

**Fuente**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_STATE`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_STATE = 8`

**Fuente**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REJECTED`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_REJECTED = 10`

**Fuente**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REVISION_MISMATCH`**

- [Estado cambiado o desactualizado](#errors-recovery-stale)
- `CDMW_MESH_INTERACTION_REVISION_MISMATCH = 6`

**Fuente**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_EXISTS`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_SESSION_EXISTS = 5`

**Fuente**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`**

- [Archivos o recursos ausentes](#errors-recovery-missing)
- `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND = 4`

**Fuente**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`**

- [Ajustes, esquemas y versiones](#errors-recovery-configuration)
- `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION = 3`

**Fuente**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`EmbeddedWindowError::InvalidParentHandle`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `embedded parent HWND is invalid`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnexpectedWindowHandle`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `the created window is not a Win32 window`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnsupportedPlatform`**

- [Operaciones no compatibles](#errors-recovery-unsupported)
- `embedded child windows are supported on Windows only`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::WindowHandleUnavailable`**

- [Archivos o recursos ausentes](#errors-recovery-missing)
- `the created window has no native HWND`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EvidenceError::DestinationExists`**

- [Salida existente o en conflicto](#errors-recovery-conflict)
- `destination already exists; refusing non-atomic replacement: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::InvalidDestination`**

- [No hay contenido para procesar](#errors-recovery-empty)
- `destination has no usable file name: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Io`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `I/O error: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Json`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `JSON error: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`FormatError::EmptyGeometry`**

- [No hay contenido para procesar](#errors-recovery-empty)
- `no validated renderable geometry was found`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidHeader`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `mesh header is invalid`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidIndex`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `mesh contains an out-of-range triangle index`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidMagic`**

- [Operaciones no compatibles](#errors-recovery-unsupported)
- `mesh container magic is unsupported`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidSkeleton`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `PAB skeleton hierarchy is invalid: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::NonFiniteGeometry`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `mesh contains non-finite decoded geometry`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ParDecompression`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `compressed PAR section failed to decompress: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ResourceLimit`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `mesh table exceeds configured resource limits`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::Truncated`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `{0} input is too small or truncated`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedExtension`**

- [Operaciones no compatibles](#errors-recovery-unsupported)
- `unsupported mesh extension`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedLayout`**

- [Operaciones no compatibles](#errors-recovery-unsupported)
- `unsupported or ambiguous mesh layout: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`HairError::Cancelled`**

- [Operaciones canceladas](#errors-recovery-cancelled)
- `Hair preparation cancelled`

**Fuente**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`HairError::Invalid`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `Invalid hair authoring state: {0}`

**Fuente**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`InteractionError::Busy`**

- [Archivos en uso](#errors-recovery-locked)
- `another modal operator already owns pointer input`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidShape`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `selection shape contains invalid coordinates`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidTransition`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `operator transition is invalid`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::Mesh`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::ShapeLimit`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `selection shape exceeds the retained-point limit`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::StaleSnapshot`**

- [Estado cambiado o desactualizado](#errors-recovery-stale)
- `interaction snapshot is stale`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`LoaderError::Busy`**

- [Archivos en uso](#errors-recovery-locked)
- `the bounded loader queue is busy`

**Fuente**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`LoaderError::Disconnected`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `the loader worker is no longer available`

**Fuente**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`MaterialSidecarError::InvalidEncoding`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `material sidecar is not valid UTF-8`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MaterialSidecarError::ResourceLimit`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `material sidecar exceeds the {MATERIAL_SIDECAR_MAX_BYTES}-byte resource limit`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MeshError::EmptyOperation`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `operation has no eligible elements`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::InvalidSource`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `source document contains an invalid vertex or face`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::Invariant`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `topology invariant failed: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::MissingLod`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `source document has no editable LOD`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::ResourceLimit`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `resource limit exceeded`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::StaleHandle`**

- [Estado cambiado o desactualizado](#errors-recovery-stale)
- `stale or missing element handle`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`OracleError::Cancelled`**

- [Operaciones canceladas](#errors-recovery-cancelled)
- `export cancelled`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::CountOverflow`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `resource count is not representable`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::DestinationExists`**

- [Salida existente o en conflicto](#errors-recovery-conflict)
- `output already exists: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Evidence`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `evidence error: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Io`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `I/O error: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Json`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `JSON error: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`RenderError::Device`**

- [Fallos gráficos y de renderizado](#errors-recovery-gpu)
- `wgpu device request failed: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::GpuFault`**

- [Fallos gráficos y de renderizado](#errors-recovery-gpu)
- `GPU rendering stopped: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidOverlay`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `overlay line geometry is invalid: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidSnapshot`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `draw snapshot material ownership is invalid: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::NoAdapter`**

- [Fallos gráficos y de renderizado](#errors-recovery-gpu)
- `no Direct3D 12 adapter is available`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::ResourceLimit`**

- [Fallos gráficos y de renderizado](#errors-recovery-gpu)
- `draw snapshot exceeds GPU index limits`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Surface`**

- [Fallos gráficos y de renderizado](#errors-recovery-gpu)
- `window surface creation failed: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFormat`**

- [No hay contenido para procesar](#errors-recovery-empty)
- `window surface has no supported format`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFrame`**

- [Fallos gráficos y de renderizado](#errors-recovery-gpu)
- `surface frame failed: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Texture`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `DDS texture upload failed: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`ReplayError::Interaction`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `interaction failed: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::InvalidOrdinal`**

- [Archivos o recursos ausentes](#errors-recovery-missing)
- `replay references an element ordinal that does not exist`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::Mesh`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`SessionError::InvalidManifest`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `CDMW session manifest is invalid: {0}`

**Fuente**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::InvalidPayload`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `CDMW session payload is invalid: {0}`

**Fuente**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Io`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `CDMW session IO failed: {0}`

**Fuente**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Json`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `CDMW session JSON failed: {0}`

**Fuente**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Protocol`**

- [Ajustes, esquemas y versiones](#errors-recovery-configuration)
- `CDMW session protocol failed: {0}`

**Fuente**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`TextureError::InvalidDimensions`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `DDS dimensions or mip count are invalid`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidHeader`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `DDS magic or header size is invalid`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidPixelPayload`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `RGBA8 pixel payload length does not match the requested DDS dimensions`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::ResourceLimit`**

- [Límites de recursos y formatos](#errors-recovery-limits)
- `DDS payload exceeds the {DDS_MAX_PAYLOAD_BYTES}-byte resource limit`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::Truncated`**

- [Archivos o recursos ausentes](#errors-recovery-missing)
- `DDS header is missing or truncated`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::TruncatedPayload`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `DDS mip payload is truncated`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedDecode`**

- [Operaciones no compatibles](#errors-recovery-unsupported)
- `DDS format is not supported for CPU material composition`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedUpload`**

- [Fallos gráficos y de renderizado](#errors-recovery-gpu)
- `DDS format or resource kind is not supported for direct 2D GPU upload`

**Fuente**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`accepted`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`access_denied`**

- [Acceso denegado](#errors-recovery-permission)

**Fuente**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`animation_family_mismatch`**

- [Fallos de salida y publicación](#errors-recovery-write)
- `{operation.operation_id} would write {command.game_path}, which is in the {family} family — not one of this equipment unit's target families ({', '.join(scope.allowed_animation_families)})`
- `{path} belongs to the {family} family, which is not one of the selected equipment unit's target families ({', '.join(sorted(allowed_families))})`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`animation_out_of_scope`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `{operation.operation_id} would replace {command.game_path}, which its own animation target allowlist does not name`
- `{path} would be replaced but is not in the operation's animation target allowlist`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`atomic_publication_failed`**

- [Fallos de salida y publicación](#errors-recovery-write)

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`case_left_behind`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `{link.part_name} ({link.role}) stays on its old socket while {unit.primary_part} moves; the two may separate or snap`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`case_not_handled`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `{unit.primary_part} moves but its {link.role} {link.part_name} was not, and no exception was confirmed`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_file_out_of_scope`**

- [Fallos de salida y publicación](#errors-recovery-write)
- `{path} changed but is not a descriptor file the selected operation may write`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_out_of_scope`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `{operation.operation_id} changed {command.target}, which its own allowlist does not name ({', '.join(scope.allowed_descriptor_parts) or 'nothing'})`
- `{part} changed but is not part of the selected operation (allowed: {', '.join(sorted(allowed_parts)) or 'none'})`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`destination_unrecorded`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `This placement operation did not record its destination socket, so the orientation zone check could not run`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`donor_risk`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`foreign_command`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `{operation.operation_id} carries commands from {', '.join(sorted(stray))}`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`invalid_decode_request`**

- [Operaciones no compatibles](#errors-recovery-unsupported)
- `unsupported output pixel type: {output_pixel_type}`

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_encode_request`**

- [Valores o selecciones no válidos](#errors-recovery-input)

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_path`**

- [Valores o selecciones no válidos](#errors-recovery-input)

**Fuente**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`invalid_png_input`**

- [Valores o selecciones no válidos](#errors-recovery-input)

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_report_json`**

- [Valores o selecciones no válidos](#errors-recovery-input)

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`io_error`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)

**Fuente**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`large_replacement`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `{len(changed.animation_paths)} animation files would be replaced`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`locked`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)

**Fuente**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing`**

- [Archivos o recursos ausentes](#errors-recovery-missing)

**Fuente**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing_input`**

- [Archivos o recursos ausentes](#errors-recovery-missing)
- `PNG input does not exist: {request.input_path}`

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`missing_job_results`**

- [Archivos o recursos ausentes](#errors-recovery-missing)
- `native report omitted {len(missing_jobs)} requested job(s)`

**Fuente**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report`**

- [Archivos o recursos ausentes](#errors-recovery-missing)

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report_items`**

- [Archivos o recursos ausentes](#errors-recovery-missing)

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`model_mismatch`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `The selected operations belong to different characters: {', '.join(sorted(models))}`
- `{operation.operation_id} is scoped to {operation.scope.model} but its equipment unit belongs to {unit.model}`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`native_decode_failed`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `native texture decode item failed`

**Fuente**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`native_helper_missing`**

- [Programas auxiliares ausentes o incompatibles](#errors-recovery-helper)

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`native_item_failed`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`nonzero_returncode`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`operation_conflict`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_unreviewed`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `The aim for {', '.join(sorted(borrowed_aims))} was borrowed or authored by hand and has not been marked reviewed`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_zone_mismatch`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `{command.target} hangs on {destination} ({want_zone}) but is aimed by {child}, which belongs to the {have_zone}`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`overwrite_rejected`**

- [Salida existente o en conflicto](#errors-recovery-conflict)
- `output exists and overwrite=false: {request.output_path}`

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`path_too_long`**

- [Límites de recursos y formatos](#errors-recovery-limits)

**Fuente**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`placement_missing`**

- [Archivos o recursos ausentes](#errors-recovery-missing)
- `{operation.operation_id} is a placement operation but records no route change, so nothing would move`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_blocked`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `The operation contains blocked preparation checks`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_invalid`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `The operation preparation record is invalid`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_mismatch`**

- [Datos de archivo no válidos o incompletos](#errors-recovery-format)
- `The operation payload differs from its reviewed preparation`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_source_changed`**

- [Estado cambiado o desactualizado](#errors-recovery-stale)
- `Preparation source changed; refresh and prepare the operation again: {path}`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preview_deferred_by_environment`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`shared_socket_modified`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `{socket_name} is used by {', '.join(users)} and was changed in place; clone it and reroute only this operation's rows`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`socket_file_out_of_scope`**

- [Fallos de salida y publicación](#errors-recovery-write)
- `{operation.operation_id} changed {command.game_path}, which its own allowlist does not name`
- `{path} changed but is not a socket file the selected operation may write`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`undefined_socket`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)
- `{command.target}.{command.field_name} points at {command.text}, which no packaged file defines`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unknown_operation`**

- [Valores o selecciones no válidos](#errors-recovery-input)
- `Operation {oid} is not in the session history, so it cannot be packaged`

**Fuente**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unsafe_dds_input`**

- [Fallos inesperados o transmitidos](#errors-recovery-internal)

**Fuente**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Operaciones de archivos de juego</strong></summary>

Estos códigos proceden del proceso de archivos, su conexión con CDMW o la recuperación del catálogo. La lectura, consulta o exportación afectada se detiene; el error por sí solo no implica corrupción. Revisa la ruta y la etapa indicadas. Cierra operaciones de archivos que compitan, comprueba el acceso y el espacio libre y reintenta. Tras actualizar el juego o los mods, vuelve a analizar las fuentes actuales. Si faltan auxiliares o son incompatibles, usa una distribución completa de CDMW con componentes coincidentes. Los bloqueos, errores de protocolo o tiempos de espera repetidos requieren el informe copiado.

**`backend_incompatible`**

- El auxiliar o su biblioteca no funciona con esta versión o arquitectura. Usa componentes coincidentes.

**Fuente**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`backend_unavailable`**

- `The standalone archive backend is unavailable.`

**Fuente**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/controller.py), [`filter_workers.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/filter_workers.py), [`scan_lifecycle.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/scan_lifecycle.py)

**`client_shutdown`**

- `Archive backend request stopped during application shutdown.`

**Fuente**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`dispatch_failed`**

- CDMW no pudo enviar la solicitud al archivo. Revisa la excepción y reintenta tras restablecer la conexión.

**Fuente**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`duplicate_request`**

- `The request id is already active.`

**Fuente**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`file_sharing`**

- [Archivos en uso](#errors-recovery-locked)

**Fuente**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_archive`**

- El lector nativo rechazó el formato del archivo. Comprueba que los archivos de índice y datos correspondan entre sí; el código por sí solo no demuestra corrupción.

**Fuente**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_data`**

- El proceso encontró datos con una estructura inesperada. Conserva la entrada e incluye los detalles en un informe.

**Fuente**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_result`**

- `Archive backend returned an invalid result.`

**Fuente**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`invalid_stream_payload`**

- `Archive backend returned an invalid {kind} payload.`

**Fuente**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`item_names_unavailable`**

- No se pudo preparar el catálogo de nombres de objetos. Revisa el origen o la advertencia de indexación y vuelve a analizar.
- `Item-name indexing did not produce an available catalogue.`

**Fuente**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`remote_finder_warmup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/remote_finder_warmup.py)

**`operation_timeout`**

- [Tiempos de espera agotados](#errors-recovery-timeout)

**Fuente**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`permission_denied`**

- [Acceso denegado](#errors-recovery-permission)

**Fuente**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`process_start_failed`**

- `Archive backend process failed to start: {detail}`

**Fuente**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`protocol_failure`**

- La reportación con el proceso de archivos fue inválida o incompleta. Reinicia con componentes compatibles y reporta los fallos repetidos.

**Fuente**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`protocol_mismatch`**

- `Unsupported worker protocol version.`

**Fuente**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`query_recovery_failed`**

- `Archive query could not be retried after worker restart.`
- `Recovered query could not be dispatched.`
- `Recovered query target has an unsupported payload.`

**Fuente**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_fingerprint_changed`**

- `Archive sources changed while the worker was restarting; stale queries were not retried.`

**Fuente**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_open_failed`**

- `Archive session reopen could not be dispatched.`

**Fuente**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_session_missing`**

- `Archive session could not be reopened after worker restart.`

**Fuente**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`request_stalled`**

- `Archive operation stopped making progress for five minutes.`

**Fuente**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`source_missing`**

- [Archivos o recursos ausentes](#errors-recovery-missing)

**Fuente**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`stale_generation`**

- `Archive backend request was superseded before dispatch.`
- `Archive backend response was invalidated by a newer UI generation.`

**Fuente**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`stale_response`**

- `Archive backend response correlation failed.`

**Fuente**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`startup_timeout`**

- El auxiliar de archivos no estuvo listo dentro del plazo de inicio. Comprueba archivos ausentes, bloqueos de seguridad y el final del registro de diagnóstico.
- `Archive backend did not become ready within 10 seconds.`

**Fuente**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unknown_error`**

- El componente no proporcionó un código reconocido. Conserva el mensaje completo y el informe.

**Fuente**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`unsupported_ignored_folders`**

- `The archive backend does not support custom ignored folders. Update or rebuild CDMW before scanning with these exclusions.`

**Fuente**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unsupported_operation`**

- [Operaciones no compatibles](#errors-recovery-unsupported)
- `Unsupported worker operation '{request.Operation}'.`

**Fuente**: [`WorkerRuntime.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerRuntime.cs), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_crashed`**

- `Archive backend stopped unexpectedly.`
- `The archive worker exited before this operation could start.`
- `Unresponsive archive worker is being stopped.`

**Fuente**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`worker_failure`**

- Se produjo una excepción no clasificada en el proceso auxiliar. Hace falta el detalle completo para diagnosticarla.
- `Archive backend request failed.`

**Fuente**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_missing`**

- Falta el ejecutable de archivos o una biblioteca necesaria. Restaura una instalación de CDMW completa y con versiones coincidentes.

**Fuente**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`write_failed`**

- `Archive backend request could not be written.`

**Fuente**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Ejecución del Editor de mallas</strong></summary>

Estos códigos estables identifican entrega de materiales, cambios de vista, sesiones de edición, escritura y publicación de paquetes. Si faltan texturas, resuelve las dependencias importadas. Si falla el renderizador, conserva un borrador finalizado y vuelve a abrir el editor. Espera las ediciones pendientes; deshaz una edición rechazada o vuelve a la última malla aceptada. Revisa la salida antes de reintentar una generación fallida. Los códigos de generación obsoleta suelen descartar respuestas antiguas y no requieren acción salvo que también esté atascada la operación actual.

**`EDIT_FINISH_PENDING_COMMANDS`**

- Finalizar espera órdenes de edición pendientes. Deja que terminen antes de finalizar.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_REQUEST_STALE`**

- La respuesta de edición pertenece a una solicitud anterior y no puede modificar la malla actual.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SELECTION_GENERATION_MISMATCH`**

- La selección pertenece a otra generación de malla. Vuelve a seleccionar la geometría deseada.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SESSION_RECOVERY_REQUIRED`**

- La sesión de edición no puede continuar con seguridad. Vuelve a la última malla aceptada o al borrador guardado.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_COMPILE_FAILED`**

- Falló la compilación del material. Revisa el detalle del compilador y reintenta con ese material.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_IMPORT_MANIFEST_MISSING`**

- Faltan metadatos de las texturas importadas. Resuelve las texturas o impórtalas de nuevo con su manifiesto.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_NO_TEXTURE_RESOURCES`**

- No se encontraron recursos de textura utilizables. Revisa la importación y las rutas.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_SEND_FAILED`**

- La actualización del material no llegó al renderizador. Vuelve a abrir el editor y reintenta.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_STALE`**

- Un resultado de material más reciente ha sustituido a este; se ignora el resultado obsoleto.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_REQUIRED_TEXTURE_MISSING`**

- Falta una textura necesaria. Restaura el archivo o resuelve de nuevo la dependencia.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_ACK_TIMEOUT`**

- El renderizador no confirmó a tiempo la actualización. Reintenta con ese material y reporta los tiempos de espera repetidos.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_UPDATE_REJECTED`**

- El renderizador rechazó una actualización de material. Revisa el motivo antes de reintentar.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_ATOMIC_COMMIT_FAILED`**

- No se pudo publicar el paquete preparado. Revisa el destino, los permisos y el error completo antes de reintentar.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_RESOURCE_REFERENCE_MISSING`**

- El paquete hace referencia a un recurso ausente. Restaura la dependencia antes de volver a generarlo.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_GENERATION_RETIRED`**

- La respuesta procede de una instancia retirada del renderizador y se ignora.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_PROCESS_UNAVAILABLE`**

- El renderizador no está ejecutándose o no responde. Conserva el trabajo aceptado y vuelve a abrir el editor.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_SEND_FAILED`**

- La solicitud del modo de vista no llegó al renderizador. Vuelve a abrir el editor.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_STALE_UPDATE`**

- La respuesta del modo de vista pertenece a un estado anterior y se ignora.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_EXACT_WRITER_REQUIRED`**

- No está disponible el escritor exacto requerido. Usa una salida compatible; no fuerces la escritura.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`**

- La salida reconstruida no coincide con la firma de formato esperada. Detente y reporta el fallo de comprobación.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_PROVENANCE_MISSING`**

- La escritura no puede demostrar el origen de la geometría editada. Vuelve a la malla aceptada y su paquete editable correspondiente.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_TOPOLOGY_UNSUPPORTED`**

- El cambio de topología no se puede escribir con seguridad por esta vía. Deshazlo o usa Free Edit.

**Fuente**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topología y procedencia</strong></summary>

La reconstrucción exacta exige demostrar la relación entre la geometría editada y la malla original. Estos bloqueos rechazan la salida si falla esa relación, la estructura admitida o la conservación de bytes. Deshaz el cambio no admitido o recupera el paquete editable original; usa Free Edit para un paquete de edición externo cuando no sea posible generar una salida exacta para el juego. No inventes identidades de vértices ni elimines las comprobaciones de procedencia. Cada sección PAC admite hasta 65.535 vértices y cada fila de pesos admitida, seis influencias positivas.

**`TOPOLOGY_BOUNDS_EXCEED_SOURCE`**

- La geometría reconstruida supera los límites admitidos por la estructura original.

**Fuente**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_CONTRACT_UNSUPPORTED`**

- La versión o estructura del contrato de topología no es compatible.
- `Topology {label} {parsed} is negative.`

**Fuente**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`**

- La edición dejaría vacía una submalla, algo que esta vía de reconstrucción no admite.
- `A topology result must keep at least one triangle.`
- `An empty topology result cannot retain triangles.`

**Fuente**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_FACE_ORIGIN_INVALID`**

- Una cara de salida no tiene una correspondencia válida con la cara original.
- `Output triangle {position} names pre-operation face {face_index} outside [0, {previous.output_face_count}).`

**Fuente**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_OPERATION_NOT_REBUILDABLE`**

- Esta operación de topología está fuera del conjunto admitido por el escritor exacto.
- `Topology provenance was submitted without an authorized topology change.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py), [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`**

- La sección supera la capacidad de vértices o índices de PAC.

**Fuente**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROTECTED_BYTES_DIVERGE`**

- Han cambiado inesperadamente bytes que la escritura exacta debe conservar.

**Fuente**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROVENANCE_REQUIRED`**

- La edición carece de una procedencia válida respecto a la geometría original.

**Fuente**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_REVISION_DISCONTINUOUS`**

- Los cambios de topología encadenados no forman un historial continuo de revisiones.

**Fuente**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`**

- Un vértice derivado necesita más influencias de huesos de las que admite la fila.

**Fuente**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_VERTEX_ORIGIN_INVALID`**

- Un vértice de salida tiene índices de origen o pesos de mezcla no válidos.
- `Output vertex {index} has more than one blend derivation.`
- `Output vertex {output_index} copies pre-operation vertex {copy_index} outside [0, {previous_count}).`
- `Output vertex {output_index} has neither a copy source nor a blend derivation.`
- `Output vertex {output_index} is both a copy and a blend derivation.`
- `Topology weight {value} is not a real number.`
- `Topology weight {value} must be finite and strictly positive.`
- `Vertex blend factor {parsed_factor} must lie strictly between 0 and 1.`
- `Vertex blend for output vertex {index} references a pre-operation vertex outside [0, {previous_count}).`
- `Vertex blend must carry index, left, right, and factor; got {len(values)} value(s).`
- `Vertex blend names output vertex {index} outside [0, {output_vertex_count}).`
- `Vertex blend(s) {missing} do not correspond to a derived output vertex.`
- `Vertex origin has no parents.`
- `Vertex origin has {len(raw_parents)} parent(s) but {len(raw_weights)} weight(s).`
- `Vertex origin merged to a non-positive parent weight.`
- `Vertex origin normalization produced a non-positive weight.`
- `Vertex origin parent {parent} is outside the original vertex range [0, {original_vertex_count}).`
- `Vertex origin weights do not sum to a positive total.`
- `Vertex origin weights sum to {math.fsum(normalized)} after normalization.`

**Fuente**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Validación e importación de mallas</strong></summary>

Estos resultados proceden del análisis de mallas, la revisión de importación, la validación de operaciones y las comprobaciones de exportación. Un bloqueo impide la reconstrucción afectada; las advertencias y diferencias necesitan revisión. Corrige la parte, cara, vértice, material o archivo auxiliar indicado y vuelve a validar. Conserva originales y datos de identidad coincidentes. Restaura los archivos auxiliares eliminados o usa una edición compatible en vez de forzar una sustitución incompatible. Si también falla una entrada válida sin modificar, indícalo en el informe.

**`BONE_DATA_CHANGED`**

- `A direct topology vertex did not preserve its original bone indices or weights.`
- `Bone indices or weights changed.`
- `Topology output does not carry one skin row per output vertex.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`EMPTY_MESH_ASSET`**

- `MeshAsset has no LODs.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`FALLBACK_SCAN_REBUILD_BLOCKED`**

- `Fallback-scan mesh layouts are preview-only until explicitly overridden.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_INDEX_RANGE`**

- `Index buffer references a missing vertex.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_VERTEX_POSITION`**

- `Vertex position is NaN, infinite, or malformed.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`LOD_COUNT_CHANGED`**

- `LOD count changed.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`MATERIAL_SLOT_COUNT_CHANGED`**

- `Material slot count changed.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`NORMAL_DATA_MISSING`**

- `Original normals are not preserved.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`RAW_VERTEX_RECORDS_CHANGED`**

- `A derived topology vertex must not carry a synthesized raw record.`
- `A direct topology vertex did not preserve its original raw record.`
- `Original raw vertex records were not preserved.`
- `Topology output does not carry one raw vertex record entry per output vertex.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_COUNT_CHANGED`**

- `A topology-changed submesh must retain the original source index count.`
- `Submesh source index count changed.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_MAP_MISSING`**

- `A topology-changed submesh must leave the same-count source index map empty.`
- `Each edited index must map back to an original source index.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_MAP_MISSING`**

- `Each edited vertex must map back to an original source vertex.`
- `Topology source vertex map does not match the validated vertex origins.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_OFFSET_CHANGED`**

- `A derived topology vertex must report no original record offset.`
- `A direct topology vertex did not preserve its original record offset.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_COUNT_CHANGED`**

- `Submesh count changed.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_INDEX_COUNT_CHANGED`**

- `Submesh index count changed.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_VERTEX_COUNT_CHANGED`**

- `Submesh vertex count changed.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`TANGENT_DATA_MISSING`**

- `Original tangent data is not preserved.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_FIELDS_CHANGED`**

- `Unknown submesh fields were not preserved.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_SECTIONS_CHANGED`**

- `Unknown binary sections were not preserved.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UV_DATA_MISSING`**

- `Original UV channel is not preserved.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`VERTEX_STRIDE_CHANGED`**

- `Original vertex stride changed.`

**Fuente**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`blocked_edit_operation`**

- `Edit operation is blocked by default: {name}.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`bone_weight_row_mismatch`**

- `Bone index and weight row lengths differ.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`bounds_mismatch`**

- `Geometry extends outside stored mesh bounds; update bounds before export.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`capture_file_collected`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`capture_file_timeout`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`degenerate_face`**

- `Face uses the same vertex more than once.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`disallowed_edit_operation`**

- `Edit operation is not allowed by sidecar rules: {name}.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`duplicate_face`**

- `Duplicate triangle found.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_mesh`**

- `Mesh has no parts to export.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_part`**

- `Mesh part has no vertices.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`existing_game_window_running`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`hair_output`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`import_failed`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`mesh_pipeline.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/mesh_pipeline.py)

**`inferred_parse_confidence`**

- `Parser confidence is inferred; verify the no-op round-trip before final rebuild.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_index`**

- `Vertex references an invalid or missing bone.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_weight`**

- `Vertex has an invalid bone weight.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face`**

- `Face is not a valid triangle.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face_index`**

- `Face references a missing vertex.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_operation_submesh`**

- `Edit operation targets a missing submesh.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`invalid_safe_skin_weight_row`**

- `Safe PAC skin-weight rows must contain one to six unique slots from the original palette and finite, nonnegative normalized weights.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_vertex_position`**

- `Vertex position is missing or non-finite.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`large_scale_bounds`**

- `Mesh bounds are very large; verify scale before export.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_count_changed`**

- `LOD count changed; LOD replacement is blocked by default.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_identity_changed`**

- `LOD identity metadata was not preserved.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_submesh_count_changed`**

- `LOD submesh count changed; topology replacement is blocked by default.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_changed`**

- `Material slot changes are blocked by default; preserve the original material unless an explicit safe material operation exists.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_changed`**

- `Material slot count changed; material replacement is blocked by default.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_mismatch`**

- `Edited part count differs from original material slot count.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`mesh_edit_dotnet_save_failed`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`tab_dotnet_launch.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_dotnet_launch.py)

**`missing-sidecars`**

- `Material sidecars were not resolved. Import can continue, but texture bindings may be incomplete.`

**Fuente**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing-uvs`**

- `Missing UVs can make textures invisible or incorrect in-game.`

**Fuente**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing_edit_operation`**

- `Edit operation is missing.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`missing_edit_operations`**

- `Imported OBJ sidecar rebuild requires explicit Mesh Editor v2 edit operations.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_material_slot`**

- `Mesh part has no material slot.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_normals`**

- `Normal count does not match vertex count.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_referenced_texture`**

- `Referenced texture is not available: {texture}.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_skeleton_metadata`**

- `Skinned mesh export needs linked skeleton metadata before export.{detail}`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_tangents`**

- `Tangents/bitangents are missing; generate them before final export if the target shader needs them.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_texture_reference`**

- `Mesh part has no referenced texture.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_not_passed`**

- `No-op round-trip status is {status}; rebuild is blocked.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_tolerant_differences`**

- `No-op round-trip passed with documented non-identical bytes.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_unexpected_differences`**

- `No-op round-trip has unexpected byte differences.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`operation_source_map_invalid`**

- `Same-count edit operation source vertex map contains invalid entries.`
- `Topology edit operation source vertex map contains invalid entries.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_source_map_missing`**

- `Safe edit operation requires a source vertex map for every edited vertex.`
- `Topology edit operation requires one source vertex map entry per output vertex.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_vertex_count_mismatch`**

- `Edit operation expected {operation.vertex_count} vertices but {target_description}.`
- `Topology edit operation expected {operation.vertex_count} vertices but submesh has {actual}.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`original-sidecar-baseline-missing`**

- `The tool could not recover the original archive sidecar bindings for one or more selected targets, so binding-level compatibility checks are incomplete.`

**Fuente**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`paired-pamlod-restored`**

- `Paired PAMLOD rebuild is prepared for {paired_lod_path}.`

**Fuente**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`part_has_no_faces`**

- `Mesh part has no faces and will not render.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`pasted_copy_not_exact`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`mesh_pac_paste_fold.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_pac_paste_fold.py)

**`pose_completed`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_failed`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_skipped`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_unknown`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`preserved_unnormalized_bone_weights`**

- `Bone weights are not normalized, but they match the original asset and will be preserved.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`renderdoc_capture_launch_requested`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`replacement_mapping`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`mesh_replacement_output.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_replacement_output.py)

**`replacement_writer`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`selected-sidecar-no-bindings`**

- `The selected material sidecar file(s) were loaded, but no supported material/texture bindings were detected. Import can continue, but compatibility checks are limited.`

**Fuente**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`shutdown_failed`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_requested`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_skipped`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`sidecar-binding-targets-changed`**

- `{len(changed)} sidecar binding locator(s) now point to different texture target(s). This can change how the model shades or make parts render incorrectly.`

**Fuente**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-added`**

- `{len(added)} extra sidecar binding locator(s) were added compared with the original archive sidecar. This is allowed, but it should be reviewed if the model is expected to remain game-compatible.`

**Fuente**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-missing`**

- `{len(missing)} original sidecar binding locator(s) are missing from the selected local sidecar set. Missing bindings can leave textures, masks, or support maps unassigned.`

**Fuente**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar_material_name_changed`**

- `OBJ sidecar material changed for submesh {submesh_index}: expected {expected_material}, got {actual_material}.`

**Fuente**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_texture_path_changed`**

- `OBJ sidecar texture changed for submesh {submesh_index}: expected {expected_texture}, got {actual_texture}.`

**Fuente**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_warning`**

- `Sidecar import warning.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_layout_unproven`**

- `Safe skin-weight replacement requires the proven 40-byte pac_slot_u10x6 layout.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_operation_requires_exact_pac`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_palette_changed`**

- `Safe PAC skin-weight replacement requires the original submesh palette metadata.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_protected_influences_present`**

- `This PAC uses protected extra influence lanes, so its skin weights cannot be edited safely.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_map_changed`**

- `Safe PAC skin-weight replacement requires the original one-to-one LOD 0 source map.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_offsets_changed`**

- `Safe PAC skin-weight replacement requires every original vertex-record offset.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_topology_changed`**

- `Safe PAC skin-weight replacement requires unchanged vertex and face topology.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_count_mismatch`**

- `An explicit skin-weight edit must retain complete bone index/weight rows.`
- `Bone index/weight rows must match vertex count.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_data_changed`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_index_count_changed`**

- `Source index count was not preserved.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_invalid`**

- `Changed geometry source vertex map contains invalid entries.`
- `Changed geometry source vertex map disagrees with the validated topology origins.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_missing`**

- `Changed geometry requires a source vertex map for every edited vertex.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_offsets_changed`**

- `Source vertex offsets were not preserved.`
- `Topology source vertex offsets disagree with the validated vertex origins.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh-count-drift`**

- `Static replacement changed the parsed output submesh count after mapped or empty draw sections were rebuilt. This is expected when replacing a mesh with a different part layout; review the static mapping summary if parts are missing.`
- `Submesh count changed compared with the original mesh. This can break bindings or make parts invisible.`

**Fuente**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`submesh_index_count_changed`**

- `Submesh index count changed; topology replacement is blocked by default.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh_vertex_count_changed`**

- `Submesh vertex count changed; topology replacement is blocked by default.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`supplemental-targets-restored`**

- `Recovered {len(mapped)} selected supplemental target path(s).`

**Fuente**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`tangent_count_mismatch`**

- `Tangent count does not match vertex count.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`texture_reference_changed`**

- `Texture reference changes are blocked by default; preserve the original texture unless an explicit safe material operation exists.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`too_many_bone_influences`**

- `Vertex has more than {influence_limit} bone influences.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`topology_operation_contract_unsupported`**

- `Topology edit operation names an unsupported provenance contract.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_metadata_missing`**

- `Topology edit operation is missing metadata: {', '.join(missing)}.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_provenance_missing`**

- `Topology edit operation requires validated topology provenance on its submesh.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unknown_fields_changed`**

- `Unknown submesh fields were not preserved.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_parse_confidence`**

- `Parser confidence is unknown: {confidence}.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_sections_changed`**

- `Unknown binary sections were not preserved.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unmapped-sidecar-targets`**

- `{len(unmapped)} selected sidecar file(s) could not be mapped back to archive targets. Examples: {_summarize_import_values(names)}.`

**Fuente**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`unnormalized_bone_weights`**

- `Vertex bone weights are not normalized.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsafe_parse_confidence`**

- `Parser confidence is {confidence}; rebuild is blocked until the layout is exact or inferred.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_edit_operation`**

- `Edit operation is not supported for safe rebuild: {name}.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_mesh_format`**

- `Unsupported game mesh format for export: {mesh_format or 'unknown'}.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_operation_lod`**

- `Only LOD 0 edit operations are supported by the current rebuild path.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_pose_action`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`unsupported_{mesh_format}_topology_change`**

- `{mesh_format.upper()} export cannot use this topology change safely yet.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`untracked_edit_channel`**

- `Mesh channel changed without a matching safe edit operation: {channel}.`
- `Mesh submesh count changed without a matching safe edit operation.`

**Fuente**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`uv_count_mismatch`**

- `UV count does not match vertex count.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`vertex_stride_changed`**

- `Original vertex stride was not preserved.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`zero_scale_bounds`**

- `Mesh bounds are effectively zero-sized.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`{code}_blocks_rebuild`**

- `{message} Rebuild is blocked until the sidecar metadata is restored or an explicit safe material operation exists.`

**Fuente**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Resúmenes de malla y recuperación</strong></summary>

Estos códigos indican que un panel no puede mostrar un resumen o validación actual. No debe presentar una instantánea antigua de Python como malla nativa actual. Espera a que termine la edición, vuelve a seleccionar la malla y actualiza el informe. Si persiste, abre el último borrador aceptado y reporta el fallo. La ausencia de resumen no equivale a una validación correcta.

**`mesh_editor_ui_state_invariant_failed`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`ui_state_reducer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/ui_state_reducer.py)

**`native_compare_snapshot_unavailable`**

- `native mesh editor compare summary unavailable; Python mesh state is stale`

**Fuente**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_skeleton_snapshot_unavailable`**

- `native mesh editor skeleton summary unavailable; Python mesh state is stale`

**Fuente**: [`mesh_service_rigging.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rigging.py)

**`native_uv_snapshot_unavailable`**

- `native mesh editor UV summary unavailable; Python mesh state is stale`

**Fuente**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_workspace_snapshot_unavailable`**

- `native mesh editor workspace summary failed; Python mesh state is stale`

**Fuente**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`rebuild_cancelled`**

- `Rebuild report cancelled.`

**Fuente**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`rebuild_worker_failed`**

- `Rebuild report failed.`

**Fuente**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`unexpected_{panel_name.value}_summary_failure`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

**`validation_worker_failed`**

- `Validation failed: {message}`

**Fuente**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`{panel_name.value}_provider_unavailable`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Validación de Crear objeto nuevo</strong></summary>

Estos códigos proceden de la definición del objeto y sus reglas de edición. El campo o paso indicado señala qué corregir; los errores bloquean el plan o la salida, y las advertencias describen opciones experimentales o inusuales. Corrige rangos, identificadores y nombres obligatorios, carga las referencias, elige registros compatibles y aplica la posición o efectos pendientes antes de rehacer el plan. Una referencia ausente puede indicar cambios en la plantilla o los datos del juego. No uses identificadores sin verificar.

**`authoring.invalid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`body_visibility.invalid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`bonuses.levels`**

- `Choose each enhancement level at most once.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`bonuses.range`**

- `Bonuses require a valid BuffInfo key and signed parameter level.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`buy_price.duplicate`**

- `Level {edit.level} prices item {edit.item_key} twice.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.level`**

- `Enchant level {edit.level} is negative.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no buy price in item {edit.item_key}.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.needed`**

- `The template has a description; the clone needs a description key too (leave both keys unset to allocate them together).`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.same_as_name`**

- `The description key must differ from the name key.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.emitters.invalid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layer.invalid`**

- `Invalid layer name or visibility.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layers.limit`**

- `An item supports at most 16 effect layers.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.color`**

- `The effect look's colour is three components between 0 and 1.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.unproven`**

- `A look edits the cloned effect's named colours, brightness, particle scale, spawn counts and lifetimes in place; which of them the game honours is unproven until the first in-game look.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.{name}`**

- `The effect look's {name} is a factor between 0.05 and 20 (1 = as shipped).`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.offset`**

- `The effect position is three metre-scale numbers within 5 of the item's origin.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.rotation`**

- `The effect rotation is three Euler degrees about the item's axes (x, then y, then z), each within 180.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.scale`**

- `The effect scale is a factor between 0.01 and 10.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.shape`**

- ``An effect is named `<stem>.<kind>.effect`, with a shipped level, action, gimmick, system or sequencer reference.``

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unknown`**

- `No shipped effect is named {stem}.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unproven`**

- `The visual effect is grafted into every compatible prefab the item owns as an EffectComponent. Compatibility is checked structurally; verify the final placement and fit in game.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.own_unproven`**

- `Cloned enhancement rows are unproven in game; sharing the template's rows is the verified form.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.shared`**

- `The item enhances through the template's own transition rows, which name the template.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`glow.invalid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`icon.generated_for_template_model`**

- `A generated icon on the template's model will look like the template's icon; that is allowed, but check it is what you want.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.empty`**

- `Give the item an internal name.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.same_as_template`**

- `The clone needs its own internal name.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.shape`**

- `Internal names are ASCII letters, digits and underscores, starting with a letter, at most 64 characters.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.taken`**

- `An item named {name} already exists.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_behavior.invalid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_definition.invalid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.ignored`**

- `The listed item groups are ignored while the template's groups are selected.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.unknown`**

- `Unknown item group key(s): {', '.join((str(k) for k in unknown))}.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_inventory.invalid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.range`**

- `Item keys are positive 32-bit integers.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.taken`**

- `Item key {spec.item_key} is already used.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_property.range`**

- `{name} must be an integer in 0..{maximum}.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.invalid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.use_model`**

- `Inventory-use templates keep their source appearance; equipment model and effect authoring require an equipment template.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_stats.invalid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`max_stack.range`**

- `Max stack count is a positive 32-bit integer.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`model_placement_not_applied`**

- `{self.model_import.label} is imported but its placement is not applied yet: step 3, Apply the placement.`

**Fuente**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`names.empty`**

- `The {code} display name is empty; leave the language out to fall back to English.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.english_missing`**

- `An English display name is required; other languages default to it.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.language_unknown`**

- `{code} is not one of the shipped language tables.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.insert_unsupported`**

- `Adding a stock entry is not available in this build; swap an existing entry instead.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.none`**

- `No shop placement: the item will exist but nothing in the game hands it out.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_missing`**

- `Choose which stock entry the new item replaces.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_not_in_store`**

- `{store} does not stock {placement.old_item_name}.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price`**

- `A placement price is a non-negative 32-bit integer.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_ignored`**

- `StoreInfo entries carry no price of their own; the shop prices the item from its buy-price list, so this price is not written.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_missing`**

- `No shop price is set. Add one before placing the item in a shop.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.stock_count`**

- `A stock count is 1 or more (0xFFFFFFFF for unlimited).`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_missing`**

- `Choose a store.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_unknown`**

- `There is no store named {store}.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.swap_not_for_dmm`**

- `DMM can only add stock lines, so a Swap placement cannot be sent to DMM or written as a DMM mod folder. Choose Add to shop for an item that goes to DMM.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.duplicate`**

- `Item {edit.item_key} is priced twice.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.not_in_template`**

- `{template.internal_name} has no price in item {edit.item_key}.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`recipes.inputs`**

- `Recipe inputs need a supported item or group and a positive quantity.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.keys`**

- `Choose each valid source recipe once.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.outputs`**

- `Recipe outputs require valid quantities and enhancement levels.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`rewards.route`**

- `Choose a supported reward consumer, entry and quantity range.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`shader_controls.invalid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.capacity`**

- `The selected perks need more slots. Increase capacity or explicitly remove perks.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py), [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.experimental`**

- `More than five slots is experimental.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.no_stat_block`**

- `The template's socket boundary has not been decoded.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.range`**

- `Each slot needs an item key and positive unlock amount; values must fit u32.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.too_many`**

- `At most eight socket slots fit the supported row.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.unknown_material`**

- `A socket unlock material is missing from the active item table.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.no_stat_block`**

- `{template.internal_name}'s stat block did not decode, so its socket items cannot be replaced.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.not_gear`**

- `Not Abyss Gear socket items (nothing shipped embeds them): {', '.join((str(k) for k in odd))}.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.range`**

- `Socket items are positive 32-bit item keys.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.too_many`**

- `At most {MAX_SOCKET_ITEMS} socket items fit the row.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unknown_item`**

- `Not item keys: {', '.join((str(k) for k in unknown))}.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unproven`**

- `No shipped item carries more than {MAX_SHIPPED_SOCKET_ITEMS} socket items; more is unproven in game.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.duplicate`**

- `Level {edit.level} sets stat {edit.status_key} twice.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.level`**

- `Enchant level {edit.level} is negative.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no {edit.status_key} entry; adding stats needs the stat-block rebuild, which this build does not have.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.range`**

- `Stat values are signed 32-bit; {edit.value} is not.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.unknown_status`**

- `{edit.status_key} is not a StatusInfo key.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.same_as_template`**

- `The new model family needs its own stem.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.shape`**

- `Model stems are lowercase letters, digits and underscores, at most 64 characters, no path separators.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.taken`**

- `Stem {stem} cannot be used: {reason}.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.unused`**

- `A stem was given but the item keeps the template's model and icon, so it is not used.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`surface_settings.invalid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.mismatch`**

- `The snapshot describes a different template than the spec names.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.missing`**

- `Choose a template item.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_owned_stems`**

- `{template.internal_name} owns no prefab stems to clone (all of its parts are borrowed).`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_stat_block`**

- `{template.internal_name}'s stat block did not decode; stats and prices cannot be edited on this template.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.not_equipment`**

- `{template.internal_name} has no equip type; only equipment can be cloned into a new item.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.placement`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`template.unknown`**

- `Item {template.key} is not in the table.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`translucency.invalid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`variant.dye`**

- `Dye assignments need exact names and three supported slot indices.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.glow`**

- `Variant glow needs three color components and a supported intensity.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.material`**

- `Choose a supported variant material route.`

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.placement`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.translucency`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant_placement_not_applied`**

- `Apply the imported placement for {state.appearance.model_path} in step 3.`

**Fuente**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`{field_name}.shape`**

- `Localisation keys are short ASCII identifiers.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.taken`**

- `Localisation key {value} already exists.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.unconventional`**

- `The game derives this key from the item key; a different key is carried in the row but the name stays blank in game. Leave it unset to allocate the derived one.`

**Fuente**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Inspección de texturas DDS</strong></summary>

Estas comprobaciones examinan la cabecera DDS, formato, dimensiones, mipmaps y datos antes de usar o exportar la textura. Los resultados fatales rechazan datos inseguros. Exporta desde la textura original con un formato compatible y una cadena completa de mipmaps; comprueba archivos truncados y espacio libre. Conserva los mapas técnicos. Un tamaño válido o un registro PATHC necesario son información del formato, no avisos de corrupción.

**`bad_dimensions`**

- `DDS dimensions are invalid: {width}x{height}.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_header_size`**

- `DDS header size is {header_size}, expected 124.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_magic`**

- `DDS magic is missing.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_pixel_format_size`**

- `DDS pixel format size is {pf_size}, expected 32.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`depth_zero`**

- `DDS depth field is 0; preserve the target template/PATHC context for Crimson replacements.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`dx10_header_too_short`**

- `DDS declares a DX10 header, but the 20-byte DX10 payload is missing.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`effective_last4`**

- `Effective Crimson last4 class is 0x{effective_last4}.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`header_too_short`**

- `DDS header is too short: {len(blob)} bytes.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`last4_mismatch`**

- `DDS header last4 is 0x{crimson_last4_header}; expected 0x{effective_last4} for this path/format.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`mip_count_zero`**

- `DDS mip count field is 0; treating it as 1.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`missing_mips`**

- `DDS mip chain has {mip_count} level(s); {expected_mips} would be a full chain for {width}x{height}.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`non_power_of_two_dims`**

- `DDS dimensions are not powers of two: {width}x{height}.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`overlay_patched`**

- `DDS header last4 already matches 0x{effective_last4}.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_size_valid`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_truncated`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`requires_pathc`**

- `DDS format {dds_format or dxgi_format} uses DX10 metadata and should be registered through PATHC/manifest metadata.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_alpha_layout`**

- `DDS uses an unsupported alpha-only layout: bits={rgb_bit_count}.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_dxgi_format`**

- `DDS uses an unknown DXGI format id: {dxgi_format}.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_fourcc`**

- `DDS uses an unknown legacy FOURCC: {pretty_fourcc}.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_luminance_layout`**

- `DDS uses an unsupported luminance layout: bits={rgb_bit_count}.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_pixel_format_flags`**

- `DDS uses unsupported pixel format flags: 0x{pf_flags}.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_rgb_layout`**

- `DDS uses an unsupported RGB layout: bits={rgb_bit_count}.`

**Fuente**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materiales y asignaciones de texturas</strong></summary>

Estos diagnósticos proceden de la inspección de materiales importados, la síntesis de vista previa y las comprobaciones del paquete. Pueden deberse a archivos ausentes, roles de textura incorrectos, funciones de sombreado no admitidas o archivos auxiliares cambiados. Reconecta las texturas correctas y revisa alfa, espacio de color, mapas de normales y canales empaquetados. Los mensajes informativos de síntesis o alternativa describen decisiones de la vista previa; no prueban que el mod esté roto. Revisa el material y sus dependencias exportadas; una vista previa correcta no demuestra compatibilidad con el juego.

**`base_texture_used_as_emissive`**

- `Same DDS is bound to both base/color and emissive parameters; source emissive authority is ambiguous.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`compiler_failed`**

- `{type(exc).__name__}: {exc}`

**Fuente**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_fallback`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_manifest_invalid`**

- `canonical material compiler exceeded the generated-channel limit`
- `canonical material compiler returned an invalid generated-channel list`
- `canonical material compiler returned an invalid submesh list`
- `canonical material compiler returned an invalid submesh row`
- `canonical material compiler returned invalid channel metadata`

**Fuente**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_owner_conservation_failed`**

- `generated PAC channels were rejected because their exact material owner was not conserved`

**Fuente**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_base_luminance_capped`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_encode_failed`**

- `{encode_channel}: {type(exc).__name__}: {exc}`

**Fuente**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_missing`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_outside_owned_root`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`inspection_failed`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`material_synthesis_budget_exceeded`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`material_synthesis_fallback`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`missing_payload`**

- `DDS payload bytes and source file are unavailable.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`multi_role_texture_binding`**

- `DDS has multiple material binding roles; verify routing is intentional.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`neutral_metal_base_synthesized`**

- `weapon/armor metal had no reliable full base albedo; neutral base seeded from vertex/material/category hints`

**Fuente**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`no_reliable_full_base_albedo`**

- `Crimson texturelayer diffuse inputs were retained as masked layer contribution, not whole-surface albedo`

**Fuente**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`normal_format_not_bc5`**

- `Normal texture is not BC5; verify tangent-space XY packing and normal Y policy.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_srgb_format`**

- `Normal texture uses an sRGB format; normals should be linear.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy`**

- `Normal Y policy is recorded for preview/export review.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy_unconfirmed`**

- `Normal source filename did not declare green_up/directx; verify Y was not flipped incorrectly.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_from_texture_channel`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_intent_without_opacity_evidence`**

- `Material name/class implies glass or translucent response, but no alpha/opacity source channel was found.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_alpha_without_opacity_texture`**

- `Source material declares alpha but no opacity/alpha texture slot is present.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_base_texture_bound_as_emissive`**

- `Texture name/path looks like a base color texture but is routed through an emissive slot.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_base_texture_bound_as_normal`**

- `Texture name/path looks like a base color texture but is routed through a normal slot.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_emissive_scalar_no_texture`**

- `Source material has emissive scalar/color data but no emissive texture.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_legacy_fixed_function_workflow`**

- `Source material uses legacy fixed-function/scalar channels rather than glTF PBR workflow.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_material_response_texture_bound_as_base`**

- `Texture name/path looks like packed material response data but is routed through a base color slot.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_base_color`**

- `Source material has no base-color texture in the package preview model.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_emissive`**

- `Source material has no emissive texture or scalar hint.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_metalness`**

- `Source material has no metalness texture or scalar hint; preview/export must use defaults or target response.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness`**

- `Source material has no roughness texture or scalar hint; preview/export must use defaults or target response.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness_metalness`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_{channel}`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_packed_a_channel_technical`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_derived_material_channels`**

- `Specular/glossiness source channels will derive roughness/metalness for Crimson material masks.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_as_base_color`**

- `Specular/gloss texture appears to be used as base color; verify source workflow routing.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_bound_as_base`**

- `Texture name/path looks like specular-glossiness data but is routed through a base color slot.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_vertex_alpha_opacity`**

- `Source material has vertex alpha opacity data.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_vertex_color_present`**

- `Source material has vertex color data that can tint or replace base color.`

**Fuente**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`technical_slot_srgb_format`**

- `Technical/material slot uses sRGB format; packed scalar channels should be linear.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texture_bound_to_visible_and_technical_roles`**

- `Same DDS is bound to visible color/emissive and technical material roles.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texturelayer_kept_masked`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`uncompressed_channel_order`**

- `Uncompressed DDS channel order detected: {channel_order.upper()}. Verify RGBA/BGRA expectations.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_linear_format_review`**

- `Visible color DDS is not marked sRGB; verify intended color space.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_technical_format`**

- `Visible color slot uses a scalar/vector technical DDS format.`

**Fuente**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Objetos independientes y evidencias de partidas guardadas</strong></summary>

Estos diagnósticos de aislamiento y evidencias corresponden a objetos independientes experimentales. Describen archivos compartidos, dependencias o evidencias de sesión cambiadas o incompletas; no demuestran seguridad de las partidas. Recupera una selección coherente de paquetes y el comprobante correspondiente, conserva copias verificadas y sigue la recuperación documentada. No modifiques el comprobante para ocultar una discrepancia ni elimines un objeto de una partida basándote solo en un código informativo.

**`:bindings`**

- `Retained provider bindings have not changed.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:environment`**

- `Executable, recorded runtime files, compiler and physical underlay remain the same.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:other-packages`**

- `Other selected package content and bindings remain the same.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:provider`**

- `Provider presence follows the intended experiment stage.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:restored-context`**

- `Restored package content, bindings, source contracts and prepared output match the baseline.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:same-absent-context`**

- `The prepared absent-provider context stayed the same.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:selected-files`**

- `Every explicitly selected save file exists in this copy.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-input`**

- `The absent-provider load starts with the original selected save bytes.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-no-save`**

- `The selected save bytes did not change during the reported load-only case.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`added-proposed-provider`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`baseline-provider`**

- `The baseline selects the provider virtually.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`borrowed-contribution-resources`**

- `Decoded contribution references still reach borrowed source resources.`

**Fuente**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`changed-proposed-context`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`changed-proposed-provider`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`existing-content-edits`**

- `The package intentionally owns assignments to existing game content.`

**Fuente**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`missing-proposed-provider`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`new-absent-save`**

- `The reported absent-provider save has different selected bytes; this alone does not prove a game write.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`no-new-item`**

- `The package does not define a new inventory item.`

**Fuente**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`package-dependency`**

- `The contribution depends on other packages with exact installation pins.`

**Fuente**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`restore-new-save-input`**

- `The restored-provider load starts with the newly written copy, not the original recovery save.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restore-save-attempt-input`**

- `The restored-provider case retains the attempted-save bytes. A failed or unknown attempt does not establish a committed save.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restored-load-no-save`**

- `The selected save bytes stayed unchanged during the restored-provider load-only case. Different bytes, including possible autosaves, leave this sequence inconsistent and unverified.`

**Fuente**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`shared-file-composition`**

- `This backend composes shared game files. Native independent registration and resource discovery are not proven.`

**Fuente**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`shared-integration`**

- `Acquisition changes add membership to existing shop or item-group records.`

**Fuente**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unknown-proposed-context`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`unverified-resource-assessment`**

- `No final resource ownership assessment was captured.`

**Fuente**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unverified-resource-boundaries`**

- `The resource graph lists unverified boundaries or a partial edge inventory.`

**Fuente**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Diagnósticos de captura y comparación</strong></summary>

Estos identificadores proceden de herramientas de captura y comparación. Algunos indican acciones correctas; otros, una ventana, captura o comparación no disponible o diferente de la referencia. Comprueba ventana de destino, foco, permisos y condiciones de referencia equivalentes. Las diferencias de color y brillo son indicaciones para revisar, no correcciones automáticas ni pruebas de fidelidad al juego. Conserva la imagen original y los detalles.

**`capture_blocked`**

- `Start/load the game, then rerun capture or pass --launch-game when launch is intended.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`client_to_screen_failed`**

- `Could not map game client point to screen.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`comparison_unavailable`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`focus_failed`**

- `Game window did not have focus after prompt interaction.`
- `Game window did not have focus; skipped key {key_label}.`
- `Game window did not have focus; skipped window capture.`
- `Game window did not have focus; skipped {button_key} mouse click.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_exe_missing`**

- `Crimson Desert executable is missing: {exe}`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_failed`**

- `Could not launch Crimson Desert: {exc}`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_requested`**

- `Launched Crimson Desert process.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_window_not_found`**

- `No running Crimson Desert game window was found.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`increase_masked_detail_contrast`**

- `Preview has weaker masked detail contrast than the reference; increase masked detail contrast before brightness hacks.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_gold_strength`**

- `Reference contains gold that preview under-represents; raise masked gold strength or mask contrast.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_green_strength`**

- `Reference contains green that preview under-represents; raise masked green strength or mask visibility.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_silver_strength`**

- `Reference contains silver that preview under-represents; raise masked silver strength or neutral metal base visibility.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_preview_luma_or_source_brightness`**

- `Preview is darker than the reference; raise source brightness slightly or lift the neutral metal base/tone response.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_red_gem_or_emissive_strength`**

- `Reference contains red that preview under-represents; check gem base/emissive color and red channel handling.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_tint_or_mask_saturation`**

- `Preview is less saturated than the reference; increase tint strength or masked green/gold/silver layer visibility.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`key_send_failed`**

- `Could not send key {key_label} to game window.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`key_sent`**

- `Sent key {key_label} to game window.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`lower_roughness_or_raise_reflection`**

- `Preview lacks highlights; lower roughness or raise specular/environment reflection.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`missing_masked_details`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`mouse_click_sent`**

- `Sent {button_key} mouse click to game window.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`mouse_move_failed`**

- `Could not move cursor inside game window.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`raise_roughness_or_reduce_reflection`**

- `Preview has too many highlights; raise roughness or reduce specular/environment reflection.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_blue_gem_or_check_channel_swizzle`**

- `Preview has more blue than the reference; check gem base/emissive color and possible red/blue channel swizzle.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_preview_luma_or_source_brightness`**

- `Preview is brighter than the reference; lower source brightness or compress the metal base tone response.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_tint_or_mask_saturation`**

- `Preview is more saturated than the reference; reduce tint strength or masked layer saturation.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`source_missing`**

- [Archivos o recursos ausentes](#errors-recovery-missing)
- `Source mod directory is missing: {source}`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`too_bright`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dark`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dull`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_glossy`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_matte`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_saturated`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_blue`**

- Los detalles adjuntos identifican el valor o la dependencia que falla. Sigue las indicaciones de recuperación de esta sección.

**Fuente**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_mod_name`**

- `Refusing to sync anything except TestRunSword.`

**Fuente**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`unsupported_mouse_button`**

- `Unsupported mouse button: {button}`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`unsupported_platform`**

- `In-game window capture is only available on Windows.`
- `Key send is only available on Windows.`
- `Mouse input is only available on Windows.`
- `Window capture is only available on Windows.`
- `Window interaction is only available on Windows.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_capture_failed`**

- `Could not capture game window: {exc}`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_captured`**

- `Captured game client area.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_interacted_for_keyboard_prompts`**

- `Focused game window and clicked inside client area.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_empty`**

- `Game client bounds were empty.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_failed`**

- `Could not read game client bounds.`

**Fuente**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

</details>

<a id="error_messages_archive"></a>

### Mensajes de error de archivos del juego

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/archive.txt)

<a id="error_messages_formats"></a>

### Mensajes de error de formatos de archivo

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/formats.txt)

<a id="error_messages_mesh"></a>

### Mensajes de error de mallas y edición

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/mesh.txt)

<a id="error_messages_materials"></a>

### Mensajes de error de materiales

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/materials.txt)

<a id="error_messages_textures"></a>

### Mensajes de error de texturas

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/textures.txt)

<a id="error_messages_items"></a>

### Mensajes de error de creación de objetos

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/items.txt)

<a id="error_messages_placement"></a>

### Mensajes de error de colocación y animación

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/placement.txt)

<a id="error_messages_packages"></a>

### Mensajes de error de paquetes y recuperación

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/packages.txt)

<a id="error_messages_independent"></a>

### Mensajes de error de objetos independientes y del cargador

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/independent.txt)

<a id="error_messages_translations"></a>

### Mensajes de error de traducción y proveedores

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/translations.txt)

<a id="error_messages_settings"></a>

### Mensajes de error de ajustes e inicio

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/settings.txt)

<a id="error_messages_capture"></a>

### Mensajes de error de capturas e investigación

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/capture.txt)

<a id="error_messages_other"></a>

### Otros mensajes de error de la aplicación

[Abrir la lista completa de mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/other.txt)

<a id="external_errors"></a>

### Errores de Windows y herramientas externas

Conserva el mensaje completo, el nombre de la herramienta, la operación y el sistema al que pertenece el error. Un error de Windows, un estado HTTP, un HRESULT, un estado nativo y un código de salida son sistemas diferentes. El mismo número decimal puede significar cosas distintas; un código de salida 1 o 2 no identifica por sí solo un fallo de CDMW.

En errores de archivos de Windows, 2 o 3 suele indicar que falta un archivo o una ruta; 5, acceso denegado; 32 o 33, un conflicto de uso compartido o bloqueo; 112, disco lleno; 123 o 206, un nombre no válido o demasiado largo. Comprueba la ruta y la acción indicadas. Estos significados son de Win32, no de códigos de salida arbitrarios de procesos.

Los errores de carga de Windows 126, 127 o 193 pueden indicar una dependencia ausente, un punto de entrada inexistente o un ejecutable incompatible. El programa indicado puede existir aunque falte una dependencia. Restaura la distribución completa correspondiente y revisa los detalles de inicio del programa auxiliar.

NTSTATUS 0xC0000005 indica una infracción de acceso; 0xC000007B, un formato binario no válido; 0xC0000135, una DLL ausente; 0xC0000142, un fallo de inicialización de DLL. El registro puede mostrar el mismo valor de 32 bits como decimal con signo. Conserva el registro del cierre y la versión: estos valores identifican una clase de fallo, no el archivo responsable ni una solución garantizada.

Para NCNN, chaiNNer, Blender, OpenImageIO, conversores de audio y otras herramientas externas, conserva la versión del ejecutable, la etapa de la comando, el estado de salida y la salida de error estándar. Comprueba el modelo elegido, el formato de entrada, la ruta de salida y los requisitos propios de la herramienta. CDMW no puede dar un significado universal a todos los mensajes de otro programa.

En los fallos HTTP o de proveedores de IA, conserva el estado y el tipo de error del proveedor. Los fallos de autenticación, límites de solicitudes, modelos no disponibles, solicitudes incorrectas y errores del servidor requieren soluciones distintas. Consulta la documentación actual y las instrucciones de reintento del proveedor. No publiques credenciales ni supongas que repetir una solicitud no válida la corregirá.

Si no aparece un código ni un detalle útil, usa Informar de un problema y adjunta el informe de diagnóstico revisado. Indica dónde hiciste clic, el tipo de entrada, el resultado esperado y si también falla un original sin cambios. La ausencia de código no significa que la operación haya tenido éxito.

[Referencia de errores del sistema Windows](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-) · [Referencia de NTSTATUS de Windows](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/596a1078-e883-4972-9bbc-49e60bebca55)

<a id="errors-recovery"></a>

<details>
<summary><strong>Guía de resolución de mensajes</strong></summary>

<a id="errors-recovery-preview"></a>

#### Vista previa alternativa de bytes sin procesar

Abre Detalles y copia la línea completa Decoded preview failed, la ruta del archivo seleccionada y el paquete. Incluye la versión de CDMW y la acción en el reporte. Las cadenas de los bytes almacenados no identifican la causa ni demuestran que el archivo esté dañado. El límite de 128 KB se aplica a la búsqueda de texto, no al archivo. Consulta el error subyacente antes de elegir una solución.

</details>

<a id="errors-recovery-missing"></a>

<details>
<summary><strong>Archivos o recursos ausentes</strong></summary>

Un archivo o una carpeta de origen ya no existe. Comprueba la ruta configurada y vuelve a analizar.

</details>

<a id="errors-recovery-helper"></a>

<details>
<summary><strong>Programas auxiliares ausentes o incompatibles</strong></summary>

Falta un programa auxiliar, una biblioteca o un entorno requerido, está bloqueado o pertenece a otra compilación. Usa una distribución completa de CDMW que coincida y comprueba la ruta del ejecutable indicada. Conserva su salida de error; no descargues DLL sueltas de sitios ajenos.

</details>

<a id="errors-recovery-permission"></a>

<details>
<summary><strong>Acceso denegado</strong></summary>

El sistema operativo denegó el acceso al archivo. Revisa los permisos de la carpeta y la protección del archivo.

</details>

<a id="errors-recovery-locked"></a>

<details>
<summary><strong>Archivos en uso</strong></summary>

Otro proceso mantiene un bloqueo de archivo incompatible. Cierra la operación que lo utiliza y reintenta.

</details>

<a id="errors-recovery-space"></a>

<details>
<summary><strong>Espacio en disco y memoria</strong></summary>

La operación no pudo obtener suficiente espacio en disco o memoria. Comprueba las unidades de salida y temporales, cierra tareas innecesarias y reduce la entrada. Conserva los archivos de recuperación; aumentar un límite de seguridad no soluciona la causa.

</details>

<a id="errors-recovery-timeout"></a>

<details>
<summary><strong>Tiempos de espera agotados</strong></summary>

La operación del motor superó el tiempo límite. Revisa la última etapa y reintenta tras solucionar la causa.

</details>

<a id="errors-recovery-cancelled"></a>

<details>
<summary><strong>Operaciones canceladas</strong></summary>

La operación se canceló o se cerró su propietario. Una cancelación no demuestra que la entrada esté dañada. Conserva el último trabajo aceptado y revisa cualquier salida o informe de recuperación antes de otro intento.

</details>

<a id="errors-recovery-unsupported"></a>

<details>
<summary><strong>Operaciones no compatibles</strong></summary>

El motor no admite la operación o entrada solicitada. Usa una vía compatible.

</details>

<a id="errors-recovery-format"></a>

<details>
<summary><strong>Datos de archivo no válidos o incompletos</strong></summary>

El lector encontró una encabezado, codificación o estructura inesperada, o datos incompletos. Confirma el tipo de archivo y sus complementos correspondientes; prueba después con un original sin cambios o vuelve a exportar con ajustes compatibles. Un error de análisis por sí solo no demuestra que la instalación del juego esté dañada.

</details>

<a id="errors-recovery-input"></a>

<details>
<summary><strong>Valores o selecciones no válidos</strong></summary>

Un valor, una selección o una relación necesaria no cumple las reglas de la herramienta. Corrige el campo, intervalo, objeto o dependencia indicado y vuelve a generar el plan o informe de validación. Usa identificadores de los datos de origen correspondientes, sin inventarlos.

</details>

<a id="errors-recovery-limits"></a>

<details>
<summary><strong>Límites de recursos y formatos</strong></summary>

La entrada supera un límite de tamaño, cantidad, índices o recursos. Reduce la selección afectada o exporta en partes compatibles. Un límite del formato puede exigir otro flujo de trabajo; no elimines la protección ni fuerces un resultado truncado.

</details>

<a id="errors-recovery-empty"></a>

<details>
<summary><strong>No hay contenido para procesar</strong></summary>

La operación no tiene una entrada, selección, coincidencia o cambio pendiente utilizable. Comprueba filtros y rutas, carga los datos necesarios y selecciona el contenido deseado. Una salida vacía no demuestra que la exportación o instalación haya funcionado.

</details>

<a id="errors-recovery-conflict"></a>

<details>
<summary><strong>Salida existente o en conflicto</strong></summary>

El destino ya existe o entra en conflicto con otro paquete u operación. Revísalo y elige un nombre de salida distinto o el procedimiento explícito de reemplazo. No borres archivos desconocidos ni combines mods que se solapen para ocultar la advertencia.

</details>

<a id="errors-recovery-stale"></a>

<details>
<summary><strong>Estado cambiado o desactualizado</strong></summary>

El origen, la selección, la revisión o el resultado ya no coincide con la operación activa. Actualiza desde el origen actual y repite la selección o validación. Conserva el trabajo aceptado; una respuesta antigua puede ignorarse deliberadamente para proteger cambios más recientes.

</details>

<a id="errors-recovery-integrity"></a>

<details>
<summary><strong>Comprobaciones de integridad e identidad</strong></summary>

Los bytes, la huella, la firma o la identidad de origen no coinciden con la entrada o salida esperada. Conserva los originales y el informe de fallo, restaura los archivos complementarios correspondientes y detén las escrituras repetidas. No modifiques manifiestos ni comprobantes para ocultar la discrepancia.

</details>

<a id="errors-recovery-recovery"></a>

<details>
<summary><strong>Rechazos de seguridad y recuperación</strong></summary>

La operación no puede demostrar que una escritura, reversión o restauración sea segura. Conserva copias de seguridad y comprobantes, revisa el informe de recuperación y sigue el procedimiento documentado para ese destino exacto. No omitas la confirmación ni elimines los datos de recuperación.

</details>

<a id="errors-recovery-gpu"></a>

<details>
<summary><strong>Fallos gráficos y de renderizado</strong></summary>

El renderizador no pudo crear o usar un dispositivo, superficie, shader o textura. Conserva el trabajo aceptado, comprueba el motor gráfico indicado y el controlador compatible y vuelve a abrir la vista previa. Comunica las pérdidas de dispositivo o cierres repetidos con el registro nativo; una vista vacía no demuestra que el recurso esté vacío.

</details>

<a id="errors-recovery-network"></a>

<details>
<summary><strong>Fallos de red y de proveedores</strong></summary>

No se pudo contactar con un servicio remoto o este respondió con un error. Comprueba la conexión, el servicio configurado y su estado; respeta cualquier espera indicada antes de reintentar. Conserva el estado HTTP y los detalles de respuesta, pero elimina las credenciales antes de compartirlos.

</details>

<a id="errors-recovery-authentication"></a>

<details>
<summary><strong>Credenciales, permisos y cuotas</strong></summary>

El servicio externo rechazó las credenciales, el acceso o los límites de uso. Comprueba el proveedor, los permisos de la cuenta y la cuota disponible. Nunca incluyas claves API, encabezados de autorización ni tokens privados en un informe.

</details>

<a id="errors-recovery-configuration"></a>

<details>
<summary><strong>Ajustes, esquemas y versiones</strong></summary>

Los ajustes, el esquema del documento o el protocolo no corresponden a esta compilación. Usa versiones coincidentes de la aplicación y sus programas auxiliares, revisa el ajuste indicado y abre o exporta de nuevo con el formato compatible. Conserva la configuración original antes de modificarla.

</details>

<a id="errors-recovery-write"></a>

<details>
<summary><strong>Fallos de salida y publicación</strong></summary>

Falló la escritura, validación o publicación de la salida. Comprueba el destino, el espacio libre, los permisos y el informe completo. Un archivo preparado no es necesariamente una salida terminada; verifica la ruta final antes de reintentar, reemplazar o instalar.

</details>

<a id="errors-recovery-internal"></a>

<details>
<summary><strong>Fallos inesperados o transmitidos</strong></summary>

El componente se detuvo o transmitió un error cuya causa exacta está en los detalles adjuntos. Anota la acción, el mensaje completo, la versión de la aplicación o programa auxiliar y una entrada reproducible. Abre el último trabajo aceptado; comunica los fallos repetidos en vez de forzar la operación.

</details>

[↑ Contenido](#contents)

---

<a id="guide-contributing"></a>

## Contribuir

<a id="contributing"></a>

1. Consulta la guía de contribución del repositorio para los requisitos de desarrollo y las normas de informes.

- Describe la tarea, el resultado esperado y un ejemplo reproducible.

1. Limita los cambios de código al tema y ejecuta las comprobaciones del comportamiento afectado.

- Distingue las comprobaciones del código fuente, paquete, vista previa y juego.

1. Mantén la Ayuda y el Wiki de GitHub sincronizados en los 14 idiomas cada vez que se edite cualquiera de ellos.

- Antes de exportar, compara el último Wiki publicado con la fuente compartida de documentación e incorpora a la Ayuda y sus traducciones las correcciones que solo estén en GitHub.
- Vuelve a generar y revisar todas las guías y referencias de diagnóstico; después de una actualización autorizada, verifica el Wiki publicado.
- Los ejecutables existentes conservan la Ayuda incluida al compilarlos hasta que se vuelvan a compilar.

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

CDMW `0.12.0-alpha.2` · `611e4beabf02`
