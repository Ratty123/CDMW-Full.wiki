# Editor de malla

[⌂ Inicio](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [☰ Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-419) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Índice de documentación</summary>

- [Abrir y editar una malla](#mesh_editor-1)
- [Piezas](#mesh_editor-2)
- [Importar reemplazos](#mesh_editor-3)
- [Experimentos de materiales](#mesh_editor-4)
- [Parámetros de vértices](#mesh_editor-5)
- [Perfiles de tela creados](#mesh_editor-6)
- [Herramientas de cabello (experimentales)](#mesh_editor-7)
- [Aparejo y pesas](#mesh_editor-8)
- [Deformación y ajuste](#mesh_editor-9)
- [Finalizar edición de malla](#mesh_editor-10)
- [Borradores](#mesh_editor-11)
- [Exportar archivo de malla](#mesh_editor-12)
- [Construir mod](#mesh_editor-13)

</details>

<a id="mesh_editor"></a>

**Editor de malla** abre archivos compatibles o mallas locales en el editor integrado Rust/D3D12. Un asistente faltante o incompatible bloquea la edición y ofrece Reintentar.

<a id="mesh_editor-1"></a>

## Abrir y editar una malla

- elija Abrir en Mesh Editor para un PAC, PAM o PAMLOD compatible. La geometría importada utiliza la ruta Free Edit disponible.
- Usa selección, transformaciones, pinceles, topología, limpieza, normales, UV, capas y Morph & Refit cuando estén habilitados. Cada control deshabilitado explica su limitación.
- Exact Game Asset conserva registros de origen protegidos. Free Edit permite cambios de geometría admitidos para una nueva salida validada.
- Las ediciones y Deshacer/Rehacer permanecen en una sesión aislada hasta que Finish Edit Mesh valide y publique el resultado. Ejecute la validación nuevamente antes de exportar la revisión modificada.

Usa Orbit para navegar sin editar: arrastra con el botón derecho para orbitar, con el central para desplazar y usa la rueda para acercar o alejar. Fit encuadra toda la malla; Frame Selected encuadra la selección. Solid (Textured) requiere materiales resueltos. Solid + Wire, X-Ray, Normals, Bounds y Bones ofrecen vistas de inspección.

<a id="mesh_editor-2"></a>

## Piezas

Ver oculta geometría solo en la vista previa; Mod o incluir controlan su inclusión en la salida. Usa Vista previa de salida para inspeccionar el resultado preparado. Islas de malla trabaja con piezas desconectadas dentro de una parte. Si no se admite la correspondencia de LOD inferiores, se bloquea la exclusión en lugar de adivinar qué triángulos deben desaparecer.

<a id="mesh_editor-3"></a>

## Importar reemplazos

Usa Import Replacement... para una malla de archivo completa o partes seleccionadas. Asigna cada parte importada y elige los materiales originales o los materiales y texturas importados.

Los modelos conservan su tamaño y posición decodificados. Fit to Original es opcional; Reset Placement restaura la colocación importada. Mod controla qué se exporta, independientemente de la visibilidad.

Las mallas de apariencia neutra muestran una advertencia Experimental; las importaciones y la inclusión en el mod están disponibles sin un botón adicional de activación. La posición, la escala o la animación pueden ser incorrectas en el juego. Los modelos importados conservan su colocación; al exportar se invierte la transformación de visualización neutra usando los pesos de deformación transferidos. La geometría no válida y las dependencias ausentes siguen bloqueando la salida.

Output Preview muestra el resultado preparado. Finaliza, valida y usa Build Mod para incluir los archivos complementarios necesarios. Los borradores conservan la geometría, las partes incluidas, los materiales y la colocación.

El reemplazo admite un archivo PAC, PAM o PAMLOD compatible a la vez. Elimina primero los vínculos activos de Morph & Refit; las estructuras incompatibles o dependencias faltantes bloquean Apply.

<a id="mesh_editor-4"></a>

## Experimentos de materiales

Selecciona partes y despliega Brillo, Translucency o Experimentos de sombreado en sus propios apartados del inspectora. Piezas puede seguir plegado mientras editas materiales. Islas de malla empieza plegado dentro de Piezas. Las opciones compatibles dependen del sombreador de origen capturado y de las dependencias de materiales. Apply prepara la edición; Restore y Undo/Redo recuperan ajustes anteriores. Finaliza, valida y utiliza Construir mod para incluir los archivos complementarios de materiales.

Las piezas que comparten un contenedor de material necesitan ajustes iguales. Restaura las anulaciones incompatibles antes de elegir otro experimento. Las vistas previas aproximan los shaders del juego; la refracción, la iluminación y la animación pueden diferir en el juego.

<a id="mesh_editor-5"></a>

## Parámetros de vértices

Abre Datos de malla > Parámetros de vértices y selecciona vértices, aristas, caras o piezas. Inspecciona Posición, Coordenadas UV, Normales y Pesos de deformación, introduce cambios compatibles y elige Aplicar para confirmar el lote como un solo paso de Deshacer. Descartar borra las entradas pendientes.

La edición depende del formato, el LOD, la asignación de origen y la compatibilidad de salida. Los canales no compatibles son de solo lectura; un lote rechazado no cambia ningún vértice. UV1 y los colores de vértice no se pueden editar. Editar pesos requiere una estructura PAC LOD0 Exacta compatible y una paleta ósea resuelta; la herramienta independiente Rig & Weights sigue oculta.

<a id="mesh_editor-6"></a>

## Perfiles de tela creados

Abre Datos de malla > Tela > Perfil de tela creado y elige una variante capturada. Usar perfil en vista previa carga los valores iniciales compatibles; los deslizadores de vista previa no cambian el mod.

En Editar perfil para mod, elige el grupo de asignación compartido y el perfil de origen; luego selecciona los valores brutos que quieres sobrescribir. Aplicar edición de perfil y Restaurar asignación de perfil admiten Deshacer/Rehacer. Finalizar y Construir mod incluyen el perfil clonado, el catálogo y la asignación del archivo complementario; una exportación PAC individual no puede contener estos archivos.

No se deduce la variante activa del juego. Editar perfiles no crea guías de tela ni vínculos óseos, y el movimiento de vista previa no demuestra el comportamiento en el juego.

<a id="mesh_editor-7"></a>

## Herramientas de cabello (experimentales)

Las herramientas de cabello para Kliff, Damiane y Oongka son experimentales. Crear comienza con un cuero cabelludo vacío de referencia; Editar carga un peinado existente. El cabello y el movimiento no se han probado en el juego y podrían no funcionar correctamente.

Draw ofrece Freehand, Straight, Arc y Circle. Usa Stroke smoothing, Bend, Follow scalp y Move reach para controlar la forma. Ctrl permite dibujar temporalmente fuera del cuero cabelludo mientras las colisiones siguen activas.

<a id="mesh_editor-8"></a>

## Aparejo y pesas

Rig & Weights está oculto temporalmente en la barra de herramientas. Su implementación se conserva.

<a id="mesh_editor-9"></a>

## Deformación y ajuste

Para un objeto existente, empieza con Modificar original. Carga o asigna el cuerpo controlador, carga las prendas, selecciona sus piezas y vincúlalas. Inspecciona el ajuste en puños, axilas, cinturones y adornos finos. Reiniciar descarta la vista previa; Hornear la conserva. Refit cambia la geometría, no el esqueleto ni la animación.

Fit to body muestra una vista previa de todas las prendas vinculadas en modo Surface al 100% de intensidad, con una separación mínima del 0.1%. No requiere un deslizador corporal. Reset descarta la vista previa; Bake la conserva.

Los ajustes grandes y los cambios de deslizadores corporales pueden tardar hasta 90 segundos. Revisa puños, axilas, cinturones y adornos finos antes de aplicar Bake; los pliegues complejos aún pueden necesitar ajustes manuales. Deshaz una aplicación incorrecta o vuelve a cargar las mallas originales antes de ajustar de nuevo.

Al ajustar y eliminar partes, una secuencia fiable es ajustar, inspeccionar, Hornear, Finalizar edición de malla y después Start next edit pass. Excluye las partes no deseadas en ese siguiente pase y genera el mod. La topología no admitida sigue sin ser compatible después de reabrir. Las salidas del cuerpo y las prendas conservan sus rutas originales de archivo por separado.

<a id="mesh_editor-10"></a>

## Finalizar edición de malla

> [!IMPORTANT]
> Finish acepta una revisión validada en CDMW. No escribe una carpeta de mod, no instala una superposición ni garantiza que se haya guardado un borrador recuperable. Construir mod puede reutilizar esa validación hasta que otra edición cambie la revisión. Edición libre utiliza su propia ruta de exportación de paquetes.

Resume current edit continúa la sesión aceptada con el origen original como referencia. Start next edit pass reconstruye los datos de juego aceptados como una nueva base. Add to Archive Browser prepara Edited results para la sesión actual de la aplicación; esas entradas no sobreviven al reinicio de CDMW.

<a id="mesh_editor-11"></a>

## Borradores

La recuperación de borradores necesita un proyecto asociado y datos de origen coincidentes. Conserva juntos el descriptor del proyecto, el manifiesto del espacio de trabajo y las generaciones guardadas. Si el origen no coincide, se rechaza la recuperación. Recuperar una generación anterior no demuestra que se hayan recuperado la última edición o el paquete exportado.

<a id="mesh_editor-12"></a>

## Exportar archivo de malla

Para editar en otra aplicación, conserva el GLB, FBX u OBJ exportado junto con sus archivos complementarios de CDMW. El retorno exacto requiere identidades estables de vértices y articulaciones; los modificadores que cambian la topología pueden invalidarlo. En Blender, conserva los atributos _CDMW_VERTEX_ID para GLB o la capa UV CDMW_VERTEX_ID para FBX, exporta las mallas y el esqueleto deseados e incluye todas las influencias de huesos. Sigue la guía de intercambio editable para los ajustes específicos del formato.

<a id="mesh_editor-13"></a>

## Construir mod

Construir mod incluye los archivos complementarios generados necesarios. La exportación de una única malla puede no estar disponible si esos archivos no pueden acompañarla. No se sobrescriben carpetas de salida ni ZIP existentes. Si el resultado es incierto, inspecciona la salida final antes de reintentar con otro destino.

Para verificar una exportación, vuelve a abrir la salida realmente terminada con sus dependencias y compara una edición conocida. Abrir la entrada original del archivo o reanudar el editor activo no vuelve a leer los bytes exportados. La apariencia de la vista previa y la validación del paquete son independientes de las pruebas en el juego.

- Exportar archivo de malla escribe un recurso reconstruido por separado. Build Mod escribe un paquete de administrador gratuito o un paquete de grupo de archivos DMM.
- La instalación como Overlay requiere revisión, confirmación, un juego cerrado y recuperación verificada. Restaurar la última instalación de superposición utiliza el recibo guardado.

Usa Texturas para editar texturas; Apariencia del cabello también ofrece una transferencia dedicada para editar DDS. Usa Crear objeto nuevo para una nueva identidad de equipo y Colocación y animaciones para colocar equipo.

Mesh Editor sigue el idioma seleccionado para la interfaz. Las herramientas disponibles siguen dependiendo del formato de origen, el LOD seleccionado y la ruta de salida.

### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)
