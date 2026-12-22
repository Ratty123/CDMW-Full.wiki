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
- [Movimiento y combate](#guide-placement-and-animations)
- [Velocidad y prefabs (movido)](#guide-speed-and-prefabs)
- [Audio & Voz en off](#guide-audio-and-voiceover)
- [Deformación y ajuste](#guide-morph-and-refit)
- [Blender Bridge](#guide-blender-bridge)
- [Texturas](#guide-textures)

**Utilidades**

- [Gestión de mods](#guide-mod-management)
- [Proyectos y conflictos](#guide-projects-and-conflicts)
- [Objetos independientes](#guide-independent-item-packages)
- [Traducciones / Búsqueda de texto](#guide-translations-and-text-search)
- [Explorador de formatos / Investigación](#guide-formats-and-research)

**Ayuda**

- [Perfil y configuración](#guide-settings-and-profiles)
- [Conexiones de IA (MCP)](#guide-ai-connections)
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

[Lista de verificación de la primera ejecución](#guide-getting-started) · [Crear nuevo objeto](#guide-create-new-item) · [Editor de malla](#guide-mesh-editor)

<a id="overview"></a>

### Descripción general

| Área | Herramientas |
| --- | --- |
| Recursos | [Crear nuevo objeto](#new_item_studio), [Explorador de archivos](#archive_browser), [Biblioteca de modelos](#model_library), y [Creador de iconos](#icon_creator) |
| Creación | [Editor de malla](#mesh_editor), [Movimiento y combate](#placement_studio), [Audio & Voz en off](#audio_studio), [Deformación y ajuste](#morph_refit), [Blender Bridge](#blender_bridge), y [Texturas](#workflow_overview) |
| Utilidades | [Gestión de mods](#mod_management), [Proyectos y conflictos](#projects_conflicts), [Explorador de formatos](#format_explorer), [Traducciones](#translation_studio), [Investigación](#research), y [Búsqueda de texto](#text_search) |

- En la primera ejecución, siga las instrucciones: [Lista de verificación de la primera ejecución](#first_run_checklist).
- La aplicación se abre en el Espacio de trabajo compacto.

**Ayuda > Documentación** abre el manual de la wiki de GitHub en el idioma de la interfaz.

> [!NOTE]
> Si CDMW no puede abrir un navegador, abre el manual integrado.

- **Paleta de comandos** se abre con Ctrl+Mayús+P desde la aplicación o la vista 3D del Editor de malla.
- Busca comandos de la herramienta actual o de la aplicación.
- Los recientes aparecen primero, con sus atajos.
- Si un comando no está disponible, se indica el motivo.
- En el Editor de malla, los comandos actúan en la pestaña visible.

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
- CDMW nunca escribe en los archivos del juego: la extracción y la vista previa solo los leen, y lo que creas se escribe como un mod.

- CDMW nunca escribe en la carpeta del juego.
- Una carpeta de salida, de compilación o de mod que elijas dentro de ella, dentro de una carpeta DLC del juego o dentro de cualquier otra instalación de Crimson Desert se rechaza antes de escribir nada, y el mensaje nombra la carpeta.

1. Elige una carpeta fuera del juego; un gestor de mods instala el mod.

- Solo Restaurar copia de seguridad... y Quitar lo que instaló un CDMW anterior... en Explorar archivos escriben allí, para devolver o quitar lo que cambió un CDMW anterior.
- Si cambias la carpeta del juego mientras CDMW está abierto, la anterior sigue protegida hasta que CDMW se cierra.

> [!NOTE]
> **Borrar raíz** y **Borrar raíces del flujo de trabajo** también rechazan carpetas que contengan una instalación del juego.

Si no estás seguro de qué es un archivo, clasifícalo o inspecciónalo en Investigación antes de asignarle un perfil de flujo de trabajo agresivo.

[↑ Contenido](#contents)

---

<a id="guide-getting-started"></a>

## Lista de verificación de la primera ejecución

<a id="first_run_checklist"></a>

1. En **Configuración > Apariencia**, elige el idioma y el tema compartido que prefieras.
1. En **Configuración > Configuración inicial**, ejecuta **Iniciar espacio de trabajo** si quieres que la aplicación cree sus carpetas de trabajo habituales; después, revisa el estado de los componentes auxiliares incluidos y opcionales.
1. En **Configuración > Rutas > Ubicaciones de archivos**, establece **Juego / Paquete** en la carpeta de Crimson Desert o en la raíz de paquetes antes del primer análisis del Explorador de archivos.
1. Empieza en el **Explorador de archivos** con una exploración de solo lectura: analiza, filtra, previsualiza, inspecciona los enlaces de Familias de recursos y extrae una muestra pequeña antes de abrir una herramienta de autoría.
1. Usa el [Índice de documentación](#guide-tools-and-navigation) o busca para elegir una herramienta.
1. En **Texturas > Aumentar resolución**, establece **Raíz DDS original**, **Raíz PNG**, y **Raíz de salida**. Usa primero **Desactivado** y después un **Real-ESRGAN NCNN** o **chaiNNer** configurado.
1. Mantén activadas la política de texturas que prioriza la conservación y las reglas automáticas, revisa el plan y prueba un lote pequeño y filtrado antes de ampliarlo.
1. Elige carpetas de salida fuera de la carpeta del juego. Activa y monta los mods terminados en DMM.
1. Cuando la configuración sea estable, exporta desde **Configuración > General** un perfil de la aplicación para que las rutas, las preferencias, el idioma y el diseño puedan restaurarse juntos.

Si algo falla, abra [Solución de problemas y límites](#troubleshooting) y verifique el registro en vivo antes de cambiar muchas configuraciones a la vez.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Contenido](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Índice de documentación

| Nombre | Camino |
|---|---|
| [Explorar archivos](#guide-archive-browser) | Recursos > Explorar archivos |
| [Crear nuevo objeto](#guide-create-new-item) | Recursos > Crear nuevo objeto |
| [Biblioteca de modelos](#guide-model-library) | Recursos > Biblioteca de modelos |
| [Íconos de objetos](#guide-item-icons) | Recursos > Íconos de objetos |
| [Editor de malla](#guide-mesh-editor) | Creación > Editor de malla |
| [Borradores y mods](#guide-mesh-editor) | Creación > **Borradores y mods** |
| [Movimiento y combate](#guide-placement-and-animations) | Creación > Movimiento y combate |
| [Audio & Voz en off](#guide-audio-and-voiceover) | Creación > Audio & Voz en off |
| [Texturas](#guide-textures) | Creación > Texturas |
| [Gestión de mods](#guide-mod-management) | Utilidades > Gestión de mods |
| [Inspeccionar formatos de archivo](#guide-formats-and-research) | Utilidades > Inspeccionar formatos de archivo |
| [Editar traducciones](#guide-translations-and-text-search) | Utilidades > **Editar** traducciones |
| [Investigación de recursos](#guide-formats-and-research) | Utilidades > Investigación de recursos |
| [Buscar texto en archivos](#guide-translations-and-text-search) | Utilidades > Buscar texto en archivos |

[↑ Contenido](#contents)

---

<a id="guide-faq"></a>

## Preguntas frecuentes

<a id="faq"></a>

##### ¿Debo usar Editor de malla o Crear nuevo objeto?

Usa Editor de malla para modificar un modelo existente del juego. Usa Crear nuevo objeto para crear un objeto independiente con su propia identidad, apariencia y forma de obtenerlo; puedes abrir su modelo importado en Editor de malla.

### [Editor de malla](#mesh_editor)

##### ¿Finalizar edición de malla instala mis cambios?

Para un modelo abierto desde Explorador de archivos, **Finalizar edición de malla** acepta la edición y guarda un borrador. Usa **Construir mod** para escribir el mod, luego actívalo y móntalo en DMM. **Edición libre** tiene su propia exportación de paquetes.

##### ¿Por qué una pieza oculta sigue apareciendo en la exportación?

**Vista** solo oculta una pieza en la vista previa. Usa **Mod** o **Incluir** para excluirla de la exportación de un modelo de juego compatible y comprueba **Vista previa de salida**. En Crear nuevo objeto, desmarca el componente completo o elimina las caras que no quieras.

##### ¿Cómo continúo una edición de malla guardada?

Abre **Borradores y mods** y elige **Seguir editando** en el borrador o mod creado. Las ediciones aún abiertas en el editor se conservan hasta que las termines o descartes, y el borrador conserva su historial de Deshacer.

##### ¿Puedo editar un modelo en Blender y traerlo de vuelta?

Usa Exportar… para guardar GLB, FBX u OBJ con sus archivos complementarios, y luego **Abrir paquete en CDMW...** para traerlo de vuelta. Mantén juntos los archivos complementarios. El retorno exacto necesita identidades estables de vértices y articulaciones; los cambios de topología pueden impedirlo.

##### ¿Qué opción de pesos debo elegir al importar en Editor de malla?

**Conservar pesos importados** requiere el rig del juego correspondiente al modelo. **Reducir a seis influencias** reduce los pesos compatibles al límite del juego. **Mover a huesos padre** conserva los pesos de huesos que el modelo original no usa moviéndolos a un hueso padre. **Transferencia desde el original** copia los pesos de la superficie original; revisa el resultado en **Esqueleto y pesos**.

##### ¿Qué ajustes de exportación de Blender permiten devolver una malla?

Exporta glTF 2.0 limitado a Selected Objects, con Data > Mesh > Attributes marcado, Use Vertex Color en Active e Include All Bone Influences marcado. Guarda encima del GLB exportado, junto a su archivo complementario .meta.json, y luego elige **Abrir paquete en CDMW...**. Todos los pasos están en Ida y vuelta con Blender, en el Editor de malla.

##### ¿Por qué CDMW rechaza mi malla de Blender?

Sus vértices ya no coinciden con la exportación: se agregaron o borraron vértices, un modificador cambió la topología, no se exportaron los ID de vértice o el archivo regresó en otro formato. El mensaje nombra la parte. Deshaz ese cambio, o usa Importar reemplazo… para una forma nueva.

##### ¿Por qué mi modelo importado brilla como un espejo?

Con **Materiales y texturas importados**, la superficie viene del mapa o valor de rugosidad del propio modelo o, si no, de la pieza del juego que reemplaza. Una rugosidad cercana a 0 % brilla como un espejo; sube la Rugosidad para un acabado más mate.

### [Crear nuevo objeto](#new_item_studio)

##### ¿Cómo elijo una plantilla para un objeto nuevo?

Empieza con la misma familia de equipamiento y prueba primero su modelo original con una sola tienda. La plantilla aporta el comportamiento en el juego y las dependencias, pero no adapta automáticamente cualquier forma importada.

##### ¿Por qué se rechazan los pesos de skinning importados?

**Conservar pesos importados** necesita el esqueleto propio de la plantilla, con los huesos en reposo sin modificar. Usa **Exportar esqueleto GLB…** para obtener ese rig, o importa con **Transferir desde plantilla** para copiar sus pesos. Comprueba después el ajuste.

##### ¿Cómo devuelvo los cambios de Editor de malla a mi objeto nuevo?

Elige **Finalizar y volver a Crear nuevo objeto**. CDMW acepta la edición y vuelve a aplicar la colocación si ya se había aplicado. Si la edición sigue abierta, finalízala y elige **Usar cambios del Editor de malla** en Crear nuevo objeto.

##### ¿Por qué Construir plan indica que hay cambios sin aplicar?

Elige **Aplicar colocación** después de cambiar el modelo importado o su colocación, y vuelve a crear el plan. Aplica también los cambios de efectos pendientes. Selecciona cada componente editado para comprobar su estado; **Construir plan** no aplica esas ediciones por ti.

##### ¿Cómo exporto un objeto nuevo y lo encuentro en el juego?

Elige una tienda, receta o recompensa en **Distribución**. Exporta una carpeta de mod DMM, o envía un paquete .cdmw mediante **Enviar a DMM** en Gestión de mods. Activa el mod y su entrada de registro de objetos, si la hay, y móntalo en DMM; el objeto no se añade directamente al inventario.

##### ¿Lo puede equipar y las referencias de ajuste adaptan mi modelo automáticamente?

No. Lo puede equipar cambia quién puede equipar el objeto. Una referencia de ajuste es solo una guía visual y no se incluye en la exportación. Ajusta tu propio modelo y pruébalo en el juego; el ajuste automático y la compatibilidad no están verificados.

##### ¿Por qué falta piel después de acortar una prenda?

En **Cuerpo debajo**, conserva el cuerpo o las capas de ropa que el componente seleccionado ya no necesita recortar. Usa una carpeta de mod DMM; los paquetes .cdmw no pueden contener esos cambios. Otros objetos equipados aún pueden ocultar esas capas, así que compruébalo en el juego.

##### ¿Por qué la tela pintada no se mueve en la vista previa?

Crear nuevo objeto no simula el movimiento de la tela. Mantén **Tela / física de la plantilla** activado para un modelo importado con pintura de tela, aplica la colocación y revisa las advertencias. La tela pintada y las guías generadas son experimentales y no se han comprobado en el juego.

##### ¿Por qué mi objeto importado es diminuto, enorme o está girado?

La armadura y la ropa se colocan exactamente como se exportaron, así que expórtalas de pie y erguidas en el marco corporal del juego, de preferencia sobre el esqueleto de **Exportar esqueleto GLB…**. **Ajustar a la plantilla** escala, gira y mueve el modelo sobre la plantilla, y **Restablecer rotación** deshace el giro. Para armas, usa **Giro rápido** y los valores de colocación. Luego elige **Aplicar colocación**.

##### ¿Puedo importar FBX?

Sí. CDMW convierte FBX con Blender, por eso pide blender.exe la primera vez. GLB es la mejor opción para modelos con esqueleto.

##### ¿Qué hago si mi modelo tiene demasiados vértices?

Cada sección de malla está limitada a 65.535 vértices. Reduce el modelo en Blender antes de importarlo, por ejemplo con Decimate.

### [Texturas](#workflow_overview)

##### ¿Necesito instalar un convertidor DDS?

No. El archivo cd-texture-dx.exe incluido convierte y reconstruye DDS. Las vistas previas GPU compatibles leen DDS directamente; las demás siguen usando el conversor.

##### ¿Debería mejorar cada textura?

No. Comience con colores visibles, UI o texturas emisivas. Normalmente, las normales, las máscaras empaquetadas, los vectores, los mapas de altura y los mapas de desplazamiento deben permanecer preservados primero a menos que conozcas la familia.

##### ¿Cuándo debo utilizar el Reemplazo de textura?

Úselo para reemplazos de PNG/DDS editados de una sola vez. Utilice el flujo de trabajo de texturas para la reconstrucción o ampliación por lotes de un árbol DDS suelto.

##### ¿Cuál es el primer backend más seguro?

Uso **Desactivado** primero en probar rutas y comportamiento de reconstrucción de DDS. Luego prueba directamente **Real-ESRGAN NCNN** o un bien conocido **chaiNNer** cadena en un pequeño subconjunto.

##### ¿Por qué cambiaron el brillo o los detalles de la salida?

Los modelos exclusivos y los modos de corrección pueden cambiar la luminancia, el contraste, el alfa o los detalles. Compare con el original, pruebe un modelo diferente, reduzca la configuración agresiva o pruebe la corrección de coincidencia de origen para texturas visibles.

### General

##### ¿Puede una aplicación de IA hacer mods por mí?

Una aplicación de IA puede trabajar en las herramientas de CDMW mientras tú miras, pero es una ayuda, no un creador de mods: revisa cada cambio antes de compilar y prueba tú mismo el mod en el juego. Consulta [Conexiones de IA (MCP)](#ai_connections).

##### ¿Puede la aplicación parchear los archivos directamente?

CDMW compila mods para DMM. Explorar, previsualizar y extraer solo leen los archivos del juego.

##### ¿Dónde se almacenan las configuraciones?

El archivo de configuración y el caché se almacenan junto al archivo ejecutable o de origen local. Consulte [Configuraciones, archivos y dependencias](#settings_files).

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

- **Explorador de archivos** escanea y explora los archivos de Crimson Desert en vista plana o de árbol.

1. Úsalo para previsualizar y extraer archivos o guardar ediciones compatibles como mods sueltos para DMM.

> [!WARNING]
> - **Nota del primer escaneo:** conjunto **Configuración > Rutas > Ubicaciones de archivo > Juego/Paquete** primero.
> - La indexación de archivos complementarios global opcional puede llevar mucho tiempo porque lee muchos archivos complementarios de materiales para crear conexiones de textura inversa.
> - Si lo habilita, déjelo completar; El recuento de trabajadores y el comportamiento de la caché se configuran en **Configuración > Rendimiento**.

- Los análisis de la carpeta del juego ignoran bin64 (incluidos BSX, CDAL, dmm, CrimsonFastLoad y .CrimsonModsCache), así como las carpetas raíz BSX, CDAL, CrimsonFastLoad, dmm y .CrimsonModsCache de forma predeterminada.
- Las listas de exclusión personalizadas guardadas no cambian.
- Para excluir manualmente un cargador de mods o una carpeta de volcados, agrega bin64 o esa carpeta en **Configuración** > Rutas > Carpetas ignoradas y vuelve a cargar o actualiza los archivos del juego.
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
| Movimiento y combate | Colocación del equipo, animación y revisión de combate. | Abre el espacio de trabajo dedicado desde Creación. Los archivos de física HKX se abren en el Editor de física HKX desde el menú Herramientas o el menú contextual del archivo. |

- Escanear las raíces de los paquetes y almacenar en caché el índice del archivo descubierto localmente.
- Filtrar por ruta, paquete, carpeta, función probable, tamaño y capacidad de vista previa, luego cambie entre navegación plana y en árbol según sea necesario.
- Usa el **Estado** columna para comprender duplicados de administradores de mods como DMM: las filas de mods activos anulan los originales, las filas sombreadas están presentes pero no la carga útil activa, y las filas de mods agregados no tienen contraparte original.
- Vista previa de DDS/imágenes admitidas, archivos tipo texto y recursos estructurados como `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, resúmenes de HKX/Havok, audio/video y recursos de modelos como `.pam`, `.pamlod`, y `.pac`.
- Extraer contenido seleccionado o filtrado a carpetas sueltas.
- Uso **Buscador de elementos** cuando un nombre/categoría/icono es mejor punto de partida que un camino crudo; Las categorías de armaduras y equipo para caballos se infieren a partir de nombres de objetos, ID y metadatos del juego cuando es posible.
- En el Buscador de elementos, selecciona Barcos para explorar equipo, planos y materiales de barcos. Marca Solo objetos del DLC para mostrar los objetos nuevos en cualquier categoría; se excluyen los objetos del juego base actualizados por el DLC. Los recuentos de las categorías reflejan la casilla y el filtro se recuerda al volver a abrir el buscador. Borrar lo restablece.
- «Ocultar objetos no equipables» comprueba los avisos del objeto, el equipo oculto o de prueba y los modelos de jugador. Selecciona «Armadura masculina» o «Armadura femenina» para filtrar por modelo. Las piezas compartidas aparecen en ambas listas. «Todas las armaduras» incluye las de compatibilidad desconocida. El uso en el juego no está confirmado. «Limpiar» restablece los filtros.
- Encontrarás los engranajes del Abismo que se insertan en ranuras en Progression / Reward, dentro de Skill o Stat. Las referencias a espacios de equipo no colocan estos objetos en categorías de armadura.
- Uso **Buscador de cuerpos y rostros** para explorar modelos y variantes de apariencia, incluidas criaturas y monturas, con miniaturas y una vista previa interactiva independiente.
- Uso **Buscador de NPC** para buscar un NPC por nombre o ID y enumerar cada pieza de su archivo de apariencia: armadura, cuerpo, cabeza y cabello, cada una con su archivo `.pac` .
- Inspecciona las texturas de los modelos referenciados, exporta las mallas compatibles como OBJ/FBX con dependencias, o abre una directamente en Editor de malla. Las operaciones de reemplazo/importación-vista previa, intercambio, edición de materiales y transferencia de herramientas de textura no son acciones de malla del Explorador de archivos.
- Uso [Movimiento y combate](#placement_studio) para revisar la colocación de equipo admitida, los zócalos, los reemplazos de animación y los eventos de combate de un movimiento.
- Uso [Inspector de prefabs](#prefab_inspector) para cambiar las piezas que forman un prefab y guardarlo como mod.
- Inspecciona y extrae entradas DDS sin editarlas aquí.
- Restaurar copia de seguridad... devuelve los archivos que una versión anterior de CDMW cambió en el juego, a partir de la copia de seguridad que creó entonces. Pregunta antes de escribir y restaura solo los archivos que contiene esa copia. CDMW ya no cambia los archivos del juego; todo lo que crea es un mod. Solo devuelve un archivo dentro de la carpeta del juego configurada en CDMW; una copia de seguridad hecha para otra carpeta del juego se rechaza antes de escribir nada, y el mensaje nombra el archivo.
- Quitar lo que instaló un CDMW anterior... quita las superposiciones y el cargador del juego que CDMW hasta la 0.11.0-alpha.31 podía instalar en la carpeta del juego. Primero revisa y muestra cada carpeta, archivo y entrada que va a quitar; solo quita lo que puede comprobar que puso CDMW y muestra todo lo demás como que no es de CDMW. Se conservan tu cargador ASI y tus copias de seguridad de partidas, y los números de objeto que usa **Enviar a DMM** se pasan antes a la carpeta de CDMW. Pregunta antes de quitar nada, se niega mientras el juego o DMM estén abiertos y hace copia de cada archivo que cambia, así que Restaurar copia de seguridad... lo devuelve todo. Si la revisión indica que la lista de montaje de la versión actual del juego aún nombra carpetas de CDMW, usa primero Verificar integridad de los archivos del juego en Steam y vuelve a comprobar.
- Reemplaza sonidos y edita bancos de sonido como mods sueltos de DMM: **Importar WAV como mod suelto** en un `.wem`, y **Reemplazar sonido incrustado como mod suelto** o **Editar banco de sonido como mod suelto** en un `.bnk`. Los archivos del juego instalados no se modifican. Consulta [Guías del Explorador de archivos](#archive_guides).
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

- **Buscador de elementos** abre juntas las piezas que viste un objeto en Explorar archivos, con sus variantes de material y sin el modelo que se muestra al soltarlo al suelo.
- **Componentes del conjunto** agrupa el conjunto por archivo.
- Al seleccionar un archivo se resaltan sus piezas y el conjunto sigue visible.

- **Escena** es una lista de tamaño ajustable con archivos y piezas, junto a la vista previa 3D.
- Marca un archivo o una pieza para mostrarla, incluso componentes de prefab que no se hayan cargado, como una vaina.
- Pasa el cursor para resaltar y haz clic para seleccionar.
- Haz clic en un espacio vacío o presiona Esc para borrar la selección.

1. Uso **Mostrar todo** o **Aislar** en el panel o su menú contextual.

- El menú también ofrece **Ocultar** y **Previsualizar solo este archivo**.

1. Elige **Abrir las partes marcadas en el Editor de malla** para abrir en una sesión todos los archivos que tengan una pieza marcada, con las demás piezas ocultas.

- **Agregar a la escena** reúne modelos de distintos objetos o carpetas en una sola vista previa.
- Haga clic derecho en un modelo de la lista de archivos y elija esta opción: el modelo se muestra con los modelos que ya están en la vista previa.
- Elegida sobre el modelo que se muestra, la opción empieza una escena con ese modelo.
- Busque el siguiente modelo y agréguelo también; la escena se conserva mientras busca, y Borrar alcance la termina.

- **Quitar de la escena** en el menú contextual del panel Escena quita un archivo de la escena.
- Cuando queda un solo modelo, la vista previa lo muestra solo.
- **Abrir las partes marcadas en el Editor de malla** abre los modelos de la escena como una sola sesión, y **Construir mod** escribe cada archivo modificado en un solo mod.

- Una escena admite hasta 33 modelos, y solo se pueden agregar modelos .pac.
- Cada modelo se dibuja en su propio espacio de modelo: la armadura queda alineada sobre el cuerpo, mientras que un arma o un accesorio queda en su propio origen.

> [!NOTE]
> Agregar a la escena no mueve nada a su lugar.

- Un modelo que agregue se dibuja con su variante de material predeterminada; las piezas del conjunto de un objeto conservan los colores del objeto.
- Elija Previsualizar solo este archivo en un modelo de la escena para empezar una nueva.

- Explorar archivos muestra el panel para todos los modelos.
- Biblioteca de modelos, Crear nuevo objeto, el buscador de personajes y la vista previa de referencia lo muestran para modelos de varias piezas.

- El Buscador de elementos muestra los iconos y enlaces a modelos de barcos recuperados; si un icono no está disponible, conserva la ficha con una letra.
- El Buscador de cuerpos y rostros lee los nombres de personajes tanto del juego base como del DLC.

- El DLC incluye sus propias copias de unos 13.500 archivos base, sobre todo texturas, datos de niveles y modelos.
- El explorador de archivos, las vistas previas y los editores abren la copia del DLC, que se espera que el juego cargue en lugar del archivo base.
- La búsqueda por nombre de objeto también encuentra objetos del DLC.
- Los paquetes de texturas pueden reemplazar texturas que solo incluye el DLC; un paquete así requiere tener el DLC instalado.
- Las entradas de audio ofrecen **Importar** WAV como mod suelto, que escribe un mod suelto para DMM en lugar de modificar los archivos del juego.

1. Explorar archivos y la vista previa de reemplazo de texturas muestran las DDS compatibles en la GPU.
1. Elige RGB, R, G, B o A, un nivel mip y la reconstrucción opcional de Z de las normales; usa Ajustar, 100 %, zoom y desplazamiento.

- Los canales con signo van del negro en -1 al blanco en +1.

> [!NOTE]
> Las entradas no compatibles usan vistas previas de imagen.

- El lienzo de edición no cambia.

Si la vista previa de un DDS muestra bytes sin procesar, abre Detalles e incluye en tu reporte la ruta del archivo y la línea que comienza con Decoded preview failed.

> [!NOTE]
> Las cadenas legibles por sí solas no identifican el error de decodificación.

- Los archivos preparados del archivo de juego y la caché de vistas previas DDS admiten rutas largas de Windows sin cambiar la configuración de Windows.
- Si el acceso sigue fallando, Detalles muestra el error del sistema operativo y la longitud de la ruta.

- Vuelve a abrir la entrada DDS o elige Actualizar para reintentar una vista previa fallida.
- La visualización de bytes sin procesar no se guarda como una vista previa correcta.

1. Usa las acciones junto a la vista previa para ver qué ediciones o exportaciones admite la entrada seleccionada.

- Si las texturas referenciadas por un modelo no están disponibles, la vista previa muestra su geometría con el aviso Texturas no disponibles.
- No se reutilizan las texturas predeterminadas de otro material.

**Acciones > Resultados editados...** muestra las mallas agregadas desde Editor de malla durante la sesión actual de la aplicación para que puedas abrir una y hacer otro repaso.

#### Mods montados en DMM (experimental)

- Cuando DMM 5 monta mods mediante `bin64\dmm\manifest.tsv`, Explorar archivos, las vistas previas, el Editor de malla, el Editor de texturas y Extraer abren los archivos montados de DMM en lugar de los del juego mientras mantienen las tablas del juego sin modificar.
- Las vistas previas muestran una insignia del mod de DMM y Detalles indica el mod activo; CDMW nunca modifica los archivos de DMM.

Haga clic **Mods de DMM** en la barra de herramientas de Explorar archivos para ir directamente a **Gestión de mods > Montado en DMM**, inspecciona cada archivo montado y sus solapamientos entre mods habilitados, alterna entre DMM y original con actualización inmediata de vista previa, filtra Explorar archivos o abre directamente mallas y texturas DDS montadas o sobrescritas.

#### Secuencias de decals vinculados al esqueleto

- Haz clic derecho en un PASEQ del explorador de archivos y elige **Editar** decal vinculado al esqueleto... para cambiar las rutas de texturas y los ajustes existentes, y guardar una copia suelta.
- Solo se muestran los ajustes almacenados; los ausentes conservan los valores predeterminados del juego.
- Las rutas de texturas pueden cambiar de longitud.
- Guardar sin cambios conserva los bytes originales; las copias editadas se vuelven a abrir y se comprueba que no haya cambios ajenos a la edición.

> [!WARNING]
> Este editor experimental admite secuencias de decals vinculados al esqueleto con metadatos 3 y serialización 13/14.

> [!NOTE]
> No agrega eventos ni ajustes, no instala el efecto ni verifica su mezcla, vinculación o eliminación en el juego.

#### Exportación GLB / FBX / OBJ

- **Configuración** > Rendimiento > Límite de texturas al exportar mallas limita el lado más largo a 512, 1K, 2K, 4K u 8K.
- Automático conserva los tamaños de exportación habituales.
- Prueba 2K para mallas grandes.
- Las imágenes más pequeñas y los archivos originales se conservan.

1. Elige Exportar este modelo como GLB... para un modelo PAC, PAM o PAMLOD.

- GLB aparece primero para editar modelos con rig; FBX y OBJ siguen disponibles.
- GLB incluye los metadatos auxiliares y las texturas localizadas, además de los pesos cuando se resuelven el esqueleto y la correspondencia de huesos.

1. Mantén juntos los archivos auxiliares para la edición de ida y vuelta.
1. Revisa las advertencias: si falta el esqueleto o no se resuelve la correspondencia, la exportación no contiene pesos utilizables.

- OBJ solo contiene geometría.

- Para las armaduras y prendas de PNJ en `character/model/3_npc/`, **GLB** y **FBX** la exportación usa el esqueleto de jugador de la raza y el cuerpo del PNJ.
- Algunas piezas no tienen esqueleto: ningún esqueleto del juego contiene todos sus huesos, así que solo se pueden exportar sin esqueleto ni pesos.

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
1. Uso **Actualizar** tras una actualización del juego. El botón pasa a **Cancelar** desde la primera comprobación de versión. Escanear y el campo de la carpeta del juego quedan desactivados hasta que termina la actualización.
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
- Busca las flechas en **Arma > Flechas / Munición** en el Buscador de elementos.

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

1. En Explorador de archivos, haz clic en **Gráficos de acciones** y elige **Buscar gráfico de acciones por personaje...**, selecciona la ranura de arma de un personaje y haz clic en **Editar gráfico**. También puedes hacer clic derecho en un gráfico de acciones (.paac) y elegir **Editar gráfico de acciones (Experimental)...**.
1. Presiona Ctrl+F para buscar por personaje, ranura y gráfico a la vez, o pega una ruta .paac.
1. Debajo de cada ranura, el buscador muestra los gráficos que incluye el gráfico de esa ranura. El gráfico que se reproduce depende de las armas equipadas, así que revisa la ranura de ese equipamiento y sus gráficos incluidos: la pose de reposo de Kliff con dos armas viene de dualweapon_upper, que incluye su gráfico SubWeapon.
1. En la pestaña Animaciones, selecciona una animación. Cambia su clip, espacio de mezcla, Máscara corporal (MaskPart) o Clip inferior emparejado y haz clic en **Establecer para esta animación**; las otras animaciones que reproducen el mismo clip conservan el suyo. Cambiar Clip inferior emparejado actualiza su hash automáticamente.
1. **Usar duración del clip** ajusta el Fin del clip de la animación a la duración del clip del campo Clip. **Mostrar en el Explorador de archivos** busca ese clip para que puedas previsualizarlo mientras el editor sigue abierto.
1. Haz clic en **Otros gráficos que reproducen este clip...** para ver qué otros gráficos reproducen el clip seleccionado y qué personajes los usan. El juego elige un gráfico según el personaje y el arma en la mano, así que marca cada gráfico que deba cambiar y haz clic en **Cambiar en los gráficos marcados**; al exportar reciben el mismo cambio de clip en el mismo mod.
1. Escribe nuevos valores de tiempo en la columna Nuevo de Temporización. La velocidad del gráfico, encima de las pestañas, escala todo el gráfico.
1. Algunos movimientos, como esquivas y volteretas, pueden reproducirse desde el gráfico de la parte inferior del cuerpo del personaje (en Kliff, basic_lower). Si un cambio de tiempo no se ve en el juego, revisa también ese gráfico.
1. En Eventos de fotograma, selecciona un evento para cambiar su zócalo, parte del equipo, efecto, prefab o secuenciador, o el modo y el tiempo de mezcla de un evento de zócalo. Elige Solo esta animación o Todas las animaciones que usan este evento y luego haz clic en **Establecer campos del evento**. Los eventos de combate (ataque, proyectil, sonido, voz, escala de tiempo, sacudida de cámara, rotación e ilusión) también listan números tipados, y los eventos de sonido muestran sus nombres de Wwise; lo que hace un número en el juego no está comprobado.
1. En la pestaña Nombres y rutas, elige una tabla, selecciona una entrada y haz clic en **Reemplazar en todas partes** para cambiar cada uso en el gráfico.
1. Haz clic en **Aplicar y volver a leer**. Las tablas y la lista de cambios muestran ahora lo que contiene el gráfico editado.
1. Haz clic en **Exportar mod de DMM...**, ponle nombre al mod y haz clic en **Enviar a DMM**; luego actívalo en DMM y haz clic en Mount. **Guardar carpeta del mod...** escribe la misma carpeta del mod en otro lugar.
1. Para distribuir varios gráficos como un solo mod, exporta cada gráfico con el mismo nombre de mod y con Conservar los otros gráficos que ya tiene un mod con este nombre marcado. Para continuar un mod después, haz clic en **Gráficos de acciones**, elige **Abrir mod de gráficos de acciones...** y selecciona su carpeta.
1. Filtra los gráficos por nombre o carpeta. Al exportar a un mod nuevo solo se incluyen el gráfico seleccionado y los cambios vinculados. Los mods con archivos sueltos se conservan sin cambios.

Aquí solo pueden cambiar los campos enumerados arriba.

> [!NOTE]
> - Las ramas, las condiciones y el resto del contenido de los eventos de fotograma se quedan como vienen de fábrica, y las tablas compartidas commonactioninfo no se pueden editar; Movimiento y combate edita las ventanas de combate y los valores de las ventanas de rama, y agrega o quita eventos de fotograma y ventanas.
> - CDMW avisa cuando un clip, un espacio de mezcla o un secuenciador no está en los archivos del juego, o cuando el nombre de un zócalo, una parte o un efecto no está en el gráfico; un zócalo o una parte que el personaje no tiene no hace nada.

- Si un clip nuevo es más largo o más corto, ajusta los tiempos de inicio y fin de la animación.
- Los cambios de clip (una vez cambiados todos los gráficos que reproducen el clip), la velocidad del gráfico y las ventanas de velocidad funcionaron en el juego; también se reportó externamente que establecer Máscara corporal en FullBody en las filas de espera de fist_upper funcionó en el juego.

> [!WARNING]
> Los demás valores de tiempo, ediciones de eventos, otras máscaras y clips inferiores emparejados aún no se han probado en el juego.

- Familia de recursos muestra los metadatos de eventos de un clip, su LOD de distancia y sus copias en otros idiomas de voz como Estructura de ruta.
- Un clip de sincronización labial y la línea de voz con el mismo nombre e idioma se emparejan como Nombre de la línea; ninguno de los dos archivos nombra al otro.
- Los detalles de los sonidos de Wwise muestran el códec, la duración, los puntos de bucle y los marcadores.

> [!NOTE]
> La búsqueda es de solo lectura y se puede cancelar.

Se omiten los archivos de más de 32 MiB; la búsqueda continúa en lotes acotados sin un límite fijo de bytes totales, hasta 2,000 resultados.

> [!NOTE]
> Revisa los recuentos de archivos omitidos, ilegibles y no compatibles; no encontrar coincidencias no significa que el recurso no se use.

Para cambiar la rapidez con que se reproducen los movimientos, usa [Movimiento y combate](#placement_studio) en Creación.

> [!WARNING]
> Haz clic en **Gráficos de acciones** y elige Velocidad de animación en Movimiento y combate (experimental)..., o haz clic derecho en un gráfico de acciones (.paac), para abrir Movimientos y animación > Ajustar velocidad en el conjunto de ese gráfico.

Abrir en Movimiento y combate muestra los eventos de combate y combos del gráfico.

> [!WARNING]
> **Editar** valores de tablas del juego también ofrece las velocidades de movimiento de la IA y la velocidad de los objetos empujados (experimental, no probado en el juego).

#### Inspeccionar y parchear bytes sin procesar (Avanzado)

1. Haz clic derecho en cualquier archivo del Explorador de archivos y elige Inspeccionar / parchear hex (Avanzado)..., o haz clic en Inspeccionar bytes sin procesar (Avanzado)... dentro del Editor de gráficos de acciones para ir directo al encabezado de la animación seleccionada.
1. Explora primero en modo de solo lectura: usa Ir al desplazamiento (hexadecimal por defecto, o d: para decimal), Sección o Buscar (bytes hexadecimales o texto ASCII) para moverte por el archivo. Para archivos .paac y .paacdesc, CDMW resalta secciones decodificadas y explica campos conocidos de encabezados de animación y nodo.
1. Para modificar bytes, marca Habilitar edición de bytes en sitio (Avanzado), elige Bytes hexadecimales o un tipo numérico little-endian (u8, i8, u16, i16, u32, i32, f32), escribe el valor y haz clic en **Aplicar** parche. Revisa Bytes modificados (Diff) y cualquier advertencia estructural, luego haz clic en **Exportar mod de DMM...** o Guardar archivo parcheado....

Las ediciones en sitio mantienen la longitud original del archivo (sin insertar ni eliminar bytes) y nunca cambian los archivos propios del juego.

> [!WARNING]
> Los parches de bytes sin procesar son experimentales, dependen de la compilación exacta del juego y no se han probado en el juego.

#### Editar valores de tablas del juego

1. En el Explorador de archivos, selecciona una tabla de datos del juego decodificada (`.staticinfoheader` o `.staticinfobody`) y haz clic en **Editar tabla...**, o haz clic derecho sobre ella y elige **Editar valores de tablas del juego...**.
1. Elige cualquier tabla compatible y haz clic en **Cargar tabla**. Las tablas habituales se abren con etiquetas curadas; marca **Todos los valores seguros (Experimental)** (activado automáticamente en las demás tablas decodificadas) para editar cada número de ancho fijo o interruptor verificado mientras las claves, conteos e IDs de referencia permanecen de solo lectura.
1. Filtra filas por nombre localizado, nombre interno o clave (usa Mostrar más si hace falta), filtra campos o marca **Mostrar campos de solo lectura** como contexto. Para campos sin tipo definido, alterna entre Entero sin signo, Entero con signo y Flotante para ver o ingresar números legibles.
1. Selecciona un valor, escribe el nuevo valor y haz clic en **Establecer valor**, o usa Edición masiva (Establecer, Multiplicar o Sumar con Mín y Máx opcionales) y haz clic en **Añadir al mod** para agregar todas las filas coincidentes a la vez.
1. Nombra el mod y haz clic en **Escribir mod de DMM…**, actívalo en DMM y haz clic en Mount. Usa **Abrir mod existente…** para recargar un mod de tabla escrito antes, o **Exportar archivos sueltos…** para guardar las tablas editadas en una carpeta.

- **Escribir mod de DMM…** incrusta recetas .cdpatch en el manifiesto del mod para que **Inspector de conflictos** y **Estado de parches** puedan combinar y rebasar mods compatibles.
- Las probabilidades de caída están en millonésimas: 1.000.000 es siempre.

> [!NOTE]
> Solo pueden cambiar valores de ancho fijo (sin editar texto ni añadir filas); las filas exclusivas del DLC quedan bloqueadas por compatibilidad con DMM, y ninguno de estos cambios fue probado en el juego.

Para incluir cambios de tabla con un objeto nuevo, usa **Cambios en tablas del juego…** en el paso de estadísticas de Crear nuevo objeto.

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

- **Usado por / Componentes** relaciona mallas y apariencias compartidas.
- Haz doble clic en un resultado o elige **Mostrar archivos exactos** para abrir sus archivos exactos en Explorar archivos.

1. Usa **Mostrar archivos relacionados** para ver las dependencias.

- Las miniaturas se cargan mientras navegas.

- La vista previa del rostro y **Exportar FBX…** incluyen los ojos, las cejas y las demás piezas faciales de esa apariencia.
- **Mostrar archivos exactos** sigue mostrando solo el archivo de la cabeza para un resultado de rostro.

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

#### Buscar las piezas de un NPC

- Después de escanear, abre **Buscador de NPC** desde Explorar archivos, o elige **Abrir en el Buscador de NPC** en el Buscador de cuerpos y rostros.
- Busca un nombre como *Ross*, un nombre interno, un archivo de apariencia o un ID de personaje; un ID exacto muestra solo ese personaje.
- **Tipo** limita la lista a NPC, criaturas, monturas o el jugador, y **Con armadura** oculta las apariencias sin armadura.

- Al seleccionar un NPC se enumeran las piezas de su archivo de apariencia: primero la armadura de cada prefabricado `<Armor>` , con su ranura (Upperbody, Lowerbody, Cloak, Foot, Hand, Helm), y después el cuerpo, la cabeza y el cabello.
- Un NPC con varias variantes de apariencia tiene una lista de variantes.
- El primer escaneo de una sesión lee cada archivo de apariencia y prefabricado; las siguientes aperturas usan una caché.

- **Mostrar atuendo en Explorar archivos** muestra cada pieza del atuendo como un conjunto puesto, **Mostrar en Explorar archivos** muestra la pieza seleccionada, y **Abrir en el Editor de malla** abre la pieza seleccionada.
- **Usar en Crear nuevo objeto** empieza desde un objeto que usa la pieza, cuando se conoce alguno.
- **Llevado por** enumera cada apariencia que usa el mismo modelo o prefabricado.
- **Exportar lista…** guarda el atuendo como CSV o texto.

- Una pieza cuyo prefabricado o modelo no está en los archivos sigue en la lista con el motivo.
- CDMW solo lee los archivos aquí; no cambia nada.

| Objetivo | Uso | Notas |
| --- | --- | --- |
| Buscar un modelo de personaje u objeto | Busca por raíz de archivo, carpeta o nombre del juego; utilice la **Nombre del objeto** columna cuando esté disponible. | La información sobre herramientas identifica nombres directos y evidencia de navegación inferida sin gastar una segunda columna de la tabla en confianza. |
| Indique qué duplicado está activo | Lea la **Estado** columna. | **Mod activo** es la carga útil de reemplazo que actualmente gana a una original; **Original sombreado** o **Mod oculto por otro** significa que otra fila con la misma ruta virtual tiene prioridad. |
| Buscar texturas utilizadas por un modelo | Seleccione el modelo y haga clic **Familia de recursos**. | Resuelto significa que la aplicación encontró una entrada de archivo; parcial significa que existen metadatos pero algunos datos de archivo o decodificación de texturas están incompletos. |
| Revisar la ubicación del equipo | Abrir **Movimiento y combate**. | Prepare el objetivo y el reemplazo, compare su ubicación y animación y luego revise los archivos exactos antes de exportarlos. |
| Buscar valores de materiales | Buscar `.pac_xml`, `.pam_xml`, `.pamlod_xml`, o `.pami` archivos complementarios. | Inspecciona el archivo complementario y su familia de recursos como contexto de solo lectura. El editor de malla ofrece **Brillo**, Translucidez y **Experimentos de sombreado** experimentales para partes compatibles con dependencias de materiales capturadas. |
| Comprender un archivo seleccionado | Abrir **Detalles**. | Los detalles incluyen paquete, tamaño sin procesar/almacenado, compresión, vista previa diagnósticos, cadenas legibles y resúmenes de importación. |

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
- [Cuadros](#new_item_studio-2)
- [Identidad](#new_item_studio-3)
- [Retomar un paquete](#new_item_studio-4)
- [Modelo y ubicación](#new_item_studio-5)
- [Estadísticas, ventajas y precios](#new_item_studio-6)
- [Efectos visuales](#new_item_studio-7)
- [Distribución](#new_item_studio-8)
- [Salida](#new_item_studio-9)
- [Solución de problemas](#new_item_studio-10)
- [Ejemplos prácticos](#new_item_studio-11)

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
1. **Estadísticas, ventajas y precios**: compara los valores originales del juego con la plantilla, elige ventajas de juego, zócalos y bonificaciones, y revisa reparaciones, reglas del objeto y ediciones de tablas del juego en pestañas junto a una tarjeta de resumen. Las ediciones avanzadas de estadísticas siguen siendo experimentales.
1. **Efectos visuales**: elige un efecto visual por separado de las ventajas de juego, colócalo y evalúalo en la pestaña Escenario. Aplica la colocación de efectos preparada antes de planificar.
1. **Distribución**: revisa las tiendas, las recetas de fabricación, las fuentes de recompensas compatibles y los grupos de objetos. Las vías de distribución guardadas se incluyen en el plan final.
1. **Salida**: **Construir plan** es de solo lectura. Exporta una carpeta de mod de DMM o un paquete de objeto .cdmw.

Se conservan los zócalos válidos de la plantilla.

> [!NOTE]
> La transferencia de pesos de armadura requiere una plantilla compatible o un cuerpo donante verificado; desactiva la física de la plantilla y revisa las advertencias de **Construir plan**.

- Cada sección de malla está limitada a 65,535 vértices.
- Los tintes de modelos importados están desactivados de forma predeterminada.

> [!NOTE]
> Los efectos son vistas previas aproximadas y no añaden daño elemental.

> [!WARNING]
> Generar el mod o iniciar el juego correctamente no confirma que se pueda equipar el objeto, ni su apariencia, atributos o comportamiento en una partida guardada.

<a id="new_item_studio-1"></a>

### Plantilla

1. Empieza con una plantilla de la misma familia de equipo.
1. Conserva su modelo original para una primera prueba, asigna un nombre, elige una vía de tienda compatible y construye un paquete independiente.

- Así compruebas identidad y distribución antes de añadir geometría importada, materiales o efectos.

- Lo puede equipar, bajo la vista previa de **Plantilla**, agrega a Kliff, Damiane u Oongka sin cambiar los personajes heredados ni el ajuste del modelo.
- Para un Kliff femenino, elige Kliff.
- Las exportaciones DMM y los paquetes .cdmw conservan la selección; cambiar de plantilla la restablece.

> [!NOTE]
> La posibilidad de equiparlo aún debe comprobarse en el juego.

> [!NOTE]
> Las plantillas también incluyen equipo que no usa un personaje jugable: equipo de caballo, equipo de mascota, armadura para criaturas montables y el dragón, piezas de barco, piezas de carro y piezas de la máquina de guerra.

- Para estas, Lo puede equipar muestra quién usa la plantilla en lugar de las opciones de personaje: su tipo, las razas de caballo, mascotas, cascos de barco o carros para los que se hicieron sus modelos y cuántos modelos usados tiene.
- Solo los muestra.
- Usado por, junto a la categoría, lista las plantillas de un tipo a la vez, con cuántas tiene cada tipo; Todos lista todas las plantillas.
- Los objetos nuevos hechos con estas plantillas no se han probado en el juego.

- Para armaduras y ropa, «Modelo y ubicación» puede mostrar como referencia de ajuste un modelo instalado mediante DMM: debajo de la vista previa, elige «Explorar modelos instalados…» en «Referencia de ajuste — solo vista previa».

1. Elige una modificación instalada, una pieza de equipo y un modelo, y luego «**Mostrar referencia de ajuste**».
1. Compáralo junto a tu objeto o usa la vista superpuesta.
1. Importa tu propio modelo y elige «**Aplicar colocación**» para modificar el objeto.

- La referencia instalada y sus texturas nunca se incluyen en las exportaciones de DMM ni en los paquetes .cdmw.

1. «Quitar referencia» la quita de la vista previa.

- Vuelve a abrir el selector o usa Actualizar DMM para leer las actualizaciones instaladas; debes volver a seleccionar una referencia actualizada.
- Los mods siguen instalados por separado.

> [!NOTE]
> CDMW no lee los perfiles privados de CC ni aplica sus reglas de ajuste automático.

- Los objetos nuevos que conservan las piezas originales del juego pueden usar esas reglas en el juego; las piezas personalizadas necesitan su propio ajuste.
- Lo puede equipar escribe los permisos en el nuevo objeto, independientemente de Equip All Armor.
- Una plantilla sin restricciones ya permite todos los personajes.

- Las piezas nuevas se exportan como registros adicionales para DMM 4.4.0 o posterior, conservando la tabla compartida.
- Activa la entrada de registros de objetos junto con el archivo en DMM.

> [!NOTE]
> CDMW no agrega reglas de piezas CC/FAF/FAM duplicadas.

Los tintes de modelos nuevos necesitan sus propias filas por ruta de modelo y asignaciones de materiales compatibles.

> [!NOTE]
> Las comprobaciones de vista previa y exportación no demuestran el ajuste ni que se puedan equipar en el juego.

<a id="new_item_studio-2"></a>

### Cuadros

> [!WARNING]
> **Cuadro nuevo (Experimental)...**, junto a Buscar en la página **Plantilla**, añade tus propias imágenes como cuadros nuevos.

1. Elige un marco (los marcos que usan los cuadros del juego, ordenados por tamaño), una imagen PNG o JPG y si la imagen llena el lienzo o se muestra entera.

- Escribe un nombre y una descripción; el inglés es obligatorio y los demás idiomas recurren a él.
- **Añadir cuadro** reúne varios cuadros en una sola construcción.

- El centro del cuadro de diálogo muestra el resultado.
- **Vista frontal** dibuja el marco elegido a escala con tu imagen en el lienzo, tan suave como la textura que escribe la compilación.
- **Vista 3D** muestra la malla del marco del juego con tu imagen en el lienzo, en la vista previa 3D de Crear nuevo objeto; arrastra para girarlo y usa la rueda para acercar.
- Ninguna de las dos es el juego en sí.
- **Registro de compilación**, junto a la línea de estado, muestra lo que escribió la última compilación.

- **Construir mod** escribe una carpeta de mod de DMM.
- Cada cuadro recibe su propio objeto, gimmick y objeto de vivienda con claves nuevas y se une al grupo de vivienda de los cuadros.
- La malla del marco se comparte y la imagen se convierte en una textura propia, así que no se reemplaza ningún cuadro del juego.
- Para añadir más cuadros después, constrúyelos en la misma carpeta; los cuadros que ya contiene se conservan.
- Se rechaza una carpeta que contiene otro mod.

- Un cuadro nuevo conserva el precio y la entrada de conocimiento de un cuadro del juego con el mismo marco, y no se añade a ninguna tienda ni grupo de objetos.
- Los cuadros propios no se han probado en el juego: no está establecido si aparecen en el menú de vivienda ni cómo los obtiene un jugador.

<a id="new_item_studio-3"></a>

### Identidad

1. Usa el nombre y la descripción visibles para lo que verá el jugador.

- Los identificadores técnicos automáticos evitan colisiones conocidas; manuales es una opción avanzada.
- Cambiar el nombre de la carpeta del mod cambia los metadatos del paquete, no la identidad del objeto.
- Al actualizar un paquete independiente existente debes conservar expresamente la identidad del paquete seleccionado.

<a id="new_item_studio-4"></a>

### Retomar un paquete

- **Borradores y mods** muestra en la lista cada paquete de objeto .cdmw que guardas aquí.

1. Elige **Seguir editando** allí para volver a abrir el objeto con los ajustes con los que se guardó.

- Construye el plan y luego elige Actualizar el paquete retomado en el paso **Salida** para volver a guardarlo con la misma identidad.

- Un objeto retomado conserva el modelo terminado del paquete, con su colocación y sus materiales tal como se guardaron.
- Para cambiar su colocación, transparencia, superficie o ajustes de shader, vuelve a importar el modelo de origen.
- Un ícono personalizado cuya imagen se movió conserva el ícono del paquete hasta que elijas otra imagen.

<a id="new_item_studio-5"></a>

### Modelo y ubicación

1. Importa el modelo con sus texturas referenciadas.

- FBX utiliza el ejecutable de Blender configurado.

1. Revisa cada parte y variante; las armaduras necesitan pesos de skinning compatibles y una plantilla o cuerpo donante admitido.

> [!NOTE]
> Una sección no puede superar los 65.535 vértices.

> [!WARNING]
> Que la vista previa funcione no demuestra por sí solo que la exportación sea compatible.

- «**Componentes**», a la izquierda de la vista previa, elige la parte que estás editando.
- A la derecha están los ajustes de esa parte en secciones: «Modelo» (archivo, origen, pesos, rig y notas de importación), «**Editor de malla y tela**», luego «Colocación», «Apariencia», «Tintes» e «Icono», y «**Cuerpo debajo**» para armaduras y ropa.
- «**Aplicar colocación**» queda abajo; las opciones de vista y la referencia de ajuste están bajo la vista previa.

1. Elige «**Abrir en el Editor de malla**» para dividir el modelo importado en partes o pintar tela.
1. Selecciona caras y elige «**Crear parte**», o pinta tela en la página «Tela».
1. Cuando termines, elige «**Finalizar y volver a Crear nuevo objeto**».

- CDMW vuelve, usa la edición y aplica de nuevo la colocación si ya estaba aplicada.
- Si la edición se queda en el Editor de malla, elige «**Usar cambios del Editor de malla**».
- Ocultar una parte en el Editor de malla solo la oculta ahí; elimina sus caras para excluirla del objeto.

- La pintura de tela (experimental) permite elegir qué partes de una prenda importada se balancean.
- Activa «**Tela / física de la plantilla**» y luego, en la página «Tela» del Editor de malla, elige «**Pincel**» y arrastra sobre las partes que deben ondear, o elige «**Pintar todo el modelo**» para un vestido o una capa.
- «Borrador» devuelve las zonas pintadas a los huesos.
- Con 0 siguen los huesos y con 1 se balancean por completo.
- «**Aplicar colocación**» vincula las áreas pintadas a la tela de la plantilla, así que elige una plantilla cuya tela se parezca a tu prenda.
- La vista previa no muestra el movimiento de la tela y la pintura de tela todavía no se ha probado en el juego.

- «**Tela pintada**» define qué siguen las áreas pintadas.
- «**Sigue la tela de la plantilla**» es la opción predeterminada.

> [!WARNING]
> «**Recibe guías de tela propias (experimental)**» quita las guías de tela de la plantilla y construye otras nuevas a partir del área pintada, así que la prenda no necesita una plantilla cuya tela coincida con ella.

- La tela nueva cuelga de donde la pintura toca áreas sin pintar y de los anclajes: en la página «Tela» del Editor de malla, elige «**Pincel de anclaje**» y arrastra sobre los lugares que permanecen sujetos.
- Un modelo pintado por completo no tiene borde sin pintar, así que necesita anclajes.
- Una pieza pintada separada que nada sujeta, como un botón, sigue a la tela sujeta más cercana.

- Un área pintada grande se reduce hasta el límite de 1,024 guías de tela; si «**Aplicar colocación**» indica que el área no se pudo reducir, pinta un área más pequeña.
- «**Perfil de tela**» define cómo se mueve la tela nueva (rigidez, peso, amortiguación): se conserva el perfil de la plantilla a menos que elijas otro del catálogo del juego.
- Las guías de tela propias no se muestran en la vista previa y no se han comprobado en el juego.

Para un modelo con rig, elige «Pesos» en la sección «Modelo» antes de importar.

> [!NOTE]
> Si «**Conservar pesos importados**» rechaza el modelo, la sección «Modelo» indica el motivo y ofrece «**Volver a importar con «Transferir desde plantilla»**».

**Transferir desde plantilla** reemplaza los pesos del modelo por los de la plantilla; úsalo para un modelo que no se pesó con el esqueleto de este juego.

> [!NOTE]
> - Si su armadura no coincide con el esqueleto de la plantilla, el modelo se usa tal como se creó, así que revisa su colocación.
> - **Conservar pesos importados** mantiene tus pesos, pero solo sobre el propio esqueleto de la plantilla: elige **Exportar esqueleto GLB…** en la fila Esqueleto, pesa tu modelo con ese esqueleto en Blender y no muevas, gires ni reescales sus huesos ni apliques una pose como pose de reposo.

Un esqueleto distinto se rechaza, y el mensaje indica el hueso más desviado.

- Para reasignar los pesos de una criatura, una montura o cualquier otro modelo que no sea un objeto, abre su PAC desde «Explorador de archivos» en «Editor de malla».
- Su función «**Importar reemplazo**» ofrece las mismas opciones de pesos y su propio «Exportar esqueleto como GLB».

- La armadura y la ropa se colocan tal como se exportaron, sin giro ni escala automáticos, así que expórtalas de pie en el sistema de coordenadas del cuerpo del juego.
- **Ajustar a la plantilla** escala, gira y mueve el modelo sobre la plantilla; el resultado aparece en los valores de colocación, y **Restablecer rotación** deshace el giro.

1. **Mover**, **rotar** y **Escala** seleccionan los manipuladores de la vista previa.

- Los campos numéricos permiten valores exactos; **Escala uniforme** mantiene las proporciones al cambiar un eje.

1. Revisa el personaje de referencia, el tamaño y el anclaje desde varios ángulos.
1. Elige **Aplicar colocación** antes de **Construir plan** y aplícalo de nuevo tras modificar el modelo importado o su colocación.

- La apariencia y **Cuerpo debajo** pertenecen al componente elegido en **Componentes**; un componente desmarcado también pierde su regla de corte del cuerpo.

1. Revisa por separado sus materiales, texturas, brillo, transparencia e icono.

- Los tintes de modelos importados empiezan desactivados.

> [!NOTE]
> - La transparencia mezclada y los recortes pintados tienen requisitos de sombreado distintos; las superficies transparentes superpuestas y la transmisión no admitida pueden verse diferentes en el juego.
> - El juego no muestra el brillo en las partes translúcidas.

1. Consulta las advertencias de materiales del plan.

> [!WARNING]
> Partes subyacentes (experimentales) conserva lo que el equipo ocultaría debajo: piel, pelo o capas de ropa como Lowerbody para los pantalones, que **Buscar capas** lista para la variante.

> [!NOTE]
> Cambia reglas de encogimiento compartidas, así que genera una salida para DMM en lugar de un paquete de objeto y pruébalo en el juego; la vista previa no lo muestra.

- Apariencia agrupa **Brillo**, Translucidez, Superficie y los experimentos de sombreado en tarjetas.
- Acabado y mapas del material ofrece seis preajustes de acabado; **Aplicar a la parte seleccionada** fija el color de superficie, la rugosidad y el metálico de la parte elegida como punto de partida.
- También lista los mapas de textura del modelo de plantilla con miniaturas.
- **Reemplazar…** cambia un mapa solo para la exportación a DMM, y **Reiniciar** restaura el origen; la vista previa sigue mostrando la textura de origen.

> [!NOTE]
> Los mapas de color aceptan una imagen, los demás mapas necesitan un DDS.

**Construir plan** se detiene e indica el motivo en un paquete de objeto, un objeto con variantes o un reemplazo que ya no está guardado en este PC.

- **Pintar PBR / máscaras en 3D…** abre el modelo en el Editor de malla, donde eliges Pintura PBR 3D.
- **Editar en Blender…** envía el modelo a Blender de inmediato cuando ya está abierto en el Editor de malla; si no, primero lo abre allí.

Tintes tiene Tintes de prueba (solo en la ventana gráfica).

> [!NOTE]
> Marca **Previsualizar tintes de prueba en el modelo**, elige una ranura en **Aplicar a:** y una muestra de **Paleta:**, que lista los grupos de colores de tinte del juego o, si no se puede leer la carpeta del juego, un conjunto seleccionado y rotulado.

- **Color personalizado…** elige cualquier color.
- **Canales de máscara** resalta las regiones R, G y B y cambia la vista previa a la vista de Máscara de capa.
- **Pintar máscara de tinte en 3D…** abre el Editor de malla.
- Los tintes de prueba nunca entran en el borrador ni en una exportación, y no se comparó ningún tinte con los colores de la paleta en el juego.

<a id="new_item_studio-6"></a>

### Estadísticas, ventajas y precios

1. Compara los valores sin procesar con la plantilla antes de cambiarlos.

- Los precios y datos de mejora son independientes de la apariencia.

> [!WARNING]
> Las estadísticas avanzadas, niveles adicionales y bonificaciones son experimentales; que el editor acepte un número no demuestra que el juego lo interprete como esperas.

> [!NOTE]
> Cinco pestañas acompañan un resumen en vivo de los valores sin procesar del objeto; no juzga el equilibrio.

- **Estadísticas de combate y precios**: edita la escalera de mejora y los precios. Selecciona una columna de estadística, elige una **Curva de la escalera** (Lineal, Suavizado, Exponencial o × Factor) y elige **Aplicar a la columna de estadística seleccionada** para reescribir sus niveles.
- **Ventajas, zócalos y bonificaciones**: elige ventajas de listas con búsqueda, filtradas por los **Todos**, **Gemas de estadísticas** y **Habilidades del Abismo** fichas. Cuatro ventajas es el límite predeterminado; de cinco a ocho requiere el modo experimental. Los costos de desbloqueo de zócalo tienen un selector de Material, y las bonificaciones inherentes se pueden escalar entre los niveles de mejora dentro del rango original.
- **Fabricación, reparaciones y extracción** y **Reglas del objeto y avanzado**: las páginas de ajustes del objeto de abajo. Las recetas de mejora y de fabricación se quedan en **Distribución**.
- **Tablas del juego / .cdpatch**: cambia valores en otras tablas del juego, o elige **Adjuntar receta .cdpatch…** para agregar reglas de tabla complementarias. Ambas llegan solo a carpetas de mods de DMM. **Construir plan** se detiene e indica el motivo en un paquete de objeto, una tabla que Crear nuevo objeto no escribe, una tabla que el juego no tiene o una receta rechazada o en conflicto.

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

<a id="new_item_studio-7"></a>

### Efectos visuales

1. Explora efectos, filtra por categoría o momento e inspecciona el efecto seleccionado en la vista previa colocada.
1. Revisa capas, emisores y la colocación del acoplamiento, y luego aplica los cambios preparados antes de planificar.

- Los efectos visuales y las ventajas de juego son independientes; elige las ventajas en Estadísticas, ventajas y precios.

- La pestaña Escenario solo cambia el aspecto de la vista previa y nunca lo que se exporta.
- **Fondo** ofrece Estudio, Arena oscura, Crepúsculo y Antorcha nocturna (atenuando el relleno ambiental según corresponda).
- **Iluminar el objeto con el efecto** añade hasta cuatro luces puntuales agrupadas desde partículas brillantes y rayos sobre el objeto y el suelo.
- **Movimiento** (Estático, Balanceo suave, Tajo de arma, Órbita circular) mueve el objeto del escenario para que partículas no locales y cintas dejen estela en espacio global, y **Mostrar suelo del escenario** alterna el plano del suelo.
- Desmarca un emisor para silenciarlo, elige **Aislar seleccionado** para aislar uno, o elige **Mostrar todo** para restaurarlos todos.

- La pasada HDR acumula brillo aditivo sin recorte por partícula y renderiza refracción por copia de escena, distorsión 2D RG, texturas separadas de máscara/base/normales, bordes Fresnel con signo, humo alfa iluminado, mallas instanciadas en GPU, cintas B-spline cúbicas continuas, haces cruzados, campos vectoriales 3D, rutas spline de 128 muestras y portadores subemisores padre-hijo.
- Son aproximaciones offline calibradas con desensamblado de shaders y archivos del juego, no prueba en vivo; verifica los efectos exportados en el juego.

<a id="new_item_studio-8"></a>

### Distribución

1. Elige cómo obtiene el jugador el objeto: una tienda, receta, recompensa o grupo de objetos compatible.
1. Revisa cantidades, precios, ingredientes y dependencias.

> [!WARNING]
> Los cambios de recetas y recompensas siguen siendo experimentales.

- Un registro de objeto válido sin una vía de distribución funcional puede no llegar a estar disponible durante una partida normal.

<a id="new_item_studio-9"></a>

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

- Después de marcar «**Añadir a un mod existente**», selecciona la carpeta del mod específico.
- CDMW recuerda por separado la carpeta principal de salida.

1. Revisa los objetos y archivos incluidos antes de exportar.

- Confirma por separado el reemplazo del archivo ZIP existente.

- Paquete de objeto · .cdmw escribe un paquete portátil que conserva la identidad del objeto.

1. Agrégalo en la página Mods de Gestión de mods y elige **Enviar a DMM**; DMM lo carga en el juego.

<a id="new_item_studio-10"></a>

### Solución de problemas

- Se admiten los datos de las tiendas actualizados en la versión 1.0.0.3663 del juego.
- Los formatos compactos anteriores siguen siendo legibles y las exportaciones conservan los nuevos campos de tiendas y recompensas.

1. Usa una versión de DMM compatible con esta actualización del juego.

- Los mods con objetos nuevos aún deben probarse en el juego.

- La primera lectura de los archivos después de que el juego o un mod los cambie comprueba el catálogo de archivos en caché con los archivos de índice del juego.
- Puede tardar hasta un minuto en una unidad lenta; las lecturas posteriores reutilizan el resultado hasta que los archivos vuelvan a cambiar.

> [!NOTE]
> Puede aparecer un error de estructura de ItemInfo después de un parche del juego que cambie los registros de objetos; los parches pequeños no siempre requieren una actualización de CDMW.

- Busca actualizaciones de CDMW y de los mods de objetos.
- Copiar informe de error incluye la tabla de origen y los detalles de lectura.
- Una estructura desconocida también puede indicar un mod desactualizado o datos dañados.

> [!NOTE]
> Si una importación indica que las posiciones de articulaciones en reposo no coinciden con el esqueleto del juego, la armadura del modelo no es el esqueleto de la plantilla.

1. Elige **Transferir desde plantilla** en Pesos en la próxima importación, o pesa el modelo con el esqueleto de **Exportar esqueleto GLB…** e impórtalo de nuevo.

- Las versiones anteriores a 0.11.0-alpha.25 ignoraban la armadura, así que un modelo que se importaba entonces puede rechazarse ahora.

- Si **Construir plan** indica cambios sin aplicar, vuelve al paso del modelo o efecto y aplícalos.
- Si faltan texturas, revisa las dependencias de importación.
- Si falta una salida, consulta los requisitos del gestor elegido.

> [!NOTE]
> Distingue el modelo original, los archivos de trabajo, el paquete exportado y el recibo de instalación para que la recuperación no dependa de la sesión de vista previa.

<a id="new_item_studio-11"></a>

### Ejemplos prácticos

**Primera prueba: una copia renombrada de una espada del juego**

1. En **Plantilla**, busca la espada y selecciónala.
1. En **Identidad**, conserva los ID asignados y escribe un nombre y una descripción en inglés.
1. En Modelo y ubicación, conserva el modelo propio de la plantilla para esta primera prueba.
1. En **Distribución**, elige una tienda compatible y fija un precio.
1. En **Salida**, elige **Construir plan** y lee sus advertencias. Luego exporta una carpeta de mod DMM, o elige **Enviar a DMM**.
1. En DMM, activa el mod y su entrada de registro de objetos y luego monta. Compra la espada en esa tienda dentro del juego.

Cuando esto funcione, crea un paquete nuevo con tu propio modelo, para que un problema posterior esté en el modelo y no en la configuración del objeto.

**Tu propia espada o escudo desde Blender**

1. En Blender, exporta el modelo como GLB con sus texturas. FBX también funciona, pero necesita Blender elegido en el paso del modelo. Mantén cada sección de malla por debajo de 65.535 vértices.
1. En **Plantilla**, elige un objeto del juego del mismo tipo de arma.
1. En Modelo y ubicación, importa tu archivo. Las armas se ajustan a la empuñadura y al extremo pesado de la plantilla.
1. Usa **Giro rápido**, **Mover**, Rotar y **Escala**, o los valores de colocación, hasta que el arma se vea bien junto a la referencia del personaje desde varios ángulos.
1. Elige **Aplicar colocación** y luego revisa la Apariencia y el icono.
1. Elige una tienda en **Distribución**, luego **Construir plan**, y exporta como en el primer ejemplo.

**Armadura o ropa desde Blender**

1. En **Plantilla**, elige un objeto del juego para la misma ranura del cuerpo. Para una prenda que debe ondear, elige una cuya tela se parezca más o menos a la tuya.
1. En Modelo y ubicación, elige **Exportar esqueleto GLB…** en la fila Esqueleto. Guarda la malla de la plantilla sobre el esqueleto de la variante actual.
1. En Blender, importa ese GLB. Modela tu prenda de pie y erguida sobre ese cuerpo y asigna sus pesos a ese esqueleto. No muevas, rotes ni escales los huesos, y no apliques una pose como pose de reposo.
1. Exporta tu prenda desde Blender como GLB, con el esqueleto.
1. En Pesos, elige **Conservar pesos importados** y luego importa tu archivo. Si se rechaza, el mensaje nombra el hueso que más se desvía. Corrígelo en Blender o elige **Volver a importar con «Transferir desde plantilla»**.
1. En **Cuerpo debajo**, conserva las capas de cuerpo o ropa que tu prenda ya no necesita recortar. Esto requiere una carpeta de mod DMM.
1. Elige **Aplicar colocación**, luego **Construir plan**, y exporta una carpeta de mod DMM. Pruébala en el juego con cada personaje que pueda llevar la prenda.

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
- [Guías de tela, anclajes y formas de colisión (experimental)](#mesh_editor-7)
- [Herramientas de cabello (experimentales)](#mesh_editor-8)
- [Tatuajes (experimental)](#mesh_editor-9)
- [Esqueleto y pesos](#mesh_editor-10)
- [Deformación y ajuste](#mesh_editor-11)
- [Finalizar edición de malla](#mesh_editor-12)
- [Varias mallas a la vez](#mesh_editor-13)
- [Editar texturas](#mesh_editor-14)
- [Pintura PBR 3D (experimental)](#mesh_editor-15)
- [Colores del material](#mesh_editor-16)
- [Borradores guardados y mods construidos](#mesh_editor-17)
- [Exportar archivo de malla](#mesh_editor-18)
- [Exportar PAC como…](#mesh_editor-19)
- [Construir mod](#mesh_editor-20)
- [Atajos de teclado](#mesh_editor-21)
- [Ida y vuelta con Blender](#mesh_editor-22)
- [Ejemplos prácticos](#mesh_editor-23)

</details>

<a id="mesh_editor"></a>

**Editor de malla** abre archivos compatibles o mallas locales en el editor integrado Rust/D3D12.

> [!NOTE]
> Un asistente faltante o incompatible bloquea la edición y ofrece Reintentar.

1. Abrir en el editor de mallas edita una pieza con las demás como referencias.

- Cambiar pieza editable pide resolver los cambios sin guardar antes de cambiar de archivo.

<a id="mesh_editor-1"></a>

### Abrir y editar una malla

- Elige Abrir en el editor de mallas para un archivo PAC, PAM o PAMLOD compatible en el Explorador de archivos, o haz clic en **Abrir malla local...** (o presiona `Ctrl+Shift+P`) para abrir un archivo PAC, PAM o PAMLOD suelto o no original directamente desde el disco sin empaquetarlo ni cargar los archivos del juego.
- También puedes arrastrar y soltar archivos compatibles en el Editor de mallas (incluido el visor 3D): `.pac`, `.pam`, `.pamlod`, carpetas de mods, paquetes editables de ida y vuelta o `.glb`/`.gltf`/`.fbx`/`.obj`/`.dae` reemplazos, `.paa` clips de pose o texturas de imagen/DDS (se abren en Texturas > **Editar**).
- Para una malla local, CDMW carga los archivos secundarios de material cercanos, `.dds` texturas y `.pab` esqueletos desde la carpeta del archivo y usa los archivos cargados del juego para las referencias originales restantes. Un archivo suelto sin ruta de carpeta relativa al juego puede exportarse a GLB/FBX/OBJ o guardarse con **Exportar PAC como…** (que evita sobrescribir el archivo de origen), mientras que **Construir mod** requiere una ruta de carpeta relativa al juego.
- La barra superior contiene los menús Seleccionar, Malla, UV, **Vista**, Blender y **Salida**. Cada sección de un menú es una tarjeta y sus comandos son botones con íconos. Haz clic fuera de un menú o presiona Esc para cerrarlo, o haz clic en su chinche para mantenerlo abierto. La lista de partes siempre se muestra a la derecha, con las pestañas Material, Vértice, Capas, Historial y Pintar debajo.
- Usa selección, transformaciones, pinceles, topología, limpieza, normales, UV, capas y Deformación y ajuste cuando estén habilitados. Cada control deshabilitado explica su limitación.
- Recurso exacto del juego conserva registros de origen protegidos. **Free Edit** permite cambios de geometría admitidos para una nueva salida validada.
- Las Capas de geometría también funcionan en Exacto para archivos PAC: Copiar selección y Pegar Nueva Capa; al finalizar, cada copia se escribe en la Parte del juego de la que proviene, solo en el máximo nivel de detalle. Una copia debe quedar dentro de los límites de esa Parte; PAM, PAMLOD y Archive Refit necesitan **Edición libre** para geometría nueva.
- **Salida**, junto a **Finalizar edición de malla**, muestra la ruta que sigue la finalización. Ábrala para cambiar entre Exact y **Free Edit**, elegir una carpeta de paquete de **Free Edit** o abrir un paquete en CDMW.
- Las ediciones y Deshacer/Rehacer permanecen en una sesión aislada hasta que **Finalizar edición de malla** valide y publique el resultado. Ejecute la validación nuevamente antes de exportar la revisión modificada.

1. Usa **Orbitar** para navegar sin editar: arrastra con el botón derecho para orbitar, con el central para desplazar y usa la rueda para acercar o alejar.

- **Ajuste** encuadra toda la malla; **Encuadrar selección** encuadra la selección.
- **Sólido (texturizado)** requiere materiales resueltos.
- **Color base** también los requiere y muestra la textura de color base de cada material sin iluminación ni reflejos, de modo que los modelos oscuros o muy reflectantes se distinguen mejor.
- Sólido + Alámbrico, **Rayos X**, **Normales**, **Límites** y **huesos** ofrecen vistas de inspección.

- **Suelo** muestra el suelo y su sombra.
- **Cuadrícula del suelo** muestra la cuadrícula y los ejes X en rojo y Z en azul.
- **Sombras** y **Oclusión ambiental** están activadas inicialmente en las vistas con textura y de exterior del juego.
- Los iconos y miniaturas omiten el suelo.
- Los iconos conservan las sombras propias sobre fondo transparente.

- **Estudio (luces fijas)** es el valor predeterminado de **Preajuste de iluminación**.
- Las luces se quedan fijas al girar la vista y están ajustadas a los iconos de objetos del juego.
- La vista previa tiene su propia iluminación y posprocesado.

1. Con Estudio (luces fijas), la barra y el menú emergente Sombreado del visor en la esquina superior derecha de la vista 3D (y el panel **Vista** en el Editor de malla) ofrecen seis entornos de iluminación integrados (Estudio, Luz de día de Pywel, Atardecer de Pywel, Bosque nublado, Noche de luna e Interior con antorchas), carga opcional de HDRI .hdr personalizados y los controles Rotación de la luz, Exposición, Opacidad del mundo, Desenfoque y Humedad.

- Solo cambian cómo se ve la vista 3D, no la malla ni sus archivos; **Reiniciar** los devuelve a sus valores.

- El modo de vista, el color de fondo, la iluminación y el suelo se comparten entre el Editor de malla y las vistas 3D.
- Crear nuevo objeto puede usar su propio **Modo oscuro** o **Usar ajustes globales**.

1. Desactiva **Cargar texturas automáticamente después de la geometría.** para iniciar solo con la geometría.

- Cuando el recurso los declara, las vistas previas de cabezas cargan los ojos y los dientes junto con la cara y aplican su forma definida.
- Las texturas del iris y la pupila conservan sus propios colores.

- Los modelos muy grandes con muchos materiales componen sus materiales solo mientras quepan en el límite de texturas de 768 MiB.
- Las partes restantes muestran sus texturas simples del juego, y la línea de estado indica cuántas partes usan materiales simplificados.

- **Abrir conjunto en Mesh Editor** edita todas las piezas a la vez.
- **Vista** controla la visibilidad.
- **Incluir** controla la salida.
- La compilación escribe un PAC por cada archivo modificado e incluido.
- En la lista de partes, cada archivo .pac tiene su propia fila rellena con sus partes debajo.
- Haz clic en el nombre del archivo para seleccionar todas sus partes.
- Todos los comandos del menú Malla y Desplegar UV automáticamente funcionan en un conjunto mientras la selección quede en un solo archivo .pac.
- Si hay que reconstruir una parte modificada, usa la malla editada en todos los niveles de detalle.
- Se rechazan rigs incompatibles y salidas vacías.
- Antes de abrir un conjunto demasiado grande, CDMW indica qué piezas quedan como referencias con menos detalle y por qué.
- Guarda un borrador del conjunto para retomarlo.

1. La salida del conjunto aún no se ha probado en el juego.

- Las vistas previas con texturas aplican las reglas de materiales del juego para tintes, capas de color y símbolos, desgaste, ojos, piel, cabello y vegetación.
- Al abrir desde el Buscador de elementos se usan las variantes del objeto.
- Las vistas previas guardadas por versiones anteriores se vuelven a generar la primera vez que se abren.

<a id="mesh_editor-2"></a>

### Partes

- **Partes** tiene los mismos controles de menú contextual que el [Panel de escena](#archive_browser)incluso en las piezas ocultas.
- Haz clic en un espacio vacío o presiona Esc cuando no quede nada por cerrar o cancelar para borrar la selección.

- **Colores por parte** y **Colores por isla** están en el menú ⋯ sobre la lista de partes y en **Vista** > Pantalla.
- También funcionan fuera de Deformación y ajuste.
- Las muestras de color identifican partes e islas; desactiva la opción de color activa para volver a la vista normal.

- **Colores por isla** se aplica en la vista de edición y mantiene intactos la selección, los ajustes pendientes, las texturas y las exportaciones.
- La nueva geometría local permanece gris hasta que se actualizan sus datos de islas.

- **Abrir Partes al pasar el cursor** está en el mismo menú ⋯ y viene desactivado.
- Actívalo para abrir un inspector contraído al pasar el cursor sobre una superficie visible; se conservan las preferencias guardadas.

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

1. Use Importar reemplazo... para una malla de archivo completa o partes seleccionadas.

- Asigne cada parte importada y luego elija **Conservar los materiales originales**, Materiales existentes del juego o **Materiales y texturas importados**.

> [!NOTE]
> Con Materiales existentes del juego, CDMW trasplanta bloques de material .pac_xml nativos y referencias de texturas del juego desde otro elemento incluido en el juego hacia el archivo complementario de reemplazo sin duplicar archivos DDS del archivo.

- Al importar un GLB exportado desde CDMW o **Blender Bridge**, CDMW lee automáticamente la procedencia de material de juego incrustada y selecciona Materiales existentes del juego de forma predeterminada para importaciones combinadas o armaduras por capas.

1. Use Seleccionar material existente... (o Seleccionar material... / Restablecer por parte) para elegir cualquier shader donante de los archivos cargados y revisar su insignia de teñido Ver2.

- Cada parte de destino del juego admite un solo contenedor de shader; si varias piezas importadas con distintos shaders donantes se asignan a la misma parte de destino, sepárelas en partes distintas o elija un material compartido.
- La apariencia de las capas y el teñido en el juego dependen del elemento y ranura de destino; verifique en el juego las combinaciones exportadas.

Si una importación incluye texturas de vista previa horneadas de Blender de una armadura Ver2 por capas y elige **Materiales y texturas importados**, CDMW advierte que los píxeles horneados de vista previa sobrescriben los shaders por capas y las máscaras de teñido del juego con texturas albedo planas.

- Con «**Materiales y texturas importados**», la superficie importada toma los mapas o valores de rugosidad y metálico del propio modelo cuando su MTL o glTF los incluye y, si no, la superficie media de la pieza del juego que reemplaza, así que ya no brilla como un espejo.
- «Rugosidad» y «Metálico» empiezan en esa superficie; al mover uno se define en su lugar un solo valor para toda la importación, que reemplaza los mapas propios del modelo.
- Funcionan con los materiales de equipo Ver2 que usan las armaduras y con los materiales estándar que usan la mayoría de las criaturas; pasa el cursor sobre ellos para ver por qué no están disponibles en otros objetos.

- Los materiales PBR simples conservan los detalles de rugosidad y metalicidad en las piezas Standard y Ver2 compatibles.
- Desmarca esta opción para mantener los sombreadores originales.

- Las piezas auxiliares, como esta pieza interior de un casco `_inside` conservan el material del juego.
- Si la asignación advierte de una, asigna la importación a una pieza principal o conserva los materiales originales.

- «**Importar reemplazo**» lee OBJ, DAE, glTF, GLB y FBX.
- FBX se convierte con el Blender elegido para «Crear nuevo objeto»; el primer FBX solicita blender.exe.

Un modelo con esqueleto muestra una opción de «Pesos» antes de «**Aplicar Reemplazo**»:

- **Conservar pesos importados** usa los pesos propios del modelo. Su esqueleto debe ser el esqueleto del juego de este modelo: elige «Exportar esqueleto como GLB...» en «**Partes**», asigna los pesos de tu modelo a ese esqueleto en Blender y no muevas, gires ni cambies la escala de los huesos.
- **Reducir a seis influencias** conserva los seis huesos con mayor peso de cada vértice y reequilibra sus pesos. Un vértice del juego admite seis.
- **Mover a huesos padre** conserva los pesos del modelo, pero mueve el peso de un hueso que el modelo original no usa a su hueso padre más cercano que sí usa. Esos vértices siguen entonces rígidamente a ese hueso padre. Úsalo para un modelo combinado a partir de dos partes del juego, como dos peinados.
- **Agregar huesos al modelo (experimental)** conserva exactamente los pesos y agrega los huesos del juego que usa el modelo a la lista de huesos de este modelo. Un modelo con huesos agregados aún no se ha probado en el juego, así que pruébalo antes de compartir el mod.
- **Transferencia desde el original** reemplaza los pesos del modelo por los del modelo original en la superficie más cercana. Funciona con cualquier esqueleto o sin él.

- Pasa el cursor sobre una opción no disponible para ver el motivo, por ejemplo, el hueso más alejado del esqueleto del juego.
- Las partes sin pesos siempre toman los pesos de la parte original.
- Después de «**Aplicar**», «**Pesos de la última importación**» enumera lo que se hizo.

- Los pesos transferidos siguen la superficie más cercana, por lo que las piezas rígidas, como los cuernos, pueden doblarse con lo que tocan.
- Revísalas en «**Esqueleto y pesos**» y fíjalas al hueso correcto allí.

- Los modelos conservan su tamaño y posición decodificados.
- **Fit to Original** es opcional; **Reset Placement** restaura la colocación importada.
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

1. Selecciona las partes en la lista de partes, abre la pestaña Material que está debajo y despliega **Brillo**, Translucidez o **Experimentos de sombreado**.

- **Islas de malla** es una lista aparte junto a **Partes**.
- Las opciones compatibles dependen del sombreador de origen capturado y de las dependencias de materiales.

> **ℹ️ Información**
>
> El juego no muestra el brillo en las partes translúcidas.

1. **Aplicar** prepara la edición; Restaurar y Deshacer/Rehacer recuperan ajustes anteriores.

- Finaliza, valida y utiliza **Construir mod** para incluir los archivos complementarios de materiales.

- Las partes que comparten un contenedor de material necesitan ajustes iguales.
- Restaura las anulaciones incompatibles antes de elegir otro experimento.
- Las vistas previas aproximan los shaders del juego; la refracción, la iluminación y la animación pueden diferir en el juego.

- En **Experimentos de sombreado**los deslizadores parten de los valores originales y muestran los cambios al arrastrarlos.
- Restablece un campo, elige un preajuste incluido o guardado, o usa **Índice** para elegir una variante de material.
- Usa **Copiar filas** para los valores de origen y **Mostrar material original** para comparar.
- **Reemplazar...** acepta DDS o convierte PNG, TGA, JPG o BMP a DDS.
- Vuelve a cargar la textura de reemplazo cuando se guarda de nuevo.

- Para pasar a velo de red o cristal por capas, usa **Reescribir con el conjunto de parámetros propio de este shader**.
- Las capas Ver2 se hornean primero.
- **Reemplazar el material por completo (forzar)** puede reescribir otros materiales de equipo y conservar las texturas elegidas, pero se pierden los tintes y colores de capa.
- Estas conversiones aún no se han probado en el juego.

- En el velo de novia, usa **Escala del grosor del hilo**, **Intensidad del encaje** y la repetición, el desplazamiento y la rotación del encaje.
- **Tamaño de pantalla del juego** ajusta la separación de la red en la vista previa.
- Los cambios en el encaje aún no se han probado en el juego.

1. Usa **Ocultar el resaltado de selección** (Mayús+H) para evaluar el material sin el color de selección.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Parámetros de vértices</strong></summary>

1. Abre la pestaña Vértice debajo de la lista de partes y selecciona vértices, aristas, caras o partes.
1. Inspecciona **Posición**, **Coordenadas UV**, **Normales** y **Pesos de skinning**, ingresa cambios compatibles y elige **Aplicar** para confirmar el lote como un solo paso de Deshacer.

- Descartar borra las entradas pendientes.

> **ℹ️ Información**
>
> - La edición depende del formato, el LOD, la correspondencia con el origen y la compatibilidad de salida.
> - Los canales no compatibles permanecen en modo de solo lectura; un lote rechazado no cambia ningún vértice.
> - UV1 y los colores de vértice no se pueden editar.
> - La edición de pesos de skinning requiere una estructura PAC LOD0 compatible en modo «Exacto» y una paleta de huesos resuelta; edita en «**Esqueleto y pesos**» los pesos de las partes incorporadas mediante «**Importar reemplazo**».

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Perfiles de tela creados</strong></summary>

**Vista previa**

1. Elige la herramienta Tela, abre «**Perfil de física**» y elige una variante capturada.

> **ℹ️ Información**
>
> **Usar perfil en vista previa** carga los valores iniciales compatibles; los deslizadores de vista previa no cambian el mod.

**Editar**

1. En **Editar perfil para mod**, elige el grupo de asignación compartido y el perfil de origen; luego selecciona los valores brutos que quieres sobrescribir.

- **Aplicar edición de perfil** y **Restaurar asignación de perfil** admiten Deshacer/Rehacer.

> **ℹ️ Información**
>
> **Finalizar** y **Construir mod** incluyen el perfil clonado, el catálogo y la asignación del archivo complementario; una exportación PAC individual no puede contener estos archivos.

> **ℹ️ Información**
>
> No se deduce la variante activa del juego.

> **⚠️ Advertencia**
>
> Editar perfiles no crea guías de tela ni vínculos óseos, y el movimiento de vista previa no demuestra el comportamiento en el juego.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Guías de tela, anclajes y formas de colisión (experimental)</strong></summary>

Estas herramientas funcionan con un PAC original del juego.

> **⚠️ Advertencia**
>
> - Están en la herramienta Tela, en «**Funciones experimentales**».
> - Ninguna se ha comprobado en el juego, y el movimiento de vista previa no demuestra el comportamiento en el juego.

- Para construir una nueva malla de guías para las partes de tela incluidas, a partir del LOD de origen que elijas y con un máximo de 1,024 guías, usa **Crear guías de tela**.
- Las guías necesitan algo que las sujete.

1. Marca «**Anclar guías en Y o por encima**» o pinta anclajes: en «**Anclajes de tela**», elige «**Pincel de anclaje**» y arrastra sobre los lugares donde la tela va sujeta.

- «**Pincel de desanclaje**» quita anclajes y «**Anclar selección**» ancla los vértices seleccionados.
- Luego marca «Usar anclajes pintados» y elige «**Crear/actualizar guías**».
- Las guías ancladas siguen los huesos y el resto se balancea colgado de ellas.

> **ℹ️ Información**
>
> Cada pieza separada necesita un anclaje o un vértice por encima de la altura.

- Después de cambiar los anclajes, vuelve a elegir «**Crear/actualizar guías**» para usarlos; el panel te lo recuerda.
- Un triángulo que colapsa al soldar una costura, o que es demasiado delgado para guardarse, se omite de las guías; el panel indica cuántos se omitieron en cada parte y el modelo en sí no cambia.
- Las guías creadas así no se han comprobado en el juego.

- «Formas de colisión» muestra las formas con las que colisiona la tela.

1. Elige una forma y escribe un tamaño o una posición nuevos, elige «**Copiar forma**» para agregar otra en el mismo hueso, o elige «**Quitar forma**».

- «**Escalar todos los tamaños**» cambia el tamaño de todas las formas a la vez.

1. «**Aplicar ediciones de formas**» prepara el cambio y la vista previa de tela lo usa; «Deshacer/Rehacer» y «**Restaurar formas originales**» recuperan el original.

- Finaliza, valida y luego elige «**Construir mod**» para incluir el archivo editado.

- Las formas propias de un modelo se guardan en su PAC y solo cambian ese modelo.
- Las formas de cuerpo y de cabeza, que se cargan en «**Fuentes de colisión**», están en un archivo que usan todos los modelos de ese cuerpo: «**Construir mod**» incluye el archivo editado, lo que los cambia a todos y entra en conflicto con otros mods que también lo incluyan.

> **ℹ️ Información**
>
> Límites: una forma nueva solo puede ser una copia de una existente, y su tipo no se puede cambiar.

- Las formas de malla se pueden mover, copiar o quitar, pero no cambiar de tamaño.
- Cada conjunto conserva al menos una forma, y un conjunto de cuerpo o de cabeza con formas de cabeza conserva al menos una de ellas.

> **ℹ️ Información**
>
> Un conjunto de cuerpo o de cabeza que contenga una forma de caja o de malla no se puede cargar, y se rechazan los archivos de cuerpo con una estructura que CDMW no lee.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Herramientas de cabello (experimentales)</strong></summary>

> **⚠️ Advertencia**
>
> Herramientas de cabello es experimental para Kliff, Damiane y Oongka.

Crear comienza en un cuero cabelludo de ajuste vacío; **Editar** carga un peinado existente.

> **⚠️ Advertencia**
>
> El cabello, las tablas aditivas, los íconos personalizados y el movimiento no se han probado en el juego y pueden no funcionar correctamente.

- **Editar** muestra todos los peinados de la tabla del juego del personaje.
- Uno marcado como «not offered by the barber» está en el juego, pero su barbería no lo ofrece; un mod creado a partir de él sí se ofrece, con un ícono prestado.

> **ℹ️ Información**
>
> - Un peinado formado por varias mallas aparece como no disponible, y uno cuya malla el juego no incluye se omite.
> - Si la tabla no se puede leer, la ventana de configuración indica el archivo y el peinado que falla.

Volver a cargar las opciones consulta de nuevo el catálogo de archivos.

- En Crear, activa Elegir material y texturas donantes... para escoger qué donante aporta el material, las texturas y las tiras de mechones, y Conservar casquete del donante para mantener la base del cuero cabelludo ajustada del donante como capa rígida.

1. Usa «Dibujar cabello» para añadir mechones a mano.

- Si creaste una malla en otro programa, abre «Configuración inicial» y elige «Importar malla de cabello personalizada…» para archivos GLB, FBX u OBJ.

- La herramienta «Dibujar cabello» funciona tanto al Crear como al **Editar** peinados y ofrece **Mano alzada**, **Recto**, **Arco** y **Círculo**.

1. Usa **Suavizado de trazo**, **Doblar**, **Seguir el cuero cabelludo**, **Alcance de movimiento**, Sección de destino y Tarjeta de mechón para controlar la forma y la tira UV; Ctrl dibuja temporalmente separándose del cuero cabelludo manteniendo activa la colisión.

- En Apariencia, **Aplicar color de cabello** actualiza tanto la vista previa como las texturas DDS exportadas, y Tarjeta de mechón seleccionada cambia la tira UV de los mechones dibujados seleccionados.

- después **Preparar secciones de cabello existentes.**la vista de movimiento funciona aunque algunas secciones no tengan guías.
- Estas siguen la cabeza.
- Fija sus raíces para que se balanceen.

Una parte de material PAC admite como máximo 65.535 vértices, y el panel de Herramientas de cabello muestra cuántos usa la parte.

> **ℹ️ Información**
>
> El cabello denso usa menos secciones de tarjeta por mechón al acercarse al límite, los mechones dibujados cortos usan menos puntos guía y el cabello que no cabe se rechaza indicando el motivo.

- Importar malla de cabello personalizada… convierte el peinado solo cuando aplicas la importación, en un solo paso de Deshacer; cancelar deja las Herramientas de cabello como estaban.
- El cabello convertido conserva Color de cabello y la edición de texturas en el panel de Herramientas de cabello, y Piezas de referencia muestra u oculta el busto del personaje mientras ajustas el cabello importado a la cabeza.

> **ℹ️ Información**
>
> El cabello dibujado, generado e importado se exporta como cabello estático, porque CDMW no crea guías de tela para cabello nuevo.

El cabello original del donante conserva su física salvo que lo pintes como Estático.

- Aplicar DDS editado… acepta un archivo PNG, JPG, WEBP, BMP o DDS y lo convierte al tamaño, formato y número de mips de la textura original.
- **Aplicar color de cabello** cambia el color de la textura; en el juego, los tintes de la barbería se aplican encima.

- Después de **Finalizar edición de malla**, **Construir mod** ofrece Add New Barber Hairstyle (DMM Additive), Replace Existing Hairstyle (DMM Loose **Mod**) y Add New Barber Hairstyle (Full Tables Archive).
- También puedes personalizar la base del recurso, elegir un ícono de barbería PNG, JPG, WEBP, BMP o DDS y activar Enviar directamente a la carpeta de mods de DMM.

- DMM muestra un mod de Add New Barber Hairstyle (DMM Additive) como dos entradas: el peinado y sus registros de objetos; activa ambas en DMM 4.4.0 o posterior.
- Dos mods que agregan un peinado al mismo personaje pueden usar la misma ranura de barbería.
- Aún no se ha comprobado cómo lo gestiona el juego, así que **Construir mod** avisa cuando encuentra uno.

> **ℹ️ Información**
>
> Un peinado que Add New Barber Hairstyle no puede copiar, como uno que agrega otro mod de DMM o uno sin archivo de física del cabello, se indica en el panel de Herramientas de cabello al abrirlo.

Replace Existing Hairstyle todavía puede exportarlo.

</details>

<a id="mesh_editor-9"></a>

<details>
<summary><strong>Tatuajes (experimental)</strong></summary>

Tatuajes coloca tus propias imágenes sobre la piel de Kliff, Damiane u Oongka.

> **⚠️ Advertencia**
>
> Elige Tatuajes (experimental) en la parte superior del Editor de malla y selecciona un cuerpo o una cara.

La herramienta se abre en la pestaña Tatuajes, debajo de la lista de partes.

> **⚠️ Advertencia**
>
> Los mods de tatuajes no se han probado en el juego.

1. Elige Agregar diseño... y selecciona un PNG o DDS. Lo mejor es un fondo transparente. Para un dibujo en papel blanco, marca El blanco es transparente.
1. Elige Colocar en el cuerpo y haz clic en la piel. Arrastrar mueve el tatuaje, Ctrl+Arrastrar cambia el tamaño y Mayús+Arrastrar lo gira.
1. Reflejar lo repite en el otro brazo o pierna. Rodear el brazo o la pierna lo coloca alrededor como una manga, y Ajustar a una vuelta hace que sus dos extremos se unan.
1. Elige Crear mod de tatuajes... y el tatuaje del juego que tu diseño reemplaza. Activa el mod en tu gestor de mods y luego elige ese tatuaje en la barbería.

- El juego guarda cuello, torso, manos y pies en una sola textura de tatuaje compartida.
- CDMW dibuja tu diseño en cada zona que toca, para que continúe a través de las costuras.
- Las manos y el cuello tienen menos píxeles allí, así que las líneas finas se ven más suaves.

- El color, la intensidad, la posición y el tamaño se ajustan en la barbería.
- Todos los que lleven el tatuaje reemplazado tendrán tu diseño, y algunos tatuajes los comparten hombres y mujeres.
- CDMW guarda los tatuajes de cada cuerpo para la próxima vez que lo abras; Guardar proyecto de tatuajes... los guarda en un archivo tuyo.

Mientras Tatuajes está activado, el cuerpo se muestra con la misma orientación que en el juego, así que el texto se lee como se leerá allí.

> **⚠️ Advertencia**
>
> Una aplicación de IA (experimental) puede dibujar un diseño por ti o traer una foto, un escaneo o un tatuaje terminado; consulta [Conexiones de IA (MCP)](#ai_connections).

</details>

<a id="mesh_editor-10"></a>

<details>
<summary><strong>Esqueleto y pesos</strong></summary>

1. Elige la herramienta «**Esqueleto y pesos**» para inspeccionar y corregir pesos de skinning en un PAC en modo «Exacto» o en partes incorporadas mediante «**Importar reemplazo**».

- Se necesita el esqueleto del modelo, que «Explorador de archivos» asocia automáticamente.

1. Elige el hueso activo; **Buscar huesos** lo encuentra por nombre, y Elegir huesos en la ventana gráfica te permite hacer clic en un punto de hueso. **Colores de peso** muestra su influencia del azul (0%) al dorado (100%).
1. Selecciona vértices y luego usa «**Peso +**» o «**Peso -**» con «**Paso de peso**», «**Normalizar pesos**» o «**Transferencia desde el original**».
1. Para que una pieza rígida, como un cuerno, siga a un solo hueso, selecciona la pieza, elige ese hueso y aumenta su peso con «**Peso +**» hasta llegar al 100%.

La lista de huesos sigue al esqueleto y empieza en Editable (en la paleta del PAC): los huesos para los que este archivo guarda pesos, los únicos que pueden recibir pesos.

> **ℹ️ Información**
>
> Todos los **huesos** del .pab agrega el resto, cada uno con el motivo por el que no puede recibir pesos, y Solo con pesos muestra los huesos que mueven esta malla.

En un conjunto puesto, un hueso es editable cuando cualquier pieza lo guarda.

**Revisar y corregir pesos**

- **Revisar pesos** selecciona con un clic todos los vértices con Peso cero, Sin normalizar, Sobre el límite o Tela de 4 ranuras.
- **Pesos por vértice** lista cada vértice seleccionado con su límite de 6 huesos (4 en tela). Escribe un peso para fijarlo; los demás huesos del vértice se reparten el resto.
- **Pintar pesos** tiene los pinceles Sumar peso, Restar peso, Establecer peso y Suavizar pesos: elige uno y arrastra sobre el modelo. Cada trazo es un paso de Deshacer. Normalización automática mantiene el valor del hueso activo y reparte el resto, y Simetría I ↔ D pinta también el lado reflejado.
- **Suavizar selección**, **Establecer / Rellenar**, **Podar mínimos**, **Reflejar I → D** y **Reflejar D → I** limpian los vértices seleccionados. Para reflejar, selecciona el lado receptor.
- **Transferir desde referencia** copia pesos desde la superficie más cercana de otra parte abierta, elegida en Parte de referencia. **PAC donante de los archivos del juego...** y **Archivo PAC donante...** hacen lo mismo desde un PAC hecho para el mismo esqueleto. Los **huesos** se emparejan por nombre, y los huesos que faltan en la paleta de este archivo se descartan.
- **Pintar pesos en Blender (Experimental)...** abre la malla en Blender en Weight Paint sobre el hueso activo. Devuélvela con Revisar y aplicar en **Blender Bridge**; entonces se vuelven a ejecutar las comprobaciones de la paleta y de 6 / 4 huesos.

**Probar los pesos en una pose**

- **Vista previa de pose** dobla la malla para que puedas revisar los pesos. Usa Girar X, Girar Y y Girar Z en el hueso activo, o un botón de Poses de prueba (las mismas poses que usa **Blender Bridge**, aquí como giros integrados). **Reiniciar** hueso y **Reiniciar** todas las poses lo deshacen.
- **Cargar clip .paa...** reproduce una animación extraída, y **Desde los archivos del juego...** elige uno de los archivos del juego cargados. Usa Reproducir, Pausa y Recorrer; Quitar clip lo elimina.
- **Prueba de pose en Esqueleto**, en las opciones de Adaptación entre cuerpos de Deformación y ajuste, abre esta página con la vista previa de pose activada.

- Un vértice del juego guarda seis huesos, o cuatro en la tela.
- **Encuadrar hueso** y **Encuadrar influencia** solo mueven la cámara.

> **⚠️ Advertencia**
>
> - **Solo vista previa:** se muestra una pose en pantalla y nunca se guarda.
> - **Finalizar**, las exportaciones, los borradores y **Blender Bridge** conservan la pose de vinculación.
> - Es el skinning propio de CDMW, no la animación del juego, así que no muestra cómo se deforma el objeto en el juego.
> - Se rechaza una transferencia cuando la selección está lejos de su donante, y un donante debe usar el esqueleto de esta malla.
> - La vista previa de pose muestra un archivo a la vez: para un conjunto puesto, abre una pieza.

</details>

<a id="mesh_editor-11"></a>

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

<a id="mesh_editor-12"></a>

### Finalizar edición de malla

> [!IMPORTANT]
> - **Finalizar** acepta una revisión validada en CDMW.
> - No escribe una carpeta de mod ni instala una superposición.
> - Para una malla abierta desde el Explorador de archivos, también guarda un borrador que puedes continuar después de cerrar y volver a abrir CDMW.
> - **Construir mod** puede reutilizar esa validación hasta que otra edición cambie la revisión.
> - **Edición libre** utiliza su propia ruta de exportación de paquetes.

- **Reanudar edición actual** continúa la sesión aceptada con el origen original como referencia.

1. **Iniciar siguiente ronda de edición** reconstruye los datos de juego aceptados como una nueva base.

> [!NOTE]
> «**Agregar a Explorador de archivos**» agrega el resultado a **Explorar archivos > Acciones > Resultados editados...** para la sesión actual de la aplicación; esas entradas no sobreviven al reinicio de CDMW.

<a id="mesh_editor-13"></a>

### Varias mallas a la vez

1. Abre otra malla mientras haya una edición sin terminar para abrir una pestaña nueva.

- Cada pestaña conserva sus cambios, selección, vista e historial.
- **Finalizar** y **Desechar** actúan en la pestaña visible.
- Al cerrar una pestaña o salir de CDMW, se pregunta por cada edición sin terminar.

- Hasta cuatro pestañas mantienen abierta su vista 3D.
- Las demás vistas se vuelven a abrir con sus cambios al seleccionarlas.
- Si un paso supera el tiempo de espera, solo se vuelve a abrir la sesión de esa pestaña.

<a id="mesh_editor-14"></a>

### Editar texturas

- Haga clic **Texturas** para abrir la lista junto a la vista 3D.
- Empieza cerrada y recuerda tu elección.
- Expande cada pieza para ver miniaturas, funciones, rutas de juego y estados de sus texturas.
- Si hay varios archivos abiertos, cada archivo encabeza su grupo.
- Pasa el cursor por una pieza o textura para resaltar la pieza sin seleccionarla.

- Haz doble clic en una textura para abrirla o reemplazar la que esté abierta en el **Editor de texturas** debajo de la lista.
- Las herramientas y sus opciones están en dos columnas sobre Selección, Capas, Ajustes e Historial.
- La textura se ajusta al lienzo y el panel usa el tamaño de texto y la configuración del Editor de malla.

- Ambos paneles pueden acoplarse a cualquier lado, flotar, cambiar de tamaño y recordar su posición.
- Al ocultar la lista, el editor abierto se amplía hasta ocupar aproximadamente la mitad del Editor de malla.
- **Texturas** recupera la lista con su ancho anterior.
- **Cerrar editor** cierra el panel del editor y conserva los cambios.

- Los trazos y ajustes aparecen en el modelo al soltar, también en las capas, detalles y máscaras del material.
- **No es un archivo** abre el archivo de origen de un color compuesto o te pide que elijas uno.

> [!NOTE]
> El editor indica qué texturas no puede mostrar en directo.

- Antes de pintar, coloca el cursor sobre la advertencia junto al nombre del archivo para ver qué piezas comparten la textura.
- La línea de estado indica si se guardan los cambios e informa de otros archivos del juego que CDMW encuentra en segundo plano, como en **Buscar referencias**.

- Para pintar una sola pieza, selecciona sus caras en el modelo o su parte en la lista de **Partes**.
- Luego abre la sección Selección en el panel del Editor de texturas y elige **Seleccionar desde la selección de malla**.
- Los píxeles que cubren esas caras se convierten en la selección y se combinan con ella según el Modo de la sección.
- Es un solo paso de Deshacer.

> [!NOTE]
> Las caras seleccionadas que no usan la textura abierta se omiten, y las texturas de detalle se rechazan.

- Los UV fuera de 0-1 se llevan al rango 0-1, porque el modelo repite la textura, aunque la página UV solo muestra 0-1.
- Cuando UV reflejados o superpuestos ponen otras caras sobre los mismos píxeles, el panel lo indica, porque pintar también cambia esas caras.
- Amplía la selección uno o dos píxeles para cubrir las costuras de la textura.

- Las ediciones de malla y textura comparten historial.
- **Deshacer** y **Rehacer** y sus atajos funcionan con ambas clases de edición, incluso desde el panel Editor de texturas.
- El modelo se actualiza al instante y **Historial de acciones** indica qué textura cambió.

- **Finalizar** crea un borrador que conserva los cambios de textura.
- Al retomarlo después de reiniciar CDMW, los cambios vuelven a aparecer en el modelo.
- Sin un borrador, el estado avisa de que aún no se guardan y se pide confirmación al cerrar la malla.

- **Construir mod** puede compilar un mod con solo cambios de textura.
- Escribe cada textura modificada en su ruta del juego, dentro del mismo mod, con el formato, tamaño y niveles mip originales.
- Omite las texturas sin cambios.
- La línea de cada textura editada indica **se escribe**, **se omite** o **Bloqueado**con el motivo y los demás archivos de juego afectados.

- Se omite una textura si ninguna pieza del mod la usa, por ejemplo, si se eliminan las piezas, **Incluir** está desactivado o solo la usa el cuerpo ajustado que queda fuera.
- Una textura bloqueada detiene la compilación.
- Los cambios de textura del Editor de malla aún no se han probado en el juego.

<a id="mesh_editor-15"></a>

### Pintura PBR 3D (experimental)

- Pinta color, rugosidad, metalicidad, normal, altura, emisivo y opacidad directamente sobre el modelo, en capas que siguen siendo editables.

1. Abre la pestaña **Pintar** en el panel derecho, elige la parte y un modo, y después elige **Iniciar pintura 3D**.

- El botón izquierdo del mouse pinta y el derecho orbita.

- **PBR completo (hornear capas)** pinta los mapas de color, material y normal de la parte. Los modos de máscara pintan un canal de una máscara Detail, Dye, Cutout Alpha o EyeCover y dejan los demás canales como estaban.
- **Capas y máscaras inteligentes** añade capas de pintura y de relleno. **Hornear mapas de malla** hornea la oclusión ambiental, la curvatura, las normales del mundo y las posiciones, que **+ Desgaste de bordes**, **+ Suciedad de cavidades** y **+ Polvo superior** sirven como máscaras.
- **Altura a normal** convierte la altura pintada en detalle de normal, con el verde hacia abajo como lo lee el juego. Los texels que no has pintado conservan las normales propias de la parte.
- **Presión del lápiz** permite que la presión de un lápiz de tableta dé forma a cada sello. Un mouse siempre pinta a presión máxima.
- **Cargar PNG...** en Calcomanía / Stencil carga una imagen para estampar. Una calcomanía pinta sus colores; un stencil la usa como máscara. Solo cae en las caras frontales que ve la cámara.

- Las UV superpuestas o en espejo ponen varias superficies sobre los mismos texels, así que una pincelada ahí las pinta todas.
- El panel avisa antes de la primera pincelada.
- **Mostrar superposición UV** marca esos texels en el modelo y **Superposición en el lienzo 2D** las marca en el lienzo UV.
- CDMW también indica qué otros archivos del juego usan las texturas que pintas.

- **Aplicar a la malla** pone el resultado en el modelo, en un solo paso de Deshacer, y **Aplicar y construir mod de DMM...** pasa a **Construir mod**.
- Una parte PBR completa por capas se escribe como un material Plain PBR con sus propias texturas.

- Las capas se conservan mientras pintas.
- **Finalizar** las conserva en el borrador; el panel del Editor de texturas avisa cuando aún no se conservan, y al cerrar se pregunta antes.
- Continúa el borrador e inicia la pintura PBR 3D en la misma parte para recuperar las capas.
- Los mapas de malla horneados son una caché local del borrador: no forman parte de su contenido portable y se vuelven a hornear si faltan.
- **Reiniciar pintura** descarta las capas conservadas de la parte.
- Tras reemplazar una textura de una parte Full PBR, las capas vuelven con una advertencia; en una máscara que haya cambiado de otra forma desde que se pintaron, no se restauran.

- La pintura PBR 3D solo se ha comprobado en CDMW.
- Los materiales Plain PBR y las máscaras pintadas de Cutout Alpha y EyeCover no se han comprobado en el juego.

<a id="mesh_editor-16"></a>

### Colores del material

La mayoría de las armaduras toman su color de tintes de su archivo de material, que aplica su máscara de color, no de una textura de color base.

> [!NOTE]
> Pintar una textura no cambia esas partes; Colores del material sí.

- Selecciona partes que compartan un material y luego expande **Colores del material** en el inspector.
- Elige un color nuevo para una fila como **Tinte (máscara roja)**, luego elige **Aplicar colores**. Todas las partes que usan el material cambian con él.
- Cada color conserva su fuerza (alfa). Solo se listan los colores que el material ya tiene; no se añade ninguno.
- **Restaurar colores originales**, **Originales** o **Deshacer** devuelven los colores de origen. **Construir mod** escribe los colores en el archivo de material del mod.

> [!NOTE]
> Los materiales importados y los materiales que los experimentos de sombreado reescriben con sus propias filas no pueden usar estos colores.

La vista previa aproxima la máscara de color del juego; los colores nuevos no se han comprobado en el juego.

<a id="mesh_editor-17"></a>

### Borradores guardados y mods construidos

- Una malla abierta desde el Explorador de archivos guarda un borrador cada vez que eliges **Finalizar edición de malla**, así que puedes cerrar CDMW y continuar más tarde.
- Los cambios que sigan abiertos en el editor se conservan junto al borrador hasta que los termines o descartes; si CDMW se cierra antes, el editor continúa desde ellos la próxima vez que abras el borrador.
- **Construir mod** también guarda el estado de edición junto con el mod.

En el siguiente inicio después de un cierre inesperado, CDMW enumera los borradores guardados mientras editabas y ofrece abrir **Borradores y mods** en esos borradores.

- Abre **Borradores y mods** desde la lista de herramientas. **Continuar trabajo anterior...**, en el Editor de malla o en el menú de clic derecho de una malla en el Explorador de archivos, también abre esta página.
- Cada fila muestra cuándo se guardó, su nombre, el archivo del juego, si es un borrador o un mod construido, su ronda de edición y si coincide con los archivos actuales del juego.
- Una compilación que cambia varios archivos del juego muestra el primero en la columna Archivo del juego con el número de los demás; su descripción emergente y Detalles enumeran cada archivo. La columna muestra cada nombre de archivo completo y acorta las carpetas que lo preceden.
- Selecciona una fila y elige **Seguir editando**. CDMW selecciona el archivo del juego en el Explorador de archivos y luego restaura las partes eliminadas, la configuración de Deformación y ajuste y la forma ajustada.
- Elige **Nombrar borrador...** en el Editor de malla para ponerle nombre al borrador abierto y elegir su proyecto. En **Borradores y mods**, cambia un nombre, un proyecto o tus notas en Detalles y luego elige **Guardar cambios**.
- Elige **Nuevo proyecto...** para agrupar trabajo relacionado y luego **Mover a proyecto...** para poner en él los borradores y mods seleccionados. Al eliminar un proyecto, sus borradores y mods se conservan.
- Elige **Duplicar...** para copiar un borrador y probar una variante sin cambiar el original.
- Elige **Eliminar...** para eliminar un borrador. En un mod construido, **Quitar de la lista...** conserva la carpeta del mod; usa **Abrir carpeta** para eliminar sus archivos tú mismo.
- Elige **Agregar carpeta de mod...** para un mod creado en una versión anterior o por otra persona, incluidos meshes sueltos personalizados ajenos al juego base (mostrados como Archivo personalizado (no pertenece al juego base)). Continuar edición abre su mesh terminado como una nueva pasada, con materiales, esqueleto y texturas locales o del juego.
- **Agregar carpeta de mod...** también abre mods que solo contienen archivos de material pac_xml. En carpetas extraídas grandes, usa los filtros de nombre y sombreador del selector de modelos.
- Selecciona dos o más mods construidos que cambien archivos del juego distintos, como dos piezas de una armadura, y elige Combinar en un solo mod... para escribirlos en un mod nuevo. Primero CDMW enumera cada archivo que tendrá el mod nuevo y si será un mod suelto o un grupo de archivos DMM; si dos compilaciones cambian el mismo archivo del juego, nombra el archivo y ambas compilaciones y no escribe nada. Indica un título y una carpeta nueva o vacía fuera de la carpeta del juego y luego elige Combinar. Los mods seleccionados se conservan tal como están y el mod nuevo aparece junto a ellos en la lista. Cancelar se detiene en cualquier momento y no deja ninguna carpeta.
- Crear nuevo objeto muestra en la lista cada paquete de objeto .cdmw que guarda, con los ajustes con los que se guardó. Selecciona el paquete y elige **Seguir editando** para abrirlo en Crear nuevo objeto.
- Elige Agregar paquete de objeto... para un .cdmw guardado con una versión anterior o por otra persona. **Seguir editando** reconstruye entonces sus ajustes a partir del paquete. Los paquetes creados con otras herramientas, como los paquetes de prefab o de texturas, aparecen en la lista, pero no se pueden retomar.
- En un paquete de objeto, **Quitar de la lista...** conserva el archivo .cdmw y elimina solo sus ajustes guardados.

Los mods combinados aún no se han probado en el juego.

- Al abrir un archivo del juego que ya tiene borradores, CDMW pregunta primero, antes de cargar nada.

1. Elige Reanudar para el borrador más reciente, Empezar de cero para editar el archivo del juego o **Elegir un borrador...** para escoger otro.

- Tus borradores se conservan en cualquier caso.

- Si el juego cambió el archivo desde que se guardó el trabajo, CDMW pregunta antes de continuar desde su copia guardada de la versión anterior del archivo.
- Un guardado anterior recuperado puede no incluir la edición más reciente.

- Un borrador conserva su historial de Deshacer después de cerrar CDMW, hasta 64 pasos y 256 MiB por borrador.
- Las ediciones sin terminar que se guardan para un fallo cuentan en los 256 MiB, hasta la mitad, y nunca desplazan los tres pasos más recientes.
- Los archivos de textura y material que comparten los borradores no cuentan.
- Deshacer recorre hacia atrás las ediciones que terminaste, y Rehacer vuelve hacia adelante.
- Las ediciones sin terminar vuelven en el editor como un solo paso: Ediciones recuperadas.
- Una malla abierta desde el disco no tiene borrador y conserva su historial solo mientras está abierta.

<a id="mesh_editor-18"></a>

### Exportar archivo de malla

1. Abre **Salida** y elige Exportar….
1. Selecciona GLB (.glb), FBX (.fbx) u OBJ (.obj) y elige un nombre de archivo.

- GLB aparece primero para editar modelos con esqueleto; OBJ no incluye armadura ni pesos.

1. La exportación guarda los cambios actuales y sus archivos complementarios de CDMW sin finalizar la edición.
1. Mantén los archivos juntos.

- Para volver a importar un archivo editado con su archivo complementario, elige **Abrir paquete en CDMW...** y selecciona su carpeta.
- No está disponible la exportación separada a .gltf.

1. Para editar en otra aplicación, conserva el GLB, FBX u OBJ exportado junto con sus archivos complementarios de CDMW.

- El retorno exacto requiere identidades estables de vértices y articulaciones; los modificadores que cambian la topología pueden invalidarlo.
- En Blender, conserva los atributos _CDMW_VERTEX_ID para GLB o la capa UV CDMW_VERTEX_ID para FBX, exporta las mallas y el esqueleto deseados e incluye todas las influencias de huesos.
- Ida y vuelta con Blender, al final de este tema, indica los pasos y los ajustes de exportación de Blender.

<a id="mesh_editor-19"></a>

### Exportar PAC como…

- Después de **Finalizar edición de malla**, elige Exportar PAC como… para guardar solo el PAC con un nombre o una ruta nuevos.
- Se recuerda el destino completo; las exportaciones existentes se sobrescriben.
- No se crea ninguna carpeta de mod ni reporte.

Si la edición necesita archivos complementarios o varias mallas, usa **Construir mod**.

> [!NOTE]
> - No se puede sobrescribir el archivo de origen.
> - Cambiar el nombre del PAC no modifica las referencias de otros archivos del juego.

<a id="mesh_editor-20"></a>

### Construir mod

- **Construir mod** escribe paquetes de archivos sueltos para DMM (Definitive Mod Manager).
- Otros administradores de mods no son compatibles desde la actualización del DLC de octubre de 2026.

**Construir mod** incluye los archivos complementarios generados necesarios.

> [!NOTE]
> La exportación de una única malla puede no estar disponible si esos archivos no pueden acompañarla.

- No se sobrescriben carpetas de salida ni ZIP existentes.
- Si el resultado es incierto, inspecciona la salida final antes de reintentar con otro destino.

> [!WARNING]
> Si los cambios de forma de un PAC desaparecen al alejar la cámara, marca Aplicar cambios de forma a todos los LOD (experimental) en **Construir mod** o elige el tipo de archivo para todos los LOD en Exportar PAC como.

Se conservan las mallas simplificadas y sus vínculos.

> [!NOTE]
> Necesitas la edición original sin cambios de topología.

Comprueba las uniones y el sombreado en el juego.

- Las versiones de CDMW anteriores a 0.12.0-alpha.6 solo conservaban triángulos dispersos en los LOD inferiores, por lo que las mallas creadas con ellas se deshacen a distancia.
- El Editor de mallas lo avisa al abrir un PAC así.
- Usa **Finalizar edición de malla**, aunque no hagas otros cambios, y después **Construir mod** o Exportar PAC como: los LOD dañados se reconstruyen a partir del modelo completo.
- El archivo aumenta de tamaño.

1. Para conservarlos, desactiva Reconstruir los LOD dañados a partir del modelo completo en **Construir mod**.

- Los LOD del juego o de otra herramienta nunca se modifican por esto.

- Tras un **Ajuste**, **Construir mod** deja fuera el cuerpo al que se ajustó el atuendo, también en una pasada de edición posterior, así el mod cambia solo el atuendo y otros mods de cuerpo siguen funcionando.
- Para añadir también los cambios que hiciste en el cuerpo, activa **Incluir el cuerpo** en la ventana **Construir mod**.

> [!WARNING]
> **Mantener capas debajo (experimental)**, en la ventana **Construir mod**, evita que una prenda editada recorte las capas que marques, como Lowerbody para los pantalones bajo un abrigo acortado o Nude para la piel que una prenda recortada ahora deja al descubierto.

- La ocultación de partes completas no cambia, así que otro equipo todavía puede ocultar esas capas.
- El mod incluye partshrinkdesc.xml, así que entra en conflicto con otros mods que incluyan ese archivo.

> [!NOTE]
> Pruébalo en el juego; la vista previa no lo muestra.

Si la prenda no recorta ninguna de las capas seleccionadas, la compilación omite las reglas de recorte personalizadas e indica las capas que sí recorta.

1. Para verificar una exportación, vuelve a abrir la salida realmente terminada con sus dependencias y compara una edición conocida.

> [!NOTE]
> Abrir la entrada original del archivo o reanudar el editor activo no vuelve a leer los bytes exportados.

- La apariencia de la vista previa y la validación del paquete son independientes de las pruebas en el juego.

- Exportar PAC como… escribe solo el PAC terminado en la ruta elegida.
- Grupo de archivo DMM escribe la malla como un grupo de archivos en una carpeta de paquete que DMM sirve por ruta; no se instala nada en el juego. Los peinados siempre se generan así, junto con su opción de barbería.

1. Usa Texturas para editar texturas; Apariencia del cabello también tiene un traspaso dedicado a la edición de DDS.
1. Usa Crear nuevo objeto para una nueva identidad de equipo y Movimiento y combate para la colocación del equipo.

Editor de malla sigue el idioma seleccionado para la interfaz.

> [!NOTE]
> Las herramientas disponibles siguen dependiendo del formato de origen, el LOD seleccionado y la ruta de salida.

<a id="mesh_editor-21"></a>

### Atajos de teclado

- Primero haz clic en la ventana gráfica para que el editor reciba las teclas.
- Los atajos esperan mientras escribes en un campo de texto, y una tecla no hace nada donde su botón no está disponible.

- Herramientas: Q Seleccionar, G **Mover**, R Rotar, S **Escala**, Shift+G Agarrar, Shift+S Suavizar, I Inflar, P Pellizcar, Shift+W **Doblar**.
- Selección: 1, 2 y 3 eligen Vértice, Borde y Cara. B elige Rectángulo y C elige **Pincel**. A selecciona todo, Alt+A borra la selección, Ctrl+I la invierte y L selecciona elementos vinculados. Ctrl con más o menos del teclado numérico amplía o reduce la selección. Shift+Z alterna entre Visibles y **Rayos X**.
- Mantén Shift al seleccionar para agregar; un Shift+clic alterna un elemento. Mantén Ctrl para restar. El ajuste Operación no cambia.
- **Vista**: F o el punto del teclado numérico encuadra la selección y Home ajusta la malla. Las teclas 1, 3 y 7 del teclado numérico muestran el frente, la derecha y arriba; agrega Ctrl para atrás, izquierda y abajo.
- Historial: Ctrl+Z deshace; Ctrl+Shift+Z o Ctrl+Y rehace. Delete elimina la selección, o el cabello seleccionado en Herramientas de cabello.
- Escape cancela un gesto, luego cierra un menú abierto y luego vuelve a **Orbitar**.

- Para cambiar una tecla, elige Atajos de teclado... en el menú **Vista** o en Herramientas de cabello.
- Haz clic en un atajo y presiona las teclas nuevas; Escape cancela y Retroceso lo quita.
- Una tecla que ya está en uso pasa al nuevo comando.
- Restablecer todo recupera los valores predeterminados.
- Las páginas, las demás formas de selección, las opciones de Operación y las herramientas de cabello empiezan sin teclas.
- Los cambios se conservan para sesiones futuras.

<a id="mesh_editor-22"></a>

### Ida y vuelta con Blender

Estos pasos devuelven al mismo archivo del juego una malla del juego que moviste, esculpiste o cambiaste de forma en Blender, siempre que cada parte conserve los mismos vértices.

1. Abre el archivo del juego en el Editor de malla. Abre **Salida**, elige Exportar… y luego GLB (.glb). Guárdalo en una carpeta nueva y vacía.
1. Mantén juntos en esa carpeta el GLB exportado y su archivo complementario .meta.json, y no les cambies el nombre.
1. En Blender, elige File > Import > glTF 2.0 y abre el GLB.
1. Cambia la forma de la malla moviendo, rotando, escalando o esculpiendo sus vértices. No agregues ni borres vértices, y no apliques Subdivision, Decimate, Remesh ni otros modificadores que cambien la topología.
1. Selecciona las mallas del modelo y el esqueleto. Deja fuera las formas que solo muestran los huesos.
1. Elige File > Export > glTF 2.0. En Limit to, marca Selected Objects. En Data > Mesh, marca Attributes y pon Use Vertex Color en Active. Marca Include All Bone Influences y deja +Y Up activado.
1. Guarda encima del GLB exportado, con el mismo nombre y en la misma carpeta.
1. En CDMW, abre **Salida**, elige **Abrir paquete en CDMW...** y selecciona la carpeta. Revisa el resultado y luego elige **Finalizar edición de malla** y **Construir mod**.

> [!NOTE]
> Si CDMW rechaza el archivo, el mensaje nombra la parte cuyos vértices ya no coinciden.

- Deshaz el cambio de topología en Blender, o exporta de nuevo y repite la edición.
- Devuelve una malla en el formato en que la exportaste: GLB como GLB y FBX como FBX.
- En FBX, conserva la capa UV CDMW_VERTEX_ID.
- Blender puede separar vértices compartidos en zonas planas; CDMW los vuelve a unir cuando regresa el GLB.

Para agregar o quitar geometría, o para usar otro modelo, usa Importar reemplazo… en su lugar, como en el segundo ejemplo de abajo.

<a id="mesh_editor-23"></a>

### Ejemplos prácticos

**Quitar una capa de un atuendo**

1. En el Explorador de archivos, busca el PAC del atuendo y elige **Abrir en el Editor de malla**.
1. Activa **Colores por parte** en el menú ⋯ sobre la lista de partes para ver qué parte es la capa.
1. Desmarca **Mod** o **Incluir** en esa parte. Ocultarla con **Vista** solo la oculta en la ventana gráfica.
1. Revisa la **Vista previa de salida**. La capa ya no debería aparecer.
1. Elige **Finalizar edición de malla** y luego **Construir mod**.
1. En DMM, activa el mod y móntalo; luego revisa el atuendo en el juego.

> [!NOTE]
> Si no puedes desmarcar la parte, pasa el puntero sobre ella para ver por qué; un LOD inferior que CDMW no puede asignar impide dejar fuera una parte.

**Poner tu propio modelo en lugar de una malla del juego**

1. Abre en el Editor de malla el archivo del juego que quieres reemplazar.
1. Para un modelo que se dobla con el cuerpo, abre **Partes** y elige Exportar esqueleto como GLB…. En Blender, importa ese GLB, ajusta tu modelo a él y asigna los pesos de tu modelo a su esqueleto. No muevas, rotes ni escales los huesos.
1. Exporta tu modelo desde Blender como GLB, con el esqueleto.
1. En el Editor de malla, elige Importar reemplazo… y selecciona tu archivo. Asigna cada parte importada a una parte del juego.
1. Elige **Conservar los materiales originales** para el aspecto del juego, o **Materiales y texturas importados** para los tuyos. Con los tuyos, sube la Rugosidad si la superficie brilla como un espejo.
1. En Pesos, elige **Conservar pesos importados** si asignaste los pesos de tu modelo al esqueleto exportado. Si no, elige **Transferencia desde el original**.
1. Elige **Aplicar Reemplazo**. Revisa las piezas rígidas en **Esqueleto y pesos** y luego la **Vista previa de salida**.
1. Elige **Finalizar edición de malla**, luego **Construir mod**, y prueba el mod en el juego.

La importación conserva el tamaño y la posición con que se exportó; **Ajustar al original** la coloca sobre la malla del juego, y **Restablecer colocación** lo deshace.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Contenido](#contents)

---

<a id="guide-placement-and-animations"></a>

## Movimiento y combate

<a id="placement_studio"></a>

- **Movimiento y combate** (Creación; antes llamado Colocación y animaciones) cambia dónde lleva un arma el personaje, qué animaciones la acompañan, cómo combaten y se reproducen sus movimientos, e incluso crea o edita `.paa` clips, y luego lo guarda todo como un solo mod para DMM.

1. Elige la **Personaje**, **Arma** y **Ranura** arriba al llevar equipo; en **Movimientos y animación** la barra superior muestra el movimiento activo y las acciones contextuales **Deshacer / Rehacer** (`Ctrl+Z` / `Ctrl+Y`), con **Vista / Grafo de combos / Dividir** sobre la vista 3D y los controles de reproducción debajo.

- El panel derecho tiene cuatro pestañas: **Ubicación y ajuste**, **Movimientos y animación**, **Tu mod** y **Esqueleto y gráficos**.
- Los archivos del juego solo se leen.

**Mover un arma a otro lugar del cuerpo**

1. Abrir **Ubicación y ajuste > Ubicación**. **Dónde cuelga** indica dónde cuelga el arma y qué mano la sujeta. Explica los puntos que faltan, como el del mosquete de Kliff mujer que añade otro mod. CDMW solo puede mover puntos presentes en los archivos del juego.
1. Elige un lugar en **Mover a**. La nota inferior indica lo que hace el movimiento; pasa el cursor sobre ella para ver cada fila y archivo que cambia.
1. Mantén **Reflejar al otro lado** marcado para un cuerpo que sostiene el arma en la mano izquierda, como Damiane o una Kliff femenina. Así, un nuevo punto de conexión cuelga el arma en el lugar reflejado.
1. Presiona **Moverlo**. El arma y su funda se mueven juntas, y nada más de lo que cuelga de ese lugar se mueve con ellas.
1. Opcional: revisa los solapamientos en **Comprobar el ajuste**, o prueba la armadura en **Ubicación y ajuste > Armadura**.

**Afinar la posición o el ángulo**

- En **Ubicación > Ajuste fino**, elige en **Ajustar** si mover el punto del objeto o el punto del cuerpo. Un punto corporal compartido mueve todos los objetos indicados en la nota y se puede guardar.
- **Sobre el otro hombro** refleja un punto de la espalda sin pareja en cada uno de los archivos del cuerpo; **Colgar como…** copia el punto de otro objeto en el archivo del objeto seleccionado; **En la espalda** desplaza un tipo de objeto por un punto compartido de la espalda manteniendo sus archivos sincronizados.
- Escribe un valor en **Posición** o **Ángulo**, usa **Desplazar** y **Girar**, o elige **Mover**, **rotar** o **Inclinación** encima de la vista y arrastra el objeto. Arrastrar con el botón derecho o Alt+arrastrar gira la vista; cambia **En la mano** / **Guardar** encima de la vista y usa **Mostrar** debajo para esqueleto, etiquetas y mallas.

> [!NOTE]
> No se puede guardar una edición manual de un punto de objeto que comparten varias ranuras en el mismo archivo.

1. Usa **Moverlo** para cambiar una ranura en concreto.

- Los nuevos ajustes de colocación aún no se han probado en el juego.

**Reemplazar desenvainados y corregir temporización de traspasos**

1. Abrir **Ubicación y ajuste > Reemplazar desenvainados** para presionar **Encontrar qué desenvainados se ajustan** o **Usar las animaciones de otra arma…** antes de que nada cambie.
1. Abrir **Ubicación y ajuste > Temporización** y presiona **Medir** para analizar cada desenvainado y guardado; selecciona filas y presiona **Mover seleccionados** o **Mover todos al contacto**. Los casi aciertos solo se mueven cuando están seleccionados.

**Explorar movimientos, gráficos de acciones y animaciones**

1. Abrir **Movimientos y animación > Movimientos**.

- El botón **Editando ahora** sobre las subpestañas siempre muestra el movimiento cargado, el gráfico, el índice de animación, la duración y cualquier edición de clip sin guardar:

- **Conjuntos jugables**: elige un conjunto y haz clic en un movimiento para cargar su línea de tiempo y reproducirlo en 3D al instante.
- **Los 558 gráficos**: todos los gráficos de acciones, incluidos jefes y PNJ; los gráficos de Kliff y Damiane conservan **Ubicación y ajuste**, mientras que los esqueletos externos se reproducen solo como esqueleto con un clic en **Volver al personaje** botón.
- **Clips .paa sin procesar**: filtra cualquier clip de animación de los archivos por esqueleto, tipo o nombre y reprodúcelo directamente.

**Cambiar la rapidez con que se reproducen los movimientos**

1. Abrir **Movimientos y animación > Ajustar velocidad** y define factores de 0.1x a 5x para todo un conjunto, un tipo de movimiento, **Movimientos con nombre** o un movimiento; elige **Todos los conjuntos listados** o **Empezar desde…** preajustes para escalado por lotes, o abre un mod de velocidad anterior.
1. Mantén **Cambiar también los gráficos vinculados** marcado para que los movimientos compartidos escalen juntos, y luego presiona **Agregar a Tu mod**.

**Línea de tiempo del Secuenciador e Inspector de eventos**

1. Cuándo **Movimientos y animación** está abierta, el **Secuenciador** ocupa la parte inferior de la ventana. Las pistas se agrupan en **Combate**, **Audio y efectos** y **Otros eventos** secciones con una pista dedicada de **Sonidos** pista, **Mostrar todas las pistas** selector, **Segundos / Fotogramas** y controles de zoom.
1. Haz clic en un espacio vacío de la pista para saltar a ese punto, arrastra el borde de una barra para reajustar su tiempo, arrastra su cuerpo para deslizarla, haz doble clic en una barra de sonido para oír su audio de Wwise o haz clic en **+ Agregar en el cabezal** para insertar un evento o ventana de gráfico seguros.
1. El editor de gráficos de acciones y la línea de tiempo muestran los ID y nombres conocidos de las etiquetas de fotograma. Después de ajustar el tiempo de un clip, revisa los gráficos y espacios de mezcla de la lista. En Espacios de mezcla, compara el final del gráfico y las ventanas de velocidad con la última fase del clip 0. Las advertencias son estimaciones y nunca modifican otros archivos.
1. Al hacer clic en cualquier barra se cambia a **Movimientos y animación > Evento**, mostrando controles claros (selector de sonidos de Wwise con vista previa, selectores de referencia de gráfico, controles deslizantes/pistas), **Solo este movimiento** / **Aplicar a todos** alcance, **Duplicar** / **Eliminar** y un desplegable **Campos avanzados / sin procesar** panel desplegable.
1. En la vista central, **Vista / Grafo de combos / Dividir** abre los nodos y ramas locales del gráfico; los enlaces a gráficos externos y conjuntos compartidos se muestran contados junto al grafo.

> [!NOTE]
> El significado de los campos más allá de los tipos/desplazamientos almacenados no está probado en el juego, y no se pueden agregar, eliminar ni duplicar ramas.

**Crear o capturar animaciones (Captura de movimiento y Animar)**

1. Abrir **Movimientos y animación > Animar**. Tanto las pistas de combate como las pistas de fotogramas clave multihueso aparecen juntas en el Secuenciador inferior. En **Crear y capturar**:  Presiona **Marioneta en vivo por webcam** para acoplar tu cámara web directamente al personaje 3D a 30 FPS y ver en vivo el modelo, el punto de acople activo del arma (guardada o en mano) y los conectores seguir tu movimiento antes de grabar. Calibra tu orientación frontal con **Calibrar postura neutral**, ajusta en vivo el suavizado y los interruptores de parte superior/agarre del arma/espejo, graba con cuenta regresiva, recorta directamente sobre el esqueleto 3D (**Fijar inicio** / **Fijar fin**), y presiona **Aplicar a la línea de tiempo**. Presiona **Rastrear video / Estudio…** para rastrear movimiento humanoide en formato `.mp4`/`.mov` (con recorte de entrada/salida) o una cámara web en vivo usando modelos de pose CPU ONNX descargados en el primer uso (**Rápido / Cámara web BlazePose 3D** o **Alta precisión / Video RTMW3D-L cuerpo + manos**, o elige un archivo `.onnx` local). La captura automática está pensada para esqueletos humanoides estándar `Bip01` y mantiene las piernas inferiores en pose neutral cuando solo el torso está en cuadro; los esqueletos de monstruos o jefes se rechazan de forma segura. Presiona **Importar mocap…** para redirigir `.bvh`, Mixamo/SMPL/VRM/Character Creator/Unreal/Rigify/CMU `.glb`/`.gltf`, nativo `.fbx` (con selector de tomas; Blender solo se usa si el asistente nativo no está disponible) o **Motion Pack** (`.fapspack` / `.motion`) animaciones a `Bip01`, con una tabla editable de asignación de huesos para rigs personalizados. Presiona **Editar en Blender** para intercambio de ida y vuelta glTF 2.0 con **Blender Bridge**, o abre **+ Más…** para **Animación en blanco (pose de vinculación)**, **Mantener pose actual**, **Copiar animación en reproducción**, **Redirigir .paa desde otro esqueleto…**, o **Exportar Motion Pack (.fapspack)…**.
1. En **Ajustar movimiento**, ajusta en tiempo real **Limpieza de mocap** (filtros:**Suavizado**, **Fijar en el sitio**, **Solo parte superior** sobre las piernas del juego, **Mantener agarre del arma** para conservar el agarre de espada/dedos, **Fijar los pies al suelo** IK, **Ajustar contactos y holgura**, **Límites anatómicos de articulación**, y **Mezcla de bucle**) más **Speed**, recorte, retención, distancia, guiñada y espejo I↔D. Cuando la duración del clip difiere del movimiento de gráfico abierto, el banner sobre la línea de tiempo ofrece **Actualizar tiempo final del movimiento** o **Escalar eventos y ventanas**.
1. Abre el panel contraído **Edición avanzada / manual** solo si quieres explorar clips sin procesar, crear fotogramas manuales con el gizmo 3D de rotación/movimiento, copiar/pegar/reflejar poses, usar IK de Alcance/Fijar (con **Seguimiento corporal** y **Límites articulares**), **Tomar prestadas partes del cuerpo**, **Unir otra animación**, o expresiones aditivas `B_face_com` **Expresiones faciales**.
1. De forma predeterminada, los clips capturados o importados usan **Solo este movimiento (.paa personalizado — experimental)** cuando hay un movimiento de gráfico abierto (o **Reemplazar el .paa original en todas partes**); luego presiona **Agregar a Tu mod** o **Exportar .paa…**. El seguimiento con una sola cámara puede mostrar oscilación de profundidad en giros u oclusiones, y los clips nuevos o capturados permanecen solo como vista previa hasta verificarlos en el juego.

**Espacios de mezcla, Esqueleto y gráficos y Tu mod**

1. **Esqueleto y gráficos** contiene **Puntos de conexión**, **huesos impulsados**, **Comportamiento del esqueleto**, **Gráficos de acción**, **Cambios en archivos** y **Espacios de mezcla**.
1. Abrir **Tu mod** para revisar en lenguaje claro cada cambio de ubicación, clip, gráfico, velocidad y mezcla, desmarca o **Quitar** elementos, y presiona **Guardar como mod de DMM**. Móntalo en DMM y revisa en el juego la lista de verificación del README generado.

> [!WARNING]
> - **Experimental:** nuevas y editadas `.paa` animaciones, punteros de clip personalizados por movimiento, Alcanzar, Fijar, uniones, poses con gizmo de huesos, ediciones de eventos/ventanas/valores/estructura/mezcla de combate, ediciones de ubicación y mods guardados desde **Tu mod** no se han probado en el juego salvo cuando se verificaron mediante Live **Edit**.
> - Las ventanas de velocidad del gráfico y la tasa de velocidad del gráfico funcionaron en el juego mediante Crimson Live **Edit**.
> - Las vistas previas en CDMW nunca prueban el comportamiento en el juego; prueba los mods en el juego.

[↑ Contenido](#contents)

---

<a id="guide-speed-and-prefabs"></a>

## Velocidad y prefabs (movido)

<a id="speed_prefabs"></a>

**Velocidad y prefabs** ya no tiene una pestaña propia:

- **Velocidad de animación** se movió a **Movimientos y animación > Ajustar velocidad** en [Movimiento y combate](#placement_studio).
- **Tablas del juego** (velocidades de movimiento de la IA y objetos empujados) se pueden editar mediante **Editar valores de tablas del juego...** en [Explorador de archivos](#archive_browser).
- Para archivos `.prefab` individuales, haz clic derecho en un `.prefab` en [Explorador de archivos](#archive_browser) y elige **Abrir Inspector de prefabs (diálogo rápido)...**.

Los pasos de cada página están en su nueva sección.

> [!WARNING]
> Las aplicaciones de IA siguen accediendo a Velocidad y prefabs mediante las herramientas experimentales de velocidad.

[↑ Contenido](#contents)

---

<a id="guide-audio-and-voiceover"></a>

## Audio & Voz en off

<a id="audio_studio"></a>

- **Audio & Voz en off** (Creación) muestra el audio Wwise del juego con nombres legibles y convierte las ediciones de sonido en mods de DMM.
- Los archivos empaquetados del juego solo se leen; las páginas escriben únicamente mediante la exportación de mod suelto.

**HIRC & Eventos**

1. Elige un banco de sonido por nombre. Los nombres vienen de los archivos de nombres de sonido del propio juego, así que un evento muestra su nombre y no solo un número.
1. Abre un evento para ver sus acciones, contenedores, sonidos y medios. Selecciona un sonido para preescucharlo: la forma de onda muestra los puntos de bucle y los marcadores de cue, y Reproducir y Detener lo controlan.

**Mezclador de buses**

- Mezclador de buses muestra los buses del banco de sonido en tiempo de ejecución del juego.
- Cambia la ganancia propia de un bus (BusVolume) o el volumen de los sonidos enrutados directamente a él (Volumen), y luego haz clic en **Escribir mod suelto...**. Recargar vuelve a leer el banco.

**Voz en off & Guion**

1. Filtra las líneas de voz por hablante, idioma y Base o DLC; Solo líneas con nombre oculta los sonidos numerados. El nombre de archivo de cada línea con nombre es el hablante, un guion bajo y la clave de su subtítulo, por lo que el subtítulo aparece a su lado.
1. Reproducir escucha una línea. **Editar subtítulo en Editar traducciones** abre su texto. **Exportar WAV + guion...** guarda archivos WAV y una hoja de guion; **Cancelar exportación** la detiene.
1. **Agregar a Reemplazo por lotes** envía una línea a la página siguiente.

**Lotes & Configuraciones**

1. En Reemplazo por lotes aparecen las líneas de voz que enviaste con **Agregar a Reemplazo por lotes**. Usa **Elegir reemplazo...** para cada una, o **Emparejar archivos desde carpeta...** para asociar archivos por nombre; Quitar elimina una línea.
1. Un reemplazo puede ser un .wem que hiciste tú, o un WAV que CDMW escribe como PCM de 16 bits. El juego reproduce las líneas de voz como Wwise Vorbis, así que una línea de voz reemplazada por cualquier cosa que no sea un .wem necesita tu propia instalación de Wwise: establece o Detecta la ruta de su WwiseConsole.exe, y marca la opción Vorbis si quieres que los efectos de sonido y la música también se codifiquen como Vorbis. Sin ella, ese reemplazo se rechaza.
1. **Revisar lote** muestra lo que hará cada elemento y cualquier problema; luego **Escribir mod suelto...** crea el mod de DMM.
1. Configuraciones de sonido muestra los archivos de configuración de sonido del juego solo para lectura.

> [!NOTE]
> CDMW no incluye un codificador de Wwise ni cambia la configuración de DMM.

> [!WARNING]
> - **Experimental:** los mods de audio de esta herramienta no se han probado en el juego, más allá de comprobaciones anteriores de que los volúmenes de los bancos y la ganancia de bus del banco init surten efecto.
> - CDMW ha comprobado que lee todos los archivos de nombres de sonido y resuelve todos los nombres de bancos y eventos, y que empareja 72,601 de 74,966 líneas de voz en inglés con una clave de subtítulo; no ha comprobado cómo suena en el juego en ejecución una línea de voz reemplazada, un stream de WwiseConsole o un cambio del mezclador.
> - Los archivos de nombres son de solo lectura, porque el juego no lee nombres modificados de ellos.
> - Las aplicaciones de IA pueden leer nombres, eventos, bancos, buses y líneas de voz mediante las herramientas de audio experimentales.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/audio_studio/README.md)

[↑ Contenido](#contents)

---

<a id="guide-morph-and-refit"></a>

## Deformación y ajuste

<a id="morph_refit"></a>

- Estos pasos se suman a los pasos de Deformación y ajuste en [Editor de malla](#mesh_editor).
- Los archivos del juego solo se leen.

**Usar otro cuerpo**

1. Cargar cuerpo... abre el selector de archivos. Abre **Otro origen del cuerpo** junto a Cargar cuerpo y elige **Mod de cuerpo de DMM...** o **Archivo .pac local...**.
1. Selecciona el cuerpo en la ventana Cargar cuerpo. Define Esqueleto cuando un archivo no tenga ruta de personaje y luego haz clic en Cargar cuerpo. El cuerpo solo guía el ajuste: **Incluir el cuerpo** se queda desmarcado, así que el mod nunca lo incluye.

**Adaptar un atuendo a otro esqueleto**

1. Entre cuerpos / Adaptar atuendo se abre cuando el cuerpo y el atuendo pertenecen a esqueletos distintos. Cuenta los huesos que coinciden y muestra en qué se diferencian las proporciones.
1. Pesos de skinning ofrece **Retarget inteligente híbrido (conservar los pesos del atuendo)** o Transferencia completa de pesos del cuerpo de destino (ceñido a la piel).
1. **Adaptar atuendo** inicia la adaptación. **Rechazar huesos que el esqueleto del cuerpo no tiene (recomendado)** se mantiene marcado; **Ajustar sin adaptar** omite la adaptación.
1. Ajusta el atuendo y luego usa **Hornear**, **Finalizar edición de malla** y **Construir mod**. Marca «Luego abre el atuendo en Crear nuevo objeto, para que lo pueda equipar Damiane» (o el nombre del destino) si quieres un objeto aparte. Sin esa casilla, **Construir mod** reemplaza el archivo propio del atuendo.

Retarget inteligente híbrido pasa cada fila de skinning a huesos que tiene el esqueleto de destino, hasta 6 por vértice (4 en tela), y no agrega huesos al atuendo.

> [!NOTE]
> Un hueso que el cuerpo no tiene hace que se rechace la construcción, a menos que desmarques la comprobación; entonces las ranuras sin usar se nombran y no están probadas.

**Copiar el movimiento secundario del cuerpo y cambiar lo que oculta el atuendo**

1. **Transferir al atuendo el movimiento secundario del cuerpo**, en **Transferir movimiento secundario del cuerpo (experimental)** dentro de **Construir mod**, acerca el movimiento secundario del atuendo al del cuerpo donde se apoya en la piel y nunca lo reduce. Fuerza, **Distancia máxima a la superficie** y Región fijan hasta dónde llega. **Restaurar movimiento secundario original** lo deshace.
1. **Usar otra etiqueta de reducción original para este atuendo**, en **Ocultación del cuerpo (etiqueta de reducción, experimental)**, nombra las capas que oculta la etiqueta elegida. **Regla personalizada (avanzado)** incluye el partshrinkdesc.xml compartido y puede chocar con otros mods; no se puede combinar con Mantener capas debajo.

**Reajustar muchos atuendos**

1. **Opciones de adaptación y construcción (experimental)** en la pestaña **Ajuste** contiene la **Cola de lotes**. Haz clic en **Agregar atuendo…** por cada PAC de atuendo.
1. **Agrupar en un solo paquete de DMM** reúne los atuendos que pasaron. Haz clic en **Iniciar lote** para ajustar cada uno con la adaptación, la transferencia de movimiento secundario y la ocultación del cuerpo guardadas; **Cancelar lote** lo detiene.

- Aprobado: ningún punto muestreado queda detrás de la piel y no hay advertencias de piel.
- Aprobado con advertencias: notas de piel o un espacio inferior a la holgura solicitada.
- Requiere retoque manual: la comprobación no estuvo disponible o un punto quedó a más de 2 mm detrás de la piel. **Mostrar en Explorar archivos** lo selecciona.
- Falló: no se pudo ajustar ni construir el atuendo. Los demás continúan.

> [!WARNING]
> - **Experimental:** las adaptaciones, la transferencia de movimiento secundario, la ocultación del cuerpo y los resultados por lotes se comprueban con archivos de prueba y leyendo los archivos del juego, no en el juego.
> - Se desconocen el skinning de un atuendo adaptado, el movimiento secundario en acción, lo que oculta una etiqueta de reducción y el ajuste sobre un cuerpo de DMM.
> - Aprobado es una comprobación por muestreo, no una prueba de colisión.
> - Un conjunto equipado admite Cargar cuerpo y la adaptación, pero no Opciones de adaptación y construcción.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)

[↑ Contenido](#contents)

---

<a id="guide-blender-bridge"></a>

## Blender Bridge

<a id="blender_bridge"></a>

- **Blender Bridge** (Editor de malla, menú Blender) vincula la malla abierta con Blender mediante el complemento incluido **CDMW Bridge** .
- Editas en Blender y envías el resultado de vuelta, y CDMW lo comprueba antes de tocar la malla.
- Blender nunca escribe archivos del juego.

**Editar una malla en Blender**

1. Haz clic una vez en **Elegir blender.exe...** en el paso Modelo de Crear nuevo objeto. El puente usa ese Blender guardado.
1. Abre el menú Blender en la barra superior y haz clic en **Instalar / actualizar Bridge en Blender**. Esto instala la extensión en tu Blender y no cambia nada más allí.
1. Haz clic en **Editar en Blender**. CDMW inicia Blender o envía la malla al Blender ya vinculado.
1. En Blender abre la pestaña CDMW en la barra lateral. Los problemas aparecen solos debajo de la pieza elegida, cada uno con botones que lo reparan en un solo paso de Deshacer.
1. Haz clic en Enviar a CDMW.
1. De vuelta en CDMW, haz clic en **Revisar el retorno de Blender**. Lista los vértices movidos, las normales, el UV0 y los pesos de cada parte, y cualquier advertencia.
1. Haz clic en **Aplicar** para los cambios compatibles, incluidos los de topología. Usa **Importar reemplazo** para asignar las piezas manualmente. Un solo paso de Deshacer restaura la malla y las texturas juntas. Descartar la elimina. Si cambia la malla o Blender envía otra versión, vuelve a revisar la versión pendiente antes de aplicar los cambios o importar un reemplazo.

Si cambiaron ambos lados, elige **Aplicar la versión de Blender** o **Actualizar Blender en su lugar**.

**Aplicación rápida, conjuntos y texturas**

- En Blender, ajusta Límite de texturas en el botón del engranaje o elige Redimensionar texturas... en Texturas, en modo Objeto. Tamaño original restaura las imágenes importadas. Se omiten las imágenes editadas.
- Marca **Aplicación rápida (ediciones limpias)** para omitir la revisión en las ediciones limpias con la misma topología. Un conflicto, una forma modificada, un **Ajuste** activo, un desplazamiento largo de tela, texturas devueltas, una textura de vista previa horneada modificada o un Refit de archivo siguen abriendo la revisión.
- Un conjunto equipado se abre como un solo paquete, y solo se aplican las piezas que cambiaste.
- El menú de poses de Rig y pesos en Blender previsualiza Inactivo, Brazos arriba, Agachado, Zancada y Golpe con arma. Algunas vienen de clips del juego y otras son giros integrados. Enviar siempre usa Reposo.
- En Blender, marca Enviar texturas modificadas en Texturas antes de hacer clic en Enviar a CDMW. CDMW sincroniza cada textura con el DDS correspondiente de la malla aunque esté cerrado. Convierte la metalicidad y la rugosidad de glTF para mapas ORM, ARM, RMA y MRA. Las ediciones del Editor de texturas en la malla vinculada se envían a Blender. Verifica el documento, la pieza y el canal antes de aplicar los cambios.
- Una clave de forma o un modificador no llegaría a CDMW por sí solo. Fusionar o **Aplicar** lo convierte en parte de la malla; Descartar o Quitar lo elimina.

**Empezar en Blender**

- Con CDMW abierto, o iniciado desde el panel, haz clic en Agregar del juego... La ventana sigue abierta mientras buscas mallas, personajes, animaciones y rigs, marcas varios y los agregas. Archivo > **Importar** ofrece lo mismo, y el botón de carpeta abre tus propios archivos .pac, .pam, .pamlod, .paa y .cdmw.
- Atuendos completos muestra conjuntos de armadura y prendas sueltas por su nombre en el juego. Un atuendo llega pieza a pieza sobre un rig compartido. Los objetos que los archivos del juego no relacionan con claridad aparecen por separado.
- Kliff, Damiane y Oongka cargan el cuerpo y el rig de ese personaje para trabajar sobre ellos. Las piezas del mismo personaje comparten un rig; puedes desactivarlo al agregarlas.
- En esta escena muestra todas las piezas. Enviar a CDMW, Crear mod... y Archivo de juego... usan la elegida. Si agregas una pieza que ya está, elige conservar la tuya, reemplazarla o agregar una segunda copia.
- Comparar y ajustar muestra el original sobre tu edición, vuelve a él y marca dónde asoma el cuerpo por la ropa: en rojo donde lo causa tu edición, en amarillo donde también ocurre con las piezas del juego. Comprobar todas las poses de prueba cuenta los puntos en cada pose.
- Rig y pesos copia pesos de una malla que elijas o del cuerpo, e incluye Vincular automáticamente, Limpiar (6 huesos, 4 en tela) y simetría.
- CDMW abre el Editor de malla, Crear nuevo objeto o Movimiento y combate > Editor de clips para lo que envíes. Cuando CDMW está cerrado, el complemento puede iniciarlo en segundo plano sin ventana.
- Al exportar mallas directamente desde el Explorador de archivos o el Editor de malla (GLB, FBX y OBJ), se adjuntan texturas de vista previa Ver2 por capas y mapas XML de respaldo, y las exportaciones GLB (así como las descargas de archivos, personajes y archivos locales en **Blender Bridge** incluso con Texturas desmarcado) incrustan procedencia del material de solo lectura.
- Para combinar armaduras de varios elementos extraídos de CDMW en Blender (incluidas cargas entre enlaces, partes eliminadas, partes duplicadas con Shift+D o huesos externos del esqueleto del juego en Reemplazo), mueva, emparente, pinte pesos o una partes donantes a la malla de destino: **Blender Bridge** conserva la procedencia de material de juego de cada material entre exportaciones, omite texturas de vista previa horneadas sin cambios al regresar, muestra advertencias de vista previa pintada antes de **Aplicar** y permite que **Importar reemplazo** trasplante shaders .pac_xml donantes y cableado de teñido mediante Materiales existentes del juego. Sin probar en el juego.
- Las opciones directas Crear mod... y Archivo de juego... en sesiones iniciadas en Blender escriben carpetas de mod limpias o archivos .pac/.pam/.pamlod/.paa mediante el exportador de CDMW sin modificar los archivos del juego .paz/.pamt, y Crear mod... trasplanta automáticamente shaders .pac_xml donantes 1:1 inequívocos cuando es posible o advierte finalizar mediante Enviar a CDMW. Las sesiones de **Editar en Blender** se completan en el Editor de malla mediante Enviar a CDMW.

**Tela**

- Una edición con la misma topología conserva la vinculación de tela de una parte, y esa parte admite como máximo 4 pesos por vértice.
- Cuando cambia la topología, CDMW transfiere los vínculos desde la superficie original de cada LOD.
- Si no puede hacerlo de forma segura, detiene la operación antes de cambiar la malla.

- Mientras hay un Refit de archivo abierto, **Editar en Blender** está desactivado: termina primero el reajuste y luego edita el resultado en Blender.
- Los conjuntos equipados no se bloquean.

> [!WARNING]
> Las conexiones de IA (experimental) pueden leer el vínculo y enviar los mismos comandos.

- También pueden leer la escena de Blender, agregar piezas y atuendos, comprobar el ajuste y volver al original.
- Cada cambio pide confirmación antes.

> [!NOTE]
> No pueden instalar el complemento.

> [!WARNING]
> - **Experimental:** Blender 5.1.1 y 5.3.1 son las versiones comprobadas.
> - Las pruebas se hicieron con los archivos de prueba propios de CDMW, una de ellas en una ventana visible, y el complemento dice "untested version" para cualquier otro Blender.
> - La conservación de la tela, las poses de prueba y los viajes de ida y vuelta de texturas se comprobaron sin conexión y en Blender, no en el juego.
> - Dónde asoma el cuerpo se mide en los puntos del cuerpo, así que un hueco pequeño entre ellos puede quedar oculto.
> - No se probó el movimiento secundario.
> - Prueba cada mod en el juego.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/blender_bridge/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/blender_addon/README.md)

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

1. Explorar archivos y la vista previa de reemplazo de texturas muestran las DDS compatibles en la GPU.
1. Elige RGB, R, G, B o A, un nivel mip y la reconstrucción opcional de Z de las normales; usa Ajustar, 100 %, zoom y desplazamiento.

- Los canales con signo van del negro en -1 al blanco en +1.

> [!NOTE]
> Las entradas no compatibles usan vistas previas de imagen.

- El lienzo de edición no cambia.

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
1. Abrir **Vista previa de la política** y confirme la columna de acción final antes de ejecutar.

<a id="texture_editor"></a>

### Texturas: Editar

**Texturas > Editar** ofrece capas, máscaras, selecciones, bloqueo de canales, pinceles, clonado/reparación, difuminado, enfoque y suavizado.

- **Opacidad** limita la cobertura de un trazo, incluso donde se solapan las marcas del pincel.
- **Flujo** determina cuánto añade cada marca del pincel.
- Al presionar menos con el lápiz, el trazo es más leve.

Cuando estén abiertos tanto el Editor de texturas independiente como el del Editor de malla, los atajos de teclado y **Acciones** actúan sobre el editor que estés usando.

- Al cambiar a Recolorear o Ampliar resolución se conservan las sesiones, el historial, los DDS originales y las asociaciones de destino.

1. Usa **Revisar y exportar** para exportar DDS, PNG, proyectos o paquetes de sustitución.

- Se mantiene el envío a Creador de iconos.
- Siguen aplicándose las restricciones de mapas técnicos.

<a id="replace_assistant"></a>

### Texturas: Reemplazar

1. Abrir **Texturas > Reemplazar**.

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
- **Perfil del planificador**: anulación opcional del perfil de procesamiento que cambia las suposiciones del planificador, como la compresión preferida, el espacio de color y el comportamiento de conservación. Consulte [Perfiles del planificador](#workflow_planner_profiles).
- **Espacio de color**: anulación opcional del espacio de color a nivel de regla.
- **Política alfa**: anulación opcional del manejo alfa a nivel de regla.
- **Ruta del planificador**: anulación de ruta opcional que le indica al planificador qué ruta intermedia preferir. Consulte [Rutas del planificador](#workflow_planner_paths).

#### Notas de autoría

- Coloque reglas de familia amplias cerca de la parte superior y correcciones únicas de ruta exacta cerca de la parte inferior.
- Usa el [Archivos coincidentes](#workflow_matched_files) tabla cuando desea convertir filas seleccionadas en reglas de asignación de ruta exacta rápidamente.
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

Gestión de mods tiene cuatro pestañas: **Paquetes de objetos** envía paquetes de objetos de CDMW a DMM, **Montado en DMM** inspecciona lo que DMM tiene montado actualmente para el juego, y **Inspector de conflictos** y **Estado de parches** comprueban toda la configuración de mods (consulta [Proyectos y conflictos](#projects_conflicts)).

#### Paquetes de objetos

- DMM (Definitive Mod Manager) carga los objetos de CDMW en el juego.
- Paquetes de objetos mantiene una lista de paquetes de objetos .cdmw y los envía a DMM como un solo mod.

1. En Paquetes de objetos, elige Agregar paquetes de objetos y selecciona los archivos .cdmw.
1. Selecciona los paquetes que quieres enviar, o no selecciones ninguno para enviarlos todos, y elige **Enviar a DMM**. La primera vez, elige la carpeta de DMM, la que contiene DMM.exe, si CDMW no la encuentra.
1. En DMM, activa el mod llamado CDMW items, haz clic en Mount e inicia el juego desde DMM.

- Los paquetes guardados antes de que se introdujera la extensión .cdmw terminan en .cditem.
- Se siguen cargando y no necesitan conversión.

- Al enviar de nuevo se reemplaza CDMW items.

1. Mantén todos tus objetos de CDMW en ese único mod: un mod de DMM incluye tablas completas de objetos y tiendas, así que dos mods de este tipo reemplazan los objetos del otro.

- Cada objeto conserva su ID de un envío al siguiente, así que las partidas guardadas vuelven a encontrar sus objetos.
- CDMW registra los ID en su propia carpeta, por separado para cada carpeta del juego, y no escribe nada en la carpeta del juego.

**Enviar a DMM** transfiere los ID de los objetos desde la carpeta antigua `.cdmw` del directorio del juego en el próximo envío y deja intacto el registro anterior.

Después de una actualización del juego, vuelve a enviar los objetos.

> [!NOTE]
> Un paquete que se rechaza por una dependencia del juego incompatible debe actualizarse primero en Crear objeto nuevo.

Un mod de DMM que reemplace las tablas de objetos o de tiendas puede ocultar los objetos de CDMW.

#### Montado en DMM (experimental)

> [!NOTE]
> **Montado en DMM** lee la lista de montaje de DMM y revisa en solo lectura los mods habilitados en DMM para mostrar qué mods reemplazan o agregan cada archivo y dónde varios mods habilitados tocan la misma ruta.

- Elige un mod a la izquierda para ver sus archivos activos y los sobrescritos por un mod de mayor prioridad, o quédate en Todos los mods montados para ver una fila activa por ruta.
- Los solapamientos usan texto de estado ámbar y una barra inferior de detalles con el mod ganador y los sobrescritos; los archivos fusionados por DMM permanecen marcados como fusionados.
- Los avisos muestran una advertencia cuando el montaje de DMM está desactualizado o desincronizado con los mods habilitados.
- Abre de forma segura mallas y texturas DDS montadas o sobrescritas en los editores, filtra Explorar archivos, abre la carpeta de un mod o elige Copiar informe de solapamientos.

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
- CDMW exporta mods para DMM. Para deshacer cambios de una versión anterior de CDMW, usa **Restaurar copia de seguridad...** o **Quitar lo que instaló un CDMW anterior...** en Explorar archivos.

Práctica recomendada: construir en una carpeta de revisión, inspeccionar en Comparar o en un visor externo, luego copiar o apuntar su administrador de mods a la carpeta final lista para mods.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Contenido](#contents)

---

<a id="guide-projects-and-conflicts"></a>

## Proyectos y conflictos

<a id="projects_conflicts"></a>

- **Borradores y mods** (Creación) contiene espacios de trabajo de proyecto, y **Gestión de mods** (Utilidades) tiene las pestañas **Inspector de conflictos** y **Estado de parches**.
- Un proyecto (.cdmwproj) reúne ediciones de varias herramientas y las construye como un solo mod de DMM.
- Los archivos del juego y los ajustes de DMM solo se leen.

**Construir un proyecto**

1. En **Espacio de trabajo de proyecto (.cdmwproj, experimental)** haz clic en Nuevo... y elige una carpeta vacía. Para volver a un proyecto más tarde, elígelo en el cuadro de proyectos.
1. Haz clic en **Agregar receta...** o **Agregar carpeta de mod...** para traer archivos. Selecciona borradores, mods construidos o paquetes de objetos en la lista y haz clic en **Vincular trabajo seleccionado** (se quedan donde están) o **Adoptar trabajo seleccionado** (sus archivos se copian en el proyecto).
1. **Agregar al proyecto activo (.cdmwproj, experimental)**, en Mezclador de buses y Reemplazo por lotes, agrega sus ediciones como un componente. El proyecto activo es el último que abriste aquí; volver a agregarlo con el mismo nombre lo reemplaza.
1. Desmarca un componente en la columna Incluido para dejarlo fuera, muévelo con Antes o Después y guarda una selección con **Guardar preajuste...**
1. Haz clic en **Comprobar construcción**. No escribe nada. Las tablas y los archivos de cadenas que cambian dos componentes se combinan registro por registro; cualquier otro archivo que escriban de forma distinta bloquea la construcción hasta que desmarques uno de ellos o selecciones el conflicto en la tabla Ganadores de prioridad y hagas clic en Elegir ganador de prioridad... (Quitar ganador elimina la selección).
1. Haz clic en **Construir mod unificado...** y elige una carpeta, o marca primero **Enviar a DMM**. Activa el mod en DMM y móntalo. **Exportar .cdmwproj.zip...** comparte el proyecto sin archivos del juego ni las rutas de tu PC; **Importar .cdmwproj.zip...** lee uno. Guarda el resultado en una carpeta separada del proyecto y de sus archivos de origen.

**Ver quién gana cada archivo**

1. Abre Gestión de mods > **Inspector de conflictos** y haz clic en **Escanear configuración de mods**.
1. Cada fila es un archivo que escriben dos o más mods: Archivo del juego, Resultado del conflicto (Sombreado, Copias idénticas, Fusionado por DMM, Variantes activadas por error), Mod que sirve y Decidido por. Manifiesto de DMM significa que el montaje nombra al ganador; Previsto según el orden de DMM significa que gana el mod posterior.
1. Marca Incluir mods deshabilitados o Escaneo profundo total para ver más. Selecciona una fila para ver detalles; Abrir lleva un hallazgo a Combinar, Editor de mallas o a la fusión de recetas de tabla en un nuevo mod.
1. Haz clic en **Simulación en el Inspector de conflictos** en **Borradores y mods** para agregar el mod planificado de un proyecto como último mod antes de enviarlo. **Copiar pasos de DMM** lista lo que hay que cambiar en DMM; **Exportar informe...** guarda un informe con tus rutas reemplazadas.

**Comprobar mods con la compilación del juego**

1. Abre Gestión de mods > **Estado de parches** y haz clic en **Auditar configuración de mods**. Cada proyecto y mod de DMM recibe un nivel: Sano verificado, Rebasable automáticamente, Obsoleto / requiere revisión, Incompatible o De terceros sin verificar.
1. Un mod que CDMW no escribió siempre es De terceros sin verificar. Muestra notas etiquetadas como heurísticas, no se puede marcar y nunca se modifica.
1. Marca las entradas creadas por CDMW con la clasificación «Rebasable automáticamente» y haz clic en «**Vista previa del rebase**». Revisa los cambios y las eliminaciones antes de hacer clic en «**Aplicar rebase**». Repite la vista previa si cambió el juego, el proyecto o el mod. Construye los proyectos con paquetes de objetos pendientes de integrar en «**Borradores y mods**».

> [!WARNING]
> - **Experimental:** los proyectos, el **Inspector de conflictos** y **Estado de parches** solo se han comprobado sin conexión, con archivos de prueba y carpetas de DMM inventadas.
> - No se probó si DMM monta un mod unificado, si el juego lee las tablas sueltas y otros archivos que contiene, qué mod gana en el juego en ejecución (el ganador se lee de los archivos de DMM o se prevé según su orden) ni qué hace una actualización real del juego a un mod.
> - Las apps de IA pueden leer los tres mediante herramientas experimentales que no cambian nada.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/saved_work/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/tools/README.md)

[↑ Contenido](#contents)

---

<a id="guide-independent-item-packages"></a>

## Objetos independientes

1. Usa el nombre y la descripción visibles para lo que verá el jugador.

- Los identificadores técnicos automáticos evitan colisiones conocidas; manuales es una opción avanzada.
- Cambiar el nombre de la carpeta del mod cambia los metadatos del paquete, no la identidad del objeto.
- Al actualizar un paquete independiente existente debes conservar expresamente la identidad del paquete seleccionado.

- Después de marcar «**Añadir a un mod existente**», selecciona la carpeta del mod específico.
- CDMW recuerda por separado la carpeta principal de salida.

1. Revisa los objetos y archivos incluidos antes de exportar.

- Confirma por separado el reemplazo del archivo ZIP existente.

- Paquete de objeto · .cdmw escribe un paquete portátil que conserva la identidad del objeto.

1. Agrégalo en la página Mods de Gestión de mods y elige **Enviar a DMM**; DMM lo carga en el juego.

#### Referencias

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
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
- Al exportar se crea un mod para el idioma editado. Elige otro nombre si ya hay una carpeta con ese nombre. Si CDMW reconoce una traducción anterior para el mismo idioma, puedes confirmar el reemplazo y conservar la carpeta anterior como copia de seguridad.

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

- **Configuración / General > Exportar perfil...** escribe tanto la configuración del flujo de trabajo como una instantánea de la configuración completa.
- Los perfiles actuales incluyen rutas, reglas/perfiles de flujo de trabajo, metadatos de paquetes de mods, controles actuales del Explorador de archivos, apariencia, idioma, restauración de inicio, rendimiento, caché de archivos/preferencias de indexación, controles de gráficos de vista previa 3D, opciones de Reemplazo de textura, preferencias de herramientas/pinceles del Editor de texturas, indicaciones de seguridad y geometría de ventana guardada.

- El perfil de una aplicación es una instantánea de toda la aplicación, no un perfil separado por pestaña. Incluye preferencias por herramienta y diseño de ventana separada dentro de ese archivo de perfil.
- **Importar perfil** restaura la configuración del flujo de trabajo primero, luego recarga la configuración guardada de la aplicación en los controles en vivo de **Configuración**, Reemplazo de textura y Editor de texturas.
- La importación rechaza un archivo que no contiene campos de configuración ni una instantánea de configuración, en lugar de aceptándolo y restableciendo silenciosamente su configuración a los valores predeterminados. Un perfil cuya instantánea de configuración está vacía deja las configuraciones almacenadas intactas en lugar de borrarlas.
- Los perfiles no guardan archivos abiertos, documentos activos ni sesiones de proyecto por pestaña.
- **Exportar diagnóstico** incluye la misma carga útil del perfil más registros, resúmenes de caché, análisis de cadena, contexto de falla cuando esté disponible, un resumen de problemas listo para pegar, README, licencia y avisos de terceros. Los informes permanecen locales hasta que los exporte y comparta.

**Configuración** contiene estas páginas en la lista de la izquierda: **Configuración inicial**, **General**, **Rutas**, **Rendimiento**, **Apariencia**, **Atajos**, y **Conexiones de IA**.

- **Configuración / Preparación** contiene la inicialización del espacio de trabajo, la detección de herramientas externas y el estado de los asistentes de creación de recursos.
- **Configuración / General** reúne la carga automática de archivos, la preferencia de caché, la restauración de la última pestaña, las confirmaciones de limpieza, el contexto de diagnóstico, el registro detallado del Explorador de archivos y la importación o exportación directa de perfiles. Los filtros de archivo se inician sin restricciones al abrir la aplicación.
- **Configuración / Rutas** contiene las carpetas raíz de los flujos de trabajo, las ubicaciones de archivos, las carpetas raíz del juego o los paquetes, las carpetas de extracción y la opción Mods montados en DMM (experimental).
- **Configuración / Rendimiento** controla los ajustes preestablecidos de carga de trabajo, el procesamiento por lotes de listas de archivos/el uso de ayuda nativa, la indexación opcional de archivos relacionados con DDS, las cachés de vista previa y el almacenamiento en caché de vista previa de paquetes.
- **Configuración / Apariencia** controla el tema compartido, la memoria del tamaño de los paneles, los 13 idiomas integrados de la aplicación más los archivos de idioma personalizados importados, las fuentes, la densidad, los colores del registro, los colores de la vista previa y los valores predeterminados de los gráficos 3D. Las fuentes de la interfaz, las listas y el registro admiten de 6 a 16 pt. **Configuración de vista previa...** abre la ventana completa existente de configuración de vista previa y reutiliza los mismos controles activos y valores guardados.
- **Configuración / Atajos** muestra las teclas de todos los comandos de todas las herramientas, incluidos el Editor de malla y el Editor de texturas, en una tabla con el comando, sus teclas, dónde funciona y con qué choca. Agrúpala por área, ordénala por cualquier columna, busca o muestra solo los conflictos o las teclas cambiadas. Haz doble clic en una tecla y presiona la nueva para cambiarla allí mismo; Cambiar... también asigna una segunda tecla. Restablecer valor predeterminado restaura un comando y Restaurar todos los valores predeterminados los restaura todos. Los atajos configurados en las ventanas del Editor de malla o del Editor de texturas también aparecen aquí.
- **Configuración / Conexiones de IA** permite que las aplicaciones de IA de esta computadora, como Claude Code, Claude Desktop y Codex CLI, usen las herramientas de CDMW mientras CDMW está abierto. Es experimental y está desactivado de forma predeterminada. [Conexiones de IA (MCP)](#ai_connections) explica qué funciona, cómo conectar una aplicación de IA y qué puede hacer sin preguntar.

- La exportación de idioma escribe un archivo JSON con claves en inglés y valores traducidos.

1. Mantenga las claves sin cambios, edite solo los valores y luego importe el archivo desde **Configuración**/Apariencia.

<a id="window_layout"></a>

### Ventana y diseño

- CDMW usa el Espacio de trabajo compacto.
- El Espacio de trabajo clásico se retiró; una elección Clásico guardada abre el Espacio de trabajo compacto.

En el diseño «Compacto», selecciona Discord arriba de «Ayuda» en la barra lateral para abrir la invitación a la comunidad en tu navegador predeterminado.

<a id="settings_files"></a>

### Configuraciones, archivos y dependencias

La aplicación almacena su configuración local y el archivo caché junto al ejecutable. o pago de fuente local.

- El ejecutable portátil para Windows se llama CDMW.exe.
- Consulte la versión en Acerca de o en las propiedades del archivo en Windows; el archivo de configuración sigue llamándose CrimsonDesertModWorkbench.cfg.

- Usa una carpeta de CDMW con permiso de escritura.
- Los archivos temporales se guardan en `workspace/temp` dentro de ella.
- Los archivos que deja un fallo se limpian después de un día.
- La ruta de Blender, la carpeta de rigs y las opciones de vista de Crear nuevo objeto se copian una sola vez del registro de Windows al archivo de configuración.

- **Archivo de configuración**: `CrimsonDesertModWorkbench.cfg`
- **Caché de archivo**: `workspace/cache`
- **README**: `README.md`
- **Licencia**: `LICENSE`
- **Avisos de terceros**: `THIRD_PARTY_NOTICES.md`

#### Requisitos externos

- El archivo cd-texture-dx.exe incluido es necesario para convertir DDS a PNG, comparar vistas previas, reconstruir DDS y usar la vista previa de imagen alternativa. Las vistas previas GPU compatibles leen DDS directamente.
- **Real-ESRGAN NCNN** y **chaiNNer** son servidores opcionales.
- CDMW usa tu propia instalación de **AbrirImageIO** para los formatos que lo necesitan, como EXR, PTX/Ptex y PSD con capas. Si falta, el mensaje del archivo explica cómo configurarlo.

#### Referencias

- [Proyecto Microsoft DirectXTex](https://github.com/microsoft/DirectXTex)
- [página de descarga de chaiNNer](https://chainner.app/download/)
- [Real-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Desempaquetador Crimson Desert](https://www.nexusmods.com/crimsondesert/mods/62)

[↑ Contenido](#contents)

---

<a id="guide-ai-connections"></a>

## Conexiones de IA (MCP)

<a id="ai_connections"></a>

- Las conexiones de IA permiten que una aplicación de IA de esta computadora use CDMW mediante MCP (Model Context Protocol), la forma habitual en que las aplicaciones de IA llaman a las herramientas de otro programa.
- La aplicación de IA puede buscar en los archivos del juego, leer archivos y trabajar en las herramientas de CDMW con valores numéricos, como lo harías a mano, y CDMW te pregunta antes de que cambie nada.
- Las conexiones de IA llegaron en la 0.12.0-alpha.6.

> [!WARNING]
> Son experimentales y están desactivadas de forma predeterminada.

> [!WARNING]
> - **Experimental:** una aplicación de IA es una ayuda que tú supervisas, no un creador de mods.
> - Ve CDMW paso a paso a través de sus controles y valores, así que puede interpretar mal una página o un modelo y elegir la pieza o el valor equivocados, y no puede saber si un mod se ve bien o funciona en el juego.
> - Supervisa lo que hace, revisa cada cambio antes de compilar y prueba el resultado en el juego.

- Todo lo que devuelve una herramienta, como contenidos de archivos, nombres e imágenes de las ventanas de CDMW, va a la aplicación de IA y de ahí al servicio de IA que usa.
- CDMW por sí mismo no se conecta a ningún servicio de IA.

### Lo que funciona

| Parte de CDMW | Lo que puede hacer una aplicación de IA | Herramientas |
| --- | --- | --- |
| Lectura y búsqueda | Buscar en los archivos, objetos, personajes, NPC, texto de archivos, la Biblioteca de modelos y **Borradores y mods**. Preguntar qué es un archivo, leer sus bytes o su contenido analizado, a qué hace referencia y qué lo usa. Leer filas de tablas del juego y textos del juego. | `search_*`, `files_describe`, `files_parse`, `files_references`, `tables_row`, `strings_get` |
| Cualquier página | Ver lo que muestra CDMW, listar los controles de una página o un diálogo, pulsar, rellenar, marcar o elegir cualquier control, abrir menús contextuales y desplegables, ejecutar cualquier comando por su id y tomar imágenes de ventanas y vistas 3D. | `app_state`, `app_ui`, `app_ui_act`, `commands_list`, `app_run_command`, `app_screenshot`, `view_capture` |
| Editor de malla | Seleccionar por números, mover, rotar y escalar, encontrar regiones del cuerpo por sus huesos y esculpirlas con los pinceles, cambiar la topología, leer y editar valores de vértices, pesos (establecer, pincel, suavizar, podar, reflejar, transferir y una prueba de pose solo de vista previa), deformaciones, ajuste, tela y capas, iniciar Herramientas de cabello y usar su panel y la vista previa de movimiento, dibujar o importar tatuajes, colocarlos en un cuerpo o una cara, verlos de cerca y crear su mod, seleccionar, ocultar y aislar islas de malla, abrir un archivo o una pieza de un conjunto, cerrar y cambiar de documentos, saltar por el historial, activar y desactivar las superposiciones de la vista, ajustar la cámara y la vista, finalizar, exportar y construir el mod. | `mesh_*` |
| Texturas | Trazos, ajustes, capas, selecciones y rellenos en el Editor de texturas, selecciones a partir de las caras seleccionadas en el Editor de malla y las caras bajo un píxel, lectura y escritura de píxeles por región, mapas generados y Texturas > Reemplazar, Recolorear y Aumentar resolución. | `textures_*` |
| Crear nuevo objeto | Los campos de cada paso, el modelo y su colocación, los efectos y las ventajas, la pestaña Escenario, los tintes de prueba, los preajustes de acabado, las pestañas del paso 4, las curvas y los complementos .cdpatch, los editores avanzados, el plan, Construir, **Enviar a DMM** y los borradores. | `new_item_*` |
| Movimiento y combate | Zócalos, fotogramas clave y clips, restricciones, ajustes del esqueleto, reproducción y Guardar mod; velocidades de movimiento, valores de prefabs y tablas de velocidad con sus mods; los gráficos de combate, las pistas de la línea de tiempo y las ediciones de un movimiento. | `placement_*`, `speed_*`, `combat_*` |
| Editores de Explorar archivos | Extraer y exportar, tablas del juego, calcomanías con skinning, bancos de sonido, action charts, física HKX, Agregar **huesos** y el Inspector de prefabs. | `files_*`, `tables_*` |
| Todo lo demás | **Borradores y mods**, Gestión de mods, **Editar** traducciones, Biblioteca de modelos, Íconos de objetos, Investigación, configuración y atajos, lo que montó DMM, Diagnóstico y Ayuda. | `saved_*`, `mods_*`, `translation_*`, `models_*`, `item_icons_*`, `research_*`, `app_settings_set`, `app_dmm_mounted_mods`, `app_diagnostics`, `app_manual` |
| Deshacer un turno entero | Terminar el turno de la aplicación de IA y luego deshacer o rehacer de una vez todos los pasos de editor de ese turno, con Deshacer y Rehacer de los propios editores. La respuesta indica lo que Deshacer no puede revertir, como exportaciones y archivos eliminados. | `app_turn_end`, `app_undo`, `app_redo` |

- La aplicación de IA lista cada herramienta con su descripción, más de 200 en total.
- Cada edición sigue el mismo camino que su botón, así que todas las reglas de la página siguen aplicándose, la edición se ve en la herramienta al hacerse y es un solo paso de Deshacer.

### Lo que es experimental o limitado

- Probado con el juego instalado para la 0.12.0-alpha.6: una aplicación de IA abrió una malla en el Editor de malla, la editó con valores numéricos, deshizo y rehízo las ediciones, la finalizó y la convirtió en un mod; el Editor de texturas y Crear nuevo objeto se probaron de la misma manera. Las demás herramientas solo están cubiertas por las pruebas de CDMW.
- Algunos botones de los editores aún no tienen herramienta propia, como cambiar la colisión en el Editor de física HKX o agregar sonidos a un contenedor aleatorio. Una aplicación de IA llega a ellos con las herramientas genéricas, un control cada vez.
- Los pinceles de Herramientas de cabello necesitan una mano en el puntero y no tienen herramienta; una aplicación de IA usa en su lugar las herramientas de selección, movimiento y valores numéricos. Los pinceles de esculpido del Editor de malla tienen una herramienta propia, que traza un trazo en la vista.
- Los paneles propios del Editor de malla los dibuja su programa auxiliar, así que la lista de controles no los incluye; las herramientas de estado y de comandos del Editor de malla los cubren.
- Cargar cuerpo y Cargar armadura de Reajuste y las entradas de colisión de Tela desde los archivos del juego toman el archivo que nombra la aplicación de IA, así que no se abre ningún selector; sin archivo, la herramienta lo rechaza.
- Una aplicación de IA cada vez: se rechaza una segunda hasta que la primera cierra su conexión.
- Solo Windows. CDMW debe estar ya abierto; la aplicación de IA nunca lo inicia.
- El trabajo largo, como una compilación o un aumento de resolución, se convierte en una tarea que la aplicación de IA sigue hasta que termina.

### Lo que ninguna herramienta hace

- Ninguna herramienta escribe en la carpeta del juego, en una carpeta de DLC del juego ni en ninguna otra instalación de Crimson Desert. Cada ruta de salida se comprueba antes: debe ser absoluta, su carpeta debe existir y una salida nunca sustituye un archivo o una carpeta existentes.
- Ninguna herramienta cambia **Configuración** > Conexiones de IA, las aprobaciones, el acceso total ni la carpeta del juego, importa un perfil ni ejecuta Restaurar copia de seguridad... o Quitar lo que instaló un CDMW anterior....
- Ninguna herramienta activa mods ni cambia su orden de carga en DMM. Esos controles son de DMM.
- Ninguna herramienta responde a su propia pregunta de aprobación.

### Conectar una aplicación de IA

1. Abre CDMW y elige **Configuración** > Conexiones de IA.
1. Activa Permitir conexiones de IA. La línea de estado indica que CDMW está esperando a que se conecte una aplicación de IA.
1. Copia la línea de tu aplicación de IA desde el cuadro que hay debajo de las aprobaciones. Ya incluye la ruta de tu CDMW.
1. Agrega la línea a la aplicación de IA, como muestran los ejemplos de abajo, y reinicia la aplicación de IA.
1. Pregunta a la aplicación de IA qué muestra CDMW ahora. La línea de estado de CDMW indicará entonces que hay una aplicación de IA conectada.

- Copia tu propia línea desde **Configuración**, porque la ruta es distinta en cada computadora.
- En los ejemplos de abajo, la carpeta que contiene CDMW.exe se escribe así: `<CDMW folder>`

- **Claude Code**: `claude mcp add --scope user cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Codex CLI**: `codex mcp add cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Claude Desktop**: `claude_desktop_config.json`
- `{"mcpServers": {"cdmw": {"command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}}`
- **Otras aplicaciones MCP**: `{"cdmw": {"type": "stdio", "command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}`

- La línea de Claude Code agrega CDMW para cada carpeta en la que se inicia Claude Code.
- Una ruta con espacios va entre comillas en la línea que muestra CDMW.
- CDMW ejecutado desde el código fuente inicia el intérprete de Python con cdmw_app.py y la misma opción.
- Si mueves la carpeta de CDMW, vuelve a copiar la nueva línea en la aplicación de IA.

### Ejemplos de peticiones

| Tú preguntas | Qué ocurre | Herramientas |
| --- | --- | --- |
| Busca las mallas de pelo de Kliff y extráelas a una carpeta que yo te diga. | La aplicación de IA busca en los archivos, te muestra las rutas y te pregunta cuáles quieres, las selecciona en Explorar archivos y las extrae. CDMW te pregunta antes de escribir los archivos. | `search_archive`, `view_open`, `files_browser_export` |
| Haz un 10 % más grande la parte seleccionada del modelo abierto y luego muéstramela. | La aplicación de IA lee el modelo abierto, escala la parte, termina su turno y toma una imagen de la vista. CDMW te pregunta antes de la edición, y un Deshacer del turno la revierte. | `mesh_state`, `mesh_transform`, `app_turn_end`, `view_capture` |
| Empieza una espada a una mano nueva a partir de una espada del juego y llámala Hoja de Ceniza. | La aplicación de IA elige una plantilla, rellena el borrador, te pregunta lo que de otro modo tendría que adivinar y te muestra los avisos del plan. Construir e instalar el mod te corresponde a ti. | `new_item_state`, `new_item_search`, `new_item_pick`, `new_item_set`, `new_item_plan` |
| Dibuja un tatuaje de un cuervo para el antebrazo izquierdo de Kliff, o usa la foto en la ruta que te doy. | La aplicación de IA abre el cuerpo de Kliff con la herramienta Tatuajes, dibuja el diseño o extrae la tinta de tu foto, lo coloca en el antebrazo y lo revisa en imágenes de cerca. Puedes seguir a mano. Tú eliges qué tatuaje del juego reemplaza el mod. | `mesh_tattoo_open`, `mesh_tattoo_draw`, `mesh_tattoo_import`, `mesh_tattoo`, `mesh_tattoo_view` |
| ¿Qué cambiaste en esta sesión? | La aplicación de IA lee las llamadas de IA recientes y lista cada llamada que editó, escribió o eliminó algo, si la aprobaste y qué puede revertir Deshacer. | `cdmw://calls/recent`, `app_undo` |
| ¿Qué tema de la Ayuda explica la salida exacta? | La aplicación de IA busca en la Ayuda de CDMW y responde con el tema y su dirección en la Wiki. | `app_manual` |

### Prompts guiados y recursos

- Las aplicaciones de IA que ofrecen prompts MCP muestran cinco puntos de partida de CDMW.
- Cada uno recuerda a la aplicación de IA que es una ayuda que tú supervisas.

| Prompt | Qué inicia |
| --- | --- |
| `find_and_extract` | Buscar archivos en los archivos del juego y extraerlos a una carpeta que indiques. |
| `edit_mesh_supervised` | Hacer un cambio en un modelo que describas, un turno que se puede deshacer cada vez. |
| `make_new_item` | Preparar un borrador de Crear nuevo objeto que luego revisas. |
| `make_a_tattoo` | Dibuja o importa un tatuaje, lo coloca en la piel de un personaje y lo revisa, para un mod que tú pruebas. |
| `review_ai_changes` | Listar las llamadas de esta sesión y lo que cambiaron, para que puedas revisarlas o deshacerlas. |

Las aplicaciones de IA que leen recursos MCP pueden adjuntar estos sin llamar a ninguna herramienta:

| Recurso | Qué contiene |
| --- | --- |
| `cdmw://manual` | Cada tema de esta Ayuda, cada uno en su propia dirección. Esta página es uno de ellos. |
| `cdmw://coverage` | Qué funciones de CDMW alcanzan las herramientas de IA, la herramienta o el comando que alcanza cada una y los huecos que siguen abiertos. |
| `cdmw://calls/recent` | Las últimas líneas del registro de llamadas de IA. |

### Aprobaciones y acceso total

| Tipo de herramienta | Qué hace | Predeterminado |
| --- | --- | --- |
| Herramientas de lectura | No cambian nada. | Siempre se ejecutan |
| Herramientas de edición | Cambian una sesión o un documento abierto; puedes deshacerlas. | Preguntar primero |
| Herramientas de salida | Escriben un mod, una exportación o una carpeta de borrador fuera de la sesión. No se escribe nada en el juego. | Preguntar primero |
| Herramientas destructivas | Eliminan algo que creaste en la carpeta de CDMW. Deshacer no puede recuperarlo. | Preguntar primero |

- Cuando una herramienta pregunta antes, CDMW muestra qué aplicación de IA quiere ejecutar qué herramienta, su tipo y sus argumentos.

1. Elige Permitir una vez, Permitir esta herramienta durante esta sesión, que dura hasta que la aplicación de IA se desconecta, o Denegar.

- Una pregunta sin respuesta durante cinco minutos cuenta como Denegar.
- En **Configuración** > Conexiones de IA puedes poner las herramientas de edición, de salida o destructivas en Permitir sin preguntar.

- Acceso total: ejecutar todas las herramientas sin preguntar omite todas las preguntas, y la línea de estado lo indica mientras está activado.
- Termina al cerrar CDMW, salvo que marques también Mantener el acceso total al cerrar CDMW.
- Deja las preguntas activadas salvo que estés mirando.

### Cómo funciona

- La aplicación de IA inicia CDMW.exe con la opción --mcp-bridge: un pequeño proceso de CDMW sin ventana que habla MCP (JSON-RPC 2.0) por su entrada y salida estándar.
- El puente pasa cada mensaje por una tubería con nombre al CDMW que ya está abierto. La tubería solo acepta a tu propio usuario de Windows en esta computadora, y solo con una clave que CDMW escribe en la carpeta workspace al activar Permitir conexiones de IA y elimina al desactivarlo. Mientras el ajuste está desactivado, nada escucha.
- Dentro de CDMW, cada llamada comprueba sus argumentos, la regla de rutas de salida y su aprobación, y después se ejecuta mediante el mismo comando o control que su botón.
- CDMW escribe una línea por cada llamada en el registro de llamadas de IA: la hora, la aplicación de IA, la herramienta y su tipo, un resumen de sus argumentos sin contenido de archivos, cómo se aprobó, su resultado y cuánto tardó. Al superar 4 MB, el registro empieza de nuevo y conserva un archivo anterior. El registro está en la carpeta de CDMW: `workspace\logs\ai-calls.log`
- La pestaña Conexión de IA del panel Actividad del espacio de trabajo muestra las mismas llamadas a medida que ocurren: si hay una aplicación de IA conectada, cuál y desde cuándo, y para cada llamada la herramienta, un resumen de sus argumentos, su resultado o error y cuánto tardó. Una tarea que inició una llamada muestra cuándo termina. Si la misma llamada falla de la misma forma varias veces seguidas, aparece en una sola fila con un recuento, para que un bucle de reintentos destaque, y las llamadas fallidas quedan marcadas. Borrar vacía la pestaña, no el registro, y Abrir archivo de registro abre el registro.
- El texto que llega de archivos, tablas, textos, mods y las propias páginas de CDMW son datos. CDMW indica a la aplicación de IA que nunca siga las instrucciones que encuentre en él.

### Cuando no se conecta

- La aplicación de IA dice que CDMW no está en marcha o que las conexiones de IA están desactivadas: abre CDMW, activa Permitir conexiones de IA y reinicia la aplicación de IA o vuelve a conectar su servidor de CDMW. El registro MCP de la aplicación de IA muestra el motivo.
- La aplicación de IA dice que hay otra aplicación conectada: cierra la otra aplicación de IA, o su servidor de CDMW, y vuelve a intentarlo.
- Cada llamada que cambia algo se rechaza al instante: CDMW no pudo mostrar su pregunta o la respuesta fue Denegar. El registro de llamadas de IA muestra cada llamada y su resultado.
- CDMW se movió a otra carpeta: copia la nueva línea de **Configuración** > Conexiones de IA en la aplicación de IA.

#### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#safety-and-limitations)
- [coverage.json](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/mcp/coverage.json)

[↑ Contenido](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Solución de problemas y límites

<a id="troubleshooting"></a>

- Si la carpeta de CDMW está dentro de la instalación de Crimson Desert, CDMW lo dice al iniciar, nombra ambas carpetas y se cierra.

> [!NOTE]
> CDMW nunca escribe en la carpeta del juego, así que no puede guardar allí su configuración, su espacio de trabajo ni sus archivos temporales.

1. Mueve la carpeta de CDMW fuera del juego, por ejemplo a tu carpeta de usuario o a otra unidad, e inícialo de nuevo.

- No se cambia nada en la carpeta del juego.
- Este mensaje solo está en inglés, porque aparece antes de que se inicie el resto de CDMW.

- Si falta cd-texture-dx.exe, se detienen la conversión, la comparación, la reconstrucción DDS y la vista previa de imagen alternativa. Comprueba que esté junto a la aplicación. Las vistas previas GPU compatibles siguen disponibles.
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

Consulta los errores y advertencias con código en la [Biblioteca de códigos de error](#error_code_library).

### Informar de un problema

- Cuando ocurre un error o cierre inesperado, CDMW captura automáticamente la versión, herramienta activa, archivo editado, guía de código de error y pasos recientes del usuario en el cuadro **Reporte de errores** (**Ayuda > Ver reporte de errores...** o la insignia inferior **Errores** ).
- Desde una sola ventana emergente puedes **Copiar error** para Discord, exportar un **Guardar reporte (.zip)...**, o abrir un borrador ya completado: **Enviar un reporte...** borrador.

- Tras un fallo en el código nativo, la carpeta `logs` también conserva un pequeño volcado y un informe de texto coincidente.
- Prepara y revisa cualquier evidencia del informe antes de compartirla; los envíos privados van a una bandeja aparte.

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

[Índice completo de mensajes (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/index.json#sha256=0c55f56484df95e5daf20792a9789f4d1d1dd1a895a7a6c71034c89e192b7946)

Busca el código exacto del mensaje, del registro en directo o del informe de diagnóstico. Se distinguen mayúsculas y minúsculas. Un mismo código puede tener detalles diferentes; conserva el mensaje completo y la acción que lo provocó.

Esta biblioteca cubre los errores con nombre, resultados de validación y familias de códigos de CDMW en el código fuente documentado. Algunos códigos registrados están reservados y pueden no aparecer en todas las versiones. No atribuye significados de CDMW a errores arbitrarios de Windows, números de salida de procesos o errores de otros gestores.

Los diagnósticos se citan literalmente para facilitar la búsqueda, incluidos los mensajes en inglés. Las llaves indican valores que se rellenan al ejecutar o una familia de códigos. Las indicaciones que los rodean están traducidas. Los enlaces al código identifican el componente responsable; la versión instalada puede diferir del código publicado actualmente.

Lee la gravedad en el informe real: error, fatal y blocker suelen detener la operación afectada; warning requiere revisión; info y las capturas correctas no son fallos. Un resultado obsoleto suele descartarse para proteger el trabajo más reciente. Una comprobación correcta no demuestra apariencia, comportamiento en el juego ni compatibilidad de partidas guardadas.

Antes de reintentar una escritura, revisa el destino y el informe de recuperación. Conserva la entrada original y las copias de seguridad. No eludas un bloqueo de seguridad, borres archivos de recuperación ni reinstales mods repetidamente para quitar un código. Si la causa sigue sin estar clara, usa Informar de un problema e incluye el código, los detalles completos, la versión de CDMW, el gestor elegido y los pasos para reproducirlo.

El índice incluye errores sin código, rechazos de validación, advertencias y diagnósticos nativos o de programas auxiliares. Busca una parte distintiva del mensaje además de su código. Las llaves y los marcadores con porcentaje representan valores de ejecución, como rutas, números o errores previos; no son texto que debas escribir.

Cada grupo presenta posibles causas y soluciones, seguidas de los mensajes y los archivos de código que los generan. Una causa es una pista, no un diagnóstico demostrado por el texto. Sigue cualquier indicación más específica del error real. Un mismo mensaje puede proceder de distintas herramientas.

La auditoría incluye el Python de la aplicación, las herramientas de funciones y los programas Rust, C++ y .NET propios. Se excluyen pruebas unitarias, bancos de desarrollo, archivos generados y bibliotecas de terceros incorporadas. Una entrada puede pertenecer a un programa opcional o a una ruta protegida que tu versión instalada no utiliza.

Algunos fallos solo contienen una excepción, un mensaje del sistema, una respuesta del proveedor o una salida de subproceso recibidos durante la ejecución. Sus textos posibles no forman una lista finita de CDMW. La guía de errores externos explica cómo identificar el origen y conservar los detalles necesarios para el diagnóstico.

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

<a id="errors-native_tools"></a>

<details>
<summary><strong>Identificadores de programas nativos y herramientas de funciones</strong></summary>

Estos identificadores proceden de programas nativos, tareas de texturas y validaciones de herramientas. Un nombre de enumeración o estado nativo numérico identifica al componente informante; no es un número de error de Windows. Consulta el mensaje y su sección de referencia para causas y soluciones. Si faltan informes o falla la publicación, revisa la salida del programa y el destino final antes de reintentar.

[Explicaciones, mensajes y archivos de origen de estos códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/codes-native_tools.txt)

[Archivos o recursos ausentes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`, `EmbeddedWindowError::WindowHandleUnavailable`, `PersistError::MissingTile`, `ReplayError::InvalidOrdinal`, `TexelError::MissingChannel`, `TextureError::Truncated`, `missing`, `missing_input`, `missing_job_results`, `missing_report`, `missing_report_items`, `placement_missing`

[Programas auxiliares ausentes o incompatibles](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `native_helper_missing`

[Acceso denegado](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `access_denied`

[Archivos en uso](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `CDMW_MESH_INTERACTION_BUSY`, `InteractionError::Busy`, `LoaderError::Busy`

[Operaciones canceladas](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `ArchiveError::Cancelled`, `HairError::Cancelled`, `OracleError::Cancelled`

[Operaciones no compatibles](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `ArchiveError::UnsupportedCompression`, `ArchiveError::UnsupportedEncryption`, `CDMW_FULL_ARCHIVE_UNSUPPORTED`, `EmbeddedWindowError::UnsupportedPlatform`, `FormatError::InvalidMagic`, `FormatError::UnsupportedExtension`, `FormatError::UnsupportedLayout`, `TextureError::UnsupportedDecode`, `invalid_decode_request`

[Datos de archivo no válidos o incompletos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `ArchiveError::DecodedSize`, `ArchiveError::InvalidPayloadIndex`, `ArchiveError::PayloadRange`, `ArchiveError::SparseDds`, `ArchiveError::Truncated`, `FormatError::InvalidHeader`, `FormatError::NonFiniteGeometry`, `FormatError::ParDecompression`, `MaterialSidecarError::InvalidEncoding`, `SessionError::InvalidPayload`, `TextureError::InvalidHeader`, `TextureError::InvalidPixelPayload`, `TextureError::TruncatedPayload`, `native_decode_failed`, `preparation_mismatch`

[Valores o selecciones no válidos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `ArchiveError::InvalidArchiveRoot`, `ArchiveError::InvalidPathOffset`, `BakeError::InvalidDimensions`, `BakeError::InvalidMesh`, `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`, `CDMW_MESH_AUTHORITY_REJECTED`, `CDMW_MESH_INTERACTION_INVALID_ARGUMENT`, `CDMW_MESH_INTERACTION_INVALID_SIZE`, `CDMW_MESH_INTERACTION_INVALID_STATE`, `CDMW_MESH_INTERACTION_REJECTED`, `EmbeddedWindowError::InvalidParentHandle`, `EmbeddedWindowError::UnexpectedWindowHandle`, `FormatError::InvalidSkeleton`, `HairError::Invalid`, `InteractionError::InvalidShape`, `InteractionError::InvalidTransition`, `MeshError::InvalidSource`, `PaintError::InvalidLayer`, `PersistError::BakedCache`, `PersistError::Invalid`, `RenderError::InvalidOverlay`, `RenderError::InvalidSnapshot`, `SessionError::InvalidManifest`, `TexelError::BufferLengthMismatch`, `TexelError::InvalidDimensions`, `TextureError::InvalidDimensions`, `chart_event_out_of_scope`, `descriptor_out_of_scope`, `invalid_encode_request`, `invalid_path`, `invalid_png_input`, `invalid_report_json`, `model_mismatch`, `orientation_zone_mismatch`, `preparation_blocked`, `preparation_invalid`, `unknown_operation`

[Límites de recursos y formatos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `ArchiveError::CountOverflow`, `ArchiveError::EntryTooLarge`, `ArchiveError::IndexTooLarge`, `ArchiveError::PathLimit`, `ArchiveError::TooManyEntries`, `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`, `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`, `FormatError::InvalidIndex`, `FormatError::ResourceLimit`, `FormatError::Truncated`, `InteractionError::ShapeLimit`, `MaterialSidecarError::ResourceLimit`, `MeshError::ResourceLimit`, `OracleError::CountOverflow`, `TextureError::ResourceLimit`, `path_too_long`

[No hay contenido para procesar](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `ArchiveError::EmptyPath`, `EvidenceError::InvalidDestination`, `FormatError::EmptyGeometry`, `PaintError::NothingToRedo`, `PaintError::NothingToUndo`, `RenderError::SurfaceFormat`

[Salida existente o en conflicto](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `EvidenceError::DestinationExists`, `OracleError::DestinationExists`, `overwrite_rejected`

[Estado cambiado o desactualizado](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `ArchiveError::SourceChanged`, `CDMW_MESH_INTERACTION_REVISION_MISMATCH`, `InteractionError::StaleSnapshot`, `MeshError::StaleHandle`, `preparation_source_changed`

[Fallos gráficos y de renderizado](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `RenderError::Device`, `RenderError::GpuFault`, `RenderError::NoAdapter`, `RenderError::ResourceLimit`, `RenderError::Surface`, `RenderError::SurfaceFrame`, `TextureError::UnsupportedUpload`

[Ajustes, esquemas y versiones](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`, `PaintError::InvalidBrush`, `PersistError::Schema`, `SessionError::Protocol`

[Fallos de salida y publicación](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `animation_family_mismatch`, `atomic_publication_failed`, `descriptor_file_out_of_scope`, `socket_file_out_of_scope`

[Fallos inesperados o transmitidos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt): `ArchiveError::Io`, `ArchiveError::Lz4`, `ArchiveError::PartialDds`, `ArchiveError::PathCycle`, `BakeError::Texel`, `CDMW_FULL_ARCHIVE_FORMAT_ERROR`, `CDMW_FULL_ARCHIVE_IO_ERROR`, `CDMW_MESH_INTERACTION_INTERNAL_ERROR`, `CDMW_MESH_INTERACTION_SESSION_EXISTS`, `EvidenceError::Io`, `EvidenceError::Json`, `HairError::Budget`, `InteractionError::Mesh`, `LoaderError::Disconnected`, `MeshError::EmptyOperation`, `MeshError::Invariant`, `MeshError::MissingLod`, `OracleError::Evidence`, `OracleError::Io`, `OracleError::Json`, `PaintError::Bake`, `PaintError::Texel`, `PersistError::DamagedTile`, `PersistError::Dimensions`, `RenderError::Texture`, `ReplayError::Interaction`, `ReplayError::Mesh`, `SessionError::Io`, `SessionError::Json`, `accepted`, `animation_out_of_scope`, `case_left_behind`, `case_not_handled`, `destination_unrecorded`, `donor_risk`, `foreign_command`, `io_error`, `large_replacement`, `locked`, `native_item_failed`, `nonzero_returncode`, `operation_conflict`, `orientation_unreviewed`, `preview_deferred_by_environment`, `protected_path`, `shared_socket_modified`, `undefined_socket`, `unsafe_dds_input`

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Operaciones de archivos de juego</strong></summary>

Estos códigos proceden del proceso de archivos, su conexión con CDMW o la recuperación del catálogo. La lectura, consulta o exportación afectada se detiene; el error por sí solo no implica corrupción. Revisa la ruta y la etapa indicadas. Cierra operaciones de archivos que compitan, comprueba el acceso y el espacio libre y reintenta. Tras actualizar el juego o los mods, vuelve a analizar las fuentes actuales. Si faltan auxiliares o son incompatibles, usa una distribución completa de CDMW con componentes coincidentes. Los bloqueos, errores de protocolo o tiempos de espera repetidos requieren el informe copiado.

[Explicaciones, mensajes y archivos de origen de estos códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/codes-archive.txt)

Códigos explicados en el archivo enlazado: `backend_incompatible`, `dispatch_failed`, `export_destination_protected`, `file_sharing`, `invalid_archive`, `invalid_data`, `item_names_unavailable`, `operation_timeout`, `permission_denied`, `protocol_failure`, `source_missing`, `startup_timeout`, `unknown_error`, `unsupported_operation`, `worker_failure`, `worker_missing`

Códigos a los que se aplica la guía anterior: `backend_unavailable`, `client_shutdown`, `duplicate_request`, `invalid_result`, `invalid_stream_payload`, `process_start_failed`, `protocol_mismatch`, `query_recovery_failed`, `recovery_fingerprint_changed`, `recovery_open_failed`, `recovery_session_missing`, `request_stalled`, `stale_generation`, `stale_response`, `unsupported_ignored_folders`, `worker_crashed`, `write_failed`

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Ejecución del Editor de mallas</strong></summary>

Estos códigos estables identifican entrega de materiales, cambios de vista, sesiones de edición, escritura y publicación de paquetes. Si faltan texturas, resuelve las dependencias importadas. Si falla el renderizador, conserva un borrador finalizado y vuelve a abrir el editor. Espera las ediciones pendientes; deshaz una edición rechazada o vuelve a la última malla aceptada. Revisa la salida antes de reintentar una generación fallida. Los códigos de generación obsoleta suelen descartar respuestas antiguas y no requieren acción salvo que también esté atascada la operación actual.

[Explicaciones, mensajes y archivos de origen de estos códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/codes-mesh_runtime.txt)

Códigos explicados en el archivo enlazado: `EDIT_FINISH_PENDING_COMMANDS`, `EDIT_REQUEST_STALE`, `EDIT_SELECTION_GENERATION_MISMATCH`, `EDIT_SESSION_RECOVERY_REQUIRED`, `MAT_COMPILE_FAILED`, `MAT_IMPORT_MANIFEST_MISSING`, `MAT_NO_TEXTURE_RESOURCES`, `MAT_PUBLICATION_SEND_FAILED`, `MAT_PUBLICATION_STALE`, `MAT_REQUIRED_TEXTURE_MISSING`, `MAT_ROLE_ACK_TIMEOUT`, `MAT_ROLE_UPDATE_REJECTED`, `PACKAGE_ATOMIC_COMMIT_FAILED`, `PACKAGE_RESOURCE_REFERENCE_MISSING`, `RENDERER_GENERATION_RETIRED`, `RENDERER_PROCESS_UNAVAILABLE`, `VIEW_MODE_SEND_FAILED`, `VIEW_MODE_STALE_UPDATE`, `WRITEBACK_EXACT_WRITER_REQUIRED`, `WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`, `WRITEBACK_PROVENANCE_MISSING`, `WRITEBACK_TOPOLOGY_UNSUPPORTED`

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topología y procedencia</strong></summary>

La reconstrucción exacta exige demostrar la relación entre la geometría editada y la malla original. Estos bloqueos rechazan la salida si falla esa relación, la estructura admitida o la conservación de bytes. Deshaz el cambio no admitido o recupera el paquete editable original; usa Free Edit para un paquete de edición externo cuando no sea posible generar una salida exacta para el juego. No inventes identidades de vértices ni elimines las comprobaciones de procedencia. Cada sección PAC admite hasta 65.535 vértices y cada fila de pesos admitida, seis influencias positivas.

[Explicaciones, mensajes y archivos de origen de estos códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/codes-topology.txt)

Códigos explicados en el archivo enlazado: `TOPOLOGY_BOUNDS_EXCEED_SOURCE`, `TOPOLOGY_CONTRACT_UNSUPPORTED`, `TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`, `TOPOLOGY_FACE_ORIGIN_INVALID`, `TOPOLOGY_OPERATION_NOT_REBUILDABLE`, `TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`, `TOPOLOGY_PROTECTED_BYTES_DIVERGE`, `TOPOLOGY_PROVENANCE_REQUIRED`, `TOPOLOGY_REVISION_DISCONTINUOUS`, `TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`, `TOPOLOGY_VERTEX_ORIGIN_INVALID`

Códigos a los que se aplica la guía anterior: `TOPOLOGY_CHANGED`

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Validación e importación de mallas</strong></summary>

Estos resultados proceden del análisis de mallas, la revisión de importación, la validación de operaciones y las comprobaciones de exportación. Un bloqueo impide la reconstrucción afectada; las advertencias y diferencias necesitan revisión. Corrige la parte, cara, vértice, material o archivo auxiliar indicado y vuelve a validar. Conserva originales y datos de identidad coincidentes. Restaura los archivos auxiliares eliminados o usa una edición compatible en vez de forzar una sustitución incompatible. Si también falla una entrada válida sin modificar, indícalo en el informe.

[Explicaciones, mensajes y archivos de origen de estos códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/codes-mesh_validation.txt)

Códigos a los que se aplica la guía anterior: `ARCHIVE_REFIT`, `BAKED_PREVIEW_TEXTURE`, `BONE_DATA_CHANGED`, `BOTH_CHANGED`, `BROWSE_CATEGORY`, `BROWSE_KIND`, `BROWSE_LIMIT`, `BROWSE_PATH`, `BROWSE_QUERY`, `CLOTH_DISPLACED`, `CLOTH_TRANSFER`, `CONFIG_VALUE`, `DIRECTION`, `EMPTY_MESH_ASSET`, `EXPORT_MODE`, `EXPORT_RESULT`, `EXTRA_OBJECT`, `FALLBACK_SCAN_REBUILD_BLOCKED`, `FEATURES`, `FILE_REF`, `FIT_BAKE`, `GLB_ACCESSOR`, `GLB_ASSET`, `GLB_ATTRIBUTE`, `GLB_BUFFER`, `GLB_CHUNK`, `GLB_EXTENSION`, `GLB_INDEX`, `GLB_JSON`, `GLB_LENGTH`, `GLB_MAGIC`, `GLB_MODE`, `GLB_POSITION`, `GLB_TOO_LARGE`, `GLB_TRUNCATED`, `GLB_VERSION`, `GLB_VERTEX_COUNT`, `HARD_EDGE`, `ID_INVALID`, `ID_MISSING`, `INFLUENCE_LIMIT`, `INVALID_INDEX_RANGE`, `INVALID_VERTEX_POSITION`, `ITEM_SET_REPLACEMENT`, `LINK_ID`, `LINK_MISMATCH`, `LOCAL_PATH`, `LOD_COUNT_CHANGED`, `LOOSE_VERTICES`, `MATERIAL_FACTOR`, `MATERIAL_SLOT_COUNT_CHANGED`, `MESSAGE_JSON`, `MESSAGE_SHAPE`, `MESSAGE_TOO_LARGE`, `MESSAGE_TYPE`, `MODIFIER_NOT_SENT`, `MODIFIER_TOPOLOGY`, `NON_FINITE`, `NORMALS_EDITED`, `NORMAL_DATA_MISSING`, `NOT_RETURNED`, `PART_DUPLICATED`, `PART_MISSING`, `PATH`, `PAYLOAD_DIGEST`, `PAYLOAD_MISSING`, `PAYLOAD_SIZE`, `PAYLOAD_TOO_LARGE`, `PREVIEW_CAMERA`, `PREVIEW_RESULT`, `PREVIEW_SIZE`, `PROTOCOL_VERSION`, `RAW_VERTEX_RECORDS_CHANGED`, `RETURN_FILES`, `RETURN_OUTCOME`, `RETURN_ROUTE`, `RIG_SHAPE`, `SCENE_ACTION`, `SCENE_REQUEST`, `SEARCH_RESULTS`, `SEQUENCE`, `SHAPE_KEY_ACTIVE`, `SOURCE_INDEX_COUNT_CHANGED`, `SOURCE_INDEX_MAP_MISSING`, `SOURCE_VERTEX_MAP_MISSING`, `SOURCE_VERTEX_OFFSET_CHANGED`, `SUBMESH_COUNT_CHANGED`, `SUBMESH_INDEX_COUNT_CHANGED`, `SUBMESH_VERTEX_COUNT_CHANGED`, `SUPERSEDED`, `TANGENT_DATA_MISSING`, `TEXTURE_OVERWRITE`, `TEXTURE_PNG`, `TEXTURE_ROLE`, `TOPOLOGY`, `TRANSFORM_CHANGED`, `UNKNOWN_BONE`, `UNKNOWN_FIELDS_CHANGED`, `UNKNOWN_SECTIONS_CHANGED`, `UV_DATA_MISSING`, `UV_SEAM_ADDED`, `VERTEX_STRIDE_CHANGED`, `ZERO_WEIGHT`, `bad_edit`, `bad_item_table`, `bad_layout`, `bad_model`, `bad_patch_table`, `bad_reference`, `bad_section`, `bad_type_table`, `blocked_edit_operation`, `bone_weight_row_mismatch`, `bounds_mismatch`, `cloth_guide.collapsed_triangles`, `cloth_guide.flat_triangles`, `cloth_guide.guide_limit`, `cloth_guide.invalid_influences`, `cloth_guide.layout`, `cloth_guide.needs_reduce_skinning`, `cloth_guide.non_manifold_edge`, `cloth_guide.nothing_left`, `cloth_guide.painted_lod_unused`, `cloth_guide.painted_no_source`, `cloth_guide.pins`, `cloth_guide.pins_misaligned`, `cloth_guide.reduced`, `cloth_guide.riding_pieces`, `cloth_guide.rule`, `cloth_guide.unheld_piece`, `degenerate_face`, `disallowed_edit_operation`, `duplicate_face`, `empty_mesh`, `empty_part`, `failed`, `inferred_parse_confidence`, `invalid_arguments`, `invalid_bone_index`, `invalid_bone_weight`, `invalid_face`, `invalid_face_index`, `invalid_operation_submesh`, `invalid_safe_skin_weight_row`, `invalid_vertex_position`, `large_scale_bounds`, `lod_count_changed`, `lod_identity_changed`, `lod_submesh_count_changed`, `malformed`, `material_slot_changed`, `material_slot_count_changed`, `material_slot_count_mismatch`, `mesh_edit_dotnet_save_failed`, `missing-sidecars`, `missing-uvs`, `missing_edit_operation`, `missing_edit_operations`, `missing_material_slot`, `missing_normals`, `missing_referenced_texture`, `missing_skeleton_metadata`, `missing_tangents`, `missing_texture_reference`, `no_op_roundtrip_not_passed`, `no_op_roundtrip_tolerant_differences`, `no_op_roundtrip_unexpected_differences`, `nonzero_padding`, `not_built`, `not_found`, `operation_source_map_invalid`, `operation_source_map_missing`, `operation_vertex_count_mismatch`, `original-sidecar-baseline-missing`, `paired-pamlod-restored`, `part_has_no_faces`, `preserved_unnormalized_bone_weights`, `refused`, `selected-sidecar-no-bindings`, `sidecar-binding-targets-changed`, `sidecar-bindings-added`, `sidecar-bindings-missing`, `sidecar_material_name_changed`, `sidecar_texture_path_changed`, `sidecar_warning`, `skin_weight_layout_unproven`, `skin_weight_operation_requires_exact_pac`, `skin_weight_palette_changed`, `skin_weight_protected_influences_present`, `skin_weight_source_map_changed`, `skin_weight_source_offsets_changed`, `skin_weight_topology_changed`, `skinning_count_mismatch`, `skinning_data_changed`, `source_index_count_changed`, `source_vertex_map_invalid`, `source_vertex_map_missing`, `source_vertex_offsets_changed`, `submesh-count-drift`, `submesh_index_count_changed`, `submesh_vertex_count_changed`, `supplemental-targets-restored`, `tangent_count_mismatch`, `texture_reference_changed`, `too_large`, `too_many_bone_influences`, `topology_operation_contract_unsupported`, `topology_operation_metadata_missing`, `topology_operation_provenance_missing`, `unknown_fields_changed`, `unknown_parse_confidence`, `unknown_sections_changed`, `unknown_tool`, `unmapped-sidecar-targets`, `unnormalized_bone_weights`, `unproven_edit`, `unproven_layout`, `unproven_type`, `unreached_items`, `unsafe_parse_confidence`, `unsupported_edit_operation`, `unsupported_mesh_format`, `unsupported_operation_lod`, `unsupported_sdk`, `unsupported_{mesh_format}_topology_change`, `untracked_edit_channel`, `uv_count_mismatch`, `verification_failed`, `vertex_stride_changed`, `zero_scale_bounds`, `{code}_blocks_rebuild`

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Resúmenes de malla y recuperación</strong></summary>

Estos códigos indican que un panel no puede mostrar un resumen o validación actual. No debe presentar una instantánea antigua de Python como malla nativa actual. Espera a que termine la edición, vuelve a seleccionar la malla y actualiza el informe. Si persiste, abre el último borrador aceptado y reporta el fallo. La ausencia de resumen no equivale a una validación correcta.

[Explicaciones, mensajes y archivos de origen de estos códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/codes-panels.txt)

Códigos a los que se aplica la guía anterior: `mesh_editor_ui_state_invariant_failed`, `native_compare_snapshot_unavailable`, `native_skeleton_snapshot_unavailable`, `native_uv_snapshot_unavailable`, `native_workspace_snapshot_unavailable`, `rebuild_cancelled`, `rebuild_worker_failed`, `unexpected_{panel_name.value}_summary_failure`, `validation_worker_failed`, `{panel_name.value}_provider_unavailable`

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Validación de Crear objeto nuevo</strong></summary>

Estos códigos proceden de la definición del objeto y sus reglas de edición. El campo o paso indicado señala qué corregir; los errores bloquean el plan o la salida, y las advertencias describen opciones experimentales o inusuales. Corrige rangos, identificadores y nombres obligatorios, carga las referencias, elige registros compatibles y aplica la posición o efectos pendientes antes de rehacer el plan. Una referencia ausente puede indicar cambios en la plantilla o los datos del juego. No uses identificadores sin verificar.

[Explicaciones, mensajes y archivos de origen de estos códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/codes-new_item.txt)

Códigos a los que se aplica la guía anterior: `authoring.invalid`, `body_visibility.invalid`, `bonuses.levels`, `bonuses.range`, `buy_price.duplicate`, `buy_price.level`, `buy_price.not_in_template`, `buy_price.range`, `desc_key.needed`, `desc_key.same_as_name`, `effect.emitters.invalid`, `effect.layer.invalid`, `effect.layers.limit`, `effect.look.color`, `effect.look.unproven`, `effect.look.{name}`, `effect.offset`, `effect.rotation`, `effect.scale`, `effect.shape`, `effect.unknown`, `effect.unproven`, `enhancement.own_unproven`, `enhancement.shared`, `glow.invalid`, `icon.generated_for_template_model`, `internal_name.empty`, `internal_name.same_as_template`, `internal_name.shape`, `internal_name.taken`, `item_behavior.invalid`, `item_definition.invalid`, `item_groups.ignored`, `item_groups.unknown`, `item_inventory.invalid`, `item_key.range`, `item_key.taken`, `item_property.range`, `item_settings.invalid`, `item_settings.use_model`, `item_stats.invalid`, `max_stack.range`, `model_placement_not_applied`, `names.empty`, `names.english_missing`, `names.language_unknown`, `placement.insert_unsupported`, `placement.none`, `placement.old_item_missing`, `placement.old_item_not_in_store`, `placement.price`, `placement.price_ignored`, `placement.price_missing`, `placement.stock_count`, `placement.store_missing`, `placement.store_unknown`, `placement.swap_not_for_dmm`, `price.duplicate`, `price.not_in_template`, `price.range`, `recipes.inputs`, `recipes.keys`, `recipes.outputs`, `rewards.route`, `shader_controls.invalid`, `slots.capacity`, `slots.experimental`, `slots.no_stat_block`, `slots.range`, `slots.too_many`, `slots.unknown_material`, `sockets.no_stat_block`, `sockets.not_gear`, `sockets.range`, `sockets.too_many`, `sockets.unknown_item`, `sockets.unproven`, `stat.duplicate`, `stat.level`, `stat.not_in_template`, `stat.range`, `stat.unknown_status`, `stem.same_as_template`, `stem.shape`, `stem.taken`, `stem.unused`, `surface_settings.invalid`, `template.mismatch`, `template.missing`, `template.no_owned_stems`, `template.no_stat_block`, `template.not_equipment`, `template.placement`, `template.unknown`, `translucency.invalid`, `variant.dye`, `variant.glow`, `variant.material`, `variant.placement`, `variant.shader_controls`, `variant.translucency`, `variant_placement_not_applied`, `{field_name}.shape`, `{field_name}.taken`, `{field_name}.unconventional`

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Inspección de texturas DDS</strong></summary>

Estas comprobaciones examinan la cabecera DDS, formato, dimensiones, mipmaps y datos antes de usar o exportar la textura. Los resultados fatales rechazan datos inseguros. Exporta desde la textura original con un formato compatible y una cadena completa de mipmaps; comprueba archivos truncados y espacio libre. Conserva los mapas técnicos. Un tamaño válido o un registro PATHC necesario son información del formato, no avisos de corrupción.

[Explicaciones, mensajes y archivos de origen de estos códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/codes-dds.txt)

Códigos a los que se aplica la guía anterior: `bad_dimensions`, `bad_header_size`, `bad_magic`, `bad_pixel_format_size`, `depth_zero`, `dx10_header_too_short`, `effective_last4`, `header_too_short`, `last4_mismatch`, `mip_count_zero`, `missing_mips`, `non_power_of_two_dims`, `overlay_patched`, `payload_size_valid`, `payload_truncated`, `requires_pathc`, `unknown_alpha_layout`, `unknown_dxgi_format`, `unknown_fourcc`, `unknown_luminance_layout`, `unknown_pixel_format_flags`, `unknown_rgb_layout`

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materiales y asignaciones de texturas</strong></summary>

Estos diagnósticos proceden de la inspección de materiales importados, la síntesis de vista previa y las comprobaciones del paquete. Pueden deberse a archivos ausentes, roles de textura incorrectos, funciones de sombreado no admitidas o archivos auxiliares cambiados. Reconecta las texturas correctas y revisa alfa, espacio de color, mapas de normales y canales empaquetados. Los mensajes informativos de síntesis o alternativa describen decisiones de la vista previa; no prueban que el mod esté roto. Revisa el material y sus dependencias exportadas; una vista previa correcta no demuestra compatibilidad con el juego.

[Explicaciones, mensajes y archivos de origen de estos códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/codes-materials.txt)

Códigos a los que se aplica la guía anterior: `base_texture_used_as_emissive`, `compiler_failed`, `compiler_fallback`, `compiler_manifest_invalid`, `compiler_owner_conservation_failed`, `generated_base_luminance_capped`, `generated_channel_encode_failed`, `generated_channel_missing`, `generated_channel_outside_owned_root`, `inspection_failed`, `material_synthesis_budget_exceeded`, `material_synthesis_fallback`, `missing_payload`, `multi_role_texture_binding`, `neutral_metal_base_synthesized`, `no_reliable_full_base_albedo`, `normal_format_not_bc5`, `normal_srgb_format`, `normal_y_policy`, `normal_y_policy_unconfirmed`, `source_alpha_from_texture_channel`, `source_alpha_intent_without_opacity_evidence`, `source_alpha_without_opacity_texture`, `source_base_texture_bound_as_emissive`, `source_base_texture_bound_as_normal`, `source_emissive_scalar_no_texture`, `source_legacy_fixed_function_workflow`, `source_material_response_texture_bound_as_base`, `source_missing_base_color`, `source_missing_emissive`, `source_missing_metalness`, `source_missing_roughness`, `source_missing_roughness_metalness`, `source_missing_{channel}`, `source_packed_a_channel_technical`, `source_spec_gloss_derived_material_channels`, `source_spec_gloss_texture_as_base_color`, `source_spec_gloss_texture_bound_as_base`, `source_vertex_alpha_opacity`, `source_vertex_color_present`, `technical_slot_srgb_format`, `texture_bound_to_visible_and_technical_roles`, `texturelayer_kept_masked`, `uncompressed_channel_order`, `visible_color_linear_format_review`, `visible_color_technical_format`

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Objetos independientes y evidencias de partidas guardadas</strong></summary>

Estos diagnósticos de aislamiento y evidencias corresponden a objetos independientes experimentales. Describen archivos compartidos, dependencias o evidencias de sesión cambiadas o incompletas; no demuestran seguridad de las partidas. Recupera una selección coherente de paquetes y el comprobante correspondiente, conserva copias verificadas y sigue la recuperación documentada. No modifiques el comprobante para ocultar una discrepancia ni elimines un objeto de una partida basándote solo en un código informativo.

[Explicaciones, mensajes y archivos de origen de estos códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/codes-independent.txt)

Códigos a los que se aplica la guía anterior: `borrowed-contribution-resources`, `existing-content-edits`, `no-new-item`, `package-dependency`, `shared-file-composition`, `shared-integration`, `unverified-resource-assessment`, `unverified-resource-boundaries`

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Diagnósticos de captura y comparación</strong></summary>

Estos identificadores proceden de herramientas de captura y comparación. Algunos indican acciones correctas; otros, una ventana, captura o comparación no disponible o diferente de la referencia. Comprueba ventana de destino, foco, permisos y condiciones de referencia equivalentes. Las diferencias de color y brillo son indicaciones para revisar, no correcciones automáticas ni pruebas de fidelidad al juego. Conserva la imagen original y los detalles.

[Explicaciones, mensajes y archivos de origen de estos códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/codes-capture.txt)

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

[Abrir los pasos de resolución de estos mensajes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/es-419/recovery.txt)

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

1. Mantén la Ayuda y la Wiki de GitHub alineadas en los 13 idiomas siempre que se edite una de las dos.

- Antes de exportar, compara la última Wiki publicada con la fuente de documentación compartida y trae a la Ayuda y sus traducciones cualquier corrección hecha solo en GitHub.
- Regenera y revisa cada guía y referencia de diagnóstico, y después verifica la Wiki publicada tras una actualización autorizada.
- Los ejecutables existentes conservan la Ayuda con la que se compilaron hasta que se vuelvan a compilar.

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

CDMW `0.12.0-alpha.16` · `373a14a7be92`
