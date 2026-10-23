# Crimson Desert Mod Workbench · Documentação

[⌂ Início](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [☰ Índice da documentação](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pt-BR) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ Baixar](https://github.com/Ratty123/CDMW-Full/releases) · [Fonte](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## Comece aqui

[Lista de verificação da primeira execução](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-pt-BR) · [Criar novo item](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR) · [Editor de malha](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR)

<a id="overview"></a>

## Visão geral

| Área | Ferramentas |
| --- | --- |
| Ativos | [Criar novo item](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR#new_item_studio), [Navegador de arquivos](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pt-BR#archive_browser), [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-pt-BR#model_library), e [Criador de ícones](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-pt-BR#icon_creator) |
| Criação | [Editor de malha](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR#mesh_editor), [Posicionamento e animações](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-pt-BR#placement_studio), e [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR#workflow_overview) |
| Utilitários | [Gerenciamento de mods](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR#mod_management) (incluindo [Reempacotar](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR#mod_package_retrofit)), [Explorador de formatos](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-pt-BR#format_explorer), [Traduções](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-pt-BR#translation_studio), [Pesquisa](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-pt-BR#research), e [Pesquisa de texto](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-pt-BR#text_search) |

Na primeira execução, siga as instruções em [Lista de verificação da primeira execução](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-pt-BR#first_run_checklist). O Espaço de trabalho compacto é o layout do primeiro uso; uma escolha salva de Compacto ou Clássico continua prevalecendo.

> [!NOTE]
> A documentação acompanha a compilação de origem que descreve. Versões publicadas e de desenvolvimento podem diferir; confira as notas de versão se os controles ou opções de saída não corresponderem à versão instalada.

<a id="safety"></a>

## Modelo de segurança

O aplicativo é conservador porque muitos arquivos DDS são texturas de dados, não imagens comuns. Uma textura que parece opaca, plana, barulhenta ou cheia de canais pode conter normais, máscaras, vetores, altura ou dados de resposta de material.

- **Política de Textura** e regras automáticas tentam manter mapas técnicos arriscados longe do processamento de PNG visível genérico/upscale.
- **Perfis do planejador** e **caminhos do planejador** são controles avançados para alterar essas suposições quando você conhece a família de arquivos.
- **Política de visualização** é a visualização de simulação por arquivo. Use-o antes de grandes execuções.
- **Teste a seco** filtros de pastas pequenas são úteis para validar um plano sem se comprometer com uma passagem de saída completa.
- A correção de arquivamento requer ação explícita e usa backups quando suportado; a extração e a visualização são somente leitura.

Se você não tiver certeza do que é um arquivo, classifique-o ou inspecione-o em Pesquisa antes de atribuir um perfil de fluxo de trabalho agressivo.

## Índice da documentação

- [Lista de verificação da primeira execução](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-pt-BR)
- [Índice da documentação](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pt-BR)
- [Navegador de arquivos](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pt-BR)
- [Criar novo item](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR)
- [Editor de malha](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR)
- [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR)
- [Posicionamento e animações](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-pt-BR)
- [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-pt-BR)
- [Criador de ícones](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-pt-BR)
- [Gerenciamento de mods](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR)
- [Itens independentes](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-pt-BR)
- [Traduções / Pesquisa de texto](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-pt-BR)
- [Explorador de formatos / Pesquisa](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-pt-BR)
- [Perfil e configurações](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pt-BR)
- [Solução de problemas e limites](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR)
- [Perguntas frequentes](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-pt-BR)
- [Contribuir](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-pt-BR)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
