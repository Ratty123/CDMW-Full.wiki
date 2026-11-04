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
- [Biblioteca de códigos de erro](#guide-error-code-library)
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
| Utilitários | [Gerenciamento de mods](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#mod_management), [Explorador de formatos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#format_explorer), [Traduções](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#translation_studio), [Pesquisa](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#research), e [Pesquisa de texto](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#text_search) |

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
- [Biblioteca de códigos de erro](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-error-code-library)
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
| [Criar novo item](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-create-new-item) | Ativos > Criar novo item |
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
- [Biblioteca de códigos de erro](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#guide-error-code-library)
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
- Consulte [Configurações, arquivos e dependências](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#settings_files).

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
- [Inspetor de prefabs](#prefab_inspector)
- [Editor de física HKX](#hkx_physics_editor)

</details>

<a id="archive_browser"></a>

### Navegador de arquivos

- **Navegador de arquivos** é a superfície de inspeção no aplicativo para dados do pacote Crimson Desert.
- Ele pode navegar pelos arquivos em visualização simples ou em árvore, visualizar muitos formatos suportados diretamente, extrair arquivos e, para fluxos de trabalho suportados, aplicar patches aos arquivos do jogo ou gravar saída solta pronta para mod com confirmação e suporte para backup.

> [!WARNING]
> - **Nota da primeira verificação:** definir **Configurações > Caminhos > Locais de arquivo > Jogo / Pacote** .
> - A indexação global opcional de arquivos auxiliares pode levar muito tempo porque lê muitos arquivos auxiliares de materiais para construir conexões de textura reversa.
> - Se você habilitá-la, deixe-a ser concluída; a contagem de trabalhadores e o comportamento do cache são configurados em **Configurações > Desempenho**.

- As verificações da pasta do jogo ignoram .CrimsonModsCache e bin64/.CrimsonModsCache por padrão.
- As listas de exclusão personalizadas salvas permanecem inalteradas.
- Para excluir o cache manualmente da verificação, adicione bin64/.CrimsonModsCache em **Configurações** > Caminhos > Pastas ignoradas e recarregue ou atualize os arquivos do jogo.
- Nenhum arquivo é apagado.

- Se uma verificação falhar, a janela de erro mostra o caminho do arquivo afetado quando o processo em segundo plano o fornece.
- Para uma pasta de mods ou de backup reconhecida, Ignorar pasta e atualizar salva essa pasta em Pastas ignoradas e inicia uma nova verificação.

> [!NOTE]
> - Nenhum arquivo é apagado.
> - Essa ação não é oferecida para arquivos originais do jogo nem para pastas desconhecidas; confira Detalhes e verifique a instalação se necessário.

| Área | Para que serve | Ações típicas |
| --- | --- | --- |
| Arquivos compactados | Índice navegável de entradas de pacotes. | Filtre, classifique colunas, redimensione colunas, alterne entre planos/pastas/categorias, selecione arquivos ou pastas e leia **Estado** coluna para status de mod ativo/original/duplicado sombreado. |
| Visualização | Visualização rápida do ativo selecionado. | Veja imagens, resumos de texto/XML/HKX codificados por cores, resumos binários, áudio/vídeo, modelos 3D e contexto de material derivado de arquivo auxiliar. |
| Família de ativos | Mapa de conexão sob demanda para o ativo selecionado. | Clique **Família de ativos** para carregar ou ocultar sua lista de relacionamento de texturas, arquivos auxiliares de materiais, esqueletos, animações, metadados, pacotes, status de resolução e contagens de uso sem reduzindo a largura de visualização inicial. |
| Detalhes | Metadados e diagnósticos estruturados. | Verificar tamanhos, compactação, rótulos de pacotes, strings, resumos de importação, diagnósticos de visualização e avisos. |
| Localizador de itens | Pesquisa visual de item apoiada por informações de item, localização, ícones e relacionamentos de arquivo. | Pesquisar por nome/categoria do item, navegar pelos ícones, voltar para entradas de arquivo e escolher uma origem de posicionamento a partir de ativos de itens resolvidos. |
| Ações de malha | Inspeção, exportação e criação direta de malhas. | Abrir em Editor de malha, exportar OBJ/FBX e dependências, inspecionar referências e manter fluxos de trabalho não relacionados de Hong Kong/posicionamento separados. |
| Posicionamento e animações | Posicionamento de equipamentos e revisão de animação. | Abra o espaço de trabalho próprio em Criação. Arquivos de física HKX abrem no Editor de física HKX pelo menu Ferramentas ou pelo menu de contexto do arquivo. |

- Verifique as raízes do pacote e armazene em cache o índice de arquivo descoberto localmente.
- Filtre por caminho, pacote, pasta, função provável, tamanho e capacidade de visualização e, em seguida, alterne entre navegação simples e em árvore conforme necessário.
- Use o **Estado** coluna para entender duplicatas de gerenciadores de mods, como DMM: as linhas de mod ativas substituem as originais, as linhas sombreadas estão presentes, mas não a carga útil ativa, e as linhas adicionadas por mod não têm contraparte original.
- Visualizar DDS/imagens compatíveis, arquivos semelhantes a texto, ativos estruturados como `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, resumos HKX/Havok, áudio/vídeo e ativos de modelo, como `.pam`, `.pamlod`, e `.pac`.
- Extraia o conteúdo selecionado ou filtrado para pastas soltas.
- Uso **Localizador de itens** quando um nome/categoria/ícone é um ponto de partida melhor do que um caminho bruto; as categorias de armaduras e equipamentos para cavalos são inferidas a partir de nomes de itens, IDs e metadados do jogo sempre que possível.
- No localizador de itens, selecione Navios para ver equipamentos, projetos e materiais de navios. Marque Somente itens do DLC para mostrar os novos itens em qualquer categoria; os itens do jogo base atualizados pelo DLC são excluídos. As contagens das categorias acompanham a caixa de seleção, e o filtro é lembrado ao reabrir o localizador. Limpar o redefine.
- As engrenagens do Abismo que podem ser encaixadas ficam em Progression / Reward, nos grupos Skill ou Stat. As indicações de espaço de equipamento não colocam esses itens nas categorias de armadura.
- Uso **Buscador de corpos e rostos** para explorar modelos e variantes, incluindo criaturas e montarias, com miniaturas e uma visualização interativa independente.
- Inspecione texturas de modelos referenciados, exporte malhas compatíveis como OBJ/FBX com dependências ou abra uma diretamente no Editor de malha. Substituição/visualização de importação, troca, edição de materiais e transferência de ferramentas de textura não são ações de malha do Navegador de arquivos.
- Uso [Posicionamento e animações](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#placement_studio) para revisar o posicionamento de equipamentos suportados, soquetes e substituições de animação.
- Uso [Inspetor de prefabs](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#prefab_inspector) para alterar o que compõe um prefab e salvá-lo como mod.
- Inspecione e extraia entradas DDS sem editá-las aqui e restaure backups criados por operações de patch não texturizadas compatíveis.
- Substitua sons e edite bancos de sons como mods soltos do DMM: **Importar WAV como mod solto** em um `.wem`, e **Substituir som incorporado como mod solto** ou **Editar banco de sons como mod solto** em um `.bnk`. Os arquivos do jogo instalados não são alterados. Consulte [Guias do Navegador de arquivos](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#archive_guides).
- Use Texturas para editar, recolorir, aumentar a resolução e revisar substituições.

- DLC de outubro de 2026: examine a pasta completa do jogo para incluir dlc/dlc_01.
- A navegação, a extração e Criar novo item oferecem suporte às tabelas compactas do jogo base e do DLC.
- As tabelas vazias do DLC são ignoradas; tabelas incompletas com dados continuam impedindo o carregamento.
- Criar novo item exporta pastas de mod do DMM e pacotes de item .cdmw; outros gerenciadores de mods não são compatíveis desde a atualização.
- A alteração direta de arquivos do jogo e a instalação por sobreposição continuam indisponíveis.

> [!NOTE]
> As verificações de exportação não comprovam a compatibilidade dentro do jogo.

Uma tabela de extensões PAMT compacta pode omitir o byte zero final se o tamanho declarado corresponder exatamente.

> [!NOTE]
> Tabelas inválidas continuam sendo rejeitadas; a gravação em arquivos do jogo continua sem suporte.

- O Localizador de itens mostra os ícones de navios e os vínculos de modelos recuperados; ícones indisponíveis mantêm o bloco com uma letra.
- O Buscador de corpos e rostos lê os nomes dos personagens do jogo base e do DLC.

- A DLC traz cópias próprias de cerca de 13.500 arquivos base, principalmente texturas, dados de níveis e modelos.
- O navegador de arquivos, as visualizações e os editores abrem a cópia da DLC, que o jogo deve carregar no lugar do arquivo base.
- A busca pelo nome do item também encontra itens da DLC.
- Pacotes de texturas podem substituir texturas que só a DLC traz; um pacote assim exige a DLC instalada.
- Entradas de áudio oferecem **Importar** WAV como mod solto, que grava um mod solto para o DMM em vez de alterar os arquivos do jogo.

Se a prévia de um DDS mostrar bytes brutos, abra Detalhes e inclua no relato o caminho do arquivo e a linha que começa com Decoded preview failed.

> [!NOTE]
> As strings legíveis por si só não identificam o erro de decodificação.

- Os arquivos preparados dos arquivos de jogo e o cache de prévias DDS aceitam caminhos longos do Windows sem alterar as configurações do sistema.
- Se o acesso continuar falhando, Detalhes mostra o erro do sistema operacional e o comprimento do caminho.

- Reabra a entrada DDS ou escolha Atualizar para tentar novamente uma prévia que falhou.
- A exibição de bytes brutos não é salva como uma prévia bem-sucedida.

- Nem todo formato de arquivo é editável.
- O suporte à navegação e visualização é mais amplo do que o suporte a patches, portanto, use as ações visíveis ao lado da visualização para ver o que está atualmente disponível para a entrada selecionada.

- Se as texturas referenciadas por um modelo estiverem indisponíveis, a prévia mostra sua geometria com o aviso Texturas indisponíveis.
- As texturas padrão de outro material não são reutilizadas.

#### Exportação GLB / FBX / OBJ

1. Escolha Exportar este modelo como GLB... para um modelo PAC, PAM ou PAMLOD.

- GLB aparece primeiro para edição com rig; FBX e OBJ continuam disponíveis.
- GLB inclui metadados auxiliares e texturas encontradas, além dos pesos quando o esqueleto e o mapeamento dos ossos são resolvidos.

1. Mantenha os arquivos auxiliares juntos para a edição de ida e volta.
1. Confira os avisos: sem esqueleto ou mapeamento resolvido, a exportação não contém pesos utilizáveis.

- OBJ contém apenas geometria.

A exportação OBJ aceita caracteres chineses e outros caracteres não ingleses nos nomes das pastas e dos arquivos de saída, independentemente do idioma da interface.

1. Selecione linhas de arquivos PAC, PAM ou PAMLOD com Ctrl ou Shift. Pastas e outros tipos de arquivo são excluídos.
1. Para vários modelos, escolha «Exportar em lote os modelos selecionados como GLB...» (ou FBX ou OBJ) em Exportar e depois uma pasta de saída.
1. Cada modelo recebe uma nova pasta com seus arquivos de referência encontrados. As pastas existentes são preservadas. OBJ mantém as coordenadas originais. A exportação PAC para GLB ou FBX falha sem um esqueleto utilizável, a menos que Permitir exportação sem esqueleto esteja ativado.
1. Os modelos são exportados um de cada vez. Cancelar mantém as exportações concluídas e interrompe o trabalho restante. Revise os resultados finais de cada modelo e use Copiar relatório para compartilhar falhas ou avisos.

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

#### Busca reversa de referências

1. Selecione uma textura, som, clipe de animação, espaço de mesclagem, gráfico de ação ou sequência, abra Família de ativos e clique em Buscar referências para pesquisar arquivos compatíveis nos arquivos do jogo carregados.
1. Analise Referências confirmadas separadamente de Suposições baseadas no nome. Os arquivos que fazem referência aparecem em Usado por e Família de ativos sem se tornarem dependências automáticas de exportação.

Referências confirmadas identifica caminhos explícitos ou IDs de mídia do Wwise.

> [!NOTE]
> Um ID não identifica o idioma nem a substituição de arquivo usada durante a execução.

Cadeias completas de eventos, música e acionadores do jogo não são reconstruídas.

As buscas de sons verificam primeiro os bancos e os metadados de texto.

> [!NOTE]
> Os IDs dos bancos correspondem a nomes numéricos de arquivos .wem; sons com nome precisam de uma referência ao caminho ou ao nome do arquivo.

- Gráficos de ação, espaços de mesclagem e sequências guardam clipes e subgráficos relativos às pastas de onde o jogo os lê.
- Esses caminhos contam como referências confirmadas, e a Família de ativos de um gráfico de ação lista os clipes, espaços de mesclagem, subgráficos e prefabs que ele nomeia.

#### Editar um gráfico de ação

1. No Navegador de arquivos, clique em **Gráficos de ação** e escolha **Encontrar gráfico de ação por personagem...**, selecione o slot de arma de um personagem e clique em **Editar gráfico**. Você também pode clicar com o botão direito em um gráfico de ação (.paac) e escolher **Editar gráfico de ação...**.
1. Abaixo de cada slot, o localizador lista os gráficos que o gráfico desse slot inclui. O gráfico reproduzido depende das armas equipadas, então verifique o slot desse equipamento e os gráficos incluídos: a postura parada de Kliff com duas armas vem de dualweapon_upper, que o gráfico SubWeapon dele inclui.
1. Na aba Animações, selecione uma animação. Altere o clipe ou o espaço de mesclagem e clique em **Definir para esta animação**; as outras animações que reproduzem o mesmo clipe mantêm o delas.
1. **Usar duração do clipe** define o Fim do clipe da animação como a duração do clipe do campo Clipe. **Mostrar no Navegador de arquivos** encontra esse clipe para que você possa visualizá-lo enquanto o editor continua aberto.
1. Clique em **Outros gráficos que reproduzem este clipe...** para ver quais outros gráficos reproduzem o clipe selecionado e quais personagens os usam. O jogo escolhe um gráfico pelo personagem e pela arma em mãos, então marque cada gráfico que deve mudar e clique em **Alterar nos gráficos marcados**; na exportação eles recebem a mesma alteração de clipe no mesmo mod.
1. Digite novos valores de tempo na coluna Novo em Temporização. A velocidade do gráfico, acima das abas, escala o gráfico inteiro.
1. Alguns movimentos, como esquivas e rolamentos, podem ser reproduzidos a partir do gráfico da parte inferior do corpo do personagem (para Kliff, basic_lower). Se uma alteração de tempo não aparecer no jogo, verifique também esse gráfico.
1. Em Eventos de quadro, selecione um evento para alterar o soquete, a peça de equipamento, o efeito, o prefab ou o sequenciador, ou o modo e o tempo de transição de um evento de soquete. Escolha Somente esta animação ou Toda animação que usa este evento e clique em **Definir campos do evento**.
1. Na aba Nomes e caminhos, escolha uma tabela, selecione uma entrada e clique em **Substituir em todo lugar** para alterar cada uso dela no gráfico.
1. Clique em **Aplicar e reler**. As tabelas e a lista de alterações agora mostram o que o gráfico editado contém.
1. Clique em **Exportar mod do DMM...**, dê um nome ao mod e clique em **Enviar para o DMM**; depois ative-o no DMM e clique em Mount. **Salvar pasta do mod...** grava a mesma pasta do mod em outro lugar.
1. Para distribuir vários gráficos como um único mod, exporte cada gráfico com o mesmo nome de mod com Manter os outros gráficos que já estão em um mod com este nome marcado. Para continuar um mod depois, clique em **Gráficos de ação**, escolha **Abrir mod de gráficos de ação...** e selecione a pasta dele.

Só podem mudar os campos listados acima.

> [!NOTE]
> - Ramificações, condições e o restante do conteúdo dos eventos de quadro continuam como no original, e as tabelas compartilhadas commonactioninfo não podem ser editadas.
> - O CDMW avisa quando um clipe, espaço de mesclagem ou sequenciador não está nos arquivos do jogo, ou quando um nome de soquete, peça ou efeito não está no gráfico; um soquete ou peça que o personagem não tem não faz nada.

Se um novo clipe for mais longo ou mais curto, ajuste os tempos de início e fim da animação.

> [!WARNING]
> As alterações de clipe (depois que todos os gráficos que reproduzem o clipe foram alterados), a velocidade do gráfico e as janelas de velocidade funcionaram no jogo; os demais valores de tempo e as edições de eventos ainda não foram testados no jogo.

- Família de ativos lista os metadados de eventos de um clipe, seu LOD de distância e as cópias em outros idiomas de dublagem como Estrutura do caminho.
- Um clipe de sincronia labial e a fala dublada com o mesmo nome e idioma são pareados como Nome da fala; nenhum dos dois arquivos nomeia o outro.
- Os detalhes dos sons do Wwise mostram o codec, a duração, os pontos de loop e os marcadores.

> [!NOTE]
> A busca é somente leitura e pode ser cancelada.

Arquivos acima de 32 MiB são ignorados; a busca continua em lotes limitados, sem um limite fixo de bytes totais lidos, até 2.000 resultados.

> [!NOTE]
> Confira as contagens de arquivos ignorados, ilegíveis e não compatíveis; não encontrar correspondências não significa que o recurso não seja usado.

#### Editar valores das tabelas do jogo

1. No Navegador de arquivos, clique com o botão direito em uma tabela de dados do jogo (`.staticinfoheader` ou `.staticinfobody`), como inventory ou dropsetinfo, e escolha **Editar valores das tabelas do jogo...**.
1. Escolha uma tabela e clique em **Carregar tabela**; depois selecione uma linha. Digite parte de um nome ou de uma chave para filtrar as linhas.
1. Selecione um valor, digite o novo valor e clique em **Definir valor**. A lista de alterações reúne todas as alterações deste mod, em todas as tabelas.
1. Dê um nome ao mod e clique em **Gravar mod do DMM…**; depois ative-o no DMM e clique em Mount.

- Os valores oferecidos são tamanhos de bolsas, chances de drop e quantidades nos conjuntos de drop, a chance de um PNJ deixar cair seu equipamento, a experiência de cada nível, níveis e tempos de recarga de habilidades, aumentos de recompensa, limites de mercenários e opções de jogabilidade.
- As chances de drop são em milionésimos: 1.000.000 significa sempre.

> [!NOTE]
> - Linhas que o DLC altera mantêm os outros valores do DLC, e linhas que só existem no DLC não podem ser alteradas, porque o DMM não aceita a cópia de uma tabela do DLC feita por um mod.
> - Para incluir alterações de tabelas em um item novo, use **Alterações nas tabelas do jogo…** na etapa Estatísticas de Criar novo item; os pacotes de item (.cdmw) não as incluem.

Nenhuma dessas alterações foi testada no jogo.

#### Substituir sons e editar bancos de sons

1. Para substituir um som, clique com o botão direito em um `.wem` e escolha **Importar WAV como mod solto**, ou clique com o botão direito em um `.bnk` e escolha **Substituir som incorporado como mod solto** para escolher um dos sons que ele contém.
1. Escolha o novo áudio. Um `.wem` feito com sua própria instalação do Wwise é usado como está; outros áudios viram PCM sem compressão com os canais e a taxa de amostragem do original, o que ocupa várias vezes mais espaço.
1. O CDMW encontra todos os bancos de sons que tocam esse som e os grava com o novo arquivo em um único mod, para que os bancos descrevam o novo tamanho e formato. Isso pode levar um minuto na primeira varredura de todos os bancos.
1. Para alterar os valores armazenados de um banco, clique com o botão direito em um `.bnk` e escolha **Editar banco de sons como mod solto**. Altere volume, tom, filtros, atrasos, contagens de loop ou pesos da playlist na coluna **Novo** ou adicione ou remova essas propriedades. Você também pode adicionar um som a um contêiner aleatório (uma cópia de um dos sons dele tocando o seu áudio) ou remover um.
1. Escolha a pasta de exportação, depois copie o mod para a pasta de mods do DMM, ative-o e clique em Mount.

- Em um bus, Volume só afeta sons roteados diretamente para esse bus; BusVolume é o volume do próprio bus.
- A música mantém a duração do clipe do som original: uma substituição mais longa é cortada e uma mais curta é seguida de silêncio. A mensagem de conclusão avisa isso.
- O DMM trata os arquivos em uma pasta de idioma (por exemplo `sound\windows\english(us)\`) como uma variante de idioma e só os usa quando esse idioma está selecionado no DMM.

> [!WARNING]
> - **Limites:** O CDMW não consegue codificar Wwise Vorbis sozinho.
> - Uma fala dublada com nome (um `.wem` com um nome em vez de um número) só aceita um arquivo Wwise Vorbis `.wem`, porque é o jogo que decide como ele é decodificado; substituir uma ainda não foi testado no jogo, nem remover um som de um contêiner.
> - Sons que um banco só transmite com um prefixo não reconhecido, ou que tocam pelas fontes externas do jogo, são recusados.
> - Edições de valores, propriedades adicionadas, sons trocados, PCM e sons adicionados a contêineres foram testados no jogo pelo DMM.

#### Adicionar ossos a um esqueleto

1. Clique com o botão direito em um arquivo `.pab` de esqueleto e escolha **Adicionar ossos...**.
1. Escolha o osso do qual os novos ossos vão pender, na árvore ou nas vistas frontal e lateral, e depois clique em **Adicionar osso filho** ou **Adicionar cadeia...** e defina o deslocamento de cada osso novo.
1. Clique **Salvar como mod...** para gravar um pacote solto pronto para mod, ou **Salvar rascunho...** para continuar depois.
1. Para um item novo, escolha em vez disso **Adicionar ossos...** na linha Rig de Criar novo item, para que um modelo importado possa ser ponderado nos ossos novos e o item os inclua.

> [!WARNING]
> - **Experimental:** um esqueleto com ossos adicionados não foi testado no jogo.
> - Ossos novos não têm animação nem física próprias, ossos originais não podem ser renomeados, removidos nem reordenados, e outro mod que substitua o mesmo arquivo de esqueleto sobrescreve os ossos adicionados.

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

As prévias mantêm o formato de rosto selecionado ao compartilhar um esqueleto, e os rostos sem ajustes de formato mantêm a geometria original.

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

#### Exportar caminhos dos arquivos

- Escolha Ações > Exportar caminhos dos arquivos... para salvar uma referência TXT ou CSV sem extrair o conteúdo dos arquivos.
- Escolha Todos os arquivos, Resultados filtrados, Arquivos selecionados (até 4.096) ou Pasta selecionada (incluindo subpastas). As exportações filtradas e de pastas usam a última pesquisa aplicada e incluem as linhas correspondentes além da página visível.
- TXT grava um caminho relativo ao arquivo compactado por linha. CSV adiciona as colunas filename, package e source_pamt. Os caminhos duplicados são mantidos para distinguir as cópias nos arquivos compactados.
- Todos os arquivos inclui apenas o catálogo carregado; as pastas ignoradas continuam excluídas. Cancelar mantém o arquivo de destino existente intacto. A lista não adiciona prefixos de instalação de gerenciadores de mods.

#### Extrair ou entregar

- Selecione arquivos de qualquer tipo com Ctrl ou Shift, clique com o botão direito em uma linha selecionada e escolha Extrair selecionado. É possível combinar formatos diferentes.
- Escolha Extrair filtrado em Ações ou no menu de contexto de um arquivo para extrair todos os resultados da pesquisa aplicada, incluindo páginas não carregadas. Primeiro aplique os filtros alterados com Pesquisar.
- Clique com o botão direito em uma pasta e escolha Exportar pasta... para extrair o conteúdo correspondente e as subpastas.
- Defina a pasta de Extrair em **Locais dos arquivos** e confira o destino e as opções para arquivos existentes. Os arquivos mantêm os formatos e caminhos de pasta originais; a conversão OBJ/FBX é separada.
- A seleção de arquivos individuais é limitada a 4.096 linhas. Para conjuntos maiores, use Extrair filtrado ou Exportar pasta....
- As exportações aguardam até que cada arquivo esteja no disco antes de informar a conclusão. Desative **Configurações > Desempenho > Segurança da exportação** para exportações de muitos arquivos muito mais rápidas; uma queda de energia ou falha do sistema logo após uma exportação assim pode deixar alguns arquivos exportados vazios ou incompletos.
- Extrai imagens DDS compatíveis quando necessário e, em seguida, abre a ferramenta de textura dedicada diretamente. Navegador de arquivos mantém o processamento de textura fora de sua superfície de ação normal.

- O patch de arquivo é intencionalmente separado da navegação normal.
- As ações de patch aparecem apenas para formatos suportados e usam confirmação explícita, além de backup/restauração quando disponível.
- Em vez disso, o áudio é gravado como mods soltos do DMM.

<a id="prefab_inspector"></a>

### Inspetor de prefabs

- Um prefab lista as partes que compõem um item ou objeto: a malha e outros arquivos, soquetes, efeitos e a posição de cada parte.
- O inspetor de prefabs mostra essa lista e permite alterá-la.
- Os arquivos do jogo nunca são alterados; o resultado é salvo como um mod.

#### Abrir um prefab

1. No Navegador de arquivos, clique com o botão direito em um arquivo .prefab e escolha **Abrir o inspetor de prefabs...** A barra de progresso mostra a leitura do arquivo e a indexação dos arquivos do jogo.
1. Marque **Somente linhas que posso alterar** para ocultar tudo o que você não pode editar.

Cada objeto é um título com seus arquivos, textos e valores abaixo.

#### Alterar

- Clique duas vezes em um caminho de arquivo para digitar um novo, ou escolha **Trocar por outro arquivo...** para escolher entre os arquivos desse tipo no jogo. Qualquer comprimento é aceito.
- Clique duas vezes em um texto, como o nome de um soquete, uma tag ou um alias, para alterá-lo. Deixe uma linha vazia para apagá-la.
- Clique duas vezes em um posicionamento para movê-lo, girá-lo ou redimensioná-lo. Cada entrada de uma lista de posicionamentos tem sua própria linha.
- Clique duas vezes em um número, uma opção ou um vetor para alterá-lo. Valores cujo formato não está confirmado, como cores, são mostrados, mas não podem ser alterados.
- Clique com o botão direito em um objeto e escolha **Duplicar este objeto** ou **Remover este objeto**. Essas ações são aplicadas na hora, então salve ou desfaça antes as alterações nas linhas.
- Clique com o botão direito em uma linha e escolha **Desfazer esta linha**, ou clique em **Desfazer todas as alterações** para recomeçar.

#### Salvar

1. Clique em **Salvar alterações...**, leia a lista de alterações e os avisos e confirme.
1. Feche a janela e escolha como salvar: **Pacote de item (.cdmw)...** cria um novo pacote de item para a página Mods, **Adicionar a pacote de item...** adiciona a edição a um pacote existente como sua próxima versão, e **Pasta de arquivos soltos...** cria uma pasta de mod para o DMM.

Com **Adicionar a pacote de item...**, o prefab pode usar uma malha que o próprio item do pacote adiciona.

Para reutilizar edições, **Exportar JSON de edição do prefab...** as salva como arquivo de texto, e **Importar JSON de edição do prefab...** aplica um desses arquivos ao prefab selecionado e oferece as mesmas três formas de salvar.

> [!WARNING]
> - **Limitações:** O carregamento de prefabs editados no jogo não foi testado.
> - Cerca de 0,5% dos prefabs é lido apenas em parte; neles, um caminho de arquivo só pode ser substituído por outro de exatamente o mesmo comprimento, e nada mais pode ser alterado.
> - Um pacote de item não é carregado depois que uma atualização do jogo altera o prefab original, quando a edição foi feita na versão de outro mod ou quando um caminho aponta para um arquivo que nem o jogo nem o pacote fornecem.
> - Prefabs salvos com **Duplicar este objeto** ou **Remover este objeto** na versão 0.11.0-alpha.31 ou anterior estão danificados; refaça essas edições a partir da cópia do jogo.

<a id="hkx_physics_editor"></a>

### Editor de física HKX

- O Editor de física HKX mostra um arquivo de física Havok de forma clara e salva suas alterações como um mod do DMM.

1. Selecione um arquivo HKX no Navegador de arquivos e escolha Ferramentas > Física / HKX > Editar física HKX, ou use o menu de contexto do arquivo.

| Aba | O que você pode mudar |
| --- | --- |
| Visão geral | O que é o arquivo, quantas articulações e nomes ele tem e os passos para fazer um mod. |
| Articulações | Quanto cada articulação do ragdoll ou do sistema físico dobra, torce e balança, em graus, e quão rígida ela é. A rigidez de todas as articulações pode ser ajustada de uma vez. |
| Nomes | Nomes de corpos, ossos e articulações, de qualquer tamanho. |
| Colisão | Um item ou objeto pode receber o arquivo de colisão inteiro de outro do mesmo tipo. |

#### Criar um mod de ragdoll

1. Selecione um arquivo na pasta character/bin__/havokphysics e abra o editor.
1. Escolha uma articulação na aba Articulações e altere os valores. O valor original aparece ao lado de cada um.
1. Clique em Salvar como mod do DMM, escolha uma pasta e um nome, depois ative o mod no DMM e clique em Mount.
1. Teste no jogo e mude uma coisa de cada vez.

> [!WARNING]
> - **Limites:** a física editada não foi testada no jogo.
> - Não é possível redimensionar formas de colisão nem editá-las uma a uma, nem adicionar corpos, articulações ou tecido; nenhum arquivo HKX contém tecido.
> - Renomear uma seção do arquivo, um esqueleto ou um osso pode fazer um arquivo parar de funcionar.
> - Salvar nunca altera os arquivos do jogo.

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
- [Continuar um pacote](#new_item_studio-3)
- [Modelo e posicionamento](#new_item_studio-4)
- [estatísticas e preços](#new_item_studio-5)
- [Efeitos e vantagens](#new_item_studio-6)
- [Distribuição](#new_item_studio-7)
- [Saída](#new_item_studio-8)
- [Solução de problemas](#new_item_studio-9)

</details>

<a id="new_item_studio"></a>

**Criar novo item** cria um novo equipamento ou item utilizável a partir de um modelo de jogo compatível.

- DLC de outubro de 2026: examine a pasta completa do jogo para incluir dlc/dlc_01.
- A navegação, a extração e Criar novo item oferecem suporte às tabelas compactas do jogo base e do DLC.
- As tabelas vazias do DLC são ignoradas; tabelas incompletas com dados continuam impedindo o carregamento.
- Criar novo item exporta pastas de mod do DMM e pacotes de item .cdmw; outros gerenciadores de mods não são compatíveis desde a atualização.
- A alteração direta de arquivos do jogo e a instalação por sobreposição continuam indisponíveis.

> [!NOTE]
> As verificações de exportação não comprovam a compatibilidade dentro do jogo.

1. **Modelo**: pesquisa nomes internos, chaves de itens, tipos de equipamentos ou qualquer nome de linguagem de jogo disponível. A tabela exibe nomes em inglês quando disponíveis.
1. **Identidade**: mantenha os IDs alocados ou escolha Manual. Nomes em inglês são obrigatórios; entradas de idioma de item ausentes voltam para o inglês.
1. **Modelo e posicionamento**: mantenha o modelo ou importe glTF, GLB, OBJ, DAE, FBX ou um ZIP. FBX precisa do conversor configurado. Revise o posicionamento, os materiais, as variantes, as tinturas e o ícone.
1. **estatísticas e preços**: compare os valores brutos do jogo com o modelo. As edições avançadas de estatísticas permanecem experimentais.
1. **Efeitos e vantagens**: escolha vantagens de jogabilidade separadamente dos efeitos visuais. Quatro vantagens é o limite padrão; cinco a oito requer modo experimental. Aplique o posicionamento de efeito preparado antes de planejar.
1. **Distribuição**: revise lojas, receitas de fabricação, fontes de recompensas compatíveis e grupos de itens. As rotas de distribuição salvas são incluídas no plano final.
1. **Saída**: **Criar plano** é somente leitura. Exporte uma pasta de mod do DMM ou um pacote de item .cdmw.

Os encaixes válidos do modelo são preservados.

> [!NOTE]
> A transferência de pesos de armadura requer um modelo compatível ou um corpo doador verificado; desative a física do modelo e revise os avisos de **Criar plano**.

- Cada seção da malha é limitada a 65,535 vértices.
- As tinturas de modelos importados ficam desativadas por padrão.

As sobreposições de arquivos estão desativadas porque são incompatíveis com a atualização do DLC.

> [!NOTE]
> Os efeitos são visualizações aproximadas e não adicionam dano elemental.

> [!WARNING]
> Criar o mod ou iniciar o jogo com sucesso não confirma se o item pode ser equipado, nem sua aparência, atributos ou comportamento em uma partida salva.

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

### Continuar um pacote

- **Rascunhos e mods** lista todos os pacotes de item .cdmw que você grava aqui.

1. Escolha **Continuar editando** ali para reabrir o item com as configurações com que foi gravado.

- Crie o plano e depois escolha Atualizar o pacote continuado na etapa **Saída** para gravá-lo de volta com a mesma identidade.

- Um item continuado mantém o modelo final do pacote, com o posicionamento e os materiais como foram gravados.
- Para alterar o posicionamento, a transparência, a superfície ou as configurações de shader, importe o modelo de origem novamente.
- Um ícone personalizado cuja imagem foi movida mantém o ícone do pacote até você escolher outra imagem.

<a id="new_item_studio-4"></a>

### Modelo e posicionamento

1. Importe o modelo com as texturas referenciadas.

- FBX usa o executável do Blender configurado.

1. Confira cada parte e variante; armaduras exigem pesos de skin compatíveis e um modelo ou corpo doador suportado.

> [!NOTE]
> Uma seção não pode exceder 65.535 vértices.

> [!WARNING]
> Uma visualização funcionando, por si só, não comprova compatibilidade de exportação.

- Para um objeto 3D com rig, escolha **Pesos na próxima importação** antes de importar.
- **Transferir do modelo** substitui os pesos dele pelos do modelo; use para um objeto que não foi ponderado no esqueleto deste jogo.

> [!NOTE]
> - Se a armadura dele não corresponder ao esqueleto do modelo, o objeto é usado como foi criado, então confira o posicionamento.
> - **Manter pesos importados** mantém seus pesos, mas só no esqueleto do próprio modelo: escolha **Exportar rig em GLB…** na linha Rig, pondere o objeto nesse rig no Blender e não mova, gire nem redimensione os ossos, nem aplique uma pose como pose de repouso.

Um rig diferente é recusado, e a mensagem indica o osso mais deslocado.

- Armaduras e roupas são posicionadas como foram exportadas, sem giro ou escala automáticos, então exporte-as em pé no sistema de coordenadas do corpo do jogo.
- **Ajustar ao modelo de referência** dimensiona, gira e move o objeto sobre o modelo; o resultado aparece nos valores de posicionamento, e **Redefinir rotação** desfaz o giro.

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

<a id="new_item_studio-5"></a>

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

- Configurações do item adiciona materiais de reparo, regras de itens, recompensas de extração, ações de uso, tempos de recarga, cargas e quantidades com largura completa.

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

<a id="new_item_studio-6"></a>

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

<a id="new_item_studio-7"></a>

### Distribuição

1. Escolha como o jogador obtém o item: loja, receita, recompensa ou grupo de itens compatível.
1. Confira quantidades, preços, ingredientes e dependências.

> [!WARNING]
> Alterações de receitas e recompensas continuam experimentais.

- Um registro válido sem uma forma funcional de distribuição pode nunca ficar disponível durante o jogo normal.

<a id="new_item_studio-8"></a>

### Saída

> [!NOTE]
> **Criar plano** é somente leitura.

1. Revise os arquivos planejados, avisos e erros antes de exportar.

> [!WARNING]
> - Pasta do mod · DMM grava uma pasta de mod para o DMM (Definitive Mod Manager), com ZIP opcional.
> - Adicione a pasta no DMM e monte-a lá.

- As exportações para o DMM incluem os arquivos de textura no arquivo do mod.
- Elas omitem meta/0.pathc porque o DMM registra as texturas durante a montagem.

**Enviar para o DMM** grava o mesmo mod diretamente na pasta de mods do DMM.

> [!NOTE]
> Na primeira vez, escolha a pasta do DMM, a que contém o DMM.exe, se o CDMW não a encontrar.

Depois ative o mod no DMM e clique em Mount.

1. **Adicionar a um mod existente** amplia o pacote selecionado.
1. Revise os itens e arquivos incluídos antes de exportar.

- Pacote de item · .cdmw grava um pacote portátil que mantém a identidade do item.

1. Adicione-o na página Mods do Gerenciamento de mods e escolha **Enviar para o DMM**; o DMM o carrega no jogo.

<a id="new_item_studio-9"></a>

### Solução de problemas

- A primeira leitura dos arquivos depois que o jogo ou um mod os altera verifica o catálogo de arquivos em cache em relação aos arquivos de índice do jogo.
- Isso pode levar até um minuto em uma unidade lenta; as leituras seguintes reutilizam o resultado até que os arquivos mudem novamente.

> [!NOTE]
> Um erro na estrutura de ItemInfo pode surgir após uma atualização do jogo que altere os registros dos itens; pequenas atualizações nem sempre exigem atualizar o CDMW.

- Procure atualizações do CDMW e dos mods de itens.
- Copiar relatório de erro inclui a tabela de origem e os detalhes da leitura.
- Uma estrutura desconhecida também pode indicar um mod desatualizado ou dados danificados.

> [!NOTE]
> Se uma importação informar que as posições das articulações de repouso não correspondem ao rig do jogo, a armadura do objeto não é o esqueleto do modelo.

1. Escolha **Transferir do modelo** em **Pesos na próxima importação**, ou pondere o objeto no rig de **Exportar rig em GLB…** e importe de novo.

- Versões anteriores à 0.11.0-alpha.25 ignoravam a armadura, então um objeto que era importado antes pode ser recusado agora.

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
- Modelos que exigem download ou importação são resolvidos antes que Criar novo item abra sua etapa de Modelo.
- O posicionamento, a revisão de materiais, o planejamento de saída e qualquer decisão que altere o arquivo permanecem em Criar novo item.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ Conteúdo](#contents)

---

<a id="guide-item-icons"></a>

## Criador de ícones

<a id="icon_creator"></a>

**Criador de ícones** transforma uma imagem de origem em um recurso de ícone de item usando um destino de arquivo compatível como formato e autoridade de caminho.

- Escolha ou envie uma imagem, verifique seu ajuste e use as dimensões do ícone de destino e o contrato DDS.
- Gere um pacote de substituição para um ícone existente ou permita que Criar novo item use o resultado para uma nova identidade de equipamento.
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
- **Saída**, ao lado de Concluir Editar Malha e no topo de Ferramentas, mostra o caminho que a conclusão segue. Abra-a para alternar entre Exact e **Free Edit**, escolher uma pasta de pacote do **Free Edit** ou abrir um pacote no CDMW.
- Edições e Desfazer/Refazer permanecem em sessão isolada até que **Concluir edição de malha** valide e publique o resultado. Execute a validação novamente antes de exportar a revisão alterada.

1. Use **Orbitar** para navegar sem editar: arraste com o botão direito para orbitar, com o central para deslocar a vista e use a roda para ampliar ou reduzir.

- **Ajuste** enquadra toda a malha; **Enquadrar seleção** enquadra a seleção.
- **Sólido (texturizado)** exige materiais resolvidos.
- Sólido + Aramado, **Raio X**, **Normais**, **Limites** e **Ossos** oferecem vistas de inspeção.

- Modelos muito grandes com muitos materiais compõem seus materiais apenas enquanto couberem no limite de texturas de 768 MiB.
- As partes restantes mostram as texturas simples do jogo, e a linha de status informa quantas partes usam materiais simplificados.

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
> - Editar pesos exige uma estrutura PAC LOD0 Exata compatível e uma paleta óssea resolvida; a ferramenta separada Rig & Weights continua oculta.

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
> Editar perfis não cria guias de tecido nem vínculos ósseos, e o movimento da visualização não comprova o comportamento no jogo.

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

- Ajuste altera a geometria, não o esqueleto nem a animação.

- **Bake** é a última etapa de Transformação e ajuste, não a exportação.
- Depois de **Bake**, o painel indica as próximas etapas: escolha **Concluir edição de malha** no canto superior direito e depois **Criar mod** na página que abrir.
- Com a saída **Edição livre**, Concluir edição de malha salva o pacote diretamente.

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
- Configurações, regiões do corpo ou máscaras de proteção diferentes mantêm as ilhas independentes.

- Ajustes grandes e alterações nos controles deslizantes corporais podem levar até 90 segundos.

1. Verifique punhos, axilas, cintos e detalhes finos antes de usar Bake; dobras complexas ainda podem precisar de ajustes manuais.

- Desfaça uma aplicação ruim ou recarregue as malhas originais antes de ajustar novamente.

1. Ao ajustar e remover partes, uma sequência confiável é ajustar, conferir, **Bake**, **Concluir edição de malha** e depois **Iniciar próxima edição**.

- Exclua as partes indesejadas nessa próxima rodada de edição e crie o mod.

> [!NOTE]
> Topologia não suportada continua não suportada após reabrir.

- Corpo e roupas mantêm separados seus caminhos originais de arquivo.

<a id="mesh_editor-10"></a>

### Concluir edição de malha

> [!IMPORTANT]
> - Concluir edição de malha aceita uma revisão validada no CDMW.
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
- Criar novo item lista cada pacote de item .cdmw que grava, com as configurações com que foi gravado. Selecione o pacote e escolha **Continuar editando** para abri-lo em Criar novo item.
- Escolha Adicionar pacote de item... para um .cdmw gravado por uma versão anterior ou por outra pessoa. **Continuar editando** então reconstrói as configurações dele a partir do pacote. Pacotes criados por outras ferramentas, como pacotes de prefab ou de textura, aparecem na lista, mas não podem ser continuados.
- Para um pacote de item, **Remover da lista...** mantém o arquivo .cdmw e remove apenas as configurações salvas dele.

- Ao abrir um arquivo do jogo que já tem rascunhos, o CDMW pergunta antes de carregar qualquer coisa.

1. Escolha Retomar para o rascunho mais recente, Começar do zero para editar o arquivo do jogo ou **Escolher um rascunho...** para selecionar outro.

- Seus rascunhos são mantidos em qualquer caso.

- Se o jogo alterou o arquivo desde que o trabalho foi salvo, o CDMW pergunta antes de continuar a partir da cópia salva da versão anterior do arquivo.
- O histórico de Desfazer/Refazer não é salvo.
- Um salvamento antigo recuperado pode não incluir a edição mais recente.

<a id="mesh_editor-12"></a>

### Exportar arquivo de malha

1. Abra **Saída** e escolha Exportar….
1. Selecione GLB (.glb), FBX (.fbx) ou OBJ (.obj) e escolha um nome de arquivo.

- GLB aparece primeiro para editar modelos com esqueleto; OBJ não contém armadura nem pesos.

1. A exportação salva as alterações atuais e os arquivos complementares do CDMW sem finalizar a edição.
1. Mantenha os arquivos juntos.

- Para reimportar um arquivo editado com seu arquivo complementar, escolha Abrir pacote no CDMW... e selecione a pasta.
- A exportação separada para .gltf não está disponível.

1. Para editar em outro aplicativo, mantenha o GLB, FBX ou OBJ exportado junto dos arquivos auxiliares do CDMW.

- O retorno exato exige identidade estável de vértices e juntas; modificadores que alteram a topologia podem invalidá-lo.
- No Blender, preserve os atributos _CDMW_VERTEX_ID para GLB ou a camada UV CDMW_VERTEX_ID para FBX, exporte as malhas e a armação pretendidas e inclua todas as influências dos ossos.

1. Siga o guia de intercâmbio editável para configurações específicas de cada formato.

<a id="mesh_editor-13"></a>

### Criar mod

- **Criar mod** grava pacotes de arquivos soltos para o DMM (Definitive Mod Manager).
- Outros gerenciadores de mods não são compatíveis desde a atualização do DLC de outubro de 2026.

**Criar mod** inclui os arquivos auxiliares gerados necessários.

> [!NOTE]
> A exportação de uma única malha pode ficar indisponível se esses arquivos não puderem acompanhá-la.

- Pastas de saída e ZIPs existentes não são sobrescritos.
- Se o resultado for incerto, confira a saída final antes de tentar novamente com outro destino.

- Depois de um **Ajuste**, **Criar mod** deixa de fora o corpo ao qual a roupa foi ajustada, também em uma passada de edição posterior, assim o mod altera apenas a roupa e outros mods de corpo continuam funcionando.
- Para incluir também as alterações que você fez no corpo, ative **Incluir o corpo** na janela **Criar mod**.

1. Para verificar uma exportação, reabra a saída realmente concluída com suas dependências e compare uma edição conhecida.

> [!NOTE]
> Abrir a entrada original do arquivo ou retomar o editor ativo não relê os bytes exportados.

- A aparência da visualização e a validação do pacote continuam separadas dos testes no jogo.

- **Exportar arquivo de malha** grava um recurso reconstruído separado.
- As sobreposições de arquivos estão desativadas porque são incompatíveis com a atualização do DLC.
- Grupo de arquivo DMM grava a malha como um grupo de arquivos em uma pasta de pacote que o DMM fornece pelo caminho; nada é instalado no jogo. Penteados são sempre criados assim, junto com a opção da barbearia.

1. Use Texturas para editar texturas; Aparência do cabelo também oferece um fluxo dedicado à edição DDS.
1. Use Criar novo item para uma nova identidade de equipamento e Posicionamento e animações para posicionar equipamentos.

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

- **Posicionamento e animações** muda onde um personagem carrega uma arma e suas animações, depois salva o resultado como mod para o DMM.
- A visualização 3D fica à esquerda; as abas à direita são **Posição**, **Animações**, **Editar animação**, **Armadura**, **Seu mod**, **Avançado** e **Ajuda**.

**Mover uma arma para outro lugar no corpo**

1. Escolha **Caracter** e **Arma** no topo. O slot correspondente é escolhido para você.
1. Ligado **Posição**, escolha um lugar em **Carregada em**. A arma vai para lá ao ser guardada e recebe seu próprio ponto de fixação para que nada mais se mova junto.
1. Definir **Mostrar arma** a **Guardar**, experimente armaduras na aba **Armadura** e pressione **Verificar interseções**.
1. Opcional: em **Animações**, escolha **Usar animações de outra arma…** para dar a ela um saque que alcance o novo lugar. Você vê cada arquivo que seria alterado e pode assistir ao resultado antes de mudar algo.

**Ajustar a posição ou o ângulo**

- **Posição > Ajuste fino** já mostra o ponto de fixação que segura o item como está na tela. Use os botões **Mover** e **Etapa**, digite um **Ângulo**, ou escolha **Mover**, **Girar** ou **Inclinação** e arraste na visualização.
- A nota sob o nome do ponto diz o que mais se move com ele. Um ponto de fixação compartilhado por vários slots não pode ser salvo após uma alteração, pois moveria todos eles; mova o item com **Carregada em** em vez disso.

**Alterar uma animação ou criar uma nova**

1. Reproduza a animação em **Animações**, abra **Editar animação** e escolha **Editar a animação em reprodução**. **Criar uma nova a partir desta pose** cria uma nova animação a partir da pose na tela.
1. Escolha um **Osso**, ou clique na articulação dele na visualização, mova o cursor de reprodução na linha do tempo no topo da aba e **Virar** ou **Mover** o osso. Cada alteração cria um quadro-chave para esse osso naquele instante, somado à animação; entre quadros-chave, o osso passa suavemente de um ao seguinte. Arraste um quadro-chave na linha do tempo para movê-lo para outro instante ou clique com o botão direito nele para removê-lo.
1. Para posicionar uma mão ou um pé, use **Alcançar com uma mão ou um pé**: **Mover** a mão ou o pé e o braço ou a perna se dobrará para alcançar o ponto. **Fixar aqui** mantém a mão ou o pé no lugar, como um pé no chão ou uma mão na empunhadura, até você usar **Soltar aqui**. Se o corpo se afastar além do alcance do braço ou da perna, o membro se estica em direção ao ponto.
1. Alteração **Velocidade** ou o trecho da animação usado, reproduza ao contrário, mantenha a pose final, altere a **Distância percorrida**, **Espelhar esquerda e direita**, ou aproveite uma parte do corpo, como os braços, da animação selecionada em **Animações**. O personagem mostra cada alteração assim que você a faz.
1. **Unir outra animação depois desta** reproduz a animação selecionada em **Animações** logo depois. As duas se misturam durante a **Transição**, e o personagem continua de onde a primeira termina, voltado para a mesma direção.
1. Para animar no Blender, escolha **Exportar para Blender…**, importe o .glb no Blender, anime as articulações, exporte glTF 2.0 com a animação e escolha **Importar do Blender…**. Os ossos são associados pelo nome.
1. Verifique **Substitui**, que indica a animação do jogo a ser substituída, e depois escolha **Adicionar a Seu mod**. O jogo continua solicitando esse arquivo e recebe o novo movimento; as cópias para distâncias maiores (LOD) não são editadas.

**Salvar o mod**

1. Abrir **Seu mod**. Cada alteração é descrita em palavras simples; desmarque o que quiser deixar de fora ou remova.
1. Dê um nome ao mod e escolha **Direto na pasta de mods do DMM** ou **Uma pasta que eu escolher**, depois pressione **Salvar como mod**.
1. No DMM, marque o mod e pressione Mount. O README.txt do mod lista o que verificar no jogo.

> [!WARNING]
> **Avançado** contém a lista completa de pontos de fixação e o que cada um afeta, novos pontos, Ossos acionados (experimental: o jogo pode não ler estes arquivos), Comportamento do rig, redirecionamento de gráficos de ação e os arquivos alterados exatos.

> [!WARNING]
> - **Experimental:** animações editadas e novas, Alcançar, Fixar, junções e ajustes de tempo, e mods salvos a partir de **Seu mod** ainda não foram testados no jogo.
> - Confira o resultado no jogo antes de confiar nele.

Sempre que a aba abre, ela compara suas cópias dos arquivos com o jogo instalado e as renova após uma atualização.

> [!NOTE]
> - Alterações anteriores a uma atualização não podem ser salvas.
> - Prévias e verificações desta ferramenta não comprovam o comportamento no jogo; teste o mod no jogo.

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

- O DMM (Definitive Mod Manager) carrega os itens do CDMW no jogo.
- O Gerenciamento de mods mantém uma lista de pacotes de itens .cdmw e os envia ao DMM como um único mod.

1. Em Mods, escolha Adicionar pacotes de itens e selecione os arquivos .cdmw.
1. Selecione os pacotes a enviar, ou não selecione nenhum para enviar todos, e escolha **Enviar para o DMM**. Na primeira vez, escolha a pasta do DMM, a que contém o DMM.exe, se o CDMW não a encontrar.
1. No DMM, ative o mod chamado CDMW items, clique em Mount e inicie o jogo pelo DMM.

- Pacotes salvos antes da introdução da extensão .cdmw terminam em .cditem.
- Eles continuam carregando e não precisam de conversão.

- Enviar de novo substitui o CDMW items.

1. Mantenha todos os seus itens do CDMW nesse único mod: um mod do DMM contém tabelas completas de itens e lojas, então dois mods desse tipo substituem os itens um do outro.

- Cada item mantém seu ID de um envio para o outro, para que os jogos salvos encontrem seus itens novamente; o CDMW registra os IDs na pasta .cdmw dentro da pasta do jogo.

Após uma atualização do jogo, envie os itens de novo.

> [!NOTE]
> Um pacote recusado por uma dependência de jogo incompatível precisa ser atualizado primeiro em Criar novo item.

Um mod do DMM que substitua as tabelas de itens ou de lojas pode ocultar os itens do CDMW.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

- A conversão de mods entre gerenciadores de mods não é mais oferecida.
- Desde a atualização do DLC de outubro de 2026, o CDMW grava mods apenas para o DMM (Definitive Mod Manager), e os novos itens também como pacotes .cdmw.

<a id="mod_packaging"></a>

### Empacotamento de mods e saída

- **Criar mod** grava pacotes de arquivos soltos para o DMM (Definitive Mod Manager).
- Outros gerenciadores de mods não são compatíveis desde a atualização do DLC de outubro de 2026.

O aplicativo mantém a saída normal do fluxo de trabalho e o pacote pronto para mod separados para que você possa revisar os resultados antes de colocá-los em um gerenciador de mods.

- **Raiz de saída** é a pasta normal de resultados DDS para Fluxo de trabalho de textura.
- **Exportação pronta para mod** gravam uma árvore solta prefixada por pacote com `manifest.json` e metadados opcionais do gerenciador quando o modo de exportação estiver ativado.
- **Gerenciadores de mods de destino**: os pacotes são gravados para o DMM. Pacotes de malhas, texturas e itens novos têm estruturas e limites de compatibilidade diferentes. Mantenha a estrutura de pastas e os descritores gerados; não copie regras de metadados de outro fluxo de trabalho.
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

1. **Adicionar a um mod existente** amplia o pacote selecionado.
1. Revise os itens e arquivos incluídos antes de exportar.

- Pacote de item · .cdmw grava um pacote portátil que mantém a identidade do item.

1. Adicione-o na página Mods do Gerenciamento de mods e escolha **Enviar para o DMM**; o DMM o carrega no jogo.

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
- Em Filtro de caminho, o texto simples corresponde em qualquer parte do caminho. Com \* ou ? como curingas, \*.xml corresponde a nomes de arquivo e object/\* corresponde a essa pasta em qualquer profundidade.
- Com Regex ativado, ^ e $ marcam o início e o fim de cada linha.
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

Pesquisa de recursos estuda as texturas da exibição atual do Navegador de arquivos: como se agrupam em conjuntos, qual o tipo de cada textura, o que as referencia e como suas texturas reconstruídas se comparam com as originais.

> [!NOTE]
> Ela apenas lê os arquivos e não altera arquivos do jogo.

1. Carregue os arquivos no Navegador de arquivos e filtre-o para os arquivos que deseja estudar.
1. Abra Pesquisa de recursos em Utilitários e clique em **Atualizar pesquisa**. Conjuntos de texturas, Revisão de classificação, Mapa de calor e Análise de Textura mostram este instantâneo até você atualizar de novo; Referências faz buscas no arquivo compactado atual, e Restrições da IU tem sua própria varredura.
1. Escolha uma página na fileira de abas. Na maioria das páginas, o painel Arquivos compactados à direita lista os mesmos arquivos; selecione um para ver a prévia. Revisão de classificação e Análise de Textura mostram ali seus próprios detalhes.

| Página | O que mostra | O que fazer |
| --- | --- | --- |
| Conjuntos de texturas | Texturas relacionadas agrupadas em conjuntos e o tipo atribuído a cada textura. | Selecione um conjunto e clique em **Extrair conjunto selecionado** para extrair juntas as texturas e os arquivos sidecar dele. |
| Revisão de classificação | Texturas que não puderam ser classificadas com segurança, com prévia e os motivos de cada sugestão. | Escolha uma etiqueta. Em Salvar em, escolha este arquivo, os arquivos desconhecidos desta família ou os arquivos desconhecidos das famílias selecionadas. Remover de apaga novamente as etiquetas salvas. |
| Referências | Materiais, sidecars e arquivos XML que apontam para uma textura, ou as texturas que um material usa. | Clique em **Localizar referências** em Arquivos compactados ou clique duas vezes em um arquivo. Você também pode digitar um caminho e clicar em Resolver. |
| Restrições da IU | Texturas de interface cujo tamanho na tela é fixado por uma caixa GetRect no XML de interface do jogo. | Clique em **Digitalizar referências de interface de usuário**. Ampliar só uma textura dessas não a deixa maior no jogo. |
| Mapa de calor | Onde as texturas se concentram, classificadas por área do sistema, pasta e pacote. | Passe o mouse sobre uma linha para ver caminhos de exemplo. |
| Análise de Textura | Cadeias de mip, mapas normais e orçamento de memória das suas texturas reconstruídas comparadas com as originais. | Em Texturas, defina as duas pastas DDS, a dos originais e a das suas texturas reconstruídas, e depois atualize. Selecione uma linha para ver detalhes ou exporte o relatório como CSV ou JSON. |
| Notas | Suas próprias notas e etiquetas sobre arquivos compactados, resultados da Pesquisa de texto ou arquivos comparados. | Escolha um alvo, escreva a nota e clique em **Salvar nota**. As notas ficam salvas ao lado do EXE. |

- As etiquetas salvas ficam neste PC.
- Verificações futuras e as políticas de textura usadas na compilação as reutilizam.

> [!WARNING]
> - Os tipos de textura e as referências vêm de nomes de arquivo, caminhos e arquivos sidecar.
> - Trate-os como indícios a revisar, não como prova de como o jogo usa uma textura.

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
- [Configurações, arquivos e dependências](#settings_files)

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

No layout “Compacto”, selecione Discord acima de “Ajuda” na barra lateral para abrir o convite da comunidade no navegador padrão.

<a id="settings_files"></a>

### Configurações, arquivos e dependências

O aplicativo armazena suas configurações locais e cache de arquivo ao lado do executável ou da fonte local. checkout.

- O executável portátil para Windows se chama CDMW.exe.
- Confira a versão em Sobre ou nas propriedades do arquivo no Windows; o arquivo de configurações continua se chamando CrimsonDesertModWorkbench.cfg.

- **Arquivo de configuração**: `CrimsonDesertModWorkbench.cfg`
- **Cache de arquivo**: `workspace/cache`
- **README**: `README.md`
- **Licença**: `LICENSE`
- **Avisos de terceiros**: `THIRD_PARTY_NOTICES.md`

#### Requisitos externos

- **cd-texture-dx.exe** está incluído e é necessário para visualização de DDS, conversão de DDS para PNG, visualização de comparação e DDS reconstruir.
- **Real-ESRGAN NCNN** e **chaiNNer** são back-ends opcionais.

#### Referências

- [Projeto Microsoft DirectXTex](https://github.com/microsoft/DirectXTex)
- [página de download do chaiNNer](https://chainner.app/download/)
- [Real-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Desempacotador do Deserto Carmesim](https://www.nexusmods.com/crimsondesert/mods/62)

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

<a id="dds-raw-preview"></a>

### Bytes brutos no lugar da prévia DDS

`Showing raw stored bytes because the decoded preview path failed.`

- Este aviso pode aparecer para entradas DDS no Navegador de arquivos quando a decodificação normal da prévia falha.
- O CDMW exibe os bytes armazenados no arquivo em vez da imagem decodificada.

> [!NOTE]
> É um aviso sobre a exibição alternativa, não um código de erro numerado, e por si só não comprova que o DDS está corrompido.

1. Abra Detalhes para a entrada selecionada.
1. Copie a linha completa do erro, incluindo o texto após os dois-pontos. `Decoded preview failed: ...`
1. Inclua no relato o caminho completo da entrada no arquivo, o pacote, a versão do CDMW e a ação que provocou o aviso.

O erro original pode estar relacionado à descompactação do arquivo, à reconstrução de um DDS parcial ou ao auxiliar DDS nativo.

> [!NOTE]
> Use esse erro para escolher o próximo passo; este aviso de exibição alternativa não indica uma solução universal.

`Readable strings from the first 128.0 KB of binary data:`

São fragmentos imprimíveis encontrados em dados binários, não o erro de decodificação.

> [!NOTE]
> As sequências ilegíveis não identificam a causa.

`String scan truncated to keep the preview responsive.`

A busca para após os primeiros 128 KB para manter a prévia responsiva.

> [!NOTE]
> Isso não significa que o próprio arquivo DDS esteja truncado.

Consulte os erros e avisos identificados na [Biblioteca de códigos de erro](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_code_library).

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

<a id="guide-error-code-library"></a>

## Biblioteca de códigos de erro

<details>
<summary>Índice da documentação</summary>

- [Biblioteca de códigos de erro](#error_code_library)
- [Mensagens de erro dos arquivos do jogo](#error_messages_archive)
- [Mensagens de erro de formatos de arquivo](#error_messages_formats)
- [Mensagens de erro de malhas e edição](#error_messages_mesh)
- [Mensagens de erro de materiais](#error_messages_materials)
- [Mensagens de erro de texturas](#error_messages_textures)
- [Mensagens de erro de criação de itens](#error_messages_items)
- [Mensagens de erro de posicionamento e animação](#error_messages_placement)
- [Mensagens de erro de pacotes e recuperação](#error_messages_packages)
- [Mensagens de erro de itens independentes e do carregador](#error_messages_independent)
- [Mensagens de erro de tradução e provedores](#error_messages_translations)
- [Mensagens de erro de configurações e inicialização](#error_messages_settings)
- [Mensagens de erro de captura e pesquisa](#error_messages_capture)
- [Outras mensagens de erro do aplicativo](#error_messages_other)
- [Erros do Windows e de ferramentas externas](#external_errors)

</details>

<a id="error_code_library"></a>

### Biblioteca de códigos de erro

O índice completo de mensagens está armazenado com este Wiki nos arquivos abaixo, pois o GitHub limita o texto que uma página pode exibir. Os arquivos contêm todas as mensagens indexadas, suas origens e grupos de resolução. O arquivo JSON é destinado a ferramentas de busca e assistentes de IA.

[Índice completo de mensagens (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/index.json#sha256=cc5f210d0aeac2e73c9efb660f0b0abaf04e57da7b8c51f03ba19128c85d9747)

Busque o código exato da mensagem, do registro em tempo real ou do relatório de diagnóstico. Maiúsculas e minúsculas fazem diferença. O mesmo código pode ter detalhes diferentes; guarde a mensagem completa e a ação que o provocou.

Esta biblioteca cobre erros nomeados, resultados de validação e famílias de diagnósticos do CDMW no código-fonte documentado. Alguns códigos registrados são reservados e podem não aparecer em todas as versões. Não atribui significados do CDMW a erros arbitrários do Windows, números de saída de processos ou erros de outros gerenciadores.

O texto do diagnóstico é citado sem alterações para permitir buscas, inclusive as mensagens em inglês. Chaves indicam valores preenchidos durante a execução ou uma família de códigos. As orientações ao redor estão traduzidas. Os links do código-fonte identificam o componente responsável pela verificação; a versão instalada pode diferir do código atualmente publicado.

Leia a gravidade no relatório real: error, fatal e blocker normalmente interrompem a operação; warning pede revisão; info e capturas bem-sucedidas não são falhas. Um resultado obsoleto costuma ser descartado para proteger o trabalho mais recente. Uma verificação bem-sucedida não comprova aparência, comportamento no jogo ou compatibilidade de saves.

Antes de tentar uma gravação novamente, confira o destino e o relatório de recuperação. Guarde a entrada original e os backups. Não ignore recusas de segurança, apague arquivos de recuperação ou reinstale mods repetidamente para eliminar um código. Se a causa continuar incerta, use Relatar um problema com código, detalhes completos, versão do CDMW, gerenciador escolhido e passos para reproduzir.

O índice inclui erros sem código, recusas de validação, avisos e diagnósticos nativos ou de auxiliares. Busque uma parte característica da mensagem além do código. Chaves e marcadores com porcentagem representam valores de execução, como caminhos, números ou erros anteriores; não são texto que você deve digitar.

Cada grupo apresenta causas possíveis e soluções, seguidas das mensagens e dos arquivos de código responsáveis. Uma causa é uma pista, não um diagnóstico comprovado apenas pelo texto. Siga instruções mais específicas do erro real. A mesma mensagem pode vir de ferramentas diferentes.

A auditoria inclui o Python do aplicativo, as ferramentas de recursos e os auxiliares próprios em Rust, C++ e .NET. Testes unitários, ambientes de teste de desenvolvimento, arquivos gerados e bibliotecas de terceiros incorporadas são excluídos. Uma entrada pode pertencer a um auxiliar opcional ou caminho protegido não usado pela versão instalada.

Algumas falhas contêm apenas uma exceção, mensagem do sistema, resposta de provedor ou saída de subprocesso fornecida durante a execução. Seus textos possíveis não formam uma lista finita do CDMW. A orientação sobre erros externos explica como identificar a origem e preservar os detalhes necessários para o diagnóstico.

- [Mensagens de erro dos arquivos do jogo](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_archive)
- [Mensagens de erro de formatos de arquivo](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_formats)
- [Mensagens de erro de malhas e edição](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_mesh)
- [Mensagens de erro de materiais](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_materials)
- [Mensagens de erro de texturas](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_textures)
- [Mensagens de erro de criação de itens](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_items)
- [Mensagens de erro de posicionamento e animação](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_placement)
- [Mensagens de erro de pacotes e recuperação](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_packages)
- [Mensagens de erro de itens independentes e do carregador](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_independent)
- [Mensagens de erro de tradução e provedores](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_translations)
- [Mensagens de erro de configurações e inicialização](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_settings)
- [Mensagens de erro de captura e pesquisa](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_capture)
- [Outras mensagens de erro do aplicativo](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#error_messages_other)
- [Erros do Windows e de ferramentas externas](https://github.com/Ratty123/CDMW-Full/wiki/Portugu%C3%AAs-%28Brasil%29#external_errors)

<a id="errors-native_tools"></a>

<details>
<summary><strong>Identificadores de auxiliares nativos e ferramentas de recursos</strong></summary>

Esses identificadores vêm de auxiliares nativos, tarefas de texturas e validações das ferramentas. Um nome de enumeração ou status nativo numérico identifica o componente que informa o erro; não é um número de erro do Windows. Consulte a mensagem e sua seção de referência para causas e soluções. Se faltar um relatório ou a publicação falhar, confira a saída do auxiliar e o destino final antes de repetir.

**`ArchiveError::Cancelled`**

- [Operações canceladas](#errors-recovery-cancelled)
- `operation cancelled`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::CountOverflow`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `archive table count is not representable`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::DecodedSize`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `decoded entry size mismatch: expected {expected}, actual {actual}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EmptyPath`**

- [Nada disponível para processar](#errors-recovery-empty)
- `virtual path is empty for entry {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EntryTooLarge`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `archive entry exceeds configured limit ({actual} > {limit} bytes)`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::IndexTooLarge`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `archive index exceeds configured limit ({actual} > {limit} bytes)`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidArchiveRoot`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `invalid archive root: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPathOffset`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `invalid virtual path record at offset {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPayloadIndex`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `payload index {payload_index} is outside the PAZ table`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Io`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `I/O error: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Lz4`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `LZ4 block failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PartialDds`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `Partial DDS reconstruction failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathCycle`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `virtual path parent cycle at offset {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathLimit`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `virtual path exceeds configured depth or byte limit`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PayloadRange`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `payload range is outside {path}: offset={offset}, size={size}, file={file_size}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SourceChanged`**

- [Estado alterado ou desatualizado](#errors-recovery-stale)
- `source file changed during read: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SparseDds`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `Sparse DDS reconstruction failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::TooManyEntries`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `archive contains {actual} entries, exceeding configured limit {limit}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Truncated`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `archive index is truncated while reading {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedCompression`**

- [Operações não compatíveis](#errors-recovery-unsupported)
- `unsupported archive compression type {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedEncryption`**

- [Operações não compatíveis](#errors-recovery-unsupported)
- `unsupported archive encryption type {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`CDMW_ARCHIVE_BUFFER_TOO_SMALL`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `CDMW_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Fonte**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_FORMAT_ERROR`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `CDMW_ARCHIVE_FORMAT_ERROR = 3`

**Fonte**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_INVALID_ARGUMENT`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `CDMW_ARCHIVE_INVALID_ARGUMENT = 1`

**Fonte**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_IO_ERROR`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `CDMW_ARCHIVE_IO_ERROR = 2`

**Fonte**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_UNSUPPORTED`**

- [Operações não compatíveis](#errors-recovery-unsupported)
- `CDMW_ARCHIVE_UNSUPPORTED = 4`

**Fonte**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Fonte**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_FORMAT_ERROR`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_FORMAT_ERROR = 3`

**Fonte**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT = 1`

**Fonte**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_IO_ERROR`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_IO_ERROR = 2`

**Fonte**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_UNSUPPORTED`**

- [Operações não compatíveis](#errors-recovery-unsupported)
- `CDMW_FULL_ARCHIVE_UNSUPPORTED = 4`

**Fonte**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_MESH_AUTHORITY_REJECTED`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `CDMW_MESH_AUTHORITY_REJECTED = 2`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL = 9`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUSY`**

- [Arquivos em uso](#errors-recovery-locked)
- `CDMW_MESH_INTERACTION_BUSY = 7`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INTERNAL_ERROR`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_INTERNAL_ERROR = 11`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_ARGUMENT`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_ARGUMENT = 1`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_SIZE`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_SIZE = 2`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_STATE`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_STATE = 8`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REJECTED`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_REJECTED = 10`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REVISION_MISMATCH`**

- [Estado alterado ou desatualizado](#errors-recovery-stale)
- `CDMW_MESH_INTERACTION_REVISION_MISMATCH = 6`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_EXISTS`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_SESSION_EXISTS = 5`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`**

- [Arquivos ou recursos ausentes](#errors-recovery-missing)
- `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND = 4`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`**

- [Configurações, esquemas e versões](#errors-recovery-configuration)
- `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION = 3`

**Fonte**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`EmbeddedWindowError::InvalidParentHandle`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `embedded parent HWND is invalid`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnexpectedWindowHandle`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `the created window is not a Win32 window`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnsupportedPlatform`**

- [Operações não compatíveis](#errors-recovery-unsupported)
- `embedded child windows are supported on Windows only`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::WindowHandleUnavailable`**

- [Arquivos ou recursos ausentes](#errors-recovery-missing)
- `the created window has no native HWND`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EvidenceError::DestinationExists`**

- [Saída existente ou em conflito](#errors-recovery-conflict)
- `destination already exists; refusing non-atomic replacement: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::InvalidDestination`**

- [Nada disponível para processar](#errors-recovery-empty)
- `destination has no usable file name: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Io`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `I/O error: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Json`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `JSON error: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`FormatError::EmptyGeometry`**

- [Nada disponível para processar](#errors-recovery-empty)
- `no validated renderable geometry was found`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidHeader`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `mesh header is invalid`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidIndex`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `mesh contains an out-of-range triangle index`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidMagic`**

- [Operações não compatíveis](#errors-recovery-unsupported)
- `mesh container magic is unsupported`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidSkeleton`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `PAB skeleton hierarchy is invalid: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::NonFiniteGeometry`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `mesh contains non-finite decoded geometry`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ParDecompression`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `compressed PAR section failed to decompress: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ResourceLimit`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `mesh table exceeds configured resource limits`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::Truncated`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `{0} input is too small or truncated`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedExtension`**

- [Operações não compatíveis](#errors-recovery-unsupported)
- `unsupported mesh extension`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedLayout`**

- [Operações não compatíveis](#errors-recovery-unsupported)
- `unsupported or ambiguous mesh layout: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`HairError::Cancelled`**

- [Operações canceladas](#errors-recovery-cancelled)
- `Hair preparation cancelled`

**Fonte**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`HairError::Invalid`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `Invalid hair authoring state: {0}`

**Fonte**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`InteractionError::Busy`**

- [Arquivos em uso](#errors-recovery-locked)
- `another modal operator already owns pointer input`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidShape`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `selection shape contains invalid coordinates`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidTransition`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `operator transition is invalid`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::Mesh`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::ShapeLimit`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `selection shape exceeds the retained-point limit`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::StaleSnapshot`**

- [Estado alterado ou desatualizado](#errors-recovery-stale)
- `interaction snapshot is stale`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`LoaderError::Busy`**

- [Arquivos em uso](#errors-recovery-locked)
- `the bounded loader queue is busy`

**Fonte**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`LoaderError::Disconnected`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `the loader worker is no longer available`

**Fonte**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`MaterialSidecarError::InvalidEncoding`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `material sidecar is not valid UTF-8`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MaterialSidecarError::ResourceLimit`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `material sidecar exceeds the {MATERIAL_SIDECAR_MAX_BYTES}-byte resource limit`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MeshError::EmptyOperation`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `operation has no eligible elements`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::InvalidSource`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `source document contains an invalid vertex or face`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::Invariant`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `topology invariant failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::MissingLod`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `source document has no editable LOD`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::ResourceLimit`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `resource limit exceeded`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::StaleHandle`**

- [Estado alterado ou desatualizado](#errors-recovery-stale)
- `stale or missing element handle`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`OracleError::Cancelled`**

- [Operações canceladas](#errors-recovery-cancelled)
- `export cancelled`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::CountOverflow`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `resource count is not representable`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::DestinationExists`**

- [Saída existente ou em conflito](#errors-recovery-conflict)
- `output already exists: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Evidence`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `evidence error: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Io`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `I/O error: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Json`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `JSON error: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`RenderError::Device`**

- [Falhas gráficas e de renderização](#errors-recovery-gpu)
- `wgpu device request failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::GpuFault`**

- [Falhas gráficas e de renderização](#errors-recovery-gpu)
- `GPU rendering stopped: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidOverlay`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `overlay line geometry is invalid: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidSnapshot`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `draw snapshot material ownership is invalid: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::NoAdapter`**

- [Falhas gráficas e de renderização](#errors-recovery-gpu)
- `no Direct3D 12 adapter is available`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::ResourceLimit`**

- [Falhas gráficas e de renderização](#errors-recovery-gpu)
- `draw snapshot exceeds GPU index limits`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Surface`**

- [Falhas gráficas e de renderização](#errors-recovery-gpu)
- `window surface creation failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFormat`**

- [Nada disponível para processar](#errors-recovery-empty)
- `window surface has no supported format`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFrame`**

- [Falhas gráficas e de renderização](#errors-recovery-gpu)
- `surface frame failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Texture`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `DDS texture upload failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`ReplayError::Interaction`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `interaction failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::InvalidOrdinal`**

- [Arquivos ou recursos ausentes](#errors-recovery-missing)
- `replay references an element ordinal that does not exist`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::Mesh`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`SessionError::InvalidManifest`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `CDMW session manifest is invalid: {0}`

**Fonte**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::InvalidPayload`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `CDMW session payload is invalid: {0}`

**Fonte**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Io`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `CDMW session IO failed: {0}`

**Fonte**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Json`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `CDMW session JSON failed: {0}`

**Fonte**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Protocol`**

- [Configurações, esquemas e versões](#errors-recovery-configuration)
- `CDMW session protocol failed: {0}`

**Fonte**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`TextureError::InvalidDimensions`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `DDS dimensions or mip count are invalid`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidHeader`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `DDS magic or header size is invalid`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidPixelPayload`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `RGBA8 pixel payload length does not match the requested DDS dimensions`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::ResourceLimit`**

- [Limites de recursos e formatos](#errors-recovery-limits)
- `DDS payload exceeds the {DDS_MAX_PAYLOAD_BYTES}-byte resource limit`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::Truncated`**

- [Arquivos ou recursos ausentes](#errors-recovery-missing)
- `DDS header is missing or truncated`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::TruncatedPayload`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `DDS mip payload is truncated`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedDecode`**

- [Operações não compatíveis](#errors-recovery-unsupported)
- `DDS format is not supported for CPU material composition`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedUpload`**

- [Falhas gráficas e de renderização](#errors-recovery-gpu)
- `DDS format or resource kind is not supported for direct 2D GPU upload`

**Fonte**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`accepted`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`access_denied`**

- [Acesso negado](#errors-recovery-permission)

**Fonte**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`animation_family_mismatch`**

- [Falhas de saída e publicação](#errors-recovery-write)
- `{operation.operation_id} would write {command.game_path}, which is in the {family} family — not one of this equipment unit's target families ({', '.join(scope.allowed_animation_families)})`
- `{path} belongs to the {family} family, which is not one of the selected equipment unit's target families ({', '.join(sorted(allowed_families))})`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`animation_out_of_scope`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `{operation.operation_id} would replace {command.game_path}, which its own animation target allowlist does not name`
- `{path} would be replaced but is not in the operation's animation target allowlist`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`atomic_publication_failed`**

- [Falhas de saída e publicação](#errors-recovery-write)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`case_left_behind`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `{link.part_name} ({link.role}) stays on its old socket while {unit.primary_part} moves; the two may separate or snap`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`case_not_handled`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `{unit.primary_part} moves but its {link.role} {link.part_name} was not, and no exception was confirmed`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_file_out_of_scope`**

- [Falhas de saída e publicação](#errors-recovery-write)
- `{path} changed but is not a descriptor file the selected operation may write`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_out_of_scope`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `{operation.operation_id} changed {command.target}, which its own allowlist does not name ({', '.join(scope.allowed_descriptor_parts) or 'nothing'})`
- `{part} changed but is not part of the selected operation (allowed: {', '.join(sorted(allowed_parts)) or 'none'})`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`destination_unrecorded`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `This placement operation did not record its destination socket, so the orientation zone check could not run`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`donor_risk`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`foreign_command`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `{operation.operation_id} carries commands from {', '.join(sorted(stray))}`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`invalid_decode_request`**

- [Operações não compatíveis](#errors-recovery-unsupported)
- `unsupported output pixel type: {output_pixel_type}`

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_encode_request`**

- [Valores ou seleções inválidos](#errors-recovery-input)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_path`**

- [Valores ou seleções inválidos](#errors-recovery-input)

**Fonte**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`invalid_png_input`**

- [Valores ou seleções inválidos](#errors-recovery-input)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_report_json`**

- [Valores ou seleções inválidos](#errors-recovery-input)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`io_error`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)

**Fonte**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`large_replacement`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `{len(changed.animation_paths)} animation files would be replaced`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`locked`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)

**Fonte**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing`**

- [Arquivos ou recursos ausentes](#errors-recovery-missing)

**Fonte**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing_input`**

- [Arquivos ou recursos ausentes](#errors-recovery-missing)
- `PNG input does not exist: {request.input_path}`

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`missing_job_results`**

- [Arquivos ou recursos ausentes](#errors-recovery-missing)
- `native report omitted {len(missing_jobs)} requested job(s)`

**Fonte**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report`**

- [Arquivos ou recursos ausentes](#errors-recovery-missing)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report_items`**

- [Arquivos ou recursos ausentes](#errors-recovery-missing)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`model_mismatch`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `The selected operations belong to different characters: {', '.join(sorted(models))}`
- `{operation.operation_id} is scoped to {operation.scope.model} but its equipment unit belongs to {unit.model}`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`native_decode_failed`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `native texture decode item failed`

**Fonte**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`native_helper_missing`**

- [Auxiliares ausentes ou incompatíveis](#errors-recovery-helper)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`native_item_failed`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`nonzero_returncode`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`operation_conflict`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_unreviewed`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `The aim for {', '.join(sorted(borrowed_aims))} was borrowed or authored by hand and has not been marked reviewed`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_zone_mismatch`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `{command.target} hangs on {destination} ({want_zone}) but is aimed by {child}, which belongs to the {have_zone}`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`overwrite_rejected`**

- [Saída existente ou em conflito](#errors-recovery-conflict)
- `output exists and overwrite=false: {request.output_path}`

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`path_too_long`**

- [Limites de recursos e formatos](#errors-recovery-limits)

**Fonte**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`placement_missing`**

- [Arquivos ou recursos ausentes](#errors-recovery-missing)
- `{operation.operation_id} is a placement operation but records no route change, so nothing would move`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_blocked`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `The operation contains blocked preparation checks`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_invalid`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `The operation preparation record is invalid`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_mismatch`**

- [Dados de arquivo inválidos ou incompletos](#errors-recovery-format)
- `The operation payload differs from its reviewed preparation`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_source_changed`**

- [Estado alterado ou desatualizado](#errors-recovery-stale)
- `Preparation source changed; refresh and prepare the operation again: {path}`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preview_deferred_by_environment`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`shared_socket_modified`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `{socket_name} is used by {', '.join(users)} and was changed in place; clone it and reroute only this operation's rows`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`socket_file_out_of_scope`**

- [Falhas de saída e publicação](#errors-recovery-write)
- `{operation.operation_id} changed {command.game_path}, which its own allowlist does not name`
- `{path} changed but is not a socket file the selected operation may write`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`undefined_socket`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)
- `{command.target}.{command.field_name} points at {command.text}, which no packaged file defines`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unknown_operation`**

- [Valores ou seleções inválidos](#errors-recovery-input)
- `Operation {oid} is not in the session history, so it cannot be packaged`

**Fonte**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unsafe_dds_input`**

- [Falhas inesperadas ou repassadas](#errors-recovery-internal)

**Fonte**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Operações de arquivos de jogo</strong></summary>

Esses códigos vêm do processo de arquivos, da conexão com o CDMW ou da recuperação do catálogo. A leitura, consulta ou exportação afetada para; o erro isolado não indica um arquivo corrompido. Confira caminho e etapa informados. Feche operações concorrentes, verifique acesso e espaço livre e tente novamente. Após atualizar o jogo ou mods, faça nova varredura das fontes atuais. Para auxiliares ausentes ou incompatíveis, use uma distribuição completa e correspondente do CDMW. Travamentos, erros de protocolo ou tempos limite repetidos precisam do relatório copiado.

**`backend_incompatible`**

- O auxiliar de arquivos ou sua biblioteca não funciona com esta versão ou arquitetura. Use componentes correspondentes.

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`backend_unavailable`**

- `The standalone archive backend is unavailable.`

**Fonte**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/controller.py), [`filter_workers.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/filter_workers.py), [`scan_lifecycle.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/scan_lifecycle.py)

**`client_shutdown`**

- `Archive backend request stopped during application shutdown.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`dispatch_failed`**

- O CDMW não conseguiu enviar a solicitação ao arquivo. Confira a exceção e tente novamente após restabelecer a conexão.

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`duplicate_request`**

- `The request id is already active.`

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`file_sharing`**

- [Arquivos em uso](#errors-recovery-locked)

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_archive`**

- O leitor nativo recusou o formato do arquivo. Confira se índice e dados correspondem; o código isolado não comprova corrupção.

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_data`**

- O processo encontrou dados com estrutura inesperada. Guarde a entrada e inclua os detalhes no relatório.

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_result`**

- `Archive backend returned an invalid result.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`invalid_stream_payload`**

- `Archive backend returned an invalid {kind} payload.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`item_names_unavailable`**

- Não foi possível preparar o catálogo de nomes de itens. Confira a origem ou o aviso de indexação e faça nova varredura.
- `Item-name indexing did not produce an available catalogue.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`remote_finder_warmup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/remote_finder_warmup.py)

**`operation_timeout`**

- [Tempo limite excedido](#errors-recovery-timeout)

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`permission_denied`**

- [Acesso negado](#errors-recovery-permission)

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`process_start_failed`**

- `Archive backend process failed to start: {detail}`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`protocol_failure`**

- A comunicação com o processo de arquivos foi inválida ou incompleta. Reinicie com componentes correspondentes e relate falhas recorrentes.

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`protocol_mismatch`**

- `Unsupported worker protocol version.`

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`query_recovery_failed`**

- `Archive query could not be retried after worker restart.`
- `Recovered query could not be dispatched.`
- `Recovered query target has an unsupported payload.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_fingerprint_changed`**

- `Archive sources changed while the worker was restarting; stale queries were not retried.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_open_failed`**

- `Archive session reopen could not be dispatched.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_session_missing`**

- `Archive session could not be reopened after worker restart.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`request_stalled`**

- `Archive operation stopped making progress for five minutes.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`source_missing`**

- [Arquivos ou recursos ausentes](#errors-recovery-missing)

**Fonte**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`stale_generation`**

- `Archive backend request was superseded before dispatch.`
- `Archive backend response was invalidated by a newer UI generation.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`stale_response`**

- `Archive backend response correlation failed.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`startup_timeout`**

- O auxiliar de arquivos não ficou pronto no prazo de inicialização. Confira arquivos ausentes, bloqueios de segurança e o final do diagnóstico.
- `Archive backend did not become ready within 10 seconds.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unknown_error`**

- O componente com falha não forneceu um código reconhecido. Guarde a mensagem completa e o relatório.

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`unsupported_ignored_folders`**

- `The archive backend does not support custom ignored folders. Update or rebuild CDMW before scanning with these exclusions.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unsupported_operation`**

- [Operações não compatíveis](#errors-recovery-unsupported)
- `Unsupported worker operation '{request.Operation}'.`

**Fonte**: [`WorkerRuntime.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerRuntime.cs), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_crashed`**

- `Archive backend stopped unexpectedly.`
- `The archive worker exited before this operation could start.`
- `Unresponsive archive worker is being stopped.`

**Fonte**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`worker_failure`**

- O processo auxiliar gerou uma exceção não classificada. O detalhe completo é necessário para o diagnóstico.
- `Archive backend request failed.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_missing`**

- Falta o executável de arquivos ou uma biblioteca necessária. Restaure uma instalação completa do CDMW com componentes correspondentes.

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`write_failed`**

- `Archive backend request could not be written.`

**Fonte**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Execução do Editor de malhas</strong></summary>

Esses códigos estáveis identificam envio de materiais, mudanças de vista, sessões de edição, gravação e publicação de pacotes. Para texturas ausentes, resolva as dependências importadas. Se o renderizador falhar, guarde um rascunho finalizado e reabra o editor. Espere as edições pendentes; desfaça uma edição recusada ou volte à última malha aceita. Confira a saída antes de repetir uma geração que falhou. Códigos de geração obsoleta normalmente descartam respostas antigas sem exigir ação, salvo quando a operação atual também trava.

**`EDIT_FINISH_PENDING_COMMANDS`**

- A finalização aguarda comandos de edição pendentes. Deixe-os terminar antes de finalizar.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_REQUEST_STALE`**

- A resposta da edição pertence a uma solicitação anterior e não pode alterar a malha atual.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SELECTION_GENERATION_MISMATCH`**

- A seleção pertence a outra geração da malha. Selecione a geometria desejada novamente.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SESSION_RECOVERY_REQUIRED`**

- A sessão de edição não pode continuar com segurança. Volte à última malha aceita ou ao rascunho salvo.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_COMPILE_FAILED`**

- A compilação do material falhou. Confira o detalhe do compilador e tente novamente com o material afetado.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_IMPORT_MANIFEST_MISSING`**

- Faltam metadados das texturas importadas. Resolva as texturas ou importe-as novamente com o manifesto.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_NO_TEXTURE_RESOURCES`**

- Nenhum recurso de textura utilizável foi resolvido. Confira a importação e os caminhos das texturas.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_SEND_FAILED`**

- A atualização do material não chegou ao renderizador. Reabra o editor e tente novamente.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_STALE`**

- Um resultado de material mais recente substituiu este; o resultado obsoleto é ignorado.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_REQUIRED_TEXTURE_MISSING`**

- Uma textura necessária está indisponível. Restaure o arquivo ou resolva a dependência novamente.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_ACK_TIMEOUT`**

- O renderizador não confirmou a atualização do material a tempo. Tente novamente nesse material e relate tempos limite recorrentes.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_UPDATE_REJECTED`**

- O renderizador recusou uma atualização de material. Confira o motivo antes de tentar novamente.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_ATOMIC_COMMIT_FAILED`**

- Não foi possível publicar o pacote preparado. Confira destino, permissões e erro completo antes de tentar novamente.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_RESOURCE_REFERENCE_MISSING`**

- O pacote referencia um recurso ausente. Restaure a dependência antes de gerar novamente.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_GENERATION_RETIRED`**

- A resposta veio de uma instância encerrada do renderizador e é ignorada.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_PROCESS_UNAVAILABLE`**

- O renderizador está parado ou inacessível. Preserve o trabalho aceito e reabra o editor.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_SEND_FAILED`**

- A solicitação do modo de visualização não chegou ao renderizador. Reabra o editor.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_STALE_UPDATE`**

- A resposta do modo de visualização pertence a um estado anterior e é ignorada.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_EXACT_WRITER_REQUIRED`**

- O gravador exato necessário está indisponível. Use uma saída suportada; não force a gravação de retorno.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`**

- A saída reconstruída não corresponde à assinatura de formato esperada. Pare e relate a falha de verificação.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_PROVENANCE_MISSING`**

- A gravação não consegue comprovar a origem da geometria editada. Volte à malha aceita e ao pacote editável correspondente.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_TOPOLOGY_UNSUPPORTED`**

- A alteração de topologia não pode ser gravada com segurança por esta saída. Desfaça-a ou use Free Edit.

**Fonte**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topologia e origem</strong></summary>

A reconstrução exata exige uma relação comprovada entre a geometria editada e a malha original. Esses bloqueios recusam a saída quando falham essa relação, o layout suportado ou a preservação dos bytes. Desfaça a edição incompatível ou volte ao pacote editável original; use Free Edit para um pacote de edição externa quando a saída exata para o jogo não estiver disponível. Não invente identidades de vértices nem remova verificações de origem. Uma seção PAC admite até 65.535 vértices e uma linha de skinning suportada, seis influências positivas.

**`TOPOLOGY_BOUNDS_EXCEED_SOURCE`**

- A geometria reconstruída excede os limites suportados pelo layout original.

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_CONTRACT_UNSUPPORTED`**

- A versão ou estrutura do contrato de topologia não é suportada.
- `Topology {label} {parsed} is negative.`

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`**

- A edição deixaria uma submalha vazia, algo que esta reconstrução não pode gravar.
- `A topology result must keep at least one triangle.`
- `An empty topology result cannot retain triangles.`

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_FACE_ORIGIN_INVALID`**

- Uma face de saída não tem correspondência válida com a face original.
- `Output triangle {position} names pre-operation face {face_index} outside [0, {previous.output_face_count}).`

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_OPERATION_NOT_REBUILDABLE`**

- Esta operação de topologia não faz parte das operações suportadas pelo gravador exato.
- `Topology provenance was submitted without an authorized topology change.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py), [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`**

- A seção excede a capacidade de vértices ou índices do PAC.

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROTECTED_BYTES_DIVERGE`**

- Bytes que a gravação exata deve preservar mudaram inesperadamente.

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROVENANCE_REQUIRED`**

- A edição não tem uma origem utilizável vinculada à geometria original.

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_REVISION_DISCONTINUOUS`**

- As edições de topologia encadeadas não formam um histórico contínuo de revisões.

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`**

- Um vértice derivado precisa de mais influências de ossos do que a linha suportada pode armazenar.

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_VERTEX_ORIGIN_INVALID`**

- Um vértice de saída tem índices de origem ou pesos de mistura inválidos.
- `Output vertex {index} has more than one blend derivation.`
- `Output vertex {output_index} copies pre-operation vertex {copy_index} outside [0, {previous_count}).`
- `Output vertex {output_index} has neither a copy source nor a blend derivation.`
- `Output vertex {output_index} is both a copy and a blend derivation.`
- `Topology weight {value} is not a real number.`
- `Topology weight {value} must be finite and strictly positive.`
- `Vertex blend factor {parsed_factor} must lie strictly between 0 and 1.`
- `Vertex blend for output vertex {index} references a pre-operation vertex outside [0, {previous_count}).`
- `Vertex blend must carry index, left, right, and factor; got {len(values)} value(s).`
- `Vertex blend names output vertex {index} outside [0, {output_vertex_count}).`
- `Vertex blend(s) {missing} do not correspond to a derived output vertex.`
- `Vertex origin has no parents.`
- `Vertex origin has {len(raw_parents)} parent(s) but {len(raw_weights)} weight(s).`
- `Vertex origin merged to a non-positive parent weight.`
- `Vertex origin normalization produced a non-positive weight.`
- `Vertex origin parent {parent} is outside the original vertex range [0, {original_vertex_count}).`
- `Vertex origin weights do not sum to a positive total.`
- `Vertex origin weights sum to {math.fsum(normalized)} after normalization.`

**Fonte**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Validação e importação de malhas</strong></summary>

Esses resultados vêm da leitura de malhas, revisão de importação, validação de operações e verificações de exportação. Um bloqueio impede a reconstrução afetada; avisos e diferenças pedem revisão. Corrija parte, face, vértice, material ou arquivo auxiliar indicado e valide novamente. Guarde originais e identidades correspondentes. Restaure os auxiliares removidos ou use uma edição suportada em vez de forçar uma substituição incompatível. Informe também se uma entrada válida e inalterada falhar.

**`BONE_DATA_CHANGED`**

- `A direct topology vertex did not preserve its original bone indices or weights.`
- `Bone indices or weights changed.`
- `Topology output does not carry one skin row per output vertex.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`EMPTY_MESH_ASSET`**

- `MeshAsset has no LODs.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`FALLBACK_SCAN_REBUILD_BLOCKED`**

- `Fallback-scan mesh layouts are preview-only until explicitly overridden.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_INDEX_RANGE`**

- `Index buffer references a missing vertex.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_VERTEX_POSITION`**

- `Vertex position is NaN, infinite, or malformed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`LOD_COUNT_CHANGED`**

- `LOD count changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`MATERIAL_SLOT_COUNT_CHANGED`**

- `Material slot count changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`NORMAL_DATA_MISSING`**

- `Original normals are not preserved.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`RAW_VERTEX_RECORDS_CHANGED`**

- `A derived topology vertex must not carry a synthesized raw record.`
- `A direct topology vertex did not preserve its original raw record.`
- `Original raw vertex records were not preserved.`
- `Topology output does not carry one raw vertex record entry per output vertex.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_COUNT_CHANGED`**

- `A topology-changed submesh must retain the original source index count.`
- `Submesh source index count changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_MAP_MISSING`**

- `A topology-changed submesh must leave the same-count source index map empty.`
- `Each edited index must map back to an original source index.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_MAP_MISSING`**

- `Each edited vertex must map back to an original source vertex.`
- `Topology source vertex map does not match the validated vertex origins.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_OFFSET_CHANGED`**

- `A derived topology vertex must report no original record offset.`
- `A direct topology vertex did not preserve its original record offset.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_COUNT_CHANGED`**

- `Submesh count changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_INDEX_COUNT_CHANGED`**

- `Submesh index count changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_VERTEX_COUNT_CHANGED`**

- `Submesh vertex count changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`TANGENT_DATA_MISSING`**

- `Original tangent data is not preserved.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_FIELDS_CHANGED`**

- `Unknown submesh fields were not preserved.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_SECTIONS_CHANGED`**

- `Unknown binary sections were not preserved.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UV_DATA_MISSING`**

- `Original UV channel is not preserved.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`VERTEX_STRIDE_CHANGED`**

- `Original vertex stride changed.`

**Fonte**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`blocked_edit_operation`**

- `Edit operation is blocked by default: {name}.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`bone_weight_row_mismatch`**

- `Bone index and weight row lengths differ.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`bounds_mismatch`**

- `Geometry extends outside stored mesh bounds; update bounds before export.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`capture_file_collected`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`capture_file_timeout`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`degenerate_face`**

- `Face uses the same vertex more than once.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`disallowed_edit_operation`**

- `Edit operation is not allowed by sidecar rules: {name}.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`duplicate_face`**

- `Duplicate triangle found.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_mesh`**

- `Mesh has no parts to export.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_part`**

- `Mesh part has no vertices.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`existing_game_window_running`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`hair_output`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`import_failed`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`mesh_pipeline.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/mesh_pipeline.py)

**`inferred_parse_confidence`**

- `Parser confidence is inferred; verify the no-op round-trip before final rebuild.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_index`**

- `Vertex references an invalid or missing bone.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_weight`**

- `Vertex has an invalid bone weight.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face`**

- `Face is not a valid triangle.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face_index`**

- `Face references a missing vertex.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_operation_submesh`**

- `Edit operation targets a missing submesh.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`invalid_safe_skin_weight_row`**

- `Safe PAC skin-weight rows must contain one to six unique slots from the original palette and finite, nonnegative normalized weights.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_vertex_position`**

- `Vertex position is missing or non-finite.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`large_scale_bounds`**

- `Mesh bounds are very large; verify scale before export.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_count_changed`**

- `LOD count changed; LOD replacement is blocked by default.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_identity_changed`**

- `LOD identity metadata was not preserved.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_submesh_count_changed`**

- `LOD submesh count changed; topology replacement is blocked by default.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_changed`**

- `Material slot changes are blocked by default; preserve the original material unless an explicit safe material operation exists.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_changed`**

- `Material slot count changed; material replacement is blocked by default.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_mismatch`**

- `Edited part count differs from original material slot count.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`mesh_edit_dotnet_save_failed`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`tab_dotnet_launch.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_dotnet_launch.py)

**`missing-sidecars`**

- `Material sidecars were not resolved. Import can continue, but texture bindings may be incomplete.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing-uvs`**

- `Missing UVs can make textures invisible or incorrect in-game.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing_edit_operation`**

- `Edit operation is missing.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`missing_edit_operations`**

- `Imported OBJ sidecar rebuild requires explicit Mesh Editor v2 edit operations.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_material_slot`**

- `Mesh part has no material slot.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_normals`**

- `Normal count does not match vertex count.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_referenced_texture`**

- `Referenced texture is not available: {texture}.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_skeleton_metadata`**

- `Skinned mesh export needs linked skeleton metadata before export.{detail}`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_tangents`**

- `Tangents/bitangents are missing; generate them before final export if the target shader needs them.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_texture_reference`**

- `Mesh part has no referenced texture.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_not_passed`**

- `No-op round-trip status is {status}; rebuild is blocked.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_tolerant_differences`**

- `No-op round-trip passed with documented non-identical bytes.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_unexpected_differences`**

- `No-op round-trip has unexpected byte differences.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`operation_source_map_invalid`**

- `Same-count edit operation source vertex map contains invalid entries.`
- `Topology edit operation source vertex map contains invalid entries.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_source_map_missing`**

- `Safe edit operation requires a source vertex map for every edited vertex.`
- `Topology edit operation requires one source vertex map entry per output vertex.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_vertex_count_mismatch`**

- `Edit operation expected {operation.vertex_count} vertices but {target_description}.`
- `Topology edit operation expected {operation.vertex_count} vertices but submesh has {actual}.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`original-sidecar-baseline-missing`**

- `The tool could not recover the original archive sidecar bindings for one or more selected targets, so binding-level compatibility checks are incomplete.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`paired-pamlod-restored`**

- `Paired PAMLOD rebuild is prepared for {paired_lod_path}.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`part_has_no_faces`**

- `Mesh part has no faces and will not render.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`pasted_copy_not_exact`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`mesh_pac_paste_fold.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_pac_paste_fold.py)

**`pose_completed`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_failed`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_skipped`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_unknown`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`preserved_unnormalized_bone_weights`**

- `Bone weights are not normalized, but they match the original asset and will be preserved.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`renderdoc_capture_launch_requested`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`replacement_mapping`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`mesh_replacement_output.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_replacement_output.py)

**`replacement_writer`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`selected-sidecar-no-bindings`**

- `The selected material sidecar file(s) were loaded, but no supported material/texture bindings were detected. Import can continue, but compatibility checks are limited.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`shutdown_failed`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_requested`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_skipped`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`sidecar-binding-targets-changed`**

- `{len(changed)} sidecar binding locator(s) now point to different texture target(s). This can change how the model shades or make parts render incorrectly.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-added`**

- `{len(added)} extra sidecar binding locator(s) were added compared with the original archive sidecar. This is allowed, but it should be reviewed if the model is expected to remain game-compatible.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-missing`**

- `{len(missing)} original sidecar binding locator(s) are missing from the selected local sidecar set. Missing bindings can leave textures, masks, or support maps unassigned.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar_material_name_changed`**

- `OBJ sidecar material changed for submesh {submesh_index}: expected {expected_material}, got {actual_material}.`

**Fonte**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_texture_path_changed`**

- `OBJ sidecar texture changed for submesh {submesh_index}: expected {expected_texture}, got {actual_texture}.`

**Fonte**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_warning`**

- `Sidecar import warning.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_layout_unproven`**

- `Safe skin-weight replacement requires the proven 40-byte pac_slot_u10x6 layout.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_operation_requires_exact_pac`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_palette_changed`**

- `Safe PAC skin-weight replacement requires the original submesh palette metadata.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_protected_influences_present`**

- `This PAC uses protected extra influence lanes, so its skin weights cannot be edited safely.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_map_changed`**

- `Safe PAC skin-weight replacement requires the original one-to-one LOD 0 source map.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_offsets_changed`**

- `Safe PAC skin-weight replacement requires every original vertex-record offset.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_topology_changed`**

- `Safe PAC skin-weight replacement requires unchanged vertex and face topology.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_count_mismatch`**

- `An explicit skin-weight edit must retain complete bone index/weight rows.`
- `Bone index/weight rows must match vertex count.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_data_changed`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_index_count_changed`**

- `Source index count was not preserved.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_invalid`**

- `Changed geometry source vertex map contains invalid entries.`
- `Changed geometry source vertex map disagrees with the validated topology origins.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_missing`**

- `Changed geometry requires a source vertex map for every edited vertex.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_offsets_changed`**

- `Source vertex offsets were not preserved.`
- `Topology source vertex offsets disagree with the validated vertex origins.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh-count-drift`**

- `Static replacement changed the parsed output submesh count after mapped or empty draw sections were rebuilt. This is expected when replacing a mesh with a different part layout; review the static mapping summary if parts are missing.`
- `Submesh count changed compared with the original mesh. This can break bindings or make parts invisible.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`submesh_index_count_changed`**

- `Submesh index count changed; topology replacement is blocked by default.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh_vertex_count_changed`**

- `Submesh vertex count changed; topology replacement is blocked by default.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`supplemental-targets-restored`**

- `Recovered {len(mapped)} selected supplemental target path(s).`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`tangent_count_mismatch`**

- `Tangent count does not match vertex count.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`texture_reference_changed`**

- `Texture reference changes are blocked by default; preserve the original texture unless an explicit safe material operation exists.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`too_many_bone_influences`**

- `Vertex has more than {influence_limit} bone influences.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`topology_operation_contract_unsupported`**

- `Topology edit operation names an unsupported provenance contract.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_metadata_missing`**

- `Topology edit operation is missing metadata: {', '.join(missing)}.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_provenance_missing`**

- `Topology edit operation requires validated topology provenance on its submesh.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unknown_fields_changed`**

- `Unknown submesh fields were not preserved.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_parse_confidence`**

- `Parser confidence is unknown: {confidence}.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_sections_changed`**

- `Unknown binary sections were not preserved.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unmapped-sidecar-targets`**

- `{len(unmapped)} selected sidecar file(s) could not be mapped back to archive targets. Examples: {_summarize_import_values(names)}.`

**Fonte**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`unnormalized_bone_weights`**

- `Vertex bone weights are not normalized.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsafe_parse_confidence`**

- `Parser confidence is {confidence}; rebuild is blocked until the layout is exact or inferred.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_edit_operation`**

- `Edit operation is not supported for safe rebuild: {name}.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_mesh_format`**

- `Unsupported game mesh format for export: {mesh_format or 'unknown'}.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_operation_lod`**

- `Only LOD 0 edit operations are supported by the current rebuild path.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_pose_action`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`unsupported_{mesh_format}_topology_change`**

- `{mesh_format.upper()} export cannot use this topology change safely yet.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`untracked_edit_channel`**

- `Mesh channel changed without a matching safe edit operation: {channel}.`
- `Mesh submesh count changed without a matching safe edit operation.`

**Fonte**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`uv_count_mismatch`**

- `UV count does not match vertex count.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`vertex_stride_changed`**

- `Original vertex stride was not preserved.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`zero_scale_bounds`**

- `Mesh bounds are effectively zero-sized.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`{code}_blocks_rebuild`**

- `{message} Rebuild is blocked until the sidecar metadata is restored or an explicit safe material operation exists.`

**Fonte**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Resumos da malha e recuperação</strong></summary>

Esses códigos indicam que um painel não pode fornecer um resumo ou validação atual. Ele não deve apresentar um estado antigo de Python como a malha nativa atual. Espere a edição terminar, selecione a malha novamente e atualize o relatório. Se persistir, reabra o último rascunho aceito e relate a falha. Um resumo ausente não é uma validação bem-sucedida.

**`mesh_editor_ui_state_invariant_failed`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`ui_state_reducer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/ui_state_reducer.py)

**`native_compare_snapshot_unavailable`**

- `native mesh editor compare summary unavailable; Python mesh state is stale`

**Fonte**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_skeleton_snapshot_unavailable`**

- `native mesh editor skeleton summary unavailable; Python mesh state is stale`

**Fonte**: [`mesh_service_rigging.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rigging.py)

**`native_uv_snapshot_unavailable`**

- `native mesh editor UV summary unavailable; Python mesh state is stale`

**Fonte**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_workspace_snapshot_unavailable`**

- `native mesh editor workspace summary failed; Python mesh state is stale`

**Fonte**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`rebuild_cancelled`**

- `Rebuild report cancelled.`

**Fonte**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`rebuild_worker_failed`**

- `Rebuild report failed.`

**Fonte**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`unexpected_{panel_name.value}_summary_failure`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

**`validation_worker_failed`**

- `Validation failed: {message}`

**Fonte**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`{panel_name.value}_provider_unavailable`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Validação de Criar novo item</strong></summary>

Esses códigos vêm da especificação do item e das regras de edição. O campo ou etapa indica o que corrigir; erros bloqueiam o plano ou a saída, e avisos descrevem escolhas experimentais ou incomuns. Corrija limites, identificadores e nomes obrigatórios, carregue referências de itens, escolha registros compatíveis e aplique posições ou efeitos pendentes antes de refazer o plano. Uma referência ausente pode indicar mudanças no modelo ou nos dados do jogo. Não use IDs brutos adivinhados.

**`authoring.invalid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`body_visibility.invalid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`bonuses.levels`**

- `Choose each enhancement level at most once.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`bonuses.range`**

- `Bonuses require a valid BuffInfo key and signed parameter level.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`buy_price.duplicate`**

- `Level {edit.level} prices item {edit.item_key} twice.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.level`**

- `Enchant level {edit.level} is negative.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no buy price in item {edit.item_key}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.needed`**

- `The template has a description; the clone needs a description key too (leave both keys unset to allocate them together).`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.same_as_name`**

- `The description key must differ from the name key.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.emitters.invalid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layer.invalid`**

- `Invalid layer name or visibility.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layers.limit`**

- `An item supports at most 16 effect layers.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.color`**

- `The effect look's colour is three components between 0 and 1.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.unproven`**

- `A look edits the cloned effect's named colours, brightness, particle scale, spawn counts and lifetimes in place; which of them the game honours is unproven until the first in-game look.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.{name}`**

- `The effect look's {name} is a factor between 0.05 and 20 (1 = as shipped).`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.offset`**

- `The effect position is three metre-scale numbers within 5 of the item's origin.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.rotation`**

- `The effect rotation is three Euler degrees about the item's axes (x, then y, then z), each within 180.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.scale`**

- `The effect scale is a factor between 0.01 and 10.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.shape`**

- ``An effect is named `<stem>.<kind>.effect`, with a shipped level, action, gimmick, system or sequencer reference.``

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unknown`**

- `No shipped effect is named {stem}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unproven`**

- `The visual effect is grafted into every compatible prefab the item owns as an EffectComponent. Compatibility is checked structurally; verify the final placement and fit in game.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.own_unproven`**

- `Cloned enhancement rows are unproven in game; sharing the template's rows is the verified form.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.shared`**

- `The item enhances through the template's own transition rows, which name the template.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`glow.invalid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`icon.generated_for_template_model`**

- `A generated icon on the template's model will look like the template's icon; that is allowed, but check it is what you want.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.empty`**

- `Give the item an internal name.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.same_as_template`**

- `The clone needs its own internal name.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.shape`**

- `Internal names are ASCII letters, digits and underscores, starting with a letter, at most 64 characters.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.taken`**

- `An item named {name} already exists.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_behavior.invalid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_definition.invalid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.ignored`**

- `The listed item groups are ignored while the template's groups are selected.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.unknown`**

- `Unknown item group key(s): {', '.join((str(k) for k in unknown))}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_inventory.invalid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.range`**

- `Item keys are positive 32-bit integers.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.taken`**

- `Item key {spec.item_key} is already used.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_property.range`**

- `{name} must be an integer in 0..{maximum}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.invalid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.use_model`**

- `Inventory-use templates keep their source appearance; equipment model and effect authoring require an equipment template.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_stats.invalid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`max_stack.range`**

- `Max stack count is a positive 32-bit integer.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`model_placement_not_applied`**

- `{self.model_import.label} is imported but its placement is not applied yet: step 3, Apply the placement.`

**Fonte**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`names.empty`**

- `The {code} display name is empty; leave the language out to fall back to English.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.english_missing`**

- `An English display name is required; other languages default to it.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.language_unknown`**

- `{code} is not one of the shipped language tables.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.insert_unsupported`**

- `Adding a stock entry is not available in this build; swap an existing entry instead.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.none`**

- `No shop placement: the item will exist but nothing in the game hands it out.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_missing`**

- `Choose which stock entry the new item replaces.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_not_in_store`**

- `{store} does not stock {placement.old_item_name}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price`**

- `A placement price is a non-negative 32-bit integer.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_ignored`**

- `StoreInfo entries carry no price of their own; the shop prices the item from its buy-price list, so this price is not written.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_missing`**

- `No shop price is set. Add one before placing the item in a shop.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.stock_count`**

- `A stock count is 1 or more (0xFFFFFFFF for unlimited).`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_missing`**

- `Choose a store.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_unknown`**

- `There is no store named {store}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.swap_not_for_dmm`**

- `DMM can only add stock lines, so a Swap placement cannot be sent to DMM or written as a DMM mod folder. Choose Add to shop for an item that goes to DMM.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.duplicate`**

- `Item {edit.item_key} is priced twice.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.not_in_template`**

- `{template.internal_name} has no price in item {edit.item_key}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`recipes.inputs`**

- `Recipe inputs need a supported item or group and a positive quantity.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.keys`**

- `Choose each valid source recipe once.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.outputs`**

- `Recipe outputs require valid quantities and enhancement levels.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`rewards.route`**

- `Choose a supported reward consumer, entry and quantity range.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`shader_controls.invalid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.capacity`**

- `The selected perks need more slots. Increase capacity or explicitly remove perks.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py), [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.experimental`**

- `More than five slots is experimental.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.no_stat_block`**

- `The template's socket boundary has not been decoded.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.range`**

- `Each slot needs an item key and positive unlock amount; values must fit u32.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.too_many`**

- `At most eight socket slots fit the supported row.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.unknown_material`**

- `A socket unlock material is missing from the active item table.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.no_stat_block`**

- `{template.internal_name}'s stat block did not decode, so its socket items cannot be replaced.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.not_gear`**

- `Not Abyss Gear socket items (nothing shipped embeds them): {', '.join((str(k) for k in odd))}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.range`**

- `Socket items are positive 32-bit item keys.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.too_many`**

- `At most {MAX_SOCKET_ITEMS} socket items fit the row.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unknown_item`**

- `Not item keys: {', '.join((str(k) for k in unknown))}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unproven`**

- `No shipped item carries more than {MAX_SHIPPED_SOCKET_ITEMS} socket items; more is unproven in game.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.duplicate`**

- `Level {edit.level} sets stat {edit.status_key} twice.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.level`**

- `Enchant level {edit.level} is negative.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no {edit.status_key} entry; adding stats needs the stat-block rebuild, which this build does not have.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.range`**

- `Stat values are signed 32-bit; {edit.value} is not.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.unknown_status`**

- `{edit.status_key} is not a StatusInfo key.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.same_as_template`**

- `The new model family needs its own stem.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.shape`**

- `Model stems are lowercase letters, digits and underscores, at most 64 characters, no path separators.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.taken`**

- `Stem {stem} cannot be used: {reason}.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.unused`**

- `A stem was given but the item keeps the template's model and icon, so it is not used.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`surface_settings.invalid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.mismatch`**

- `The snapshot describes a different template than the spec names.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.missing`**

- `Choose a template item.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_owned_stems`**

- `{template.internal_name} owns no prefab stems to clone (all of its parts are borrowed).`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_stat_block`**

- `{template.internal_name}'s stat block did not decode; stats and prices cannot be edited on this template.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.not_equipment`**

- `{template.internal_name} has no equip type; only equipment can be cloned into a new item.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.placement`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`template.unknown`**

- `Item {template.key} is not in the table.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`translucency.invalid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`variant.dye`**

- `Dye assignments need exact names and three supported slot indices.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.glow`**

- `Variant glow needs three color components and a supported intensity.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.material`**

- `Choose a supported variant material route.`

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.placement`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.translucency`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant_placement_not_applied`**

- `Apply the imported placement for {state.appearance.model_path} in step 3.`

**Fonte**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`{field_name}.shape`**

- `Localisation keys are short ASCII identifiers.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.taken`**

- `Localisation key {value} already exists.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.unconventional`**

- `The game derives this key from the item key; a different key is carried in the row but the name stays blank in game. Leave it unset to allocate the derived one.`

**Fonte**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Inspeção de texturas DDS</strong></summary>

Essas verificações examinam cabeçalho DDS, formato, dimensões, mipmaps e dados antes do uso ou exportação. Falhas fatais recusam dados inseguros. Exporte novamente a textura original com formato suportado e cadeia completa de mipmaps; confira arquivos truncados e espaço livre. Preserve os mapas técnicos. Informações como dados válidos ou registro PATHC necessário descrevem o formato, não corrupção.

**`bad_dimensions`**

- `DDS dimensions are invalid: {width}x{height}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_header_size`**

- `DDS header size is {header_size}, expected 124.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_magic`**

- `DDS magic is missing.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_pixel_format_size`**

- `DDS pixel format size is {pf_size}, expected 32.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`depth_zero`**

- `DDS depth field is 0; preserve the target template/PATHC context for Crimson replacements.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`dx10_header_too_short`**

- `DDS declares a DX10 header, but the 20-byte DX10 payload is missing.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`effective_last4`**

- `Effective Crimson last4 class is 0x{effective_last4}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`header_too_short`**

- `DDS header is too short: {len(blob)} bytes.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`last4_mismatch`**

- `DDS header last4 is 0x{crimson_last4_header}; expected 0x{effective_last4} for this path/format.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`mip_count_zero`**

- `DDS mip count field is 0; treating it as 1.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`missing_mips`**

- `DDS mip chain has {mip_count} level(s); {expected_mips} would be a full chain for {width}x{height}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`non_power_of_two_dims`**

- `DDS dimensions are not powers of two: {width}x{height}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`overlay_patched`**

- `DDS header last4 already matches 0x{effective_last4}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_size_valid`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_truncated`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`requires_pathc`**

- `DDS format {dds_format or dxgi_format} uses DX10 metadata and should be registered through PATHC/manifest metadata.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_alpha_layout`**

- `DDS uses an unsupported alpha-only layout: bits={rgb_bit_count}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_dxgi_format`**

- `DDS uses an unknown DXGI format id: {dxgi_format}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_fourcc`**

- `DDS uses an unknown legacy FOURCC: {pretty_fourcc}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_luminance_layout`**

- `DDS uses an unsupported luminance layout: bits={rgb_bit_count}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_pixel_format_flags`**

- `DDS uses unsupported pixel format flags: 0x{pf_flags}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_rgb_layout`**

- `DDS uses an unsupported RGB layout: bits={rgb_bit_count}.`

**Fonte**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materiais e vínculos de texturas</strong></summary>

Esses diagnósticos vêm da inspeção de materiais importados, síntese da prévia e verificações de materiais do pacote. Podem resultar de arquivos ausentes, funções de textura incorretas, recursos de shader incompatíveis ou arquivos auxiliares alterados. Reconecte as texturas certas e confira alfa, espaço de cor, mapas de normais e canais empacotados. Informações de síntese ou alternativa descrevem decisões da prévia, não comprovam um mod defeituoso. Revise material e dependências exportadas; uma prévia correta não comprova compatibilidade com o jogo.

**`base_texture_used_as_emissive`**

- `Same DDS is bound to both base/color and emissive parameters; source emissive authority is ambiguous.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`compiler_failed`**

- `{type(exc).__name__}: {exc}`

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_fallback`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_manifest_invalid`**

- `canonical material compiler exceeded the generated-channel limit`
- `canonical material compiler returned an invalid generated-channel list`
- `canonical material compiler returned an invalid submesh list`
- `canonical material compiler returned an invalid submesh row`
- `canonical material compiler returned invalid channel metadata`

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_owner_conservation_failed`**

- `generated PAC channels were rejected because their exact material owner was not conserved`

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_base_luminance_capped`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_encode_failed`**

- `{encode_channel}: {type(exc).__name__}: {exc}`

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_missing`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_outside_owned_root`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`inspection_failed`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`material_synthesis_budget_exceeded`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`material_synthesis_fallback`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`missing_payload`**

- `DDS payload bytes and source file are unavailable.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`multi_role_texture_binding`**

- `DDS has multiple material binding roles; verify routing is intentional.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`neutral_metal_base_synthesized`**

- `weapon/armor metal had no reliable full base albedo; neutral base seeded from vertex/material/category hints`

**Fonte**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`no_reliable_full_base_albedo`**

- `Crimson texturelayer diffuse inputs were retained as masked layer contribution, not whole-surface albedo`

**Fonte**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`normal_format_not_bc5`**

- `Normal texture is not BC5; verify tangent-space XY packing and normal Y policy.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_srgb_format`**

- `Normal texture uses an sRGB format; normals should be linear.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy`**

- `Normal Y policy is recorded for preview/export review.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy_unconfirmed`**

- `Normal source filename did not declare green_up/directx; verify Y was not flipped incorrectly.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_from_texture_channel`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_intent_without_opacity_evidence`**

- `Material name/class implies glass or translucent response, but no alpha/opacity source channel was found.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_alpha_without_opacity_texture`**

- `Source material declares alpha but no opacity/alpha texture slot is present.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_base_texture_bound_as_emissive`**

- `Texture name/path looks like a base color texture but is routed through an emissive slot.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_base_texture_bound_as_normal`**

- `Texture name/path looks like a base color texture but is routed through a normal slot.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_emissive_scalar_no_texture`**

- `Source material has emissive scalar/color data but no emissive texture.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_legacy_fixed_function_workflow`**

- `Source material uses legacy fixed-function/scalar channels rather than glTF PBR workflow.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_material_response_texture_bound_as_base`**

- `Texture name/path looks like packed material response data but is routed through a base color slot.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_base_color`**

- `Source material has no base-color texture in the package preview model.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_emissive`**

- `Source material has no emissive texture or scalar hint.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_metalness`**

- `Source material has no metalness texture or scalar hint; preview/export must use defaults or target response.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness`**

- `Source material has no roughness texture or scalar hint; preview/export must use defaults or target response.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness_metalness`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_{channel}`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_packed_a_channel_technical`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_derived_material_channels`**

- `Specular/glossiness source channels will derive roughness/metalness for Crimson material masks.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_as_base_color`**

- `Specular/gloss texture appears to be used as base color; verify source workflow routing.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_bound_as_base`**

- `Texture name/path looks like specular-glossiness data but is routed through a base color slot.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_vertex_alpha_opacity`**

- `Source material has vertex alpha opacity data.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_vertex_color_present`**

- `Source material has vertex color data that can tint or replace base color.`

**Fonte**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`technical_slot_srgb_format`**

- `Technical/material slot uses sRGB format; packed scalar channels should be linear.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texture_bound_to_visible_and_technical_roles`**

- `Same DDS is bound to visible color/emissive and technical material roles.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texturelayer_kept_masked`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`uncompressed_channel_order`**

- `Uncompressed DDS channel order detected: {channel_order.upper()}. Verify RGBA/BGRA expectations.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_linear_format_review`**

- `Visible color DDS is not marked sRGB; verify intended color space.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_technical_format`**

- `Visible color slot uses a scalar/vector technical DDS format.`

**Fonte**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Itens independentes e evidências de saves</strong></summary>

Esses diagnósticos de isolamento e evidência se referem a itens independentes experimentais. Descrevem arquivos compartilhados, dependências ou evidências de sessão alteradas e incompletas; não comprovam a segurança dos saves. Restaure uma seleção consistente de pacotes e o recibo correspondente, guarde backups verificados e siga a recuperação documentada. Não altere recibos para ocultar divergências nem remova itens de saves com base apenas em um código informativo.

**`:bindings`**

- `Retained provider bindings have not changed.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:environment`**

- `Executable, recorded runtime files, compiler and physical underlay remain the same.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:other-packages`**

- `Other selected package content and bindings remain the same.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:provider`**

- `Provider presence follows the intended experiment stage.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:restored-context`**

- `Restored package content, bindings, source contracts and prepared output match the baseline.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:same-absent-context`**

- `The prepared absent-provider context stayed the same.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:selected-files`**

- `Every explicitly selected save file exists in this copy.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-input`**

- `The absent-provider load starts with the original selected save bytes.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-no-save`**

- `The selected save bytes did not change during the reported load-only case.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`added-proposed-provider`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`baseline-provider`**

- `The baseline selects the provider virtually.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`borrowed-contribution-resources`**

- `Decoded contribution references still reach borrowed source resources.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`changed-proposed-context`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`changed-proposed-provider`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`existing-content-edits`**

- `The package intentionally owns assignments to existing game content.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`missing-proposed-provider`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`new-absent-save`**

- `The reported absent-provider save has different selected bytes; this alone does not prove a game write.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`no-new-item`**

- `The package does not define a new inventory item.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`package-dependency`**

- `The contribution depends on other packages with exact installation pins.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`restore-new-save-input`**

- `The restored-provider load starts with the newly written copy, not the original recovery save.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restore-save-attempt-input`**

- `The restored-provider case retains the attempted-save bytes. A failed or unknown attempt does not establish a committed save.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restored-load-no-save`**

- `The selected save bytes stayed unchanged during the restored-provider load-only case. Different bytes, including possible autosaves, leave this sequence inconsistent and unverified.`

**Fonte**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`shared-file-composition`**

- `This backend composes shared game files. Native independent registration and resource discovery are not proven.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`shared-integration`**

- `Acquisition changes add membership to existing shop or item-group records.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unknown-proposed-context`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`unverified-resource-assessment`**

- `No final resource ownership assessment was captured.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unverified-resource-boundaries`**

- `The resource graph lists unverified boundaries or a partial edge inventory.`

**Fonte**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Diagnósticos de captura e comparação</strong></summary>

Esses identificadores vêm das ferramentas de captura e comparação. Alguns indicam ações bem-sucedidas; outros, uma janela, captura ou comparação indisponível ou diferente da referência. Confira janela de destino, foco, permissões e condições de referência equivalentes. Diferenças de cor e brilho são indicações para revisão, não correções automáticas nem provas de fidelidade ao jogo. Preserve a imagem original e os detalhes.

**`capture_blocked`**

- `Start/load the game, then rerun capture or pass --launch-game when launch is intended.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`client_to_screen_failed`**

- `Could not map game client point to screen.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`comparison_unavailable`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`focus_failed`**

- `Game window did not have focus after prompt interaction.`
- `Game window did not have focus; skipped key {key_label}.`
- `Game window did not have focus; skipped window capture.`
- `Game window did not have focus; skipped {button_key} mouse click.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_exe_missing`**

- `Crimson Desert executable is missing: {exe}`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_failed`**

- `Could not launch Crimson Desert: {exc}`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_requested`**

- `Launched Crimson Desert process.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_window_not_found`**

- `No running Crimson Desert game window was found.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`increase_masked_detail_contrast`**

- `Preview has weaker masked detail contrast than the reference; increase masked detail contrast before brightness hacks.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_gold_strength`**

- `Reference contains gold that preview under-represents; raise masked gold strength or mask contrast.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_green_strength`**

- `Reference contains green that preview under-represents; raise masked green strength or mask visibility.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_silver_strength`**

- `Reference contains silver that preview under-represents; raise masked silver strength or neutral metal base visibility.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_preview_luma_or_source_brightness`**

- `Preview is darker than the reference; raise source brightness slightly or lift the neutral metal base/tone response.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_red_gem_or_emissive_strength`**

- `Reference contains red that preview under-represents; check gem base/emissive color and red channel handling.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_tint_or_mask_saturation`**

- `Preview is less saturated than the reference; increase tint strength or masked green/gold/silver layer visibility.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`key_send_failed`**

- `Could not send key {key_label} to game window.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`key_sent`**

- `Sent key {key_label} to game window.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`lower_roughness_or_raise_reflection`**

- `Preview lacks highlights; lower roughness or raise specular/environment reflection.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`missing_masked_details`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`mouse_click_sent`**

- `Sent {button_key} mouse click to game window.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`mouse_move_failed`**

- `Could not move cursor inside game window.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`raise_roughness_or_reduce_reflection`**

- `Preview has too many highlights; raise roughness or reduce specular/environment reflection.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_blue_gem_or_check_channel_swizzle`**

- `Preview has more blue than the reference; check gem base/emissive color and possible red/blue channel swizzle.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_preview_luma_or_source_brightness`**

- `Preview is brighter than the reference; lower source brightness or compress the metal base tone response.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_tint_or_mask_saturation`**

- `Preview is more saturated than the reference; reduce tint strength or masked layer saturation.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`source_missing`**

- [Arquivos ou recursos ausentes](#errors-recovery-missing)
- `Source mod directory is missing: {source}`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`too_bright`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dark`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dull`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_glossy`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_matte`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_saturated`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_blue`**

- O detalhe anexo identifica o valor ou dependência com falha. Siga as orientações de recuperação desta seção.

**Fonte**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_mod_name`**

- `Refusing to sync anything except TestRunSword.`

**Fonte**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`unsupported_mouse_button`**

- `Unsupported mouse button: {button}`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`unsupported_platform`**

- `In-game window capture is only available on Windows.`
- `Key send is only available on Windows.`
- `Mouse input is only available on Windows.`
- `Window capture is only available on Windows.`
- `Window interaction is only available on Windows.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_capture_failed`**

- `Could not capture game window: {exc}`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_captured`**

- `Captured game client area.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_interacted_for_keyboard_prompts`**

- `Focused game window and clicked inside client area.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_empty`**

- `Game client bounds were empty.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_failed`**

- `Could not read game client bounds.`

**Fonte**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

</details>

<a id="error_messages_archive"></a>

### Mensagens de erro dos arquivos do jogo

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/archive.txt)

<a id="error_messages_formats"></a>

### Mensagens de erro de formatos de arquivo

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/formats.txt)

<a id="error_messages_mesh"></a>

### Mensagens de erro de malhas e edição

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/mesh.txt)

<a id="error_messages_materials"></a>

### Mensagens de erro de materiais

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/materials.txt)

<a id="error_messages_textures"></a>

### Mensagens de erro de texturas

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/textures.txt)

<a id="error_messages_items"></a>

### Mensagens de erro de criação de itens

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/items.txt)

<a id="error_messages_placement"></a>

### Mensagens de erro de posicionamento e animação

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/placement.txt)

<a id="error_messages_packages"></a>

### Mensagens de erro de pacotes e recuperação

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/packages.txt)

<a id="error_messages_independent"></a>

### Mensagens de erro de itens independentes e do carregador

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/independent.txt)

<a id="error_messages_translations"></a>

### Mensagens de erro de tradução e provedores

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/translations.txt)

<a id="error_messages_settings"></a>

### Mensagens de erro de configurações e inicialização

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/settings.txt)

<a id="error_messages_capture"></a>

### Mensagens de erro de captura e pesquisa

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/capture.txt)

<a id="error_messages_other"></a>

### Outras mensagens de erro do aplicativo

[Abrir a lista completa de mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/other.txt)

<a id="external_errors"></a>

### Erros do Windows e de ferramentas externas

Preserve a mensagem completa, o nome da ferramenta, a operação e o sistema de identificação do erro. Erro do Windows, status HTTP, HRESULT, status nativo e código de saída de processo são sistemas diferentes. O mesmo número decimal pode ter sentidos diferentes; código de saída 1 ou 2 não identifica sozinho uma falha do CDMW.

Em erros de arquivos do Windows, 2 ou 3 geralmente indica arquivo ou caminho ausente; 5, acesso negado; 32 ou 33, conflito de compartilhamento ou bloqueio; 112, disco cheio; 123 ou 206, nome inválido ou longo demais. Confira o caminho e a ação informados. Esses significados valem para erros Win32, não para códigos de saída arbitrários de processos.

Erros de carregamento do Windows 126, 127 ou 193 podem indicar dependência ausente, ponto de entrada ausente ou executável incompatível. O programa indicado pode existir mesmo faltando uma dependência. Restaure a distribuição completa correspondente e confira os detalhes de inicialização do auxiliar.

NTSTATUS 0xC0000005 indica violação de acesso; 0xC000007B, formato binário inválido; 0xC0000135, DLL ausente; 0xC0000142, falha na inicialização de DLL. O registro pode mostrar o mesmo valor de 32 bits como decimal com sinal. Preserve o registro da falha e a versão: esses valores identificam uma classe de erro, não o arquivo responsável nem uma solução garantida.

Para NCNN, chaiNNer, Blender, OpenImageIO, conversores de áudio e outras ferramentas externas, preserve a versão do executável, a etapa do comando, o status de saída e a saída de erro padrão. Confira o modelo, formato de entrada, caminho de saída e requisitos da ferramenta. O CDMW não pode atribuir um significado universal a toda mensagem de outro programa.

Em falhas HTTP ou de provedores de IA, preserve o status e o tipo de erro do provedor. Falhas de autenticação, limites de requisições, modelos indisponíveis, solicitações malformadas e falhas do servidor exigem soluções diferentes. Siga a documentação atual e as instruções de nova tentativa do provedor. Não publique credenciais nem suponha que repetir uma solicitação inválida vai corrigi-la.

Se não houver código ou detalhe útil, use Relatar um problema e anexe o relatório de diagnóstico revisado. Informe onde clicou, o tipo de entrada, o resultado esperado e se um original inalterado também falha. A ausência de código não significa que a operação foi bem-sucedida.

[Referência de erros do sistema Windows](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-) · [Referência de NTSTATUS do Windows](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/596a1078-e883-4972-9bbc-49e60bebca55)

<a id="errors-recovery"></a>

<details>
<summary><strong>Orientações para resolver as mensagens</strong></summary>

<a id="errors-recovery-preview"></a>

#### Prévia alternativa de bytes brutos

Abra Detalhes e copie a linha completa Decoded preview failed, o caminho do arquivo selecionado e o pacote. Inclua a versão do CDMW e a ação no relato. As sequências dos bytes armazenados não identificam a causa nem comprovam corrupção do arquivo. O limite de 128 KB se aplica à busca de texto, não ao arquivo. Consulte o erro original antes de escolher uma solução.

</details>

<a id="errors-recovery-missing"></a>

<details>
<summary><strong>Arquivos ou recursos ausentes</strong></summary>

Um arquivo ou pasta de origem não existe mais. Confira o caminho configurado e faça uma nova varredura.

</details>

<a id="errors-recovery-helper"></a>

<details>
<summary><strong>Auxiliares ausentes ou incompatíveis</strong></summary>

Um auxiliar, biblioteca ou ambiente obrigatório está ausente, bloqueado ou pertence a outra compilação. Use uma distribuição completa e compatível do CDMW e confira o caminho do executável informado. Preserve a saída de erro; não baixe DLLs avulsas de sites sem relação com o projeto.

</details>

<a id="errors-recovery-permission"></a>

<details>
<summary><strong>Acesso negado</strong></summary>

O sistema operacional negou acesso ao arquivo. Confira as permissões da pasta e a proteção do arquivo.

</details>

<a id="errors-recovery-locked"></a>

<details>
<summary><strong>Arquivos em uso</strong></summary>

Outro processo mantém um bloqueio de arquivo incompatível. Feche a operação concorrente e tente novamente.

</details>

<a id="errors-recovery-space"></a>

<details>
<summary><strong>Espaço em disco e memória</strong></summary>

A operação não conseguiu espaço em disco ou memória suficiente. Confira as unidades de saída e temporárias, feche tarefas desnecessárias e reduza a entrada. Preserve os arquivos de recuperação; aumentar um limite de segurança não resolve a causa.

</details>

<a id="errors-recovery-timeout"></a>

<details>
<summary><strong>Tempo limite excedido</strong></summary>

A operação excedeu o tempo limite. Confira a última etapa e tente novamente após corrigir a causa.

</details>

<a id="errors-recovery-cancelled"></a>

<details>
<summary><strong>Operações canceladas</strong></summary>

A operação foi cancelada ou seu proprietário foi fechado. Cancelamento não comprova corrupção da entrada. Preserve o último trabalho aceito e confira qualquer saída ou relatório de recuperação antes de tentar novamente.

</details>

<a id="errors-recovery-unsupported"></a>

<details>
<summary><strong>Operações não compatíveis</strong></summary>

O mecanismo não suporta a operação ou entrada solicitada. Use uma rota compatível.

</details>

<a id="errors-recovery-format"></a>

<details>
<summary><strong>Dados de arquivo inválidos ou incompletos</strong></summary>

O leitor encontrou cabeçalho, codificação ou estrutura inesperada, ou dados incompletos. Confirme o tipo de arquivo e os complementos correspondentes; teste um original inalterado ou exporte novamente com configurações compatíveis. Uma falha de análise não comprova sozinha corrupção na instalação do jogo.

</details>

<a id="errors-recovery-input"></a>

<details>
<summary><strong>Valores ou seleções inválidos</strong></summary>

Um valor, seleção ou relação obrigatória não atende às regras da ferramenta. Corrija o campo, intervalo, item ou dependência indicado e gere novamente o plano ou relatório de validação. Use identificadores dos dados de origem correspondentes, sem inventar substitutos.

</details>

<a id="errors-recovery-limits"></a>

<details>
<summary><strong>Limites de recursos e formatos</strong></summary>

A entrada ultrapassa um limite de tamanho, quantidade, índice ou recursos. Reduza a seleção afetada ou exporte em partes compatíveis. Um limite do formato pode exigir outro fluxo; não remova a proteção nem force um resultado truncado.

</details>

<a id="errors-recovery-empty"></a>

<details>
<summary><strong>Nada disponível para processar</strong></summary>

A operação não tem entrada, seleção, resultado correspondente ou alteração pendente utilizável. Confira filtros e caminhos, carregue os dados necessários e selecione o conteúdo desejado. Saída vazia não comprova que a exportação ou instalação funcionou.

</details>

<a id="errors-recovery-conflict"></a>

<details>
<summary><strong>Saída existente ou em conflito</strong></summary>

O destino já existe ou conflita com outro pacote ou operação. Examine-o e escolha outro nome de saída ou o procedimento explícito de substituição da ferramenta. Não exclua arquivos desconhecidos nem combine mods sobrepostos para esconder o aviso.

</details>

<a id="errors-recovery-stale"></a>

<details>
<summary><strong>Estado alterado ou desatualizado</strong></summary>

A origem, seleção, revisão ou resultado não corresponde mais à operação ativa. Atualize a partir da origem atual e repita a seleção ou validação. Preserve o trabalho aceito; uma resposta antiga pode ser ignorada de propósito para proteger edições recentes.

</details>

<a id="errors-recovery-integrity"></a>

<details>
<summary><strong>Verificações de integridade e identidade</strong></summary>

Os bytes, hash, assinatura ou identidade da origem não correspondem à entrada ou saída esperada. Preserve os originais e o relatório de falha, restaure os arquivos complementares correspondentes e interrompa gravações repetidas. Não edite manifestos ou comprovantes para ocultar a divergência.

</details>

<a id="errors-recovery-recovery"></a>

<details>
<summary><strong>Recusas de segurança e recuperação</strong></summary>

A operação não pode comprovar que uma gravação, reversão ou restauração é segura. Preserve backups e comprovantes, confira o relatório de recuperação e siga o procedimento documentado para esse destino exato. Não ignore a confirmação nem remova os dados de recuperação.

</details>

<a id="errors-recovery-gpu"></a>

<details>
<summary><strong>Falhas gráficas e de renderização</strong></summary>

O renderizador não conseguiu criar ou usar um dispositivo, superfície, shader ou textura. Preserve o trabalho aceito, confira o mecanismo gráfico e o driver compatível e reabra a prévia. Relate perdas de dispositivo ou falhas recorrentes com o registro nativo; uma prévia vazia não comprova que o recurso esteja vazio.

</details>

<a id="errors-recovery-network"></a>

<details>
<summary><strong>Falhas de rede e de provedores</strong></summary>

Não foi possível acessar um serviço remoto ou sua resposta indicou falha. Confira a conexão, o serviço configurado e seu estado. Respeite o intervalo indicado antes de tentar novamente. Preserve o status HTTP e os detalhes da resposta, removendo credenciais antes de compartilhar.

</details>

<a id="errors-recovery-authentication"></a>

<details>
<summary><strong>Credenciais, permissões e cotas</strong></summary>

O serviço externo rejeitou as credenciais, o acesso ou os limites de uso. Confira o provedor, a permissão da conta e a cota disponível. Nunca inclua chaves de API, cabeçalhos de autorização ou tokens privados em relatórios.

</details>

<a id="errors-recovery-configuration"></a>

<details>
<summary><strong>Configurações, esquemas e versões</strong></summary>

As configurações, o esquema do documento ou o protocolo não correspondem a esta compilação. Use versões compatíveis do aplicativo e dos auxiliares, confira a configuração indicada e reabra ou exporte no formato aceito. Preserve a configuração original antes de alterá-la.

</details>

<a id="errors-recovery-write"></a>

<details>
<summary><strong>Falhas de saída e publicação</strong></summary>

A gravação, validação ou publicação da saída falhou. Confira destino, espaço livre, permissões e relatório completo. Um arquivo preparado não é necessariamente uma saída concluída; verifique o caminho final antes de repetir, substituir ou instalar.

</details>

<a id="errors-recovery-internal"></a>

<details>
<summary><strong>Falhas inesperadas ou repassadas</strong></summary>

O componente parou ou repassou um erro cuja causa exata está nos detalhes anexos. Registre a ação, mensagem completa, versão do aplicativo/auxiliar e uma entrada reproduzível. Reabra o último trabalho aceito; relate falhas recorrentes em vez de forçar a operação.

</details>

[↑ Conteúdo](#contents)

---

<a id="guide-contributing"></a>

## Contribuir

<a id="contributing"></a>

1. Use o guia de contribuição do repositório para requisitos de desenvolvimento e política de relatos.

- Descreva a tarefa, o resultado esperado e um exemplo reproduzível.

1. Mantenha as alterações de código focadas e execute as verificações do comportamento afetado.

- Diferencie verificações de código-fonte, pacote, visualização e jogo.

1. Mantenha a Ajuda e a Wiki do GitHub alinhadas nos 14 idiomas sempre que uma delas for editada.

- Antes de exportar, compare a última Wiki publicada com a fonte compartilhada da documentação e incorpore à Ajuda e às traduções as correções feitas somente no GitHub.
- Gere novamente e confira todos os guias e referências de diagnóstico; depois de uma atualização autorizada, verifique a Wiki publicada.
- Os executáveis existentes mantêm a Ajuda incluída na compilação até serem compilados novamente.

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

CDMW `0.12.0-alpha.2` · `611e4beabf02`
