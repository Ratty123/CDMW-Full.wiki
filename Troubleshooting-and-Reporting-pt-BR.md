# Solução de problemas e limites

[⌂ Início](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [☰ Índice da documentação](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pt-BR) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="troubleshooting"></a>

- **Auxiliar DDS nativo ausente**: visualização DDS e parada de reconstrução com um back-end nativo explícito erro. Verifique se `cd-texture-dx.exe` foi empacotado ao lado do aplicativo.
- **Modelos NCNN ausentes**: NCNN direto requer um executável válido e correspondente `.param` / `.bin` modelos.
- **Nenhuma saída PNG correspondente**: se o back-end selecionado não produzir saída PNG utilizável, a reconstrução do DDS não terá nada para converter.
- **Caminhos de chaiNNer errados**: caminhos de cadeia codificados podem fazer com que a cadeia leia ou grave no diretório errado.
- **Brilho ou desvio de detalhes**: compare os resultados com cuidado, teste outro modelo ou altere a pós-correção NCNN direta.
- **Limites de visualização de arquivo**: layouts DDS incomuns e varreduras de arquivos muito grandes ainda são casos de melhor esforço.
- **Texturas técnicas**: o manuseio preservar primeiro ainda é o padrão mais seguro para normais, máscaras, canais compactados, vetores e outros mapas sensíveis à precisão.

## Report a Problem

Report a Problem fica abaixo de Apoie-me na barra lateral e também em Ajuda. Inclua versão instalada, ação exata, passos para reproduzir, resultado esperado e real e configuração relevante do jogo ou gerenciador. Prepare e revise o rascunho de diagnóstico e as capturas antes de enviar. Os relatos vão para uma caixa privada separada; mantenha privados os links das evidências.

### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
