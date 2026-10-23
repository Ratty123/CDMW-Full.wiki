# Troubleshooting & Limits

[⌂ Home](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [☰ Documentation Index](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation) · [🌐 Language](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="troubleshooting"></a>

- **Missing native DDS helper**: DDS preview and rebuild stop with an explicit native-backend error. Check that `cd-texture-dx.exe` was packaged beside the app.
- **Missing NCNN models**: direct NCNN requires a valid executable and matching `.param` / `.bin` models.
- **No matching PNG outputs**: if the selected backend produces no usable PNG output, DDS rebuild has nothing to convert.
- **Wrong chaiNNer paths**: hardcoded chain paths can make the chain read from or write to the wrong directory.
- **Brightness or detail drift**: compare outputs carefully, test another model, or change direct-NCNN post correction.
- **Archive preview limits**: unusual DDS layouts and very large archive scans are still best-effort cases.
- **Technical textures**: preserve-first handling is still the safer default for normals, masks, packed channels, vectors, and other precision-sensitive maps.

## Report a Problem

Report a Problem is below Support Me in the sidebar and also under Help. Include the installed version, exact action, reproduction steps, expected and actual result, and relevant game or manager setup. Prepare and review the diagnostic draft and screenshots before sending. Reports go to a separate private inbox; keep report evidence links private.

### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
