# Gestión de mods

[⌂ Inicio](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [☰ Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-419) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Índice de documentación</summary>

- [Gestión de mods](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Empaquetado y salida de mods](#mod_packaging)

</details>

<a id="mod_management"></a>

## Gestión de mods

Abierto **Utilidades > Gestión de Mods** sin crear un artículo o leer primero los archivos de Crear nuevo artículo.

- **Descripción general** muestra el estado de las instalaciones, las carpetas de archivos que faltan y los accesos directos. **Mods instalados** enumera las instalaciones de CDMW con vistas previas de los modelos. **Objetos independientes** instala paquetes experimentales .cditem.
- **Reempaquetar** convierte carpetas o ZIP de mods para un administrador compatible y muestra los resultados en la misma página.
- **Combinar mods** combina carpetas de mods compatibles en un paquete separado. **Comprobar mods tras actualizaciones del juego** compara los datos de origen grabados con el juego actual.
- **Recuperación** ofrece acciones para reconstruir, volver a aplicar y empezar de nuevo, y revisa los cambios en archivos originales antes de trasladarlos a un overlay.
- La eliminación y recuperación requieren revisión y confirmación, luego preservar el flujo de trabajo de copia de seguridad y reversión existente. La vista previa no escribe en los archivos del juego.

<a id="mod_package_retrofit"></a>

## Retrofit/Repackage

Abierto **Utilidades > Administración de mods > Reempaquetar** para inspeccionar y convertir carpetas o ZIP de mods existentes para un administrador compatible.

- Abre el mod existente, revisa los archivos y metadatos detectados y elige el diseño de destino deseado.
- Escribir el resultado reempaquetado como una salida independiente en lugar de modificar los archivos del juego distribuidos.
- Utilice los metadatos del administrador y el informe de carpetas generados para revisar el resultado antes de la instalación.

<a id="mod_packaging"></a>

## Empaquetado y salida de mods

La aplicación mantiene la salida del flujo de trabajo normal y el empaquetado listo para mods separados para que puedas revisar los resultados antes de colocarlos en un administrador de mods.

- **Raíz de salida** es la carpeta de resultados DDS normal para Texture Workflow.
- **Exportación lista para modificaciones** escribe un árbol suelto con prefijo de paquete `manifest.json` y metadatos de administrador opcionales cuando ese modo de exportación está habilitado.
- **Administradores de modificaciones de destino**: elige un perfil compatible con la herramienta que genera el paquete. Los paquetes de mallas, texturas y objetos nuevos tienen estructuras y límites de compatibilidad distintos. Conserva la estructura de carpetas y los descriptores generados; no copies reglas de metadatos de otro flujo de trabajo.
- **Reemplazo de textura** suele ser la ruta más limpia para una salida de textura única lista para mod porque comienza desde el archivo editado y su coincidencia. original.
- **Explorador de archivos** los flujos de trabajo de parches son operaciones explícitas y confirmadas con soporte de copia de seguridad/restauración cuando se implementen. No forman parte de la navegación normal.

Práctica recomendada: crear en una carpeta de revisión, inspeccionar en Comparar o en un visor externo, luego copiar o apuntar su administrador de mods a la carpeta final lista para mods.

### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
