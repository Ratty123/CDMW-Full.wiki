# Preguntas frecuentes

[⌂ Inicio](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [☰ Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-ES) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="faq"></a>

**¿Necesito instalar un convertidor DDS?** No. Paquetes CDMW **cd-texture-dx.exe** y lo usa para todos los flujos de trabajo de vista previa y reconstrucción de DDS.

**¿Debería mejorar cada textura?** No. Comience con colores visibles, UI o texturas emisivas. Normalmente, las normales, las máscaras empaquetadas, los vectores, los mapas de altura y los mapas de desplazamiento deben permanecer preservados primero a menos que conozcas la familia.

**¿Cuándo debo usar Texture Reemplazor?** Úselo para reemplazos de PNG/DDS editados de una sola vez. Utilice el flujo de trabajo de texturas para la reconstrucción o ampliación por lotes de un árbol DDS suelto.

**¿Cuál es el ¿El primer backend más seguro?** Uso **Desactivado** primero para probar las rutas y el comportamiento de reconstrucción de DDS. Luego prueba directamente **Real-ESRGAN NCNN** o en un producto conocido **chaiNNer** cadena en un pequeño subconjunto.

**¿Por qué cambió el brillo o los detalles de la salida?** Los modelos exclusivos y los modos de corrección pueden cambiar luma, contraste, alfa o detalle. Compárelo con el original, pruebe un modelo diferente, reduzca las configuraciones agresivas o pruebe la corrección de coincidencia de origen para texturas visibles.

**¿Puede la aplicación parchear los archivos directamente?** Solo para flujos de trabajo compatibles. La navegación, vista previa y extracción ordinarias son de sólo lectura; las acciones de parche requieren confirmación explícita y utilizan soporte de copia de seguridad/restauración cuando esté implementado.

**¿Dónde se almacenan las configuraciones?** El archivo de configuración y el caché se almacenan junto al ejecutable o al código fuente local. Ver [Configuracion, archivos y dependencias](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-ES#profile_settings).

**¿Por qué la búsqueda no encuentra mi tema?** Pruebe nombres de funciones, nombres de pestañas, tipos de archivos, etiquetas de campos o síntomas como `DDS nativo`, `Brillo`, `normales`, `archivo`, `perfil`, o `modelos listos para mod`.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/FAQ) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hant)
