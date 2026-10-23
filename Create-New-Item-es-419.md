# Crear artículo nuevo

[⌂ Inicio](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [☰ Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-419) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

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

**Crear artículo nuevo** crea una identidad de equipo independiente a partir de una plantilla enviada.

1. **Plantilla**busca nombres internos, claves de elementos, tipos de equipos o cualquier nombre de idioma de juego disponible. La tabla muestra nombres en inglés cuando están disponibles.
1. **Identidad**: mantenga las ID asignadas o elija Manual. Se requieren nombres en inglés; las entradas de idioma de elementos que faltan vuelven al inglés.
1. **Modelo y ubicación**: conserva la plantilla o importa glTF, GLB, OBJ, DAE, FBX o ZIP. FBX necesita el convertidor configurado. Revise la ubicación, los materiales, las variantes, los tintes y el ícono.
1. **Estadísticas y precios**compara los valores sin procesar del juego con la plantilla. Las ediciones avanzadas de estadísticas siguen siendo experimentales.
1. **Efectos y ventajas**elige las ventajas del juego por separado de los efectos visuales. Cuatro ventajas es el límite predeterminado; de cinco a ocho requiere modo experimental. Aplique la colocación del efecto por etapas antes de planificar.
1. **Distribución**: revisa las tiendas, las recetas de fabricación, las fuentes de recompensas compatibles y los grupos de objetos. Las vías de distribución guardadas se incluyen en el plan final.
1. **Salida**: Crear plan solo lee datos. Exporta un paquete de mod o revisa y confirma una instalación como superposición. Crear nuevo objeto no instala en los archivos originales del juego.

Se conservan los puntos de anclaje válidos de la plantilla. La transferencia de pesos de armadura requiere una plantilla compatible o un cuerpo donante verificado; desactiva la física de la plantilla y revisa las advertencias de Crear plan. Cada sección de malla está limitada a 65,535 vértices. Los tintes de modelos importados están desactivados de forma predeterminada.

Superposiciones instaladas elimina una instalación de CDMW seleccionada y conserva las demás. Los conflictos en archivos compartidos y las dependencias de recetas pueden impedir la eliminación.

Combinar mods escribe un paquete DMM independiente a partir de carpetas de mods compatibles. Los conflictos bloquean la exportación. Usa el paquete combinado en lugar de sus paquetes de origen.

Comprobar mods tras actualizaciones del juego compara los originales registrados con el juego actual. Revisa los conflictos antes de escribir un paquete DMM actualizado independiente; los mods de origen y los archivos del juego no cambian.

Los efectos son vistas previas aproximadas y no añaden daño elemental. Generar el mod o iniciar el juego correctamente no confirma que se pueda equipar el objeto, ni su apariencia, atributos o comportamiento en una partida guardada.

<a id="new_item_studio-1"></a>

## Plantilla

Empieza con una plantilla de la misma familia de equipo. Conserva su modelo original para una primera prueba, asigna un nombre, elige una vía de tienda compatible y genera un paquete independiente. Así compruebas identidad y distribución antes de añadir geometría importada, materiales o efectos.

<a id="new_item_studio-2"></a>

## Identidad

Usa el nombre y la descripción visibles para lo que verá el jugador. Los identificadores técnicos automáticos evitan colisiones conocidas; manuales es una opción avanzada. Cambiar el nombre de la carpeta del mod cambia los metadatos del paquete, no la identidad del objeto. Al actualizar un paquete independiente existente debes conservar expresamente la identidad del paquete seleccionado.

<a id="new_item_studio-3"></a>

## Modelo y ubicación

Importa el modelo con sus texturas referenciadas. FBX utiliza el ejecutable de Blender configurado. Revisa cada pieza y variante; las armaduras necesitan pesos de deformación compatibles y una plantilla o cuerpo donante admitido. Una sección no puede superar los 65.535 vértices. Que la vista previa funcione no demuestra por sí solo que la exportación sea compatible.

Mover, rotar y Escala seleccionan los manipuladores de la vista previa. Los campos numéricos permiten valores exactos; Escala uniforme mantiene las proporciones al cambiar un eje. Revisa el personaje de referencia, el tamaño y el anclaje desde varios ángulos. Elige Aplicar colocación antes de Construir plan y aplícalo de nuevo tras modificar el modelo importado o su colocación.

La apariencia pertenece a la variante de modelo seleccionada. Revisa por separado sus materiales, texturas, brillo, transparencia e icono. Los tintes de modelos importados empiezan desactivados. La transparencia mezclada y los recortes pintados tienen requisitos de sombreado distintos; las superficies transparentes superpuestas y la transmisión no admitida pueden verse diferentes en el juego. Consulta las advertencias de materiales del plan.

<a id="new_item_studio-4"></a>

## Estadísticas y precios

Compara los valores sin procesar con la plantilla antes de cambiarlos. Los precios y datos de mejora son independientes de la apariencia. Las estadísticas avanzadas, niveles adicionales y bonificaciones son experimentales; que el editor acepte un número no demuestra que el juego lo interprete como esperas.

Grado, Nivel requerido y Durabilidad máx. heredan la plantilla hasta que se cambian. Restablecer recupera la herencia. Son valores brutos del juego; las estructuras desconocidas se desactivan y sus efectos en el juego siguen sin verificar. Los cambios explícitos usan .cditem v2 y requieren un lector compatible con item.properties; las recetas sin ellos conservan la compatibilidad con v1.

<a id="new_item_studio-5"></a>

## Efectos y ventajas

Explora los efectos, filtra por categoría o comportamiento temporal e inspecciona el efecto seleccionado en la vista previa colocada. Revisa capas, emisores y puntos de anclaje y aplica los cambios pendientes antes de planificar. Los efectos visuales y las ventajas de jugabilidad son independientes. Mantén el límite predeterminado de cuatro ventajas salvo que quieras probar expresamente el límite superior experimental.

<a id="new_item_studio-6"></a>

## Distribución

Elige cómo obtiene el jugador el objeto: una tienda, receta, recompensa o grupo de objetos compatible. Revisa cantidades, precios, ingredientes y dependencias. Los cambios de recetas y recompensas siguen siendo experimentales. Un registro de objeto válido sin una vía de distribución funcional puede no llegar a estar disponible durante una partida normal.

<a id="new_item_studio-7"></a>

## Salida

Elige el gestor, destino y cualquier mod existente usado como base antes de Construir plan. Lee las incorporaciones previstas, dependencias, advertencias y errores que bloquean la operación. Cambiar esos datos invalida el plan. Construir plan solo lee; exportar una carpeta, escribir un paquete e instalar una superposición son acciones independientes.

> [!WARNING]
> Carpeta del mod admite CDUMM, JMM y, según la compilación, DMM, con un ZIP opcional. DMM se ha vuelto a habilitar para pruebas con un gestor actualizado; aún falta comprobar en el juego la conservación de objetos nuevos y texturas. Las compilaciones antiguas desactivan esta ruta. Revisa las versiones instaladas y las notas de versión antes de elegirla.

Añadir a un mod existente amplía deliberadamente un paquete seleccionado. Incluir objetos montados en un mod nuevo copia objetos compatibles de las superposiciones instaladas a un paquete independiente. Revisa todos los objetos y archivos incluidos y sigue las instrucciones generadas de sustitución y recuperación, en lugar de activar a la vez los paquetes originales y el combinado.

Independent item package escribe un paquete de autoría portátil .cditem, no un archivo del juego. Añádelo en Gestión de mods, revisa Aplicar cambios y utiliza la ruta experimental de inicio documentada. La instalación física es una acción avanzada independiente. Los conflictos de propiedad sin resolver, las dependencias ausentes y los módulos no admitidos siguen bloqueados.

<a id="new_item_studio-8"></a>

## Solución de problemas

Si Construir plan indica cambios sin aplicar, vuelve al paso del modelo o efecto y aplícalos. Si faltan texturas, revisa las dependencias de importación. Si falta una salida, consulta los requisitos del gestor elegido. Distingue el modelo original, los archivos de trabajo, el paquete exportado y el recibo de instalación para que la recuperación no dependa de la sesión de vista previa.

### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant)
