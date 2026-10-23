# Gerenciamento de mods

[⌂ Início](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [☰ Índice da documentação](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pt-BR) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Índice da documentação</summary>

- [Gerenciamento de mods](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Embalagem e saída de mod](#mod_packaging)

</details>

<a id="mod_management"></a>

## Gerenciamento de mods

Abrir **Utilitários > Gerenciamento de Mod** sem criar um item ou ler primeiro os arquivos Criar Novo Item.

- **Visão geral** mostra o estado das instalações, pastas de arquivos ausentes e atalhos. **Mods instalados** lista as instalações do CDMW com prévias dos modelos. **Itens independentes** instala pacotes experimentais .cditem.
- **Reempacotar** converte pastas ou ZIPs de mods para um gerenciador compatível e mostra os resultados na mesma página.
- **Combinar mods** combina pastas mod compatíveis em um pacote separado. **Verificar mods após atualizações do jogo** compara os dados de origem gravados com o jogo atual.
- **Recuperação** oferece ações para reconstruir, reaplicar e recomeçar, e revisa alterações nos arquivos originais antes de movê-las para um overlay.
- A remoção e a recuperação exigem revisão e confirmação e, em seguida, preservam o fluxo de trabalho de backup e reversão existente. A visualização não grava nos arquivos do jogo.

<a id="mod_package_retrofit"></a>

## Retrofit/Repackage

Abrir **Utilitários > Gerenciamento de mods > Reempacotar** para inspecionar e converter pastas ou ZIPs de mods existentes para um gerenciador compatível.

- Abra o mod existente, revise os arquivos e metadados detectados e escolha o layout de destino desejado.
- Grave o resultado reempacotado como uma saída separada, em vez de modificar os arquivos do jogo.
- Use os metadados do gerenciador e o relatório de pastas gerados para revisar o resultado antes da instalação.

<a id="mod_packaging"></a>

## Embalagem e saída de mod

O aplicativo mantém a saída normal do fluxo de trabalho e o pacote pronto para mod separados para que você possa revisar os resultados antes de colocá-los em um gerenciador de mod.

- **Raiz de saída** é a pasta normal de resultados DDS para Texture Workflow.
- **Exportação pronta para mod** gravam uma árvore solta prefixada por pacote com `manifest.json` e metadados opcionais do gerenciador quando o modo de exportação estiver ativado.
- **Gerentes de mod alvo**: escolha um perfil compatível com a ferramenta que gera o pacote. Pacotes de malhas, texturas e itens novos têm estruturas e limites de compatibilidade diferentes. Mantenha a estrutura de pastas e os descritores gerados; não copie regras de metadados de outro fluxo de trabalho.
- **Substituto de Textura** geralmente é o caminho mais limpo para uma saída única de textura pronta para mod porque começa a partir do arquivo editado e seu original correspondente.
- **Navegador de arquivos** fluxos de trabalho de patch são operações explícitas e confirmadas com suporte de backup/restauração quando implementado. Eles não fazem parte da navegação comum.

Prática recomendada: crie uma pasta de revisão, inspecione no Compare ou em um visualizador externo e, em seguida, copie ou aponte seu gerenciador de mod para a pasta final pronta para mod.

### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
