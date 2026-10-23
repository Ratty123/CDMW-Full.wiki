# Solucion de problemas y limites

[⌂ Inicio](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [☰ Índice de documentación](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-es-ES) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="troubleshooting"></a>

- **Falta el asistente DDS nativo**: vista previa de DDS y parada de reconstrucción con una error de backend nativo. Comprueba que `cd-texture-dx.exe` fue empaquetado al lado de la aplicación.
- **Faltan modelos NCNN**: NCNN directo requiere un ejecutable válido y coincidente `.param` / `.bin` modelos.
- **No hay salidas PNG coincidentes**: si el backend seleccionado no produce resultados PNG utilizables, la reconstrucción DDS no tiene nada que convertir.
- **Rutas de cadena incorrectas**: las rutas de cadena codificadas pueden hacer que la cadena lea o escriba en el directorio incorrecto.
- **Desviacion de brillo o detalle**: compare resultados cuidadosamente, pruebe otro modelo o cambie la corrección posterior directa NCNN.
- **Límites de vista previa de archivo**: diseños DDS inusuales y escaneos de archivos muy grandes siguen siendo los mejores casos.
- **Texturas técnicas**: el manejo de preservar primero sigue siendo el valor predeterminado más seguro para normales, máscaras, canales empaquetados, vectores y otros mapas sensibles a la precisión.

## Report a Problem

Report a Problem está debajo de Apóyame en la barra lateral y también en Ayuda. Incluye la versión instalada, la acción exacta, los pasos para reproducir el fallo, el resultado esperado y real y la configuración relevante del juego o gestor. Prepara y revisa el borrador de diagnóstico y las capturas antes de enviarlos. Los informes llegan a un buzón privado independiente; mantén privados sus enlaces de evidencias.

### Referencias

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
