# Crimson Desert Mod Workbench · Documentação

**Português (Brasil)** · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="contents"></a>

<details>
<summary>Conteúdo</summary>

**Comece aqui**

- [Início](#guide-home)
- [Lista de verificação da primeira execução](#guide-getting-started)
- [Índice da documentação](#guide-tools-and-navigation)
- [Perguntas frequentes](#guide-faq)

**Ativos**

- [Navegador de arquivos](#guide-archive-browser)
- [Criar novo item](#guide-create-new-item)
- [Biblioteca de modelos](#guide-model-library)
- [Criador de ícones](#guide-item-icons)

**Criação**

- [Editor de malha](#guide-mesh-editor)
- [Posicionamento e animações](#guide-placement-and-animations)
- [Texturas](#guide-textures)

**Utilitários**

- [Gerenciamento de mods](#guide-mod-management)
- [Itens independentes](#guide-independent-item-packages)
- [Traduções / Pesquisa de texto](#guide-translations-and-text-search)
- [Explorador de formatos / Pesquisa](#guide-formats-and-research)

**Ajuda**

- [Perfil e configurações](#guide-settings-and-profiles)
- [Solução de problemas e limites](#guide-troubleshooting-and-reporting)
- [Contribuir](#guide-contributing)

</details>

---

<a id="guide-home"></a>

## Início

[⬇ Download](https://github.com/Ratty123/CDMW-Full/releases) · [Fonte](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

<a id="start-here"></a>

### Comece aqui

[Lista de verificação da primeira execução](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-getting-started) · [Criar novo item](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-create-new-item) · [Editor de malha](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-mesh-editor)

<a id="overview"></a>

### Visão geral

| Área | Ferramentas |
| --- | --- |
| Ativos | [Criar novo item](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#new_item_studio), [Navegador de arquivos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#archive_browser), [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#model_library), e [Criador de ícones](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#icon_creator) |
| Criação | [Editor de malha](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#mesh_editor), [Posicionamento e animações](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#placement_studio), e [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#workflow_overview) |
| Utilitários | [Gerenciamento de mods](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#mod_management) (incluindo [Reempacotar](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#mod_package_retrofit)), [Explorador de formatos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#format_explorer), [Traduções](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#translation_studio), [Pesquisa](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#research), e [Pesquisa de texto](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#text_search) |

- Na primeira execução, siga as instruções em [Lista de verificação da primeira execução](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#first_run_checklist).
- O Espaço de trabalho compacto é o layout do primeiro uso; uma escolha salva de Compacto ou Clássico continua prevalecendo.

> [!NOTE]
> - A documentação acompanha a compilação de origem que descreve.
> - Versões publicadas e de desenvolvimento podem diferir; confira as notas de versão se os controles ou opções de saída não corresponderem à versão instalada.

<a id="safety"></a>

### Modelo de segurança

- O aplicativo é conservador porque muitos arquivos DDS são texturas de dados, não imagens comuns.
- Uma textura que parece opaca, plana, barulhenta ou cheia de canais pode conter normais, máscaras, vetores, altura ou dados de resposta de material.

- **Política de Textura** e regras automáticas tentam manter mapas técnicos arriscados longe do processamento de PNG visível genérico/upscale.
- **Perfis do planejador** e **caminhos do planejador** são controles avançados para alterar essas suposições quando você conhece a família de arquivos.
- **Política de visualização** é a visualização de simulação por arquivo. Use-o antes de grandes execuções.
- **Teste a seco** filtros de pastas pequenas são úteis para validar um plano sem se comprometer com uma passagem de saída completa.
- A aplicação de patches aos arquivos requer ação explícita e usa backups quando suportado; a extração e a visualização são somente leitura.

Se você não tiver certeza do que é um arquivo, classifique-o ou inspecione-o em Pesquisa antes de atribuir um perfil de fluxo de trabalho agressivo.

### Índice da documentação

- [Lista de verificação da primeira execução](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-getting-started)
- [Índice da documentação](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-tools-and-navigation)
- [Navegador de arquivos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-archive-browser)
- [Criar novo item](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-create-new-item)
- [Editor de malha](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-mesh-editor)
- [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-textures)
- [Posicionamento e animações](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-placement-and-animations)
- [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-model-library)
- [Criador de ícones](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-item-icons)
- [Gerenciamento de mods](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-mod-management)
- [Itens independentes](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-independent-item-packages)
- [Traduções / Pesquisa de texto](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-translations-and-text-search)
- [Explorador de formatos / Pesquisa](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-formats-and-research)
- [Perfil e configurações](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-settings-and-profiles)
- [Solução de problemas e limites](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-troubleshooting-and-reporting)
- [Perguntas frequentes](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-faq)
- [Contribuir](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-contributing)

[↑ Conteúdo](#contents)

---

<a id="guide-getting-started"></a>

## Lista de verificação da primeira execução

<a id="first_run_checklist"></a>

1. Em **Configurações > Aparência**, escolha o idioma, o tema compartilhado e o layout Compacto ou Clássico desejados. Compacto é o padrão na primeira execução; uma escolha salva continua tendo prioridade.
1. Em **Configurações > Configuração inicial**, execute **Iniciar espaço de trabalho** se quiser que o aplicativo crie as pastas de trabalho usuais; depois, revise o status dos componentes auxiliares incluídos e opcionais.
1. Em **Configurações > Caminhos > Locais dos arquivos**, defina **Jogo / Pacote** como a pasta do Crimson Desert ou a raiz de pacotes antes da primeira verificação do Navegador de arquivos.
1. Comece no **Navegador de arquivos** com uma exploração somente leitura: examine, filtre, visualize, inspecione os links de Família de ativos e extraia uma pequena amostra antes de abrir uma ferramenta de autoria.
1. Use o [Índice da documentação](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-tools-and-navigation) ou pesquise para escolher uma ferramenta.
1. Em **Texturas > Aumentar resolução**, defina **Raiz DDS original**, **Raiz PNG**, e **Raiz de saída**. Primeiro, use **Desativado** e depois um **Real-ESRGAN NCNN** ou **chaiNNer** configurado.
1. Mantenha ativadas a política de textura que prioriza a preservação e as regras automáticas, visualize o plano e teste um pequeno lote filtrado antes de ampliá-lo.
1. Trate as ações de aplicar patch e instalar arquivos como gravações deliberadas: revise o destino, a confirmação, o backup e o modo de saída. A visualização, a extração e a criação comum de pacotes soltos não alteram os arquivos.
1. Quando a configuração estiver estável, acesse **Configurações > Geral** e exporte um perfil do aplicativo para que caminhos, preferências, idioma e layout possam ser restaurados juntos.

Se algo falhar, abra [Solução de problemas e limites](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#troubleshooting) e verifique o Live Log antes de alterar muitas configurações de uma vez.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Conteúdo](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Índice da documentação

| Nome | Caminho |
|---|---|
| [Explorar arquivos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-archive-browser) | Ativos > Explorar arquivos |
| [Criar novo item](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-create-new-item) | Ativos > **Criar** novo item |
| [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-model-library) | Ativos > Biblioteca de modelos |
| [Ícones de item](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-item-icons) | Ativos > Ícones de item |
| [Editor de malha](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-mesh-editor) | Criação > Editor de malha |
| [Rascunhos e mods](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-mesh-editor) | Criação > **Rascunhos e mods** |
| [Posicionamento e animações](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-placement-and-animations) | Criação > Posicionamento e animações |
| [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-textures) | Criação > Texturas |
| [Gerenciamento de mods](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-mod-management) | Utilitários > Gerenciamento de mods |
| [Inspecionar formatos de arquivo](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-formats-and-research) | Utilitários > Inspecionar formatos de arquivo |
| [Editar traduções](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-translations-and-text-search) | Utilitários > **Editar** traduções |
| [Pesquisa de recursos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-formats-and-research) | Utilitários > Pesquisa de recursos |
| [Buscar texto em arquivos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-translations-and-text-search) | Utilitários > Buscar texto em arquivos |

### Índice da documentação

- [Crimson Desert Mod Workbench · Documentação](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-home)
- [Lista de verificação da primeira execução](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-getting-started)
- [Navegador de arquivos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-archive-browser)
- [Criar novo item](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-create-new-item)
- [Editor de malha](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-mesh-editor)
- [Texturas](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-textures)
- [Posicionamento e animações](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-placement-and-animations)
- [Biblioteca de modelos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-model-library)
- [Criador de ícones](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-item-icons)
- [Gerenciamento de mods](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-mod-management)
- [Itens independentes](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-independent-item-packages)
- [Traduções / Pesquisa de texto](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-translations-and-text-search)
- [Explorador de formatos / Pesquisa](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-formats-and-research)
- [Perfil e configurações](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-settings-and-profiles)
- [Solução de problemas e limites](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-troubleshooting-and-reporting)
- [Perguntas frequentes](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-faq)
- [Contribuir](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-contributing)

[↑ Conteúdo](#contents)

---

<a id="guide-faq"></a>

## Perguntas frequentes

<a id="faq"></a>

##### Preciso instalar um conversor DDS?

- Não.
- Pacotes CDMW **cd-texture-dx.exe** e use-o para todos os fluxos de trabalho de visualização e reconstrução do DDS.

##### Devo aumentar a escala de cada textura?

- Não.

1. Comece com cores visíveis, UI ou texturas emissivas.

- **Normais**, máscaras compactadas, vetores, mapas de altura e mapas de deslocamento geralmente devem permanecer preservados em primeiro lugar, a menos que você conheça a família.

##### Quando devo usar o Substituto de Textura?

1. Use-o para substituições PNG/DDS editadas únicas.
1. Use o Fluxo de trabalho de textura para reconstrução em lote ou upscale em lote de uma árvore DDS solta.

##### Qual é o primeiro backend mais seguro?

1. Uso **Desativado** primeiro para provar os caminhos e o comportamento de reconstrução do DDS.

- Em seguida, teste primeiro o Direct **Real-ESRGAN NCNN** ou em uma extração **chaiNNer** cadeia em um pequeno subconjunto.

##### Por que o brilho ou os detalhes da saída mudaram?

- Modelos sofisticados e modos de correção podem alterar luma, contraste, alfa ou detalhes.

1. Compare com o original, teste um modelo diferente, reduza configurações agressivas ou tente a correção Source Match para texturas visíveis.

##### O aplicativo pode aplicar patches aos arquivos diretamente?

Somente para fluxos de trabalho suportados.

> [!NOTE]
> A navegação, visualização e extração comuns são somente leitura; as ações de patch exigem confirmação explícita e usam suporte de backup/restauração quando implementadas.

##### Onde as configurações são armazenadas?

- O arquivo de configuração e o cache são armazenados ao lado do executável ou do checkout de origem local.
- Consulte [Configurações, arquivos e dependências](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#profile_settings).

##### Por que a pesquisa não encontra meu tópico?

Tente nomes de recursos, nomes de guias, tipos de arquivos, rótulos de campos ou sintomas como `DDS nativo`, `Brilho`, `normal`, `arquivo`, `perfil`, ou `pronto para mod`.

[↑ Conteúdo](#contents)

---

<a id="guide-archive-browser"></a>

## Navegador de arquivos

<details>
<summary>Índice da documentação</summary>

- [Navegador de arquivos](#archive_browser)
- [Guias do Navegador de arquivos](#archive_guides)

</details>

<a id="archive_browser"></a>

### Navegador de arquivos

- **Navegador de arquivos** é a superfície de inspeção no aplicativo para dados do pacote Crimson Desert.
- Ele pode navegar pelos arquivos em visualização simples ou em árvore, visualizar muitos formatos suportados diretamente, extrair arquivos e, para fluxos de trabalho suportados, aplicar patches aos arquivos do jogo ou gravar saída solta pronta para mod com confirmação e suporte para backup.

> [!WARNING]
> - **Nota da primeira verificação:** definir **Configurações > Caminhos > Locais de arquivo > Jogo / Pacote** .
> - A indexação global opcional de arquivos auxiliares pode levar muito tempo porque lê muitos arquivos auxiliares de materiais para construir conexões de textura reversa.
> - Se você habilitá-la, deixe-a ser concluída; a contagem de trabalhadores e o comportamento do cache são configurados em **Configurações > Desempenho**.

| Área | Para que serve | Ações típicas |
| --- | --- | --- |
| Arquivos compactados | Índice navegável de entradas de pacotes. | Filtre, classifique colunas, redimensione colunas, alterne entre planos/pastas/categorias, selecione arquivos ou pastas e leia **Estado** coluna para status de mod ativo/original/duplicado sombreado. |
| Visualização | Visualização rápida do ativo selecionado. | Veja imagens, resumos de texto/XML/HKX codificados por cores, resumos binários, áudio/vídeo, modelos 3D e contexto de material derivado de arquivo auxiliar. |
| Família de ativos | Mapa de conexão sob demanda para o ativo selecionado. | Clique **Família de ativos** para carregar ou ocultar sua lista de relacionamento de texturas, arquivos auxiliares de materiais, esqueletos, animações, metadados, pacotes, status de resolução e contagens de uso sem reduzindo a largura de visualização inicial. |
| Detalhes | Metadados e diagnósticos estruturados. | Verificar tamanhos, compactação, rótulos de pacotes, strings, resumos de importação, diagnósticos de visualização e avisos. |
| Localizador de itens | Pesquisa visual de item apoiada por informações de item, localização, ícones e relacionamentos de arquivo. | Pesquisar por nome/categoria do item, navegar pelos ícones, voltar para entradas de arquivo e escolher uma origem de posicionamento a partir de ativos de itens resolvidos. |
| Ações de malha | Inspeção, exportação e criação direta de malhas. | Abrir em Editor de malha, exportar OBJ/FBX e dependências, inspecionar referências e manter fluxos de trabalho não relacionados de Hong Kong/posicionamento separados. |
| Posicionamento e animações | Posicionamento de equipamentos e revisão de animação. | Abra o espaço de trabalho dedicado em Criação. As ações do HKX estão temporariamente ausentes dos menus de contexto de ferramentas e arquivos; a inspeção somente leitura permanece disponível. |

- Verifique as raízes do pacote e armazene em cache o índice de arquivo descoberto localmente.
- Filtre por caminho, pacote, pasta, função provável, tamanho e capacidade de visualização e, em seguida, alterne entre navegação simples e em árvore conforme necessário.
- Use o **Estado** coluna para entender duplicatas de gerenciadores de mods, como DMM: as linhas de mod ativas substituem as originais, as linhas sombreadas estão presentes, mas não a carga útil ativa, e as linhas adicionadas por mod não têm contraparte original.
- Visualizar DDS/imagens compatíveis, arquivos semelhantes a texto, ativos estruturados como `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, resumos HKX/Havok, áudio/vídeo e ativos de modelo, como `.pam`, `.pamlod`, e `.pac`.
- Extraia o conteúdo selecionado ou filtrado para pastas soltas.
- Uso **Localizador de itens** quando um nome/categoria/ícone é um ponto de partida melhor do que um caminho bruto; as categorias de armaduras e equipamentos para cavalos são inferidas a partir de nomes de itens, IDs e metadados do jogo sempre que possível.
- Uso **Buscador de corpos e rostos** para explorar modelos e variantes, incluindo criaturas e montarias, com miniaturas e uma visualização interativa independente.
- Inspecione texturas de modelos referenciados, exporte malhas compatíveis como OBJ/FBX com dependências ou abra uma diretamente no Editor de malha. Substituição/visualização de importação, troca, edição de materiais e transferência de ferramentas de textura não são ações de malha do Navegador de arquivos.
- Uso [Posicionamento e animações](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#placement_studio) para revisar o posicionamento de equipamentos suportados, soquetes e substituições de animação.
- Inspecione e extraia entradas DDS sem editá-las aqui, aplique patches em entradas de áudio compatíveis e restaure backups criados por operações de patch não texturizadas compatíveis.
- Use Texturas para editar, recolorir, aumentar a resolução e revisar substituições.

- Nem todo formato de arquivo é editável.
- O suporte à navegação e visualização é mais amplo do que o suporte a patches, portanto, use as ações visíveis ao lado da visualização para ver o que está atualmente disponível para a entrada selecionada.

<a id="archive_guides"></a>

### Guias do Navegador de arquivos

#### Verifique pacotes

1. Defina a raiz do pacote em **Configurações > Caminhos > Locais dos arquivos**. Esta deve ser a pasta do Crimson Desert ou a raiz de pacotes que contém os arquivos de jogo.
1. Clique **Digitalizar**. Em verificações repetidas, use o resultado em cache quando os arquivos do pacote não tiverem mudado.
1. Use a visualização plana ao pesquisar amplamente e a visualização em árvore ao seguir pastas.

> [!NOTE]
> - **Encontrar coisas rapidamente:** a pesquisa principal verifica caminhos, nomes de base e aliases de item/localização vinculados quando o índice de nome do item está disponível.
> - **Nome do item** mostra um nome de hash ItemInfo/localização para modelo direto quando disponível, caso contrário, mostra a melhor família de modelo relacionada, ícone, textura ou nome de arquivo auxiliar.
> - Passe o mouse na célula para ver se o nome é exato ou inferido; um nome inferido é uma evidência de navegação, não uma prova de que o arquivo selecionado é aquele item.

#### Encontre arquivos úteis

- Filtre por fragmentos de caminho, pacote, extensão de arquivo, função, tamanho e capacidade de visualização.
- Use filtros de inclusão para o que você deseja e filtros de exclusão para famílias barulhentas.
- Para malhas e arquivos auxiliares, clique em **Família de ativos** para carregar texturas relacionadas, XML, arquivos auxiliares de materiais, esqueletos e metadados somente quando necessário.
- Uso **Localizador de itens** para pesquisa baseada em nome/ícone/categoria quando o caminho do arquivo é desconhecido.

#### Encontrar corpos e rostos

- Após examinar, abra **Buscador de corpos e rostos**.

1. Escolha **Corpos** ou **Faces**, então **Recursos únicos** ou **Variantes de aparência**.

- Pesquise nomes, IDs ou caminhos e filtre por componente, família e estado de resolução.

- **Usado por / Componentes** conecta malhas compartilhadas e aparências.
- **Mostrar arquivos exatos** ou **Mostrar arquivos relacionados** devolve a seleção ao Navegador de arquivos para extração ou exportação.
- As miniaturas carregam durante a navegação.

- **Aparência base** aplica o contexto compatível; a personalização completa não é reproduzida.
- **Texturas indisponíveis** indica uma visualização apenas da geometria.
- Rostos integrados usam seu corpo e modelos não resolvidos mantêm as evidências de origem.

> [!NOTE]
> Reabra o buscador após atualizar os arquivos.

- **Exportar FBX…** exporta os modelos selecionados como arquivos FBX, cada um com o formato de rosto que a aparência selecionada lhe dá.

1. Escolha uma pasta de saída; a próxima exportação começa nela.

- **Aparência de Kliff do Character Creator…** exporta a aparência que o mod Character Creator de Khione95 dá ao Kliff como um FBX por parte (corpo, cabeça, cabelo e barba), cada um com o formato de rosto que o prefab do jogo dá a ele.
- Ele lê os arquivos do mod em `bin64\CharacterCreator` e não altera nada ali nem nos seus jogos salvos.
- O botão fica disponível quando o mod está instalado; escolha uma pasta de saída, e o resultado lista os arquivos de cada parte.

Altura, escala da cabeça, cores e controles deslizantes são informados, mas não aplicados aos arquivos FBX.

> [!NOTE]
> - Apenas a aparência de Kliff é lida, porque os perfis de Damiane e Oongka não chegam a esses personagens no jogo.
> - O CDMW lê o Character Creator 9.1.16 e recusa outras versões.

| Meta | Uso | Notas |
| --- | --- | --- |
| Encontre um personagem ou modelo de item | Pesquise por raiz de arquivo, pasta ou nome no jogo; use **Nome do item** coluna quando disponível. | A dica de ferramenta identifica nomes diretos e evidências de navegação inferidas sem gastar uma segunda coluna da tabela em confiança. |
| Informar qual duplicata está ativa | Leia o **Estado** coluna. | **Mod ativo** é a carga útil de substituição que atualmente vence um original; **Original sombreado** ou **Mod sobreposto** significa que outra linha com o mesmo caminho virtual tem prioridade. |
| Encontre texturas usadas por um modelo | Selecione o modelo e clique em **Família de ativos**. | Resolvido significa que o aplicativo encontrou uma entrada de arquivo; parcial significa que existem metadados, mas alguma decodificação de textura ou dados de arquivo estão incompletos. |
| Revise o posicionamento do equipamento | Abrir **Posicionamento e animações**. | Prepare o destino e a substituição, compare seu posicionamento e animação e revise os arquivos exatos antes de exportar. |
| Encontrar valores de materiais | Procure `.pac_xml`, `.pam_xml`, `.pamlod_xml`, ou `.pami` arquivos auxiliares. | Inspecione o arquivo auxiliar e sua família de recursos como contexto somente leitura. O Editor de malha oferece **Brilho**, Translucidez e **Experimentos de shader** experimentais para partes compatíveis com dependências de materiais capturadas. |
| Entenda um arquivo selecionado | Abrir **Detalhes**. | Os detalhes incluem pacote, tamanho bruto/armazenado, compactação, diagnóstico de visualização, legível strings e resumos de importação. |

#### Duplicatas modificadas e linhas ativas

- Quando pacotes originais e modificados contêm o mesmo caminho virtual, o navegador mantém ambas as linhas visíveis para que você possa inspecionar exatamente o que existe.
- **Mod ativo** e **Original ativo** marca a linha que atualmente vence para esse caminho virtual. **Sombreado** as linhas têm prioridade mais baixa. **Adicionado por mod** significa que o arquivo existe apenas em um pacote mod.
- Use antes de extrair ou substituir arquivos para saber se está olhando os dados originais do jogo ou uma substituição do DMM/gerenciador de mods.

#### Extrair ou entregar

- **Exportar selecionado** é o caminho mais seguro para um pequeno número de arquivos.
- **Exportar tudo** em bom estado ou filtrada é útil depois de verificar se o filtro corresponde exatamente ao que você espera.
- Extrai imagens DDS compatíveis quando necessário e, em seguida, abre a ferramenta de textura dedicada diretamente. Navegador de arquivos mantém o processamento de textura fora de sua superfície de ação normal.

- O patch de arquivo é intencionalmente separado da navegação normal.
- As ações de patch aparecem apenas para formatos suportados e usam confirmação explícita, além de backup/restauração quando disponível.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

[↑ Conteúdo](#contents)

---

<a id="guide-create-new-item"></a>

## Criar novo item

<details>
<summary>Índice da documentação</summary>

- [Modelo](#new_item_studio-1)
- [Identidade](#new_item_studio-2)
- [Modelo e posicionamento](#new_item_studio-3)
- [estatísticas e preços](#new_item_studio-4)
- [Efeitos e vantagens](#new_item_studio-5)
- [Distribuição](#new_item_studio-6)
- [Saída](#new_item_studio-7)
- [Solução de problemas](#new_item_studio-8)

</details>

<a id="new_item_studio"></a>

**Criar novo item** cria um novo equipamento ou item utilizável a partir de um modelo de jogo compatível.

1. **Modelo**: pesquisa nomes internos, chaves de itens, tipos de equipamentos ou qualquer nome de linguagem de jogo disponível. A tabela exibe nomes em inglês quando disponíveis.
1. **Identidade**: mantenha os IDs alocados ou escolha Manual. Nomes em inglês são obrigatórios; entradas de idioma de item ausentes voltam para o inglês.
1. **Modelo e posicionamento**: mantenha o modelo ou importe glTF, GLB, OBJ, DAE, FBX ou um ZIP. FBX precisa do conversor configurado. Revise o posicionamento, os materiais, as variantes, as tinturas e o ícone.
1. **estatísticas e preços**: compare os valores brutos do jogo com o modelo. As edições avançadas de estatísticas permanecem experimentais.
1. **Efeitos e vantagens**: escolha vantagens de jogabilidade separadamente dos efeitos visuais. Quatro vantagens é o limite padrão; cinco a oito requer modo experimental. Aplique o posicionamento de efeito preparado antes de planejar.
1. **Distribuição**: revise lojas, receitas de fabricação, fontes de recompensas compatíveis e grupos de itens. As rotas de distribuição salvas são incluídas no plano final.
1. **Saída**: **Criar plano** é somente leitura. Exporte um pacote de mod ou revise e confirme uma instalação como sobreposição. **Criar** novo item não instala nos arquivos originais do jogo.

Os encaixes válidos do modelo são preservados.

> [!NOTE]
> A transferência de pesos de armadura requer um modelo compatível ou um corpo doador verificado; desative a física do modelo e revise os avisos de **Criar plano**.

- Cada seção da malha é limitada a 65,535 vértices.
- As tinturas de modelos importados ficam desativadas por padrão.

Sobreposições instaladas remove uma instalação do CDMW selecionada e preserva as demais.

> [!NOTE]
> Conflitos em arquivos compartilhados e dependências de receitas podem impedir a remoção.

- Mesclar mods grava um pacote DMM separado a partir de pastas de mods compatíveis.

> [!NOTE]
> Conflitos bloqueiam a exportação.

1. Use o pacote mesclado no lugar dos pacotes de origem.

- Verificar mods após atualizações do jogo compara os originais registrados com o jogo atual.

1. Revise os conflitos antes de gravar um pacote DMM atualizado separado; os mods de origem e os arquivos do jogo permanecem inalterados.

> [!NOTE]
> Os efeitos são visualizações aproximadas e não adicionam dano elemental.

> [!WARNING]
> **Criar** o mod ou iniciar o jogo com sucesso não confirma se o item pode ser equipado, nem sua aparência, atributos ou comportamento em uma partida salva.

<a id="new_item_studio-1"></a>

### Modelo

1. Comece com um modelo da mesma família de equipamentos.
1. Mantenha seu modelo original para um primeiro teste, defina um nome, escolha uma loja compatível e crie um pacote separado.

- Isso verifica identidade e distribuição antes de adicionar geometria importada, materiais ou efeitos.

<a id="new_item_studio-2"></a>

### Identidade

1. Use nome e descrição visíveis para o que o jogador verá.

- Identificadores técnicos automáticos evitam colisões conhecidas; Manuais é uma opção avançada.
- Mudar o nome da pasta do mod altera os metadados do pacote, não a identidade do item.
- Atualizar um pacote independente existente exige preservar explicitamente a identidade do pacote selecionado.

<a id="new_item_studio-3"></a>

### Modelo e posicionamento

1. Importe o modelo com as texturas referenciadas.

- FBX usa o executável do Blender configurado.

1. Confira cada parte e variante; armaduras exigem pesos de skin compatíveis e um modelo ou corpo doador suportado.

> [!NOTE]
> Uma seção não pode exceder 65.535 vértices.

> [!WARNING]
> Uma visualização funcionando, por si só, não comprova compatibilidade de exportação.

1. **Mover**, **Girar** e **Escala** selecionam os manipuladores da visualização.

- Os campos numéricos permitem valores exatos; **Escala uniforme** mantém as proporções ao alterar um eixo.

1. Confira personagem de referência, tamanho e fixação de vários ângulos.
1. Escolha **Aplicar posicionamento** antes de **Criar plano** e aplique novamente após mudar o modelo importado ou seu posicionamento.

- A aparência pertence à variante de modelo selecionada.

1. Revise separadamente materiais, texturas, brilho, transparência e ícone.

- Tingimentos de modelos importados começam desativados.

> [!NOTE]
> - Transparência suave e recortes pintados exigem sombreadores diferentes; superfícies transparentes sobrepostas e transmissão não suportada podem aparecer de outra forma no jogo.
> - O jogo não exibe o brilho em partes translúcidas.

1. Confira os avisos de materiais do plano.

<a id="new_item_studio-4"></a>

### estatísticas e preços

1. Compare os valores brutos com o modelo antes de alterá-los.

- Preços e dados de aprimoramento são separados da aparência.

> [!WARNING]
> Estatísticas avançadas, níveis extras e bônus são experimentais; um número aceito pelo editor não prova que o jogo o interpreta como esperado.

- Categoria, Nível necessário e Durabilidade máxima herdam o modelo até serem alterados.
- **Redefinir** restaura a herança.

> [!WARNING]
> São valores internos do jogo; estruturas indisponíveis ficam desativadas e os efeitos no jogo não foram verificados.

> [!NOTE]
> Receitas de equipamento sem substituições mantêm a compatibilidade v1; configurações estendidas exigem o leitor v2 correspondente.

- **Configurações** do item adiciona materiais de reparo, regras de itens, recompensas de extração, ações de uso, tempos de recarga, cargas e quantidades com largura completa.

1. Carregue as referências de itens antes de escolher recursos.

- Valores vazios herdam o modelo; listas vazias apagam o conteúdo.

1. Escolha Itens utilizáveis em **Modelo** para os modelos de uso pelo inventário compatíveis; eles mantêm a aparência original.

> [!NOTE]
> As configurações estendidas exigem item.properties versão 2.

> [!WARNING]
> Dependências ausentes e estruturas desconhecidas são recusadas; o comportamento no jogo e nos arquivos salvos não foi verificado.

- Atributos e habilidades passivas permite editar contadores de regeneração e parâmetros brutos dependentes do nível nos níveis de melhoria existentes.

1. Carregue as referências de itens, adicione ou remova entradas de atributos e edite as habilidades passivas do equipamento e seus níveis.

- Valores vazios herdam o modelo; **Redefinir** restaura a herança.
- As listas de habilidades passivas podem ser herdadas ou explicitamente esvaziadas.

> [!NOTE]
> - Essas configurações exigem item.stats versão 1.
> - Referências ausentes de estado ou habilidade são recusadas.

> [!WARNING]
> Os parâmetros dependentes do nível são bytes brutos, não bônus fixos; seu significado no jogo não foi verificado.

- Inventário e consumíveis permite editar opções de consumo, IDs brutos de tipos e tags, espaços de reserva e elegibilidade de materiais.
- Marque Substituir para trocar uma lista; uma lista marcada vazia a apaga.
- Separe as entradas com ponto e vírgula.
- Reservas usam espaço:condição; grupos usam grupo:valor bruto.
- Pilha máxima aceita inteiros exatos até 18.446.744.073.709.551.615; em branco herda.

> [!NOTE]
> - Pilhas maiores e alterações de inventário exigem item.inventory versão 1.
> - Referências ausentes de materiais ou reservas são recusadas.

> [!WARNING]
> IDs, enumerações, parâmetros de grupo e efeitos no jogo e nos salvamentos continuam sem verificação.

- Definição ampliada de item agrupa texto e conhecimento, itens vinculados e conjuntos, indicadores, equipamento e afiação, apresentação e campos de mundo e economia.

1. Carregue referências de definição, selecione um campo e marque Substituir campo selecionado.

- Edite Valor; selecione listas para adicionar entradas ou linhas para removê-las.
- Desmarque para herdar; uma lista substituída vazia limpa o conteúdo.

> [!NOTE]
> - Descrições secundárias precisam de um item de origem com uma descrição secundária existente; idiomas sem substituição usam inglês ou texto de origem.
> - Estas configurações exigem item.definition versão 1 e preservam os pacotes anteriores.
> - Referências ausentes ou ambíguas são recusadas.

> [!WARNING]
> Seletores brutos, identificadores monetários, roteamento, unidades de reaparecimento e efeitos no jogo e nos salvamentos continuam não verificados.

- Comportamento adicional do item abrange classificação, vínculos, metadados, padrões de saque, páginas e inspeção, eventos de inventário, encaixe, moeda, ícones e prefabs condicionais.

1. Carregue as referências de comportamento, escolha um campo e marque Substituir campo selecionado.

- Edite Valor; adicione ou remova entradas de listas.
- Ativar seção cria dados opcionais; remover a raiz os limpa.
- Desmarque para herdar.

> [!NOTE]
> Essas configurações exigem item.behavior versão 1.

- Referências aninhadas de itens e recursos são verificadas.

> [!WARNING]
> O significado de seletores, hashes, bits do deslocamento ao descartar, unidades monetárias e efeitos no jogo e nos saves continua sem verificação.

- Gravar pacote para item existente exporta as configurações atuais de combate e item do modelo selecionado sem criar um plano de item novo.
- Mantém a identidade existente e não aloca novos IDs de item.
- Aparência, nomes de itens novos e posicionamento em lojas usam a exportação normal de itens novos.

> [!NOTE]
> - Edições de itens existentes exigem item.overrides versão 1 e fontes correspondentes.
> - Campos compatíveis são combinados; substituições conflitantes e alterações em registros emprestados são recusadas.
> - Selecione referências de tradução existentes; novos textos traduzidos exigem um item novo.

Dados auxiliares opacos e buscas em execução continuam sendo dependências de origem.

<a id="new_item_studio-5"></a>

### Efeitos e vantagens

1. Explore os efeitos, filtre por categoria ou comportamento temporal e confira o efeito selecionado na visualização posicionada.
1. Revise camadas, emissores e pontos de fixação, depois aplique as alterações pendentes antes de planejar.

- Efeitos visuais e vantagens de jogabilidade são separados.

> [!WARNING]
> Mantenha o limite padrão de quatro vantagens, salvo para testar intencionalmente o limite experimental maior.

> [!NOTE]
> As partículas do tipo sprite ignoram referências a malhas não utilizadas, para que arquivos de malha ausentes não as ocultem.

- As partículas de malha mantêm sua geometria.
- Rastros em fita e trajetórias de emissores em movimento não são totalmente simulados.
- Partículas que dependem de um emissor principal não aparecem quando a quantidade de partículas geradas por ele é zero.
- Partículas de vida infinita, como a chama de Torch 4, permanecem na visualização onde termina sua vida definida e continuam reproduzindo sua animação; não foi decifrado como o jogo as move depois disso.
- Ciclo, ativado por padrão, reproduz novamente os efeitos que tocam uma só vez.

<a id="new_item_studio-6"></a>

### Distribuição

1. Escolha como o jogador obtém o item: loja, receita, recompensa ou grupo de itens compatível.
1. Confira quantidades, preços, ingredientes e dependências.

> [!WARNING]
> Alterações de receitas e recompensas continuam experimentais.

- Um registro válido sem uma forma funcional de distribuição pode nunca ficar disponível durante o jogo normal.

<a id="new_item_studio-7"></a>

### Saída

1. Escolha o tipo de saída e qualquer mod existente usado como base e depois selecione **Criar plano** abaixo do estado do plano em Destino.
1. Leia as adições previstas, dependências, avisos e erros que bloqueiam a operação.

- Alterações no item, no mod existente usado como base ou na escolha do pacote de item descartam o plano, e o estado informa o motivo.
- A pasta de saída, o gerenciador, o nome do mod e o número da pasta de sobreposição são aplicados na gravação e mantêm o plano.

> [!NOTE]
> **Criar plano** apenas lê; exportar uma pasta, gravar um pacote e instalar uma sobreposição são ações separadas.

> [!WARNING]
> - **Pasta do mod** oferece CDUMM, JMM e, dependendo da compilação, DMM, com ZIP opcional.
> - DMM foi reativado para testes com um gerenciador atualizado; a preservação de novos itens e texturas ainda precisa de verificação no jogo.
> - Compilações antigas desativam essa opção.
> - Confira versões instaladas e notas de versão antes de escolhê-la.

1. **Adicionar a um mod existente** amplia deliberadamente um pacote selecionado.

- **Incluir itens montados em um novo mod** copia itens compatíveis das sobreposições instaladas para um pacote separado.

1. Confira todos os itens e arquivos incluídos e siga as instruções geradas de substituição e reversão, em vez de ativar os pacotes originais e o combinado ao mesmo tempo.

Pacote de item independente grava um pacote portátil de autoria .cditem, não um arquivo do jogo.

> [!WARNING]
> Adicione-o em Gerenciamento de mods, confira **Aplicar alterações** e use a forma experimental de inicialização documentada.

A instalação física é uma ação avançada separada.

> [!NOTE]
> Conflitos de propriedade não resolvidos, dependências ausentes e módulos não suportados continuam bloqueados.

> [!WARNING]
> Em Arquivos compartilhados, analise os itens independentes instalados nos arquivos, ative JSON de campos DMM V3 (experimental) e escolha Exportar itens instalados.

- Mesclar mods oferece a mesma opção para exportações semânticas preservadas.
- A opção começa desativada.

> [!NOTE]
> Apenas modelos e ícones existentes são compatíveis; alterações não compatíveis são recusadas.

- Novas linhas de estoque são acrescentadas ao final.

1. Importe ou exporte novamente cdmw-source/cdmw-semantic.cditem pelo CDMW para preservar as identidades originais, os IDs atribuídos e as evidências de dependências.

Ative o pacote DMM no lugar de suas contribuições originais.

> [!NOTE]
> O DMM não exige hashes de origem na montagem: exporte novamente após atualizações do jogo e confira o registro.

> [!WARNING]
> A montagem no DMM, o comportamento no jogo e a compatibilidade de saves continuam sem verificação.

<a id="new_item_studio-8"></a>

### Solução de problemas

- A primeira leitura dos arquivos depois que o jogo ou um mod os altera verifica o catálogo de arquivos em cache em relação aos arquivos de índice do jogo.
- Isso pode levar até um minuto em uma unidade lenta; as leituras seguintes reutilizam o resultado até que os arquivos mudem novamente.

- Se **Criar plano** informar alterações não aplicadas, volte à etapa do modelo ou efeito e aplique-as.
- Para texturas ausentes, confira as dependências de importação.
- Para saídas indisponíveis, leia os requisitos do gerenciador escolhido.

> [!NOTE]
> Diferencie modelo original, arquivos de trabalho, pacote exportado e recibo de instalação para que a recuperação não dependa da sessão de visualização.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

[↑ Conteúdo](#contents)

---

<a id="guide-model-library"></a>

## Biblioteca de modelos

<a id="model_library"></a>

- **Biblioteca de modelos** mantém a descoberta de modelos reutilizáveis ​​separada da inspeção de arquivos.
- Analise os locais configurados, inspecione a visualização e os metadados disponíveis e, em seguida, escolha **Usar em Criar novo item** para levar o modelo resolvido ao fluxo de criação guiado.

- **Espelhar** e **Local** alternam entre o catálogo do espelho e suas próprias pastas de modelos. **Fontes** mostra as configurações do catálogo ou as pastas da visualização atual, e **Filtros** adiciona filtros de licença, criador, formato e por coluna. Ambos os painéis podem ser ocultados.
- Use filtros e visualize antes de selecionar uma fonte; a biblioteca não sobrescreve silenciosamente um recurso fornecido.
- Modelos que exigem download ou importação são resolvidos antes que **Criar** novo item abra sua etapa de **Modelo**.
- O posicionamento, a revisão de materiais, o planejamento de saída e qualquer decisão que altere o arquivo permanecem em **Criar** novo item.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ Conteúdo](#contents)

---

<a id="guide-item-icons"></a>

## Criador de ícones

<a id="icon_creator"></a>

**Criador de ícones** transforma uma imagem de origem em um recurso de ícone de item usando um destino de arquivo compatível como formato e autoridade de caminho.

- Escolha ou envie uma imagem, verifique seu ajuste e use as dimensões do ícone de destino e o contrato DDS.
- Gere um pacote de substituição para um ícone existente ou permita que **Criar** novo item use o resultado para uma nova identidade de equipamento.
- Editor de Textura pode enviar um resultado achatado diretamente para Criador de ícones a partir de seu **Enviar para** menu.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/item_icons/README.md)

[↑ Conteúdo](#contents)

---

<a id="guide-mesh-editor"></a>

## Editor de malha

<details>
<summary>Índice da documentação</summary>

- [Abrir e editar uma malha](#mesh_editor-1)
- [Partes](#mesh_editor-2)
- [Importar substituições](#mesh_editor-3)
- [Experimentos de materiais](#mesh_editor-4)
- [Parâmetros de vértices](#mesh_editor-5)
- [Perfis de tecido criados](#mesh_editor-6)
- [Ferramentas de cabelo (experimental)](#mesh_editor-7)
- [Rig e pesos](#mesh_editor-8)
- [Transformação e ajuste](#mesh_editor-9)
- [Concluir edição de malha](#mesh_editor-10)
- [Rascunhos salvos e mods criados](#mesh_editor-11)
- [Exportar arquivo de malha](#mesh_editor-12)
- [Criar mod](#mesh_editor-13)
- [Atalhos de teclado](#mesh_editor-14)

</details>

<a id="mesh_editor"></a>

**Editor de malha** abre arquivos suportados ou malhas locais no editor Rust/D3D12 integrado.

> [!NOTE]
> Um auxiliar ausente ou incompatível bloqueia a edição e oferece Nova tentativa.

<a id="mesh_editor-1"></a>

### Abrir e editar uma malha

- Escolha **Abrir no Editor de malha** para um PAC, PAM ou PAMLOD compatível. A geometria importada usa a rota **Free Edit** disponível.
- Use seleção, transformações, pincéis, topologia, limpeza, normais, UVs, camadas e Transformação e ajuste quando estiverem habilitados. Cada controle desabilitado explica sua limitação.
- **Exact Game Asset** preserva registros de origem protegidos. **Free Edit** permite alterações de geometria suportadas para uma nova saída validada.
- As Camadas Geométricas também funcionam em Exato para arquivos PAC: Copiar Seleção e Colar Nova Camada; ao concluir, cada cópia é gravada na Parte do jogo de onde veio, somente no nível de detalhe máximo. Uma cópia precisa ficar dentro dos limites dessa Parte; PAM, PAMLOD e Archive Refit precisam de **Edição livre** para geometria nova.
- **Saída**, ao lado de Concluir **Editar** Malha e no topo de Ferramentas, mostra o caminho que a conclusão segue. Abra-a para alternar entre Exact e **Free Edit**, escolher uma pasta de pacote do **Free Edit** ou abrir um pacote no CDMW.
- Edições e Desfazer/Refazer permanecem em sessão isolada até que **Concluir edição de malha** valide e publique o resultado. Execute a validação novamente antes de exportar a revisão alterada.

1. Use **Orbitar** para navegar sem editar: arraste com o botão direito para orbitar, com o central para deslocar a vista e use a roda para ampliar ou reduzir.

- **Ajuste** enquadra toda a malha; **Enquadrar seleção** enquadra a seleção.
- **Sólido (texturizado)** exige materiais resolvidos.
- Sólido + Aramado, **Raio X**, **Normais**, **Limites** e **Ossos** oferecem vistas de inspeção.

<a id="mesh_editor-2"></a>

### Partes

1. Abra **Partes** para encontrar **Cores por parte** e **Cores por ilha** acima das duas listas.

- Essas opções também ficam em Janela de visualização > Exibição e funcionam fora de Transformação e ajuste.
- As amostras de cor identificam partes e ilhas; desative a opção de cor ativa para voltar à exibição normal.

- **Cores por ilha** se aplica na visualização de edição e mantém inalterados a seleção, os ajustes pendentes, as texturas e as exportações.
- A nova geometria local permanece cinza até que os dados das ilhas sejam atualizados.

- **Abrir Partes ao passar o mouse** fica abaixo das opções de cor em **Partes** e vem desativado.
- Ative-o para abrir a lista ao passar o mouse sobre uma superfície visível; as preferências salvas são mantidas.

1. As listas abertas continuam destacando e mostrando os nomes correspondentes, mantendo a aba **Partes** ou **Ilhas de malha** escolhida.

- A seleção e os ajustes pendentes não mudam.

- Passe o mouse sobre o nome de uma ilha em **Ilhas de malha** ou Transformação e ajuste > Escolher ilhas de malha para destacar apenas essa ilha na visualização.
- Passe o mouse sobre uma ilha visível na visualização para destacar e mostrar seu nome nas listas abertas.

1. Afaste o ponteiro para remover o destaque.

- A seleção e os ajustes pendentes não mudam; a geometria oculta permanece oculta.

- **Ver** oculta a geometria apenas na visualização; **Mod** ou **Incluir** controlam sua inclusão na saída.

1. Use **Visualização de saída** para conferir o resultado preparado.

- **Ilhas de malha** trata partes desconectadas dentro de uma parte.

> [!NOTE]
> Correspondências de LODs inferiores não suportadas bloqueiam a exclusão em vez de adivinhar quais triângulos devem desaparecer.

<a id="mesh_editor-3"></a>

### Importar substituições

1. Use **Import Replacement...** para uma malha inteira do arquivo ou partes selecionadas.

- Mapeie cada parte importada e escolha os materiais originais ou os materiais e texturas importados.

- As importações mantêm o tamanho e a posição decodificados.
- **Fit** to Original é opcional; **Redefinir** posicionamento restaura o posicionamento importado.
- **Mod** controla o que será exportado, independentemente da visibilidade.

> [!WARNING]
> - Malhas com aparência neutra mostram um aviso Experimental; as importações e a inclusão no mod ficam disponíveis sem um botão adicional de ativação.
> - A posição, a escala ou a animação podem estar incorretas no jogo.

Os modelos importados mantêm seu posicionamento; a exportação inverte a transformação de exibição neutra usando os pesos de skin transferidos.

> [!NOTE]
> Geometria inválida e dependências ausentes continuam bloqueando a saída.

- **Visualização de saída** mostra o resultado preparado.
- Finalize, valide e use **Criar mod** para incluir os arquivos auxiliares necessários.
- Os rascunhos preservam geometria, partes incluídas, materiais e posicionamento.

A substituição aceita um arquivo PAC, PAM ou PAMLOD compatível por vez.

> [!NOTE]
> Remova primeiro os vínculos ativos de Transformação e ajuste; estruturas incompatíveis ou dependências ausentes bloqueiam **Aplicar**.

<a id="mesh_editor-4"></a>

<details>
<summary><strong>Experimentos de materiais</strong></summary>

1. Abra **Partes** no topo do inspetor e selecione as partes ali.
1. Escolha **Voltar ao inspetor** e depois abra **Brilho**, Translucidez ou **Experimentos de shader** nos respectivos títulos do inspetor.

- A página **Partes** substitui o inspetor, então essas seções ficam ocultas enquanto ela estiver aberta.
- **Ilhas de malha** é uma aba separada na página **Partes**.
- As opções compatíveis dependem do shader de origem capturado e das dependências de materiais.

> **ℹ️ Informações**
>
> O jogo não exibe brilho em partes translúcidas.

1. **Aplicar** prepara a edição; Restaurar e Desfazer/Refazer recuperam configurações anteriores.

- Conclua, valide e use **Criar mod** para incluir os arquivos auxiliares de materiais.

- **Partes** que compartilham um invólucro de material precisam de configurações iguais.
- Restaure as sobreposições incompatíveis antes de escolher outro experimento.
- As visualizações aproximam os shaders do jogo; refração, iluminação e animação podem ser diferentes no jogo.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Parâmetros de vértices</strong></summary>

1. Abra Dados da malha > **Parâmetros de vértices** e selecione vértices, arestas, faces ou partes.
1. Inspecione **Posição**, **Coordenadas UV**, **Normais** e **Pesos de skin**, informe alterações compatíveis e escolha **Aplicar** para confirmar o lote como uma única etapa de Desfazer.

- **Descartar** limpa as entradas pendentes.

> **ℹ️ Informações**
>
> - A edição depende do formato, LOD, mapeamento de origem e suporte à saída.
> - Canais não compatíveis são somente leitura; um lote rejeitado não altera vértices.
> - UV1 e cores de vértices não são editáveis.
> - **Editar** pesos exige uma estrutura PAC LOD0 Exata compatível e uma paleta óssea resolvida; a ferramenta separada Rig & Weights continua oculta.

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Perfis de tecido criados</strong></summary>

**Visualização**

1. Abra Dados da malha > Tecido > Perfil de tecido criado e escolha uma variante capturada.

> **ℹ️ Informações**
>
> **Usar perfil na visualização** carrega os valores iniciais compatíveis; os controles da visualização não alteram o mod.

**Editar**

1. Em **Editar perfil para mod**, escolha o grupo de atribuição compartilhado e o perfil de origem; selecione os valores brutos a sobrescrever.

- **Aplicar edição de perfil** e **Restaurar atribuição de perfil** aceitam Desfazer/Refazer.

> **ℹ️ Informações**
>
> Finalizar e **Criar mod** incluem o perfil clonado, o catálogo e a atribuição do arquivo auxiliar; uma exportação PAC única não pode conter esses arquivos.

> **ℹ️ Informações**
>
> A variante ativa do jogo não é inferida.

> **⚠️ Aviso**
>
> **Editar** perfis não cria guias de tecido nem vínculos ósseos, e o movimento da visualização não comprova o comportamento no jogo.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Ferramentas de cabelo (experimental)</strong></summary>

> **⚠️ Aviso**
>
> As Ferramentas de cabelo para Kliff, Damiane e Oongka são experimentais.

**Criar** começa com um couro cabeludo vazio de referência; **Editar** carrega um penteado existente.

> **⚠️ Aviso**
>
> O cabelo e o movimento não foram testados no jogo e podem não funcionar corretamente.

- **Draw** oferece **Freehand**, **Straight**, **Arc** e **Circle**.

1. Use **Stroke smoothing**, **Bend**, **Follow scalp** e **Move reach** para controlar a forma.

- Ctrl permite desenhar temporariamente longe do couro cabeludo enquanto as colisões continuam ativas.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Rig e pesos</strong></summary>

> **ℹ️ Informações**
>
> Rig & Weights está temporariamente oculto na barra de ferramentas.

Sua implementação foi mantida.

</details>

<a id="mesh_editor-9"></a>

### Transformação e ajuste

1. Para um item existente, comece por **Abrir no Editor de malha**.
1. Carregue ou atribua o corpo controlador, carregue as roupas, selecione suas partes e vincule-as.
1. Confira o ajuste em punhos, axilas, cintos e detalhes finos.
1. **Redefinir** descarta a visualização; **Bake** a mantém.

- **Ajuste** altera a geometria, não o esqueleto nem a animação.

- **Bake** é a última etapa de Transformação e ajuste, não a exportação.
- Depois de **Bake**, o painel indica as próximas etapas: escolha **Concluir edição de malha** no canto superior direito e depois **Criar mod** na página que abrir.
- Com a saída **Edição livre**, **Concluir edição de malha** salva o pacote diretamente.

- Ajustar todas as roupas ativadas inicia novas configurações com ajuste de 100% e mantém as escolhas explícitas de partes e ilhas da malha.
- As camadas de tecido permanecem separadas; acessórios sólidos reconhecidos e laços presos mantêm a forma.

1. Use Componente rígido para detalhes duros não reconhecidos.

> [!NOTE]
> - Os nomes dos materiais, por si só, não determinam a rigidez.
> - Superfícies excluídas não afetam o ajuste.

1. **Redefinir** descarta a visualização; **Bake** a mantém.

- Para roupas carregadas do arquivo do jogo, o ajuste também usa o corpo para o qual foram criadas, encontrado pelo esqueleto.
- Ele leva esse corpo ao atual e aplica a diferença a todas as camadas juntas, mantendo caimentos soltos, a ordem das camadas e as peças rígidas.
- O painel mostra o corpo usado.

1. Desative "**Usar o corpo original**" para ajustar apenas ao corpo atual.

> [!NOTE]
> Enquanto o corpo original é usado, o ajuste não muda o quanto o tecido acompanha o corpo.

- Muitos conjuntos deixam espaço para roupas usadas por baixo.
- Aproximar da pele fecha essa parte do espaço próprio do conjunto até o corpo, até a folga definida, enquanto o corpo original é usado.
- As camadas de cima acompanham, e o tecido pendurado bem afastado do corpo mantém o caimento.
- Em 0%, o padrão, o conjunto fica como foi feito.

> [!NOTE]
> Se o ajuste não puder usar o corpo original, uma linha abaixo de **Ajuste todas as roupas ativadas** explica o motivo; esse ajuste usou apenas o corpo atual.

- Esse ajuste também dá ao tecido próximo à pele os pesos de skin do corpo atual, para que ele se mova com este corpo e não com aquele para o qual foi criado.

> [!NOTE]
> - O tecido feito para cair solto, como uma capa ao lado do braço, mantém os próprios pesos, e cada parte rígida ou parte pequena fechada recebe um único conjunto, então não se dobra.
> - **Partes** cujo arquivo do jogo não consegue guardar pesos novos mantêm os seus, e o ajuste informa quais são.

1. Desative "**Usar os pesos do corpo**" para manter os pesos do conjunto.

- Com o ajuste máximo, o tecido na cintura acompanha o contorno do corpo e os cintos flexíveis se ajustam sobre ele.
- Defina adagas e outras peças duras como Componente rígido para que acompanhem a superfície ajustada que as sustenta sem se curvar.

- As bordas dobradas mantêm a largura original enquanto o tecido se ajusta ao corpo e às outras camadas.
- As costuras correspondentes entre materiais permanecem unidas.
- Verifique todos os lados antes de Assar; fixações incompatíveis podem impedir um ajuste seguro.

O reajuste preserva o sombreamento suave nas emendas de texturas e materiais sem arredondar bordas intencionalmente duras.

> [!NOTE]
> Ele não adiciona polígonos: contornos pouco detalhados e dobras originais podem continuar angulares.

Formas incompatíveis ainda podem exigir edições manuais da malha.

- Pequenas tampas podem permanecer unidas a um acessório rígido maior na mesma parte quando as configurações das ilhas coincidem.
- **Configurações**, regiões do corpo ou máscaras de proteção diferentes mantêm as ilhas independentes.

- Ajustes grandes e alterações nos controles deslizantes corporais podem levar até 90 segundos.

1. Verifique punhos, axilas, cintos e detalhes finos antes de usar **Bake**; dobras complexas ainda podem precisar de ajustes manuais.

- Desfaça uma aplicação ruim ou recarregue as malhas originais antes de ajustar novamente.

1. Ao ajustar e remover partes, uma sequência confiável é ajustar, conferir, **Bake**, **Concluir edição de malha** e depois **Iniciar próxima edição**.

- Exclua as partes indesejadas nessa próxima rodada de edição e crie o mod.

> [!NOTE]
> Topologia não suportada continua não suportada após reabrir.

- Corpo e roupas mantêm separados seus caminhos originais de arquivo.

<a id="mesh_editor-10"></a>

### Concluir edição de malha

> [!IMPORTANT]
> - **Concluir edição de malha** aceita uma revisão validada no CDMW.
> - Não grava uma pasta de mod nem instala uma sobreposição.
> - Para uma malha aberta pelo Navegador de arquivos, também salva um rascunho que você pode continuar depois de reiniciar o CDMW.
> - **Criar mod** pode reutilizar essa validação até outra edição mudar a revisão.
> - **Edição livre** usa sua própria exportação de pacotes.

- **Retomar edição atual** continua a sessão aceita mantendo a origem original como referência.

1. **Iniciar próxima edição** reconstrói os dados de jogo aceitos como nova base.

> [!NOTE]
> **Adicionar ao Navegador de arquivos** prepara **Resultados editados** para a sessão atual; essas entradas não persistem após reiniciar o CDMW.

<a id="mesh_editor-11"></a>

### Rascunhos salvos e mods criados

- Uma malha aberta pelo Navegador de arquivos salva um rascunho sempre que você escolhe **Concluir edição de malha**, então você pode fechar o CDMW e continuar depois.
- As alterações ainda abertas no editor são salvas quando você as conclui.
- **Criar mod** também guarda o estado de edição junto com o mod.

- Abra **Rascunhos e mods** pela lista de ferramentas. **Continuar trabalho anterior...**, no Editor de malha ou no menu do botão direito de uma malha no Navegador de arquivos, também abre esta página.
- Cada linha mostra quando foi salvo, o nome, o arquivo do jogo, se é um rascunho ou um mod criado, a rodada de edição e se corresponde aos arquivos atuais do jogo.
- Selecione uma linha e escolha **Continuar editando**. O CDMW seleciona o arquivo do jogo no Navegador de arquivos e depois restaura as partes removidas, a configuração de Transformação e ajuste e a forma ajustada.
- Escolha **Nomear rascunho...** no Editor de malha para dar nome ao rascunho aberto e escolher o projeto dele. Em **Rascunhos e mods**, altere um nome, um projeto ou suas notas em Detalhes e depois escolha **Salvar alterações**.
- Escolha **Novo projeto...** para agrupar trabalhos relacionados e depois **Mover para projeto...** para colocar nele os rascunhos e mods selecionados. Excluir um projeto mantém os rascunhos e mods dele.
- Escolha **Duplicar...** para copiar um rascunho e testar uma variação sem alterar o original.
- Escolha **Excluir...** para apagar um rascunho. Para um mod criado, **Remover da lista...** mantém a pasta do mod; use **Abrir pasta** para excluir os arquivos você mesmo.
- Escolha **Adicionar pasta de mod...** para um mod criado por uma versão anterior ou por outra pessoa. **Continuar editando** abre a malha finalizada como uma nova rodada de edição, com os materiais, o esqueleto e as texturas do próprio jogo.

- Ao abrir um arquivo do jogo que já tem rascunhos, o CDMW pergunta antes de carregar qualquer coisa.

1. Escolha Retomar para o rascunho mais recente, Começar do zero para editar o arquivo do jogo ou **Escolher um rascunho...** para selecionar outro.

- Seus rascunhos são mantidos em qualquer caso.

- Se o jogo alterou o arquivo desde que o trabalho foi salvo, o CDMW pergunta antes de continuar a partir da cópia salva da versão anterior do arquivo.
- O histórico de Desfazer/Refazer não é salvo.
- Um salvamento antigo recuperado pode não incluir a edição mais recente.

<a id="mesh_editor-12"></a>

### Exportar arquivo de malha

1. Para editar em outro aplicativo, mantenha o GLB, FBX ou OBJ exportado junto dos arquivos auxiliares do CDMW.

- O retorno exato exige identidade estável de vértices e juntas; modificadores que alteram a topologia podem invalidá-lo.
- No Blender, preserve os atributos _CDMW_VERTEX_ID para GLB ou a camada UV CDMW_VERTEX_ID para FBX, exporte as malhas e a armação pretendidas e inclua todas as influências dos ossos.

1. Siga o guia de intercâmbio editável para configurações específicas de cada formato.

<a id="mesh_editor-13"></a>

### Criar mod

**Criar mod** inclui os arquivos auxiliares gerados necessários.

> [!NOTE]
> A exportação de uma única malha pode ficar indisponível se esses arquivos não puderem acompanhá-la.

- Pastas de saída e ZIPs existentes não são sobrescritos.
- Se o resultado for incerto, confira a saída final antes de tentar novamente com outro destino.

- Depois de um **Ajuste**, **Criar mod** deixa de fora o corpo ao qual a roupa foi ajustada, também em uma passada de edição posterior, assim o mod altera apenas a roupa e outros mods de corpo continuam funcionando.
- Instalar como sobreposição também o deixa de fora.
- Para incluir também as alterações que você fez no corpo, ative **Incluir o corpo** na janela **Criar mod**.

1. Para verificar uma exportação, reabra a saída realmente concluída com suas dependências e compare uma edição conhecida.

> [!NOTE]
> Abrir a entrada original do arquivo ou retomar o editor ativo não relê os bytes exportados.

- A aparência da visualização e a validação do pacote continuam separadas dos testes no jogo.

- **Exportar arquivo de malha** grava um ativo reconstruído separado. **Build Mod** grava um pacote de gerenciador solto ou um pacote de grupo de arquivos DMM.
- Instalar como sobreposição requer revisão, confirmação, jogo fechado e recuperação verificada. Restaurar a última instalação de sobreposição usa o recibo salvo.

1. Use Texturas para editar texturas; Aparência do cabelo também oferece um fluxo dedicado à edição DDS.
1. Use **Criar** novo item para uma nova identidade de equipamento e Posicionamento e animações para posicionar equipamentos.

Editor de malha segue o idioma selecionado para a interface.

> [!NOTE]
> A disponibilidade das ferramentas ainda depende do formato de origem, do LOD selecionado e da forma de saída.

<a id="mesh_editor-14"></a>

### Atalhos de teclado

- Clique primeiro na janela de visualização para que o editor receba as teclas.
- Os atalhos aguardam enquanto você digita em um campo de texto, e uma tecla não faz nada onde o botão dela não está disponível.

- Ferramentas: Q Selecionar, G **Mover**, R **Girar**, S **Escala**, Shift+G Agarrar, Shift+S Suavizar, I Inflar, P Beliscar, Shift+W **Dobrar**.
- Seleção: 1, 2 e 3 escolhem Vértice, Borda e Face. B escolhe Retângulo e C escolhe Pincel. A seleciona tudo, Alt+A limpa a seleção, Ctrl+I a inverte e L seleciona elementos vinculados. Ctrl com mais ou menos do teclado numérico aumenta ou reduz a seleção. Shift+Z alterna entre Visível e **Raio X**.
- Segure Shift ao selecionar para adicionar; um Shift+clique alterna um elemento. Segure Ctrl para subtrair. A configuração Operação não muda.
- Visualização: F ou o ponto do teclado numérico enquadra a seleção e Home ajusta a malha. As teclas 1, 3 e 7 do teclado numérico mostram frente, direita e topo; adicione Ctrl para trás, esquerda e base.
- Histórico: Ctrl+Z desfaz; Ctrl+Shift+Z ou Ctrl+Y refaz. Delete remove a seleção, ou o cabelo selecionado em Ferramentas de cabelo.
- Esc cancela um gesto, depois fecha o painel flutuante da frente e depois volta para **Orbitar**.

- Para mudar uma tecla, escolha Atalhos de teclado... em Janela de visualização ou em Ferramentas de cabelo.
- Clique em um atalho e pressione as novas teclas; Esc cancela e Backspace o remove.
- Uma tecla já em uso passa para o novo comando.
- **Redefinir** tudo restaura os padrões.
- Páginas, as outras formas de seleção, as opções de Operação e as ferramentas de cabelo começam sem teclas.
- As alterações são mantidas para as próximas sessões.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Conteúdo](#contents)

---

<a id="guide-placement-and-animations"></a>

## Posicionamento e animações

<a id="placement_studio"></a>

**Posicionamento e animações** é o espaço de trabalho focado para alterar a posição de uma arma ou peça de armadura e como sua rota de animação de saque/guarda se comporta.

- Revisar o alvo na viewport, ajustar os valores de posicionamento suportados e direcioná-lo para outro soquete compatível.
- **Redefinir** o alvo para referências de animação de desenho/arrasto suportadas sem apresentar a criação de animação completa não suportada como segura.
- Escolha Preparar visualização, compare Antes e Depois e inspecione Detalhes e arquivos exatos. As verificações distinguem Aprovado, Aviso, Não verificado e Bloqueado; o comportamento de tempo de execução não suportado permanece não verificado.
- O pacote revisou as alterações para CDUMM, DMM ou JMM; trocas de grafos não suportadas ou edições binárias de comprimento variável permanecem fora do fluxo de trabalho delimitado.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#placement--animations)

[↑ Conteúdo](#contents)

---

<a id="guide-textures"></a>

## Texturas

<details>
<summary>Índice da documentação</summary>

- [Texturas](#workflow_overview)
- [Guias do Fluxo de trabalho de textura](#texture_workflow_guides)
- [Texturas: Editar](#texture_editor)
- [Texturas: Substituir](#replace_assistant)
- [Texturas: Recolorir](#texture_recolor)
- [Revisar e exportar](#compare_review)
- [Perfis de fluxo de trabalho](#workflow_profiles)
- [Regras ordenadas](#workflow_rules)
- [Arquivos correspondentes](#workflow_matched_files)
- [Saída DDS e preparação](#dds_output)
- [Upscaling e back-ends](#upscaling_backends)
- [Perfis do planejador](#workflow_planner_profiles)
- [Caminhos do planejador](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

### Texturas

**Texturas** mantém os mesmos documentos, camadas, histórico, seleção e vínculos com os DDS originais ao editar, substituir, recolorir e ampliar.

- **Editar**: adicione imagens ou abra um projeto existente e use o editor em camadas.
- **Substituir**: abra uma pasta de arquivos PNG/DDS editados externamente, encontre os originais automaticamente e crie um mod. **Recarregar pasta** atualiza o lote; Remover selecionados e Limpar tudo o gerenciam sem editar cada arquivo.
- **Recolorir**: adicione uma pasta de mod ou ZIP, selecione texturas ou cores de materiais compatíveis e revise um modelo.
- **Aumentar resolução**: examine a raiz de DDS originais configurada ou use os recursos atuais, configure caminhos de saída, perfis, regras e um mecanismo e visualize a política.
- **Revisar e exportar**: escolha exportação de imagens editadas, correspondências de substituição, pacotes recoloridos ou saída ampliada. Originais ambíguos exigem uma associação explícita.

- As tarefas em lote preparam as saídas e só as publicam após o sucesso.
- Cancelamentos ou falhas preservam a saída anterior.
- Essas exportações não modificam os mods de origem nem os arquivos do jogo.

<a id="texture_workflow_guides"></a>

### Guias do Fluxo de trabalho de textura

#### Reconstruir DDS sem aumento de escala

1. Definir **Raiz DDS original**, **Raiz PNG**, e **Raiz de saída**. O auxiliar DDS nativo incluído é selecionado automaticamente.
1. Definir back-end para **Desativado**.
1. Coloque os arquivos PNG editados em **Raiz PNG** usando caminhos relativos correspondentes.
1. Uso **Digitalizar**, então **Política de visualização**, então **Começar**.

#### Teste de upscale Direct NCNN

1. Configure o executável NCNN e a pasta do modelo.
1. Comece apenas com conteúdo colorido/IU/emissivo ou atribua regras de caminho exato para os arquivos que você deseja testar.
1. Use um valor de bloco modesto se a VRAM for limitada. Se o back-end falhar, reduza o tamanho do bloco antes de alterar os modelos.
1. Revise em Comparar e só então expanda o filtro.

#### Use perfis para uma pasta mista

1. Crie ou duplique perfis de fluxo de trabalho para cores visíveis, mapas técnicos somente de preservação e quaisquer necessidades especiais de saída DDS.
1. Adicione regras glob amplas para famílias de sufixos comuns perto do topo.
1. Uso **Arquivos correspondentes** para criar regras de caminho exato para exceções próximas à parte inferior.
1. Abrir **Política de visualização** e confirme a coluna de ação final antes de executar.

<a id="texture_editor"></a>

### Texturas: Editar

**Texturas > Editar** oferece camadas, máscaras, seleções, bloqueio de canais, pincéis, clonagem/correção, borrão, nitidez e suavização.

- Ao alternar para Recolorir ou Aumentar resolução, as sessões, o histórico, os DDS originais e os vínculos de destino são mantidos.

1. Use **Revisar e exportar** para saída DDS, PNG, projeto ou pacote de substituição.

- O envio ao Criador de ícones continua disponível.
- As restrições de mapas técnicos continuam válidas.

<a id="replace_assistant"></a>

### Texturas: Substituir

1. Abrir **Texturas > Substituir**.

- **Abrir pasta** substitui o trabalho compartilhado de texturas por arquivos PNG/DDS de uma pasta e suas subpastas.
- **Recarregar pasta** lê novamente essa pasta após edições externas; **Adicionar arquivos** adiciona arquivos.
- Carregamentos de pastas cancelados, malsucedidos ou vazios mantêm o lote atual.

1. Selecione linhas para **Remover selecionado**, ou use **Limpar tudo**.

- As caixas de seleção controlam o que será exportado.
- O fechamento dos documentos do editor pede confirmação apenas uma vez; os arquivos de origem e os pacotes anteriores são preservados.

1. Em **Associar originais automaticamente**, escolha **Arquivos do jogo** para buscar correspondências no arquivo carregado, ou **Pasta DDS local** e **Escolher pasta...** para buscar correspondências em uma pasta e nas subpastas.

- Clique em **Correspondência automática** novamente após adicionar originais.
- A **Arquivo selecionado** linha oferece **Escolher DDS local...** e **Escolher DDS do arquivo...** para atribuir um original a uma substituição.

Resolva os originais ausentes ou ambíguos, escolha um perfil de pacote e crie um pacote de substituição descompactado.

> [!NOTE]
> Os arquivos importados não são abertos no editor.

**Abrir no editor** abre uma textura de forma intencional, e suas edições atuais continuam disponíveis para criar pacotes.

<a id="texture_recolor"></a>

### Texturas: Recolorir

- **Texturas > Recolorir** aceita uma pasta de mod descompactada ou ZIP.
- Seus destinos aparecem na lista de recursos compartilhada.

1. Escolha um modelo e os destinos, visualize o tratamento de cor na tela compartilhada e abra texturas editáveis em **Editar** quando necessário.

- As edições atuais do documento alimentam visualizações e exportações de recoloração.
- Os destinos de cores de materiais mantêm a identidade do arquivo auxiliar.

1. Uso **Revisar e exportar > Pacote de recoloração** para escolher os perfis de gerenciador e a saída.

- As fontes permanecem inalteradas; tarefas malsucedidas preservam a saída anterior.

<a id="compare_review"></a>

### Revisar e exportar

**Revisar e exportar** usa os recursos selecionados e o estado atual do documento.

- **Textura editada**: exporte DDS ou PNG ou salve o projeto em camadas.
- **Correspondências de substituição**: abre a aba Substituir para importar pastas, associar originais e criar pacotes. Escolha explicitamente as correspondências ambíguas.
- **Pacote de recoloração**: escolha um perfil de gerenciador e um local de saída para o modelo de recoloração atual.
- **Pacote com resolução aumentada**: revise o progresso do lote e as configurações de saída.

- A tela compartilhada oferece visualizações do original e dividida.

1. Os resultados exportados continuam disponíveis ao alternar os modos; lotes com falha ou cancelados preservam a saída anterior utilizável.

<a id="workflow_profiles"></a>

### Perfis de fluxo de trabalho

<details>
<summary>Perfis de fluxo de trabalho</summary>

- **Perfis de fluxo de trabalho** são conjuntos de substituição nomeados reutilizáveis.
- Eles são atribuídos por regras ordenadas e substituem apenas os campos preenchidos.
- Os campos em branco herdam as configurações globais atuais do fluxo de trabalho.

#### Perfil selecionado campos

- **Nome**: nome de exibição usado na tabela de regras e arquivos correspondentes tabela.
- **Ação**: força um modo de ação para arquivos correspondentes. `Herdar planejador` permite que o planejador decida; `Aprimorar e reconstruir`, `Reconstruir a partir de PNG`, `Preservar original`, e `Pular` forçar esse resultado.
- **Formato DDS / Tamanho DDS / Mipmaps**: substituições de saída DDS opcionais aplicadas após a correspondência do arquivo.
- **Modelo Direct NCNN / Escala / Bloco / Args extras / Correção posterior**: substituições opcionais de NCNN diretas por arquivo. Isso importa apenas quando o back-end selecionado é direto **Real-ESRGAN NCNN**.

#### Perfis iniciais

- **Cor inicial / Albedo**: linha de base de upscale em lote para texturas de estilo de cores visíveis.
- **Normal inicial**: preservar a primeira linha de base para mapas de normais.
- **Altura / deslocamento inicial**: preservar a primeira linha de base para mapas escalares de altura/deslocamento.
- **Especular inicial**: preservar a primeira linha de base para máscaras escalares do tipo especular.

- Os iniciadores devem ser padrões sensatos, não universais “melhores” respostas.
- Se uma família de arquivos realmente precisar ser reconstruída ou NCNN direta, duplique o iniciador e crie uma variante mais agressiva.

</details>

<a id="workflow_rules"></a>

### Regras ordenadas

<details>
<summary>Regras ordenadas</summary>

- **Regras ordenadas** são avaliados de cima para baixo com **a última correspondência prevalece**.
- Regras de caminho exato e regras glob compartilham uma única lista.

#### Campos de regras selecionados

- **Habilitado**: regras desabilitadas permanecem na lista, mas são ignoradas.
- **Correspondência**: `Padrão glob` corresponde ao nome base ou padrões de caminho relativo; `Caminho exato` tem como alvo um caminho relativo exato.
- **Padrão**: o glob ou caminho relativo exato a ser correspondido.
- **Perfil de fluxo de trabalho**: atribui um dos perfis de fluxo de trabalho reutilizáveis acima.
- **Semântico**: substituição semântica manual opcional, como as `normal:normal` ou `height:displacement`.
- **Perfil do planejador**: substituição opcional do perfil de processamento que altera as suposições do planejador, como compactação preferencial, espaço de cores e comportamento de preservação. Consulte [Perfis do planejador](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#workflow_planner_profiles).
- **Espaço de cores**: substituição opcional de espaço de cores em nível de regra.
- **Política Alfa**: substituição opcional de manipulação alfa em nível de regra.
- **Caminho do planejador**: substituição de caminho opcional que informa ao planejador qual rota intermediária preferir. Consulte [Caminhos do planejador](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#workflow_planner_paths).

#### Notas de autoria

- Coloque regras de família amplas perto da parte superior e correções únicas de caminho exato perto da parte inferior.
- Use o [Arquivos correspondentes](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#workflow_matched_files) única quando você deseja transformar linhas selecionadas em regras de atribuição de caminho exato rapidamente.
- Se não tiver certeza, inspecione o resultado em **Política de visualização** antes de executar **Começar**.

</details>

<a id="workflow_matched_files"></a>

### Arquivos correspondentes

<details>
<summary>Arquivos correspondentes</summary>

**Arquivos correspondentes** é uma tabela ativa para o conjunto de correspondências de fluxo de trabalho atual: arquivos DDS em **Raiz DDS original** que também correspondem ao filtro de pasta/arquivo atual.

#### Colunas

- **Caminho**: caminho relativo dentro da raiz DDS original atual.
- **Semântico**: tipo/subtipo semântico atual inferido ou substituído.
- **Regra**: a última regra ordenada correspondente.
- **Fluxo de trabalho**: o perfil de fluxo de trabalho atribuído, se houver.
- **Saída DDS**: resumo de substituição de saída DDS efetiva.
- **NCNN**: resumo efetivo de NCNN direto para esse arquivo.
- **Ação**: ação final planejada após o planejador, a regra, o perfil, o back-end e a lógica de segurança serem combinados.

- **Atribuir perfil** cria novas regras de caminho exato para as linhas selecionadas.
- Como as regras ordenadas são as que vencem na última partida, essas regras de atribuição únicas são anexadas ao final da lista de regras atual.

</details>

<a id="dds_output"></a>

### Saída DDS e preparação

<details>
<summary>Saída DDS e preparação</summary>

> **ℹ️ Informações**
>
> **Saída DDS** define os padrões globais de reconstrução para arquivos que não recebem uma substituição de perfil de fluxo de trabalho.

- **Formato**: corresponde ao DDS original ou força um formato DDS nativo compatível.
- **Tamanho**: reconstruir para PNG tamanho, tamanho DDS original ou tamanho personalizado.
- **Mipmaps**: manter a contagem original, gerar uma cadeia completa, usar um único mip ou forçar uma contagem personalizada.
- **Estadiamento DDS**: quando ativado com um back-end de upscaling, o aplicativo primeiro converte os arquivos DDS correspondentes em uma raiz PNG de teste antes da execução do back-end.

- Os perfis de fluxo de trabalho podem substituí-los por arquivo.
- É por isso que DDS **Output** deve ser pensado como a camada padrão global, nem sempre o resultado final.

</details>

<a id="upscaling_backends"></a>

### Upscaling e back-ends

<details>
<summary>Upscaling e back-ends</summary>

O aplicativo suporta três modos de alto nível em **Aumento de escala**.

- **Desativado**: sem back-end sofisticado. O fluxo de trabalho ainda pode reconstruir o DDS a partir de entradas PNG existentes.
- **Real-ESRGAN NCNN**: back-end direto no aplicativo com modelo global, escala, bloco, argumentos extras, comportamento de nova tentativa/fallback e pós-correção opcional.
- **chaiNNer**: back-end externo baseado em cadeia. A cadeia continua sendo a fonte da verdade para o que realmente acontece.

#### Notas importantes

- As substituições diretas de NCNN por arquivo só se aplicam quando o back-end selecionado for direto **Real-ESRGAN NCNN**.
- As regras de textura automáticas e o comportamento do planejador ainda são importantes mesmo quando um back-end sofisticado está ativado.
- **Resumo da execução** é a visualização de comprovação somente leitura para fontes atuais, back-end, predefinição de textura e comportamento de exportação.
- **Política de visualização** é a visualização do plano por arquivo para o conjunto de correspondências de fluxo de trabalho atual.

</details>

<a id="workflow_planner_profiles"></a>

### Perfis do planejador

<details>
<summary>Perfis do planejador</summary>

- **Perfil do planejador** é um perfil de processamento de baixo nível usado pelo planejador.
- Ele influencia o formato de textura preferido, espaço de cores, política alfa, dica mip, tipos de caminho permitidos e comportamento de preservação primeiro.

- `color_default`: texturas de cores visíveis. Prefere manipulação de cores com reconhecimento de sRGB e tratamento mip de estilo de cor.
- `color_cutout_alpha`: texturas visíveis com recorte alfa onde a cobertura alfa deve ser preservada com mais cuidado.
- `ui_alpha`: texturas visíveis no estilo UI com alfa.
- `normal_bc5`: mapas de normais. Linear, orientado para BC5, preservar primeiro.
- `scalar_bc4`: dados escalares/máscaras genéricos de canal único. Linear, orientado a BC4, preservar primeiro.
- `scalar_high_precision_bc4`: mapas técnicos escalares elegíveis que podem usar o caminho técnico de alta precisão em vez do caminho PNG visível genérico.
- `packed_mask_preserve_layout`: máscaras de canais compactados e mapas de resposta. Preserve primeiro para evitar desvios de canal.
- `premultiplied_alpha_review_required`: conteúdo alfa pré-multiplicado que deve ser revisado manualmente.
- `float_or_vector_preserve_only`: dados flutuantes, vetoriais ou outros dados técnicos sensíveis à precisão que devem permanecer somente para preservação.

Na prática, use perfis de fluxo de trabalho para o comportamento em lote voltado ao usuário e use perfis de planejador somente quando você precisar alterar especificamente o suposições técnicas do planejador para um arquivo ou família de arquivos correspondente.

</details>

<a id="workflow_planner_paths"></a>

### Caminhos do planejador

<details>
<summary>Caminhos do planejador</summary>

**Caminho do planejador** escolhe a rota intermediária que o planejador deve preferir para um arquivo correspondente.

- `visible_color_png_path`: Caminho PNG de cor visível: imagens intermediárias genéricas de 8 bits para texturas de cor.
- `technical_preserve_path`: Caminho técnico de preservação: mantém o DDS original inalterado porque o fluxo atual não é considerado confiável para esta textura.
- `technical_high_precision_path`: Caminho técnico de alta precisão: usa PNGs intermediários com alta profundidade de bits para texturas técnicas escalares elegíveis, em vez do caminho genérico de cor visível.

#### Comportamento de back-end

- **Backend desativado**: caminho de cor visível é reconstruído a partir de entradas PNG atuais. O caminho de alta precisão pode ser reconstruído a partir de dados PNG válidos com alta profundidade de bits, se presentes.
- **Direto Real-ESRGAN NCNN**: caminho de cor visível é suportado. O caminho técnico de alta precisão não é suportado na tranche atual, portanto, o comportamento de preservação vence quando esse caminho é escolhido.
- **chaiNNer**: somente o caminho da cor visível é confiável na tranche atual. Os caminhos técnicos de preservação/alta precisão permanecem em primeiro lugar.

1. Use as substituições do caminho do planejador com cuidado.

- Forçando texturas técnicas `visible_color_png_path` é tratado intencionalmente como uma escolha de alto risco.

</details>

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

[↑ Conteúdo](#contents)

---

<a id="guide-mod-management"></a>

## Gerenciamento de mods

<details>
<summary>Índice da documentação</summary>

- [Gerenciamento de mods](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Empacotamento de mods e saída](#mod_packaging)

</details>

<a id="mod_management"></a>

### Gerenciamento de mods

1. Abrir **Utilitários > Gerenciamento de mods** sem criar um item ou ler primeiro os arquivos de **Criar** novo item.

- **Visão geral** mostra o estado das instalações, pastas de arquivos ausentes e atalhos. **Mods instalados** lista as instalações do CDMW com visualizações dos modelos. **Itens independentes** instala pacotes experimentais .cditem.
- **Reempacotar** converte pastas ou ZIPs de mods para um gerenciador compatível e mostra os resultados na mesma página.
- **Combinar mods** combina pastas mod compatíveis em um pacote separado. **Verificar mods após atualizações do jogo** compara os dados de origem gravados com o jogo atual.
- **Recuperação** oferece ações para reconstruir, reaplicar e recomeçar, e revisa alterações nos arquivos originais antes de movê-las para uma sobreposição.
- A remoção e a recuperação exigem revisão e confirmação e, em seguida, preservam o fluxo de trabalho de backup e reversão existente. A visualização não grava nos arquivos do jogo.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

1. Abrir **Utilitários > Gerenciamento de mods > Reempacotar** para inspecionar e converter pastas ou ZIPs de mods existentes para um gerenciador compatível.

- Abra o mod existente, revise os arquivos e metadados detectados e escolha o layout de destino desejado.
- Grave o resultado reempacotado como uma saída separada, em vez de modificar os arquivos do jogo.
- Use os metadados do gerenciador e o relatório de pastas gerados para revisar o resultado antes da instalação.

<a id="mod_packaging"></a>

### Empacotamento de mods e saída

O aplicativo mantém a saída normal do fluxo de trabalho e o pacote pronto para mod separados para que você possa revisar os resultados antes de colocá-los em um gerenciador de mods.

- **Raiz de saída** é a pasta normal de resultados DDS para Fluxo de trabalho de textura.
- **Exportação pronta para mod** gravam uma árvore solta prefixada por pacote com `manifest.json` e metadados opcionais do gerenciador quando o modo de exportação estiver ativado.
- **Gerenciadores de mods de destino**: escolha um perfil compatível com a ferramenta que gera o pacote. Pacotes de malhas, texturas e itens novos têm estruturas e limites de compatibilidade diferentes. Mantenha a estrutura de pastas e os descritores gerados; não copie regras de metadados de outro fluxo de trabalho.
- **Substituto de Textura** geralmente é o caminho mais limpo para uma saída única de textura pronta para mod porque começa a partir do arquivo editado e seu original correspondente.
- **Navegador de arquivos** fluxos de trabalho de patch são operações explícitas e confirmadas com suporte de backup/restauração quando implementado. Eles não fazem parte da navegação comum.

Prática recomendada: crie uma pasta de revisão, inspecione no Compare ou em um visualizador externo e, em seguida, copie ou aponte seu gerenciador de mods para a pasta final pronta para mod.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Conteúdo](#contents)

---

<a id="guide-independent-item-packages"></a>

## Itens independentes

1. Use nome e descrição visíveis para o que o jogador verá.

- Identificadores técnicos automáticos evitam colisões conhecidas; Manuais é uma opção avançada.
- Mudar o nome da pasta do mod altera os metadados do pacote, não a identidade do item.
- Atualizar um pacote independente existente exige preservar explicitamente a identidade do pacote selecionado.

1. **Adicionar a um mod existente** amplia deliberadamente um pacote selecionado.

- **Incluir itens montados em um novo mod** copia itens compatíveis das sobreposições instaladas para um pacote separado.

1. Confira todos os itens e arquivos incluídos e siga as instruções geradas de substituição e reversão, em vez de ativar os pacotes originais e o combinado ao mesmo tempo.

Pacote de item independente grava um pacote portátil de autoria .cditem, não um arquivo do jogo.

> [!WARNING]
> Adicione-o em Gerenciamento de mods, confira **Aplicar alterações** e use a forma experimental de inicialização documentada.

A instalação física é uma ação avançada separada.

> [!NOTE]
> Conflitos de propriedade não resolvidos, dependências ausentes e módulos não suportados continuam bloqueados.

#### Referências

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
- [VIRTUAL_LOADER.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/VIRTUAL_LOADER.md)
- [INDEPENDENT_TEXTURES.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/INDEPENDENT_TEXTURES.md)

[↑ Conteúdo](#contents)

---

<a id="guide-translations-and-text-search"></a>

## Traduções / Pesquisa de texto

<details>
<summary>Índice da documentação</summary>

- [Traduções](#translation_studio)
- [Pesquisa de texto](#text_search)

</details>

<a id="translation_studio"></a>

### Traduções

- **Traduções** é o espaço de trabalho de texto do jogo para pesquisa.
- `.paloc` tabelas.
- Mantém um idioma de trabalho e um idioma de referência opcional em exibição, enquanto as edições permanecem separadas até a exportação.

1. Abra arquivos .paloc existentes sem instalar o jogo ou use a pasta do jogo configurada para carregar as tabelas de idioma atuais.

- A exportação mantém o caminho original de cada tabela no arquivo e preserva o pacote existente se falhar.

- Escolha um idioma e uma referência opcional, carregue-os e, em seguida, pesquise chaves e texto ou filtre por grupo.
- Clique duas vezes na coluna Texto para editar. Destaque, dicas de ferramentas de texto original, **Reverter linha**, **Somente editado**, e **Redefinir tudo** para manter explícito o conjunto de alterações.
- A tradução por IA opcional com sua própria chave está disponível em suas configurações; a edição manual comum não a requer.
- Exportar grava o idioma editado como um mod para o gerenciador compatível selecionado. A tabela de arquivos fornecida não é alterada pela edição normal.

<a id="text_search"></a>

### Pesquisa de texto

**Pesquisa de texto** é para pesquisa de arquivos ou arquivos soltos em recursos semelhantes a texto, como `.xml`, `.json`, `.cfg`, `.lua`, e formatos semelhantes.

- Pesquisar com visualização e contexto de correspondência com cores de sintaxe.
- Trabalhar com dados de arquivo ou pastas soltas.
- Exportar resultados correspondentes preservando a pasta estrutura.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/text_search/README.md)

[↑ Conteúdo](#contents)

---

<a id="guide-formats-and-research"></a>

## Explorador de formatos / Pesquisa

<details>
<summary>Índice da documentação</summary>

- [Explorador de formatos](#format_explorer)
- [Pesquisa](#research)

</details>

<a id="format_explorer"></a>

### Explorador de formatos

**Explorador de formatos** responde o que é um formato de jogo, até que ponto a compilação atual pode lê-lo ou gravá-lo e qual ferramenta do Workbench possui o caminho de edição compatível.

- Pesquise ou filtre por extensão e área ou mostre apenas os formatos que podem ser editados no momento.
- Selecione uma linha para ler suas evidências e limitações restantes em vez de tratar uma cor de status como prova.
- A ferramenta de links direciona diretamente para o espaço de trabalho proprietário. Os dados provêm do mesmo manifesto de capacidade que o relatório de decodificação do projeto, portanto, as duas superfícies compartilham uma única fonte de verdade.

<a id="research"></a>

### Pesquisa

**Pesquisa** é a superfície de análise para famílias de texturas agrupadas e revisão pesada de metadados.

- Inspecione famílias DDS agrupadas e suas funções semânticas inferidas.
- Uso **Resolvedor desconhecido** para revisar e atribuir classificações incertas.
- Abra análises DDS, relatórios, referências e notas locais.
- Revise os resumos do planejador/caminho/perfil e o contexto de nível familiar antes de se comprometer com um fluxo de trabalho arriscado substituições.

#### Referências

- [crimson-desert-research.md](https://github.com/Ratty123/CDMW-Full/blob/main/docs/crimson-desert-research.md)
- [archive_content_capabilities.v1.json](https://github.com/Ratty123/CDMW-Full/blob/main/schemas/archive_content_capabilities.v1.json)

[↑ Conteúdo](#contents)

---

<a id="guide-settings-and-profiles"></a>

## Perfil e configurações

<details>
<summary>Índice da documentação</summary>

- [Perfil e configurações](#profile_settings)
- [Janela e layout](#window_layout)

</details>

<a id="profile_settings"></a>

### Perfil e configurações

- **Perfil > Exportar perfil** gravam a configuração do fluxo de trabalho e um instantâneo completo das configurações.
- Os perfis atuais incluem caminhos, regras/perfis de fluxo de trabalho, metadados de pacote mod, controles atuais do Navegador de arquivos, aparência, idioma, restauração de inicialização, desempenho, cache de arquivo/preferências de indexação, controles gráficos de visualização 3D, opções do Substituto de Textura, preferências de pincel/ferramenta do Editor de Textura, avisos de segurança e geometria de janela salva.

- Um perfil de aplicativo é um instantâneo de todo o aplicativo, não um perfil separado por guia. Inclui preferências por ferramenta e layout de janela separada dentro desse arquivo de perfil.
- **Importar perfil** restaura a configuração do fluxo de trabalho primeiro e, em seguida, recarrega as configurações salvas do aplicativo nos controles ativos **Configurações**, Substituto de Textura e Editor de Textura.
- A importação rejeita um arquivo que não contém campos de configuração nem um instantâneo de configurações, em vez de aceitá-lo e redefinindo silenciosamente sua configuração para os padrões. Um perfil cujo instantâneo de configurações está vazio deixa as configurações armazenadas intactas em vez de apagá-las.
- Os perfis não salvam arquivos abertos, documentos ativos ou sessões de projeto por guia.
- **Exportar diagnóstico** inclui a mesma carga útil do perfil mais logs, resumos de cache, análise de cadeia, contexto de falha quando disponível, um resumo de problema pronto para colar, README, licença e avisos de terceiros. Os relatórios permanecem locais até você exportá-los e compartilhá-los.

As **Configurações** têm cinco páginas na lista à esquerda: **Configuração inicial**, **Geral**, **Caminhos**, **Desempenho**, e **Aparência**.

- **Configurações / Preparação** reúne a inicialização do espaço de trabalho, a detecção de ferramentas externas e o status dos auxiliares de criação de recursos.
- **Configurações / Geral** reúne o carregamento automático de arquivos, a preferência de cache, a restauração da última aba, as confirmações de limpeza, o contexto de diagnóstico, os registros detalhados do Navegador de arquivos e a importação ou exportação direta de perfis. Os filtros de arquivo começam sem restrições após a inicialização.
- **Configurações / Caminhos** reúne as pastas raiz dos fluxos de trabalho, os locais dos arquivos, as pastas raiz do jogo ou dos pacotes e as pastas de extração.
- **Configurações / Desempenho** controla predefinições de carga de trabalho, lote de lista de arquivos/uso de auxiliar nativo, indexação opcional de arquivos relacionados ao DDS, caches de visualização e cache de pacote de visualização.
- **Configurações / Aparência** controla o layout, o tema compartilhado, a memória do tamanho dos painéis, todos os 14 idiomas integrados do aplicativo e os arquivos de idioma personalizados importados, as fontes, a densidade, as cores do registro e da visualização e os padrões de gráficos 3D. **Configurações de visualização...** abre a janela completa existente de configurações de visualização e reutiliza os mesmos controles ativos e valores salvos.

- A exportação de idioma grava um arquivo JSON com chaves em inglês e valores traduzidos.

1. Mantenha as chaves inalteradas, edite apenas os valores e importe o arquivo em **Configurações**/Aparência.

<a id="window_layout"></a>

### Janela e layout

1. Escolha Compacto ou Clássico em **Configurações** > Aparência > Layout e reinicie.

Compacto é o padrão; sua escolha de layout salva é preservada.

[↑ Conteúdo](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Solução de problemas e limites

<a id="troubleshooting"></a>

- **Auxiliar DDS nativo ausente**: visualização DDS e parada de reconstrução com um back-end nativo explícito erro. Verifique se `cd-texture-dx.exe` foi empacotado ao lado do aplicativo.
- **Modelos NCNN ausentes**: NCNN direto requer um executável válido e correspondente `.param` / `.bin` modelos.
- **Nenhuma saída PNG correspondente**: se o back-end selecionado não produzir saída PNG utilizável, a reconstrução do DDS não terá nada para converter.
- **Caminhos de chaiNNer errados**: caminhos de cadeia codificados podem fazer com que a cadeia leia ou grave no diretório errado.
- **Brilho ou desvio de detalhes**: compare os resultados com cuidado, teste outro modelo ou altere a pós-correção NCNN direta.
- **Limites de visualização de arquivo**: layouts DDS incomuns e varreduras de arquivos muito grandes ainda são casos de melhor esforço.
- **Texturas técnicas**: o manuseio preservar primeiro ainda é o padrão mais seguro para normais, máscaras, canais compactados, vetores e outros mapas sensíveis à precisão.

### Relatar um problema

- **Relatar um problema** fica abaixo de Apoie-me na barra lateral e também em Ajuda.
- Inclua versão instalada, ação exata, passos para reproduzir, resultado esperado e real e configuração relevante do jogo ou gerenciador.
- Prepare e revise o rascunho de diagnóstico e as capturas antes de enviar.
- Os relatos vão para uma caixa privada separada; mantenha privados os links das evidências.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Conteúdo](#contents)

---

<a id="guide-contributing"></a>

## Contribuir

<a id="contributing"></a>

1. Use o guia de contribuição do repositório para requisitos de desenvolvimento e política de relatos.

- Descreva a tarefa, o resultado esperado e um exemplo reproduzível.

1. Mantenha as alterações de código focadas e execute as verificações do comportamento afetado.

- Diferencie verificações de código-fonte, pacote, visualização e jogo.

- Atualize o Wiki do GitHub e a documentação da Ajuda quando mudarem fluxos, controles, saídas suportadas ou limitações.

1. Mantenha os 14 idiomas da interface alinhados.

- A fonte compartilhada da documentação e os catálogos de tradução alimentam as duas versões; exporte e confira o Wiki antes de publicar.

1. Mantenha descobertas detalhadas sobre formatos na referência pública de pesquisa e os contratos exatos na documentação da funcionalidade responsável.

> [!NOTE]
> Não inclua recursos do jogo, arquivos extraídos, diagnósticos privados ou saídas de compilação nas contribuições.

- Relatos sensíveis seguem a política de segurança.

- [Contribuir](https://github.com/Ratty123/CDMW-Full/blob/main/CONTRIBUTING.md)
- [Compilar a partir do código-fonte](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#build-from-source)
- [Testes](https://github.com/Ratty123/CDMW-Full/blob/main/tests/README.md)
- [Segurança](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Conteúdo](#contents)

---

CDMW `0.11.0-alpha.27` · `435a6497b614`
