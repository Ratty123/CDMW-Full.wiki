# Explorador de archivos

[⌂ Inicio](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [☰ Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-419) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Índice de documentación</summary>

- [Explorador de archivos](#archive_browser)
- [Guías del navegador de archivos](#archive_guides)

</details>

<a id="archive_browser"></a>

## Explorador de archivos

**Explorador de archivos** es la superficie de inspección en la aplicación para el paquete Crimson Desert datos. Puede explorar archivos en vista plana o de árbol, obtener una vista previa de muchos formatos compatibles directamente, extraer archivos y, para los flujos de trabajo compatibles, parchear los archivos del juego o escribir resultados sueltos listos para modificaciones con soporte de confirmación y copia de seguridad.

> [!WARNING]
> **Nota del primer escaneo:** conjunto **Configuración > Rutas > Ubicaciones de archivo > Juego/Paquete** primero. La indexación de sidecars global opcional puede llevar mucho tiempo porque lee muchos sidecars de materiales para crear conexiones de textura inversa. Si lo habilita, déjelo completar; El recuento de trabajadores y el comportamiento de la caché se configuran en **Configuración > Rendimiento**.

| Área | Para qué sirve | Acciones típicas |
| --- | --- | --- |
| Archivar archivos | Índice navegable de entradas de paquetes. | Filtrar, ordenar columnas, cambiar el tamaño de las columnas, cambiar Plano/Carpetas/Categorías, seleccionar archivos o carpetas y lea el **Estado** columna para estado de mod activo/original/duplicado sombreado. |
| Vista previa | Vista rápida del recurso seleccionado. | Ver imágenes, texto codificado por colores/resúmenes XML/HKX, resúmenes binarios, audio/vídeo, modelos 3D y contexto de material derivado de sidecar. |
| Familia de activos | Mapa de conexión bajo demanda para el recurso seleccionado. | Haga clic **Familia de activos** para cargar u ocultar su lista de relaciones de texturas, sidecars de materiales, esqueletos, animaciones, metadatos, paquetes, estado de resolución y recuentos de uso sin reducir el ancho de vista previa inicial. |
| Detalles | Metadatos y diagnósticos estructurados. | Verifique tamaños, compresión, etiquetas de paquetes, cadenas, resúmenes de importación, vista previa de diagnósticos y advertencias. |
| Buscador de elementos | Búsqueda visual de elementos respaldada por información del elemento, localización, íconos y relaciones de archivo. | Buscar por nombre/categoría de elemento, explorar íconos, regresar a las entradas del archivo y elegir una fuente de ubicación entre los activos de elementos resueltos. |
| Acciones de malla | Inspección, exportación y creación directa de malla. | Abre en Editor de malla, exporta OBJ/FBX y sus dependencias, inspecciona las referencias y mantén separados los flujos de trabajo de colocación/HKX no relacionados. |
| Colocación y animaciones | Revisión de animación y colocación de equipos. | Abra el espacio de trabajo dedicado desde Autoría. Las acciones HKX están temporalmente ausentes de los menús contextuales de archivos y herramientas; La inspección de solo lectura permanece disponible. |

- Escanear las raíces de los paquetes y almacenar en caché el índice del archivo descubierto localmente.
- Filtrar por ruta, paquete, carpeta, función probable, tamaño y capacidad de vista previa, luego cambie entre navegación plana y en árbol según sea necesario.
- Usa el **Estado** columna para comprender duplicados de administradores de mods como DMM: las filas de mods activos anulan los originales, las filas sombreadas están presentes pero no la carga útil activa, y las filas de mods agregados no tienen contraparte original.
- Vista previa de DDS/imágenes admitidas, archivos tipo texto y activos estructurados como `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, resúmenes de HKX/Havok, audio/video y recursos de modelos como `.pam`, `.pamlod`, y `.pac`.
- Extraer contenido seleccionado o filtrado a carpetas sueltas.
- Uso **Buscador de elementos** cuando un nombre/categoría/icono es mejor punto de partida que un camino crudo; Las categorías de armaduras y equipo para caballos se infieren a partir de nombres de elementos, ID y metadatos del juego cuando es posible.
- Uso **Buscador de cuerpos y rostros** para explorar modelos y variantes de apariencia, incluidas criaturas y monturas, con miniaturas y una vista previa interactiva independiente.
- Inspecciona las texturas de los modelos referenciados, exporta las mallas compatibles como OBJ/FBX con dependencias, o abre una directamente en Editor de malla. Las operaciones de reemplazo/importación-previsualización, intercambio, edición de materiales y transferencia de herramientas de textura no son acciones de malla Explorador de archivos.
- Uso [Colocación y animaciones](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-es-419#placement_studio) para revisar la ubicación de los equipos admitidos, los enchufes y los reemplazos de animaciones.
- Inspecciona y extrae las entradas DDS sin editarlas aquí, parchea las entradas de audio compatibles y restaura las copias de seguridad creadas por las operaciones de parcheo sin textura compatibles.
- Usa Texturas para editar, recolorear, ampliar resolución y revisar sustituciones.

No todos los formatos de archivo son editables. La compatibilidad con navegación y vista previa es más amplia que la compatibilidad con parches, así que utilice las acciones visibles junto a la vista previa para ver qué está disponible actualmente para la entrada seleccionada.

<a id="archive_guides"></a>

## Guías del navegador de archivos

### Escanear paquetes

1. Establezca la raíz del paquete en **Configuración > Rutas > Ubicaciones de archivos**. Esta debe ser la carpeta de Crimson Desert o la raíz de paquetes que contiene los archivos del juego.
1. Haga clic **Escanear**. Use el resultado en caché en los análisis repetidos cuando no hayan cambiado los archivos del paquete.
1. Utilice la vista plana cuando realice búsquedas amplias y la vista de árbol cuando siga carpetas.

> [!NOTE]
> **Encontrar cosas rápidamente:** la búsqueda principal verifica rutas, nombres base y alias de elementos/localizaciones vinculados cuando el índice de nombres de elementos está disponible. **Nombre del artículo** muestra un nombre hash directo de ItemInfo/localización al modelo cuando está disponible; de lo contrario, muestra el nombre de familia de modelos, ícono, textura o sidecar mejor relacionado. Pase el cursor sobre la celda para ver si el nombre es exacto o inferido; un nombre inferido es evidencia de navegación, no prueba de que el archivo seleccionado sea ese elemento.

### Encontrar archivos útiles

- Filtrar por fragmentos de ruta, paquete, extensión de archivo, función, tamaño y capacidad de vista previa.
- Utilice filtros de inclusión para lo que desee y filtros de exclusión para familias ruidosas.
- Para mallas y sidecars, haga clic **Familia de activos** para cargar texturas relacionadas, XML, sidecars de materiales, esqueletos y metadatos solo cuando sea necesario.
- Uso **Buscador de elementos** para búsquedas basadas en nombre/icono/categoría cuando se desconoce la ruta del archivo.

### Buscar cuerpos y rostros

Después de escanear, abre **Buscador de cuerpos y rostros**. Elige **Cuerpos** o **Caras**, luego **Recursos únicos** o **Variantes de apariencia**. Busca nombres, ID o rutas y filtra los resultados por componente, familia y estado de resolución.

**Usado por / Componentes** conecta mallas compartidas y apariencias. **Mostrar archivos exactos** o **Mostrar archivos relacionados** devuelve la selección al explorador de archivos para extraerla o exportarla. Las miniaturas se cargan al explorar.

**Apariencia base** aplica el contexto compatible; no reproduce toda la personalización. **Texturas no disponibles** indica una vista previa solo de geometría. Los rostros integrados usan su cuerpo y los modelos sin resolver conservan sus pruebas de origen. Al actualizar los archivos, hay que reabrir el buscador.

| Objetivo | Uso | Notas |
| --- | --- | --- |
| Buscar un modelo de personaje o elemento | Busca por raíz de archivo, carpeta o nombre del juego; utilice la **Nombre del artículo** columna cuando esté disponible. | La información sobre herramientas identifica nombres directos y evidencia de navegación inferida sin gastar una segunda columna de la tabla en confianza. |
| Indique qué duplicado está activo | Lea la **Estado** columna. | **Modificación activa** es la carga útil de reemplazo que actualmente gana a una original; **Original sombreado** o **Modo sombreado** significa que otra fila con la misma ruta virtual tiene prioridad. |
| Buscar texturas utilizadas por un modelo | Seleccione el modelo y haga clic **Familia de activos**. | Resuelto significa que la aplicación encontró una entrada de archivo; parcial significa que existen metadatos pero algunos datos de archivo o decodificación de texturas están incompletos. |
| Revisar la ubicación del equipo | Abierto **Colocación y animaciones**. | Prepare el objetivo y el reemplazo, compare su ubicación y animación y luego revise los archivos exactos antes de exportarlos. |
| Buscar valores materiales | Buscar `.pac_xml`, `.pam_xml`, `.pamlod_xml`, o `.pami` sidecars. | Inspecciona el archivo complementario y su familia de recursos como contexto de solo lectura. El editor de mallas ofrece Brillo, Translucidez y Experimentos de sombreado experimentales para piezas compatibles con dependencias de materiales capturadas. |
| Comprender un archivo seleccionado | Abierto **Detalles**. | Los detalles incluyen paquete, tamaño sin procesar/almacenado, compresión, vista previa diagnósticos, cadenas legibles y resúmenes de importación. |

### Duplicados modificados y filas activas

- Cuando los paquetes originales y modificados contienen la misma ruta virtual, el navegador mantiene ambas filas visibles para que pueda inspeccionar exactamente lo que existe.
- **Modificación activa** y **Original activo** marca la fila que actualmente gana para esa ruta virtual. **Sombreado** las filas tienen menor prioridad. **Mod agregado** significa que el archivo existe solo en un paquete mod.
- Utiliza esto antes de extraer o reemplazar archivos para saber si estás viendo datos originales del juego o un reemplazo de DMM/mod-manager.

### Extraer o entregar

- **Exportar seleccionado** es la ruta más segura para una pequeña cantidad de archivos.
- **Exportar todo** o una extracción filtrada es útil después de verificar que el filtro coincida exactamente con lo que espera.
- Extraiga las imágenes DDS compatibles cuando sea necesario y, a continuación, abra directamente la herramienta de texturas dedicada. Explorador de archivos mantiene el procesamiento de texturas fuera de su superficie de acción normal.

El parche de archivo está intencionalmente separado de la navegación normal. Las acciones de parche solo aparecen para formatos compatibles y utilizan confirmación explícita más copia de seguridad/restauración cuando esté disponible.

### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hant)
