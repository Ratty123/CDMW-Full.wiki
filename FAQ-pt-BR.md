# Perguntas frequentes

[⌂ Início](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [☰ Índice da documentação](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pt-BR) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="faq"></a>

**Preciso instalar um conversor DDS?** Não. Pacotes CDMW **cd-texture-dx.exe** e use-o para todos os fluxos de trabalho de visualização e reconstrução do DDS.

**Devo aumentar a escala de cada textura?** Não. Comece com cores visíveis, UI ou texturas emissivas. Normais, máscaras compactadas, vetores, mapas de altura e mapas de deslocamento geralmente devem permanecer preservados em primeiro lugar, a menos que você conheça a família.

**Quando devo usar o Texture Replacer?** Use-o para substituições PNG/DDS editadas únicas. Use o Texture Workflow para reconstrução em lote ou upscale em lote de uma árvore DDS solta.

**Qual é o primeiro backend mais seguro?** Uso **Desativado** primeiro para provar os caminhos e o comportamento de reconstrução do DDS. Em seguida, teste primeiro o Direct **Real-ESRGAN NCNN** ou em uma extração **chaiNNer** cadeia em um pequeno subconjunto.

**Por que o brilho ou os detalhes da saída mudaram?** Modelos sofisticados e modos de correção podem alterar luma, contraste, alfa ou detalhes. Compare com o original, teste um modelo diferente, reduza configurações agressivas ou tente a correção Source Match para texturas visíveis.

**O aplicativo pode corrigir os arquivos diretamente?** Somente para fluxos de trabalho suportados. A navegação, visualização e extração comuns são somente leitura; as ações de patch exigem confirmação explícita e usam suporte de backup/restauração quando implementadas.

**Onde as configurações são armazenadas?** O arquivo de configuração e o cache são armazenados ao lado do executável ou do checkout de origem local. Consulte [Configurações, arquivos e dependências](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pt-BR#profile_settings).

**Por que a pesquisa não encontra meu tópico?** Tente nomes de recursos, nomes de guias, tipos de arquivos, rótulos de campos ou sintomas como `DDS nativo`, `Brilho`, `normalmente`, `arquivo`, `perfil`, ou `modelos prontos para mod`.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/FAQ) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hant)
