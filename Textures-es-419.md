# Texturas

[⌂ Inicio](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [☰ Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-419) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Índice de documentación</summary>

- [Texturas](#workflow_overview)
- [Texture Workflow Guías](#texture_workflow_guides)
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

## Texturas

**Texturas** conserva los mismos documentos, capas, historial, selección y vínculos a los DDS originales en Editar, Reemplazar, Recolorear y Aumentar resolución.

- **Editar**: añade imágenes o abre un proyecto existente y usa el editor por capas.
- **Reemplazar**: abre una carpeta de archivos PNG/DDS editados externamente, busca sus originales automáticamente y crea un mod. Recargar carpeta actualiza el lote; Eliminar seleccionado y Borrar todo lo administran sin editar cada archivo.
- **Recolorear**: añade una carpeta de mod o ZIP, selecciona texturas o colores de material compatibles y revisa una plantilla.
- **Aumentar resolución**: escanea la raíz de DDS originales configurada o usa los recursos actuales, configura rutas de salida, perfiles, reglas y un motor, y previsualiza la política.
- **Revisar y exportar**: elige exportación de imágenes editadas, coincidencias de sustitución, paquetes de recoloración o salida ampliada. Los originales ambiguos requieren una asociación explícita.

Los trabajos por lotes preparan la salida y solo la publican al completarse correctamente. Si se cancelan o fallan, conservan la salida anterior. Estas rutas de exportación no modifican los mods de origen ni los archivos del juego.

<a id="texture_workflow_guides"></a>

## Texture Workflow Guías

### Reconstruir DDS sin escalar

1. Establecer **Raíz DDS original**, **Raíz PNG**, y **Raíz de salida**. El asistente DDS nativo incluido se selecciona automáticamente.
1. Establezca el backend en **Desactivado**.
1. Coloque los archivos PNG editados en **Raíz PNG** usando rutas relativas coincidentes.
1. Uso **Escanear**, luego **Vista previa de la política**, luego **Empezar**.

### Prueba de escalamiento NCNN directo

1. Configurar el ejecutable NCNN y la carpeta del modelo.
1. Comience solo con color/UI/contenido emisivo, o asigne reglas de ruta exacta para los archivos que desea probar.
1. Utilizar un valor de mosaico modesto si la VRAM es limitada. Si el backend falla, reduzca el tamaño del mosaico antes de cambiar los modelos.
1. Revisar en Comparar y solo luego expandir el filtro.

### Utilice perfiles para una carpeta mixta

1. Cree o duplique perfiles de flujo de trabajo para colores visibles, mapas técnicos de solo conservación y cualquier necesidad especial de salida DDS.
1. Agregue reglas globales amplias para familias de sufijos comunes cerca de la parte superior.
1. Uso **Archivos coincidentes** para crear reglas de ruta exacta para excepciones cerca de la parte inferior.
1. Abierto **Vista previa de la política** y confirme la columna de acción final antes de ejecutar.

<a id="texture_editor"></a>

## Texturas: Editar

**Texturas > Editar** ofrece capas, máscaras, selecciones, bloqueo de canales, pinceles, clonado/reparación, difuminado, enfoque y suavizado.

Al cambiar a Recolorear o Ampliar resolución se conservan las sesiones, el historial, los DDS originales y las asociaciones de destino. Usa **Revisar y exportar** para exportar DDS, PNG, proyectos o paquetes de sustitución. Se mantiene el envío a Creador de iconos. Siguen aplicándose las restricciones de mapas técnicos.

<a id="replace_assistant"></a>

## Texturas: Reemplazar

Abierto **Texturas > Reemplazar**. **Abrir carpeta** reemplaza el trabajo compartido de texturas con archivos PNG/DDS de una carpeta y sus subcarpetas. **Recargar carpeta** vuelve a leer esa carpeta después de cambios externos; **Agregar archivos** agrega archivos. Las cargas de carpetas canceladas, fallidas o vacías conservan el lote actual.

Selecciona filas para **Eliminar seleccionado**, o usa **Borrar todo**. Las casillas controlan qué se incluye en la exportación. Se pide confirmación una sola vez antes de cerrar los documentos del editor; los archivos fuente y los paquetes anteriores se conservan.

En **Originales para coincidencia automática**, selecciona **Archivos del juego** para buscar coincidencias en el archivo cargado, o **Carpeta DDS local** y **Elegir carpeta...** para buscar coincidencias en una carpeta y sus subcarpetas. Haz clic en **Coincidencia automática** otra vez después de agregar originales. La **Archivo seleccionado** fila ofrece **Elegir DDS local...** y **Elegir DDS del archivo...** para asignar un original a un reemplazo.

Resuelve los originales faltantes o ambiguos, elige un perfil de paquete y crea un paquete de reemplazo sin comprimir. Los archivos importados no se abren en el editor. **Abrir en el editor** abre una textura de forma explícita y sus cambios actuales siguen disponibles para crear paquetes.

<a id="texture_recolor"></a>

## Texturas: Recolorear

**Texturas > Recolorear** acepta una carpeta de mod sin empaquetar o un ZIP. Sus destinos aparecen en la lista de recursos compartida.

Elige una plantilla y los destinos, previsualiza el color en el lienzo compartido y abre las texturas editables en Editar cuando sea necesario. Las ediciones actuales se usan en las vistas previas y exportaciones de recoloración. Los colores de material conservan la identidad de su archivo auxiliar.

Uso **Revisar y exportar > Paquete de cambio de color** para elegir perfiles de gestor y salida. Los archivos de origen no cambian; los trabajos fallidos conservan la salida anterior.

<a id="compare_review"></a>

## Revisar y exportar

**Revisar y exportar** usa los recursos seleccionados y el estado actual del documento.

- **Textura editada**: exporta DDS o PNG, o guarda el proyecto por capas.
- **Coincidencias de reemplazo**: abre la pestaña Reemplazar para importar carpetas, buscar originales y crear paquetes. Elige explícitamente las coincidencias ambiguas.
- **Paquete de cambio de color**: elige un perfil de gestor y una ubicación de salida para la plantilla de recoloración actual.
- **Paquete de resolución aumentada**: revisa el progreso del lote y los ajustes de salida.

El lienzo compartido ofrece vistas del original y divididas. Los resultados de exportación siguen disponibles al cambiar de modo; los lotes fallidos o cancelados conservan la salida útil anterior.

<a id="workflow_profiles"></a>

## Perfiles de flujo de trabajo

<details>
<summary>Perfiles de flujo de trabajo</summary>

**Perfiles de flujo de trabajo** son conjuntos de anulación con nombre reutilizables. Se asignan mediante reglas ordenadas y solo anulan los campos que usted completa. Los campos en blanco heredan la configuración actual del flujo de trabajo global.

### Campos de perfil seleccionados

- **Nombre**: nombre para mostrar usado en la tabla de reglas y tabla de archivos coincidentes.
- **acción**: forzar un modo de acción para archivos coincidentes. `Heredar planificador` permite que el planificador decida; `Mejorar y luego reconstruir`, `Reconstruir desde PNG`, `Conservar original`, y `Saltar` forzar ese resultado.
- **Formato DDS / Tamaño DDS / Mipmaps**: anulaciones de salida DDS opcionales aplicadas después de que el archivo coincida.
- **Modelo NCNN directo/escala/mosaico/argumentos adicionales/corrección posterior**: anulaciones opcionales de NCNN directa por archivo. Estos sólo importan cuando el backend seleccionado es directo **Real-ESRGAN NCNN**.

### Perfiles de inicio

- **Color inicial/Albedo**: línea de base mejorada por lotes para texturas de estilo de color visibles.
- **Iniciador normal**: preservar la primera línea de base para mapas normales.
- **Altura/desplazamiento inicial**: preservar la primera línea de base para mapas escalares de altura/desplazamiento.
- **Iniciador especular**: preservar la primera línea de base para máscaras escalares de tipo especular.

Los elementos iniciales deben ser valores predeterminados sensatos, no las “mejores” respuestas universales. Si una familia de archivos realmente necesita ser reconstruida o NCNN directa, duplique el inicio y cree una variante más agresiva.

</details>

<a id="workflow_rules"></a>

## Reglas ordenadas

<details>
<summary>Reglas ordenadas</summary>

**Reglas ordenadas** se evalúan de arriba a abajo con **la última coincidencia gana**. Las reglas de ruta exacta y las reglas glob comparten una misma lista.

### Campos de reglas seleccionados

- **Habilitado**: las reglas deshabilitadas permanecen en la lista pero se ignoran.
- **Partido**: `Patrón glob` coincide con el nombre base o los patrones de ruta relativos; `Ruta exacta` se dirige a un relativo exacto ruta.
- **Patrón**: la ruta global o relativa exacta a coincidir.
- **Perfil de flujo de trabajo**: asigna uno de los perfiles de flujo de trabajo reutilizables anteriores.
- **semántico**: semántica manual opcional anulación como `normal:normal` o `height:displacement`.
- **Perfil del planificador**: anulación opcional del perfil de procesamiento que cambia las suposiciones del planificador, como la compresión preferida, el espacio de color y el comportamiento de conservación. Consulte [Perfiles del planificador](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419#workflow_planner_profiles).
- **Espacio de color**: anulación opcional del espacio de color a nivel de regla.
- **Política alfa**: anulación opcional del manejo alfa a nivel de regla.
- **Ruta del planificador**: anulación de ruta opcional que le indica al planificador qué ruta intermedia preferir. Consulte [Rutas del planificador](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419#workflow_planner_paths).

### Notas de autoría

- Coloque reglas de familia amplias cerca de la parte superior y correcciones únicas de ruta exacta cerca de la parte inferior.
- Usa el [Archivos coincidentes](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419#workflow_matched_files) tabla cuando desea convertir filas seleccionadas en reglas de asignación de ruta exacta rápidamente.
- Si no estás seguro, inspecciona el resultado en **Vista previa de la política** antes de ejecutar **Empezar**.

</details>

<a id="workflow_matched_files"></a>

## Archivos coincidentes

<details>
<summary>Archivos coincidentes</summary>

**Archivos coincidentes** es una tabla en vivo para el conjunto de coincidencias de flujo de trabajo actual: los archivos DDS en **Raíz DDS original** que también coinciden con el filtro de carpeta/archivo actual.

### columnas

- **Camino**: ruta relativa dentro de la raíz DDS original actual.
- **semántico**: tipo/subtipo semántico actual inferido o anulado.
- **regla**: la última regla ordenada coincidente.
- **Flujo de trabajo**: el perfil de flujo de trabajo asignado, si corresponde.
- **Salida DDS**: resumen de anulación de salida DDS efectiva.
- **NCNN**: resumen NCNN directo efectivo para ese archivo.
- **acción**: acción planificada final después de combinar el planificador, la regla, el perfil, el backend y la lógica de seguridad.

**Asignar perfil** crea nuevas reglas de ruta exacta para las filas seleccionadas. Dado que las reglas ordenadas son las que ganan en la última coincidencia, estas reglas de asignación única se agregan al final de la lista de reglas actual.

</details>

<a id="dds_output"></a>

## Salida y preparación de DDS

<details>
<summary>Salida y preparación de DDS</summary>

**Salida DDS** define los valores predeterminados de reconstrucción global para archivos que no reciben un perfil de flujo de trabajo override.

- **Formato**: haga coincidir el DDS original o fuerce un formato DDS nativo compatible.
- **Tamaño**: reconstruir al tamaño PNG, tamaño DDS original o un tamaño personalizado.
- **mapas mip**: mantiene el recuento original, genera una cadena completa, utiliza un solo MIP o fuerza un recuento personalizado.
- **Estadificación DDS**: cuando se habilita con un backend escalable, la aplicación primero convierte los archivos DDS coincidentes en una raíz PNG provisional antes de que se ejecute el backend.

Los perfiles de flujo de trabajo pueden anularlos por archivo. Es por eso que la salida DDS debe considerarse como la capa predeterminada global, no siempre como el resultado final.

</details>

<a id="upscaling_backends"></a>

## Mejora y backends

<details>
<summary>Mejora y backends</summary>

La aplicación admite tres modos de alto nivel en **Ampliación**.

- **Desactivado**: sin backend exclusivo. El flujo de trabajo aún puede reconstruir DDS a partir de entradas PNG existentes.
- **Real-ESRGAN NCNN**: backend directo en la aplicación con modelo global, escala, mosaico, argumentos adicionales, comportamiento de reintento/retroceso y corrección posterior opcional.
- **chaiNNer**: backend externo basado en cadena. La cadena sigue siendo la fuente de verdad de lo que realmente sucede.

### Notas importantes

- Las anulaciones NCNN directas por archivo solo se aplican cuando el backend seleccionado es directo **Real-ESRGAN NCNN**.
- Las reglas de textura automáticas y el comportamiento del planificador siguen siendo importantes incluso cuando se habilita un backend exclusivo.
- **Resumen de ejecución** es la vista de verificación previa de solo lectura para fuentes actuales, backend, ajustes preestablecidos de textura y comportamiento de exportación.
- **Vista previa de la política** es la vista del plan por archivo para el conjunto de coincidencias de flujo de trabajo actual.

</details>

<a id="workflow_planner_profiles"></a>

## Perfiles del planificador

<details>
<summary>Perfiles del planificador</summary>

**Perfil del planificador** es un perfil de procesamiento de bajo nivel utilizado por el planificador. Influye en el formato de textura preferido, el espacio de color, la política alfa, la sugerencia MIP, los tipos de ruta permitidos y el comportamiento de preservar primero.

- `color_default`: texturas de color visibles. Prefiere el manejo del color compatible con sRGB y el tratamiento Mip de estilo de color.
- `color_cutout_alpha`: texturas visibles con corte alfa donde la cobertura alfa debe conservarse con más cuidado.
- `ui_alpha`: texturas visibles estilo UI con alfa.
- `normal_bc5`: mapas normales. Lineal, orientado a BC5, preservar primero.
- `scalar_bc4`: datos escalares/máscara genéricos de un solo canal. Lineal, orientado a BC4, preservar primero.
- `scalar_high_precision_bc4`: mapas técnicos escalares elegibles que pueden usar la ruta técnica de alta precisión en lugar de la ruta PNG visible genérica.
- `packed_mask_preserve_layout`: máscaras de canales empaquetados y mapas de respuesta. Preservar primero para evitar la deriva del canal.
- `premultiplied_alpha_review_required`: contenido alfa premultiplicado que debe revisarse manualmente.
- `float_or_vector_preserve_only`: datos flotantes, vectoriales u otros datos técnicos sensibles a la precisión que deben conservarse únicamente.

En la práctica, utilice perfiles de flujo de trabajo para el comportamiento por lotes de cara al usuario y utilice perfiles del planificador solo cuando necesite cambiar específicamente las suposiciones técnicas del planificador para un archivo o familia de archivos coincidentes.

</details>

<a id="workflow_planner_paths"></a>

## Rutas del planificador

<details>
<summary>Rutas del planificador</summary>

**Ruta del planificador** elige la ruta intermedia que el planificador debería preferir para un archivo coincidente.

- `visible_color_png_path`: Ruta PNG de color visible: imágenes intermedias genéricas de 8 bits para texturas de color.
- `technical_preserve_path`: Ruta técnica de conservación: mantiene el DDS original sin cambios porque el flujo actual no se considera fiable para esta textura.
- `technical_high_precision_path`: Ruta técnica de alta precisión: usa PNG intermedios de alta profundidad de bits para texturas técnicas escalares compatibles, en lugar de la ruta genérica de color visible.

### Comportamiento del servidor

- **Backend deshabilitado**: la ruta de color visible se reconstruye a partir de las entradas PNG actuales. La ruta de alta precisión se puede reconstruir a partir de datos PNG válidos de alta profundidad de bits, si están presentes.
- **NCNN Real-ESRGAN directo**: se admite la ruta de color visible. La ruta técnica de alta precisión no es compatible con el tramo actual, por lo que se conserva el comportamiento cuando se elige esa ruta.
- **chaiNNer**: solo se confía en la ruta de color visible en el tramo actual. Las rutas de preservación técnica/alta precisión se mantienen en primer lugar.

Utilice las anulaciones de ruta del planificador con cuidado. Forzar texturas técnicas en `visible_color_png_path` se trata intencionalmente como una opción de mayor riesgo.

</details>

### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Textures) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant)
