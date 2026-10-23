# Preguntas frecuentes

[⌂ Inicio](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [☰ Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-419) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="faq"></a>

**¿Necesito instalar un convertidor DDS?** No. Paquetes CDMW **cd-texture-dx.exe** y usarlo para todos los flujos de trabajo de vista previa y reconstrucción de DDS.

**¿Debería mejorar cada textura?** No. Comience con colores visibles, UI o texturas emisivas. Normalmente, las normales, las máscaras empaquetadas, los vectores, los mapas de altura y los mapas de desplazamiento deben permanecer preservados primero a menos que conozcas la familia.

**¿Cuándo debo utilizar el Reemplazo de texturas?** Úselo para reemplazos de PNG/DDS editados de una sola vez. Utilice el flujo de trabajo de texturas para la reconstrucción o ampliación por lotes de un árbol DDS suelto.

**¿Cuál es el primer backend más seguro?** Uso **Desactivado** primero en probar rutas y comportamiento de reconstrucción de DDS. Luego prueba directamente **Real-ESRGAN NCNN** o un bien conocido **chaiNNer** cadena en un pequeño subconjunto.

**¿Por qué cambiaron el brillo o los detalles de la salida?** Los modelos exclusivos y los modos de corrección pueden cambiar la luminancia, el contraste, el alfa o los detalles. Compare con el original, pruebe un modelo diferente, reduzca la configuración agresiva o pruebe la corrección de coincidencia de origen para texturas visibles.

**¿Puede la aplicación parchear los archivos directamente?** Solo para flujos de trabajo compatibles. La navegación, vista previa y extracción ordinarias son de sólo lectura; las acciones de parche requieren confirmación explícita y utilizan soporte de copia de seguridad/restauración cuando esté implementado.

**¿Dónde se almacenan las configuraciones?** El archivo de configuración y el caché se almacenan junto al archivo ejecutable o de origen local. Consulte [Configuraciones, archivos y dependencias](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-419#profile_settings).

**¿Por qué la búsqueda no encuentra mi tema?** Pruebe nombres de funciones, nombres de pestañas, tipos de archivos, etiquetas de campos o síntomas como `DDS nativo`, `Brillo`, `normales`, `archivo`, `perfil`, o `modelos listos para modificar`.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/FAQ) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hant)
