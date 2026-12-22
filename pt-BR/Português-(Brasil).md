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
- [Movimento e combate](#guide-placement-and-animations)
- [Velocidade e prefabs (movida)](#guide-speed-and-prefabs)
- [Áudio & dublagem](#guide-audio-and-voiceover)
- [Transformação e ajuste](#guide-morph-and-refit)
- [Blender Bridge](#guide-blender-bridge)
- [Texturas](#guide-textures)

**Utilitários**

- [Gerenciamento de mods](#guide-mod-management)
- [Projetos e conflitos](#guide-projects-and-conflicts)
- [Itens independentes](#guide-independent-item-packages)
- [Traduções / Pesquisa de texto](#guide-translations-and-text-search)
- [Explorador de formatos / Pesquisa](#guide-formats-and-research)

**Ajuda**

- [Perfil e configurações](#guide-settings-and-profiles)
- [Conexões de IA (MCP)](#guide-ai-connections)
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

[Lista de verificação da primeira execução](#guide-getting-started) · [Criar novo item](#guide-create-new-item) · [Editor de malha](#guide-mesh-editor)

<a id="overview"></a>

### Visão geral

| Área | Ferramentas |
| --- | --- |
| Ativos | [Criar novo item](#new_item_studio), [Navegador de arquivos](#archive_browser), [Biblioteca de modelos](#model_library), e [Criador de ícones](#icon_creator) |
| Criação | [Editor de malha](#mesh_editor), [Movimento e combate](#placement_studio), [Áudio & dublagem](#audio_studio), [Transformação e ajuste](#morph_refit), [Blender Bridge](#blender_bridge), e [Texturas](#workflow_overview) |
| Utilitários | [Gerenciamento de mods](#mod_management), [Projetos e conflitos](#projects_conflicts), [Explorador de formatos](#format_explorer), [Traduções](#translation_studio), [Pesquisa](#research), e [Pesquisa de texto](#text_search) |

- Na primeira execução, siga as instruções em [Lista de verificação da primeira execução](#first_run_checklist).
- O aplicativo abre no Espaço de trabalho compacto.

**Ajuda > Documentação** abre o manual da wiki do GitHub no idioma da interface.

> [!NOTE]
> Se o CDMW não conseguir abrir um navegador, ele abre o manual integrado.

- **Paleta de comandos** abre com Ctrl+Shift+P pelo aplicativo ou na vista 3D do Editor de malha.
- Busque comandos da ferramenta atual ou do aplicativo.
- Os comandos recentes aparecem primeiro, com seus atalhos.
- Os indisponíveis mostram o motivo.
- No Editor de malha, os comandos agem na aba visível.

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
- O CDMW nunca grava nos arquivos do jogo: a extração e a visualização apenas os leem, e o que você cria é gravado como um mod.

- O CDMW nunca grava na pasta do jogo.
- Uma pasta de saída, de build ou de mod que você escolher dentro dela, dentro de uma pasta de DLC do jogo ou dentro de qualquer outra instalação do Crimson Desert é recusada antes de qualquer gravação, e a mensagem mostra a pasta.

1. Escolha uma pasta fora do jogo; um gerenciador de mods instala o mod.

- Só Restaurar backup... e Remover o que um CDMW anterior instalou... em Explorar arquivos gravam lá, para devolver ou tirar o que um CDMW anterior mudou.
- Se você mudar a pasta do jogo com o CDMW aberto, a anterior continua protegida até o CDMW fechar.

> [!NOTE]
> **Limpar raiz** e **Limpar raízes do fluxo de trabalho** também recusam pastas que contêm uma instalação do jogo.

Se você não tiver certeza do que é um arquivo, classifique-o ou inspecione-o em Pesquisa antes de atribuir um perfil de fluxo de trabalho agressivo.

[↑ Conteúdo](#contents)

---

<a id="guide-getting-started"></a>

## Lista de verificação da primeira execução

<a id="first_run_checklist"></a>

1. Em **Configurações > Aparência**, escolha o idioma e o tema compartilhado desejados.
1. Em **Configurações > Configuração inicial**, execute **Iniciar espaço de trabalho** se quiser que o aplicativo crie as pastas de trabalho usuais; depois, revise o status dos componentes auxiliares incluídos e opcionais.
1. Em **Configurações > Caminhos > Locais dos arquivos**, defina **Jogo / Pacote** como a pasta do Crimson Desert ou a raiz de pacotes antes da primeira verificação do Navegador de arquivos.
1. Comece no **Navegador de arquivos** com uma exploração somente leitura: examine, filtre, visualize, inspecione os links de Família de ativos e extraia uma pequena amostra antes de abrir uma ferramenta de autoria.
1. Use o [Índice da documentação](#guide-tools-and-navigation) ou pesquise para escolher uma ferramenta.
1. Em **Texturas > Aumentar resolução**, defina **Raiz DDS original**, **Raiz PNG**, e **Raiz de saída**. Primeiro, use **Desativado** e depois um **Real-ESRGAN NCNN** ou **chaiNNer** configurado.
1. Mantenha ativadas a política de textura que prioriza a preservação e as regras automáticas, visualize o plano e teste um pequeno lote filtrado antes de ampliá-lo.
1. Escolha pastas de saída fora da pasta do jogo. Ative e monte os mods prontos no DMM.
1. Quando a configuração estiver estável, acesse **Configurações > Geral** e exporte um perfil do aplicativo para que caminhos, preferências, idioma e layout possam ser restaurados juntos.

Se algo falhar, abra [Solução de problemas e limites](#troubleshooting) e verifique o Live Log antes de alterar muitas configurações de uma vez.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Conteúdo](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Índice da documentação

| Nome | Caminho |
|---|---|
| [Explorar arquivos](#guide-archive-browser) | Ativos > Explorar arquivos |
| [Criar novo item](#guide-create-new-item) | Ativos > Criar novo item |
| [Biblioteca de modelos](#guide-model-library) | Ativos > Biblioteca de modelos |
| [Ícones de item](#guide-item-icons) | Ativos > Ícones de item |
| [Editor de malha](#guide-mesh-editor) | Criação > Editor de malha |
| [Rascunhos e mods](#guide-mesh-editor) | Criação > **Rascunhos e mods** |
| [Movimento e combate](#guide-placement-and-animations) | Criação > Movimento e combate |
| [Áudio & dublagem](#guide-audio-and-voiceover) | Criação > Áudio & dublagem |
| [Texturas](#guide-textures) | Criação > Texturas |
| [Gerenciamento de mods](#guide-mod-management) | Utilitários > Gerenciamento de mods |
| [Inspecionar formatos de arquivo](#guide-formats-and-research) | Utilitários > Inspecionar formatos de arquivo |
| [Editar traduções](#guide-translations-and-text-search) | Utilitários > **Editar** traduções |
| [Pesquisa de recursos](#guide-formats-and-research) | Utilitários > Pesquisa de recursos |
| [Buscar texto em arquivos](#guide-translations-and-text-search) | Utilitários > Buscar texto em arquivos |

[↑ Conteúdo](#contents)

---

<a id="guide-faq"></a>

## Perguntas frequentes

<a id="faq"></a>

##### Devo usar Editor de malha ou Criar novo item?

Use Editor de malha para alterar um modelo existente do jogo. Use Criar novo item para criar um item separado com identidade, aparência e forma de obtenção próprias; você pode abrir o modelo importado dele em Editor de malha.

### [Editor de malha](#mesh_editor)

##### Concluir edição de malha instala minhas alterações?

Para um modelo aberto pelo Navegador de arquivos, **Concluir edição de malha** aceita a edição e salva um rascunho. Use **Criar mod** para gravar o mod, depois ative e monte-o no DMM. **Edição livre** usa sua própria exportação de pacote.

##### Por que uma parte oculta ainda aparece na exportação?

**Ver** oculta uma parte apenas na prévia. Use **Mod** ou **Incluir** para deixá-la fora da exportação de um modelo de jogo compatível, depois confira **Visualização de saída**. Em Criar novo item, desmarque o componente inteiro ou exclua as faces indesejadas.

##### Como continuo uma edição de malha salva?

Abra **Rascunhos e mods** e escolha **Continuar editando** no rascunho ou no mod criado. Edições ainda abertas no editor ficam guardadas até você concluí-las ou descartá-las, e o rascunho mantém o histórico de Desfazer.

##### Posso editar um modelo no Blender e trazê-lo de volta?

Use Exportar… para salvar GLB, FBX ou OBJ com seus arquivos complementares, depois **Abrir pacote em CDMW...** para trazê-lo de volta. Mantenha os arquivos complementares juntos. O retorno exato exige identidades estáveis de vértices e articulações; alterações de topologia podem impedi-lo.

##### Qual opção de pesos devo escolher ao importar em Editor de malha?

**Manter pesos importados** exige o rig do jogo correspondente ao modelo. **Reduzir para seis influências** reduz os pesos compatíveis ao limite do jogo. **Mover para ossos pai** mantém os pesos de ossos que o modelo original não usa, movendo-os para um osso pai. **Transferência do Original** copia os pesos da superfície original; confira o resultado em **Rig e pesos**.

##### Quais configurações de exportação do Blender trazem uma malha de volta?

Exporte glTF 2.0 limitado a Selected Objects, com Data > Mesh > Attributes marcado, Use Vertex Color em Active e Include All Bone Influences marcado. Salve por cima do GLB exportado, ao lado do arquivo auxiliar .meta.json, e escolha **Abrir pacote em CDMW...**. Todos os passos estão em Ida e volta com o Blender, no Editor de malha.

##### Por que o CDMW recusa minha malha do Blender?

Os vértices não correspondem mais à exportação: vértices foram adicionados ou excluídos, um modificador mudou a topologia, os IDs de vértice não foram exportados ou o arquivo voltou em outro formato. A mensagem informa a parte. Desfaça essa mudança, ou use Importar substituição… para uma forma nova.

##### Por que meu modelo importado brilha como um espelho?

Com **Materiais e Texturas Importados**, a superfície vem do mapa ou valor de rugosidade do próprio modelo ou, caso contrário, da peça do jogo que ele substitui. Uma rugosidade perto de 0% brilha como um espelho; aumente a Rugosidade para um acabamento mais fosco.

### [Criar novo item](#new_item_studio)

##### Como escolho um modelo base para um novo item?

Comece pela mesma família de equipamento e teste primeiro o modelo original com uma única loja. O modelo base fornece comportamento no jogo e dependências, sem ajustar automaticamente qualquer forma importada.

##### Por que meus pesos de skinning importados são recusados?

**Manter pesos importados** exige o próprio esqueleto do modelo base, com os ossos em repouso inalterados. Use **Exportar rig em GLB…** para obter esse rig, ou importe com **Transferir do modelo** para copiar seus pesos. Confira o ajuste depois.

##### Como trago as alterações de Editor de malha de volta ao meu novo item?

Escolha **Concluir e voltar para Criar novo item**. O CDMW aceita a edição e reaplica o posicionamento se ele já havia sido aplicado. Se a edição continuar aberta, conclua-a e escolha **Usar alterações do Editor de malha** em Criar novo item.

##### Por que Criar plano informa alterações não aplicadas?

Escolha **Aplicar posicionamento** após mudar o modelo importado ou seu posicionamento, depois refaça o plano. Aplique também as alterações de efeitos pendentes. Selecione cada componente editado para conferir seu estado; **Criar plano** não aplica essas edições por você.

##### Como exporto um novo item e o encontro no jogo?

Escolha uma loja, receita ou recompensa em **Distribuição**. Exporte uma pasta de mod DMM, ou envie um pacote .cdmw por **Enviar para o DMM** em Gerenciamento de mods. Ative o mod e a entrada de registro de itens, se houver, depois monte no DMM; o item não é adicionado diretamente ao inventário.

##### Pode ser equipado por e as referências de ajuste adaptam meu modelo automaticamente?

Não. Pode ser equipado por muda quem pode equipar o item. Uma referência de ajuste é apenas um guia visual e não é incluída na exportação. **Ajuste** seu próprio modelo e teste no jogo; ajuste automático e compatibilidade não foram verificados.

##### Por que falta pele depois que encurto uma roupa?

Em **Corpo por baixo**, mantenha o corpo ou as camadas de roupa que o componente selecionado não precisa mais recortar. Use uma pasta de mod DMM; pacotes .cdmw não podem incluir essas alterações. Outros itens equipados ainda podem ocultar essas camadas, então confira no jogo.

##### Por que o tecido pintado não se move na prévia?

Criar novo item não simula movimento de tecido. Mantenha **Tecido / física de referência** ativado para um modelo importado com pintura de tecido, aplique o posicionamento e confira os avisos. **Tecido pintado** e guias geradas são experimentais e ainda não foram verificados no jogo.

##### Por que meu item importado está minúsculo, enorme ou virado?

Armaduras e roupas são posicionadas exatamente como foram exportadas, então exporte-as em pé e eretas no referencial do corpo do jogo, de preferência no rig de **Exportar rig em GLB…**. **Ajustar ao modelo de referência** redimensiona, gira e move o modelo sobre o modelo-base, e **Redefinir rotação** desfaz o giro. Para armas, use **Giro rápido** e os valores de posicionamento. Depois escolha **Aplicar posicionamento**.

##### Posso importar FBX?

Sim. O CDMW converte FBX com o Blender, por isso pede o blender.exe na primeira vez. GLB é a melhor escolha para modelos com rig.

##### E se meu modelo tiver vértices demais?

Cada seção da malha é limitada a 65.535 vértices. Reduza o modelo no Blender antes de importá-lo, por exemplo com Decimate.

### [Texturas](#workflow_overview)

##### Preciso instalar um conversor DDS?

Não. O cd-texture-dx.exe incluído converte e reconstrói DDS. Prévias GPU compatíveis leem DDS diretamente; as demais continuam usando o conversor.

##### Devo aumentar a escala de cada textura?

Não. Comece com cores visíveis, UI ou texturas emissivas. **Normais**, máscaras compactadas, vetores, mapas de altura e mapas de deslocamento geralmente devem permanecer preservados em primeiro lugar, a menos que você conheça a família.

##### Quando devo usar o Substituto de Textura?

Use-o para substituições PNG/DDS editadas únicas. Use o Fluxo de trabalho de textura para reconstrução em lote ou upscale em lote de uma árvore DDS solta.

##### Qual é o primeiro backend mais seguro?

Uso **Desativado** primeiro para provar os caminhos e o comportamento de reconstrução do DDS. Em seguida, teste primeiro o Direct **Real-ESRGAN NCNN** ou em uma extração **chaiNNer** cadeia em um pequeno subconjunto.

##### Por que o brilho ou os detalhes da saída mudaram?

Modelos sofisticados e modos de correção podem alterar luma, contraste, alfa ou detalhes. Compare com o original, teste um modelo diferente, reduza configurações agressivas ou tente a correção Source Match para texturas visíveis.

### Geral

##### Um aplicativo de IA pode fazer mods para mim?

Um aplicativo de IA pode trabalhar nas ferramentas do CDMW enquanto você acompanha, mas ele é um ajudante, não um criador de mods: revise cada alteração antes de compilar e teste você mesmo o mod no jogo. Veja [Conexões de IA (MCP)](#ai_connections).

##### O aplicativo pode aplicar patches aos arquivos diretamente?

O CDMW compila mods para o DMM. Navegar, visualizar e extrair apenas leem os arquivos do jogo.

##### Onde as configurações são armazenadas?

O arquivo de configuração e o cache são armazenados ao lado do executável ou do checkout de origem local. Consulte [Configurações, arquivos e dependências](#settings_files).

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

- **Navegador de arquivos** escaneia e navega pelos arquivos de Crimson Desert em modo plano ou de árvore.

1. Use para visualizar e extrair arquivos ou salvar edições compatíveis como mods soltos para DMM.

> [!WARNING]
> - **Nota da primeira verificação:** definir **Configurações > Caminhos > Locais de arquivo > Jogo / Pacote** .
> - A indexação global opcional de arquivos auxiliares pode levar muito tempo porque lê muitos arquivos auxiliares de materiais para construir conexões de textura reversa.
> - Se você habilitá-la, deixe-a ser concluída; a contagem de trabalhadores e o comportamento do cache são configurados em **Configurações > Desempenho**.

- As verificações da pasta do jogo ignoram bin64 (incluindo BSX, CDAL, dmm, CrimsonFastLoad e .CrimsonModsCache), bem como as pastas de nível superior BSX, CDAL, CrimsonFastLoad, dmm e .CrimsonModsCache por padrão.
- As listas de exclusão personalizadas salvas permanecem inalteradas.
- Para excluir manualmente um carregador de mods ou pasta de despejo, adicione bin64 ou essa pasta em **Configurações** > Caminhos > Pastas ignoradas e recarregue ou atualize os arquivos do jogo.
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
| Movimento e combate | Revisão de posicionamento, animação e combate de equipamentos. | Abra o espaço de trabalho próprio em Criação. Arquivos de física HKX abrem no Editor de física HKX pelo menu Ferramentas ou pelo menu de contexto do arquivo. |

- Verifique as raízes do pacote e armazene em cache o índice de arquivo descoberto localmente.
- Filtre por caminho, pacote, pasta, função provável, tamanho e capacidade de visualização e, em seguida, alterne entre navegação simples e em árvore conforme necessário.
- Use o **Estado** coluna para entender duplicatas de gerenciadores de mods, como DMM: as linhas de mod ativas substituem as originais, as linhas sombreadas estão presentes, mas não a carga útil ativa, e as linhas adicionadas por mod não têm contraparte original.
- Visualizar DDS/imagens compatíveis, arquivos semelhantes a texto, ativos estruturados como `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, resumos HKX/Havok, áudio/vídeo e ativos de modelo, como `.pam`, `.pamlod`, e `.pac`.
- Extraia o conteúdo selecionado ou filtrado para pastas soltas.
- Uso **Localizador de itens** quando um nome/categoria/ícone é um ponto de partida melhor do que um caminho bruto; as categorias de armaduras e equipamentos para cavalos são inferidas a partir de nomes de itens, IDs e metadados do jogo sempre que possível.
- No localizador de itens, selecione Navios para ver equipamentos, projetos e materiais de navios. Marque Somente itens do DLC para mostrar os novos itens em qualquer categoria; os itens do jogo base atualizados pelo DLC são excluídos. As contagens das categorias acompanham a caixa de seleção, e o filtro é lembrado ao reabrir o localizador. Limpar o redefine.
- “Ocultar itens não equipáveis” verifica avisos, equipamentos de teste e ocultos e modelos do jogador. Escolha “Armaduras masculinas” ou “Armaduras femininas” para filtrar por modelo. Peças compartilhadas aparecem nas duas listas. “Todas as armaduras” inclui casos incertos. O uso no jogo não é garantido. “Limpar” redefine os filtros.
- As engrenagens do Abismo que podem ser encaixadas ficam em Progression / Reward, nos grupos Skill ou Stat. As indicações de espaço de equipamento não colocam esses itens nas categorias de armadura.
- Uso **Buscador de corpos e rostos** para explorar modelos e variantes, incluindo criaturas e montarias, com miniaturas e uma visualização interativa independente.
- Uso **Localizador de NPCs** para encontrar um NPC por nome ou ID e listar cada peça do arquivo de aparência dele: armadura, corpo, cabeça e cabelo, cada uma com seu arquivo `.pac` .
- Inspecione texturas de modelos referenciados, exporte malhas compatíveis como OBJ/FBX com dependências ou abra uma diretamente no Editor de malha. Substituição/visualização de importação, troca, edição de materiais e transferência de ferramentas de textura não são ações de malha do Navegador de arquivos.
- Uso [Movimento e combate](#placement_studio) para revisar o posicionamento de equipamentos compatíveis, soquetes, substituições de animação e os eventos de combate de um movimento.
- Uso [Inspetor de prefabs](#prefab_inspector) para alterar o que compõe um prefab e salvá-lo como mod.
- Inspecione e extraia entradas DDS sem editá-las aqui.
- Restaurar backup... devolve os arquivos que uma versão anterior do CDMW alterou no jogo, a partir do backup criado naquela época. Ele pergunta antes de gravar e restaura apenas os arquivos desse backup. O próprio CDMW não altera mais os arquivos do jogo; tudo o que ele cria é um mod. Ele só grava um arquivo de volta dentro da pasta do jogo definida no CDMW; um backup feito para outra pasta do jogo é recusado antes de gravar qualquer coisa, e a mensagem cita o arquivo.
- Remover o que um CDMW anterior instalou... retira as sobreposições e o carregador do jogo que o CDMW até a 0.11.0-alpha.31 podia instalar na pasta do jogo. Primeiro ele verifica e lista cada pasta, arquivo e entrada que vai remover; só remove o que consegue provar que o CDMW colocou ali e lista todo o resto como não sendo do CDMW. Seu carregador ASI e seus backups de saves são mantidos, e os números de itens que **Enviar para o DMM** usa passam antes para a pasta do CDMW. Ele pergunta antes de remover qualquer coisa, recusa enquanto o jogo ou o DMM estiver aberto e faz backup de cada arquivo que altera, então Restaurar backup... devolve tudo. Se a verificação disser que a lista de montagem da versão atual do jogo ainda cita pastas do CDMW, use primeiro Verificar integridade dos arquivos do jogo na Steam e confira de novo.
- Substitua sons e edite bancos de sons como mods soltos do DMM: **Importar WAV como mod solto** em um `.wem`, e **Substituir som incorporado como mod solto** ou **Editar banco de sons como mod solto** em um `.bnk`. Os arquivos do jogo instalados não são alterados. Consulte [Guias do Navegador de arquivos](#archive_guides).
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

- **Localizador de itens** abre juntas as partes usadas por um item em Explorar arquivos, com as variantes de material do item e sem o modelo que aparece ao soltá-lo no chão.
- **Componentes do conjunto** agrupa o conjunto por arquivo.
- Ao selecionar um arquivo, suas partes são destacadas e o conjunto permanece visível.

- **Cena** é uma lista redimensionável de arquivos e partes ao lado da prévia 3D.

1. Marque um arquivo ou parte para exibi-lo, incluindo peças de prefab não carregadas, como uma bainha.

- Passe o cursor para destacar, clique para selecionar e clique no espaço vazio ou pressione Esc para limpar a seleção.

1. Uso **Mostrar tudo** ou **Isolar** no painel ou no menu de contexto.

- O menu também oferece **Esconder** e **Pré-visualizar apenas este arquivo**.

1. Escolha **Abrir as partes marcadas no Editor de malha** para abrir em uma sessão todos os arquivos com uma parte marcada, com as partes desmarcadas ocultas.

- **Adicionar à cena** reúne modelos de itens ou pastas diferentes em uma única pré-visualização.
- Clique com o botão direito em um modelo na lista de arquivos e escolha esta opção: o modelo aparece com os modelos que já estão na pré-visualização.
- Escolhida no modelo mostrado, a opção começa uma cena com esse modelo.
- Pesquise o próximo modelo e adicione-o também; a cena é mantida enquanto você pesquisa, e Limpar escopo a encerra.

- **Remover da cena** no menu de contexto do painel Cena tira um arquivo da cena.
- Quando resta um só modelo, a pré-visualização o mostra sozinho.
- **Abrir as partes marcadas no Editor de malha** abre os modelos da cena como uma única sessão, e **Criar mod** grava cada arquivo alterado em um único mod.

- Uma cena comporta até 33 modelos, e só é possível adicionar modelos .pac.
- Cada modelo é desenhado no próprio espaço de modelo: a armadura se alinha ao corpo, enquanto uma arma ou um objeto de cena fica na própria origem.

> [!NOTE]
> Adicionar à cena não move nada para o lugar.

- Um modelo que você adiciona é desenhado na variante de material padrão; as peças do conjunto de um item mantêm as cores do item.
- Escolha Pré-visualizar apenas este arquivo em um modelo da cena para começar uma nova.

- Explorar arquivos mostra o painel para todos os modelos.
- Biblioteca de modelos, Criar novo item, o localizador de personagens e a prévia de referência o mostram para modelos com várias partes.

- O Localizador de itens mostra os ícones de navios e os vínculos de modelos recuperados; ícones indisponíveis mantêm o bloco com uma letra.
- O Buscador de corpos e rostos lê os nomes dos personagens do jogo base e do DLC.

- A DLC traz cópias próprias de cerca de 13.500 arquivos base, principalmente texturas, dados de níveis e modelos.
- O navegador de arquivos, as visualizações e os editores abrem a cópia da DLC, que o jogo deve carregar no lugar do arquivo base.
- A busca pelo nome do item também encontra itens da DLC.
- Pacotes de texturas podem substituir texturas que só a DLC traz; um pacote assim exige a DLC instalada.
- Entradas de áudio oferecem **Importar** WAV como mod solto, que grava um mod solto para o DMM em vez de alterar os arquivos do jogo.

1. Explorar arquivos e a prévia de substituição de texturas mostram DDS compatíveis na GPU.
1. Escolha RGB, R, G, B ou A, um nível mip e a reconstrução opcional do Z das normais; use Ajustar, 100%, zoom e deslocamento.

- Canais com sinal vão do preto em -1 ao branco em +1.

> [!NOTE]
> Entradas incompatíveis usam prévias de imagem.

- A tela de edição não muda.

Se a prévia de um DDS mostrar bytes brutos, abra Detalhes e inclua no relato o caminho do arquivo e a linha que começa com Decoded preview failed.

> [!NOTE]
> As strings legíveis por si só não identificam o erro de decodificação.

- Os arquivos preparados dos arquivos de jogo e o cache de prévias DDS aceitam caminhos longos do Windows sem alterar as configurações do sistema.
- Se o acesso continuar falhando, Detalhes mostra o erro do sistema operacional e o comprimento do caminho.

- Reabra a entrada DDS ou escolha Atualizar para tentar novamente uma prévia que falhou.
- A exibição de bytes brutos não é salva como uma prévia bem-sucedida.

1. As ações ao lado da prévia mostram as edições ou exportações disponíveis para a entrada selecionada.

- Se as texturas referenciadas por um modelo estiverem indisponíveis, a prévia mostra sua geometria com o aviso Texturas indisponíveis.
- As texturas padrão de outro material não são reutilizadas.

**Ações > Resultados editados...** lista malhas adicionadas a partir do Editor de malha durante a sessão atual do aplicativo para que você possa abrir uma em outra passagem.

#### Mods montados no DMM (experimental)

- Quando o DMM 5 monta mods por meio de `bin64\dmm\manifest.tsv`, Explorar arquivos, as pré-visualizações, o Editor de malha, o Editor de texturas e Extrair abrem os arquivos montados do DMM no lugar dos do jogo, mantendo as tabelas do jogo originais.
- As pré-visualizações exibem um emblema do mod do DMM e Detalhes informa o mod ativo; o CDMW nunca altera os arquivos do DMM.

Clique **Mods DMM** na barra de ferramentas de Explorar arquivos para ir direto para **Gerenciamento de mods > Montado no DMM**, inspecione cada arquivo montado e sobreposições entre mods habilitados, alterne entre DMM e original com atualização imediata da prévia, filtre Explorar arquivos ou abra diretamente malhas e texturas DDS montadas ou sobrescritas.

#### Sequências de decals vinculados ao esqueleto

- Clique com o botão direito em um PASEQ no navegador de arquivos e escolha **Editar** decal vinculado ao esqueleto... para alterar os caminhos das texturas e as configurações existentes e salvar uma cópia avulsa.
- Só são exibidas as configurações armazenadas; as ausentes mantêm os padrões do jogo.
- Os caminhos das texturas podem mudar de tamanho.
- Salvar sem alterações preserva os bytes originais; as cópias editadas são reabertas e verificadas quanto a alterações não solicitadas.

> [!WARNING]
> Este editor experimental aceita sequências de decals vinculados ao esqueleto com metadados 3 e serialização 13/14.

> [!NOTE]
> Ele não adiciona eventos ou configurações, não instala o efeito nem verifica mistura, vinculação ou remoção no jogo.

#### Exportação GLB / FBX / OBJ

- **Configurações** > Desempenho > Limite de texturas na exportação de malhas limita o lado mais longo a 512, 1K, 2K, 4K ou 8K.
- Automático mantém os tamanhos de exportação habituais.
- Experimente 2K para malhas grandes.
- Imagens menores e arquivos originais permanecem inalterados.

1. Escolha Exportar este modelo como GLB... para um modelo PAC, PAM ou PAMLOD.

- GLB aparece primeiro para edição com rig; FBX e OBJ continuam disponíveis.
- GLB inclui metadados auxiliares e texturas encontradas, além dos pesos quando o esqueleto e o mapeamento dos ossos são resolvidos.

1. Mantenha os arquivos auxiliares juntos para a edição de ida e volta.
1. Confira os avisos: sem esqueleto ou mapeamento resolvido, a exportação não contém pesos utilizáveis.

- OBJ contém apenas geometria.

- Para armaduras e roupas de NPC em `character/model/3_npc/`, **GLB** e **FBX** as exportações usam o esqueleto de jogador da raça e do corpo do NPC.
- Algumas peças não têm rig: nenhum esqueleto do jogo contém todos os seus ossos, então elas só podem ser exportadas sem esqueleto nem pesos.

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
1. Uso **Atualizar** depois de uma atualização do jogo. O botão muda para **Cancelar** desde a primeira verificação de versão. A opção de escanear e o campo da pasta do jogo ficam desativados até terminar a atualização.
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
- Encontre flechas em **Arma > Flechas / Munição** no Localizador de itens.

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

1. No Navegador de arquivos, clique em **Gráficos de ação** e escolha **Encontrar gráfico de ação por personagem...**, selecione o slot de arma de um personagem e clique em **Editar gráfico**. Você também pode clicar com o botão direito em um gráfico de ação (.paac) e escolher **Editar gráfico de ação (Experimental)...**.
1. Pressione Ctrl+F para pesquisar por personagem, espaço e gráfico ao mesmo tempo ou cole um caminho .paac.
1. Abaixo de cada slot, o localizador lista os gráficos que o gráfico desse slot inclui. O gráfico reproduzido depende das armas equipadas, então verifique o slot desse equipamento e os gráficos incluídos: a postura parada de Kliff com duas armas vem de dualweapon_upper, que o gráfico SubWeapon dele inclui.
1. Na aba Animações, selecione uma animação. Altere o clipe, espaço de mesclagem, Máscara corporal (MaskPart) ou Clipe inferior pareado e clique em **Definir para esta animação**; as outras animações que reproduzem o mesmo clipe mantêm o delas. Alterar Clipe inferior pareado atualiza automaticamente o hash correspondente.
1. **Usar duração do clipe** define o Fim do clipe da animação como a duração do clipe do campo Clipe. **Mostrar no Navegador de arquivos** encontra esse clipe para que você possa visualizá-lo enquanto o editor continua aberto.
1. Clique em **Outros gráficos que reproduzem este clipe...** para ver quais outros gráficos reproduzem o clipe selecionado e quais personagens os usam. O jogo escolhe um gráfico pelo personagem e pela arma em mãos, então marque cada gráfico que deve mudar e clique em **Alterar nos gráficos marcados**; na exportação eles recebem a mesma alteração de clipe no mesmo mod.
1. Digite novos valores de tempo na coluna Novo em Temporização. A velocidade do gráfico, acima das abas, escala o gráfico inteiro.
1. Alguns movimentos, como esquivas e rolamentos, podem ser reproduzidos a partir do gráfico da parte inferior do corpo do personagem (para Kliff, basic_lower). Se uma alteração de tempo não aparecer no jogo, verifique também esse gráfico.
1. Em Eventos de quadro, selecione um evento para mudar o soquete, a parte do equipamento, o efeito, o prefab ou o sequenciador dele, ou o modo e o tempo de mesclagem de um evento de soquete. Escolha Somente esta animação ou Todas as animações que usam este evento e clique em **Definir campos do evento**. Os eventos de combate (ataque, projétil, som, fala, escala de tempo, tremor de câmera, rotação e ilusão) também listam números tipados, e os eventos de som mostram seus nomes do Wwise; o que um número faz no jogo não está comprovado.
1. Na aba Nomes e caminhos, escolha uma tabela, selecione uma entrada e clique em **Substituir em todo lugar** para alterar cada uso dela no gráfico.
1. Clique em **Aplicar e reler**. As tabelas e a lista de alterações agora mostram o que o gráfico editado contém.
1. Clique em **Exportar mod do DMM...**, dê um nome ao mod e clique em **Enviar para o DMM**; depois ative-o no DMM e clique em Mount. **Salvar pasta do mod...** grava a mesma pasta do mod em outro lugar.
1. Para distribuir vários gráficos como um único mod, exporte cada gráfico com o mesmo nome de mod com Manter os outros gráficos que já estão em um mod com este nome marcado. Para continuar um mod depois, clique em **Gráficos de ação**, escolha **Abrir mod de gráficos de ação...** e selecione a pasta dele.
1. Filtre os gráficos por nome ou pasta. Ao exportar para um novo mod, apenas o gráfico selecionado e as alterações vinculadas serão incluídos. Mods com arquivos soltos permanecem intactos.

Só os campos listados acima podem mudar aqui.

> [!NOTE]
> - As ramificações, as condições e o restante do conteúdo dos eventos de quadro permanecem como foram distribuídos, e as tabelas compartilhadas commonactioninfo não podem ser editadas; Movimento e combate edita janelas de combate e valores de janelas de ramificação e adiciona ou remove eventos de quadro e janelas.
> - O CDMW avisa quando um clipe, espaço de mesclagem ou sequenciador não está nos arquivos do jogo, ou quando o nome de um soquete, parte ou efeito não está no gráfico; um soquete ou uma parte que o personagem não tem não faz nada.

- Se um clipe novo for mais longo ou mais curto, ajuste os tempos de início e fim da animação.
- As alterações de clipe (depois que todos os gráficos que reproduzem o clipe foram alterados), a taxa de velocidade do gráfico e as janelas de velocidade funcionaram no jogo; definir Máscara corporal como FullBody nas linhas de espera de fist_upper também foi relatado externamente como funcional no jogo.

> [!WARNING]
> Os outros valores de tempo, edições de eventos, outras máscaras e edições de clipe inferior pareado ainda não foram testados no jogo.

- Família de ativos lista os metadados de eventos de um clipe, seu LOD de distância e as cópias em outros idiomas de dublagem como Estrutura do caminho.
- Um clipe de sincronia labial e a fala dublada com o mesmo nome e idioma são pareados como Nome da fala; nenhum dos dois arquivos nomeia o outro.
- Os detalhes dos sons do Wwise mostram o codec, a duração, os pontos de loop e os marcadores.

> [!NOTE]
> A busca é somente leitura e pode ser cancelada.

Arquivos acima de 32 MiB são ignorados; a busca continua em lotes limitados, sem um limite fixo de bytes totais lidos, até 2.000 resultados.

> [!NOTE]
> Confira as contagens de arquivos ignorados, ilegíveis e não compatíveis; não encontrar correspondências não significa que o recurso não seja usado.

Para mudar a velocidade dos movimentos, use [Movimento e combate](#placement_studio) em Criação.

> [!WARNING]
> Clique em **Gráficos de ação** e escolha Velocidade da animação em Movimento e combate (experimental)..., ou clique com o botão direito em um gráfico de ação (.paac), para abrir Movimentos e animação > Definir velocidade no conjunto desse gráfico.

Abrir em Movimento e combate mostra os eventos de combate e combos do gráfico.

> [!WARNING]
> **Editar** valores das tabelas do jogo também oferece as velocidades de movimento da IA e a velocidade de objetos empurrados (experimental, não testado no jogo).

#### Inspecionar e aplicar patch em bytes brutos (Avançado)

1. Clique com o botão direito em qualquer arquivo no Navegador de arquivos e escolha Inspecionar / aplicar patch hex (Avançado)..., ou clique em Inspecionar bytes brutos (Avançado)... no Editor de gráficos de ação para ir diretamente ao cabeçalho da animação selecionada.
1. Navegue primeiro no modo somente leitura: use Ir para o deslocamento (hexadecimal por padrão, ou d: para decimal), Seção ou Localizar (bytes hexadecimais ou texto ASCII) para percorrer o arquivo. Para arquivos .paac e .paacdesc, o CDMW destaca as seções decodificadas e explica campos conhecidos de cabeçalhos de animação e nó.
1. Para modificar bytes, marque Habilitar edição de bytes no local (Avançado), escolha Bytes hexadecimais ou um tipo numérico little-endian (u8, i8, u16, i16, u32, i32, f32), digite o valor e clique em **Aplicar** patch. Confira Bytes modificados (Diff) e eventuais avisos estruturais e clique em **Exportar mod do DMM...** ou Salvar arquivo com patch....

As edições no local mantêm o tamanho original do arquivo (sem inserir nem excluir bytes) e nunca alteram os arquivos do jogo.

> [!WARNING]
> Patches de bytes brutos são experimentais, vinculados à compilação exata do jogo e ainda não foram testados no jogo.

#### Editar valores das tabelas do jogo

1. No Navegador de arquivos, selecione uma tabela de dados do jogo decodificada (`.staticinfoheader` ou `.staticinfobody`) e clique em **Editar tabela...**, ou clique com o botão direito nela e escolha **Editar valores das tabelas do jogo...**.
1. Escolha qualquer tabela compatível e clique em **Carregar tabela**. Tabelas comuns de jogabilidade abrem com rótulos selecionados; marque **Todos os valores seguros (Experimental)** (ativado automaticamente nas demais tabelas decodificadas) para editar qualquer número de largura fixa ou chave verificada enquanto chaves, contagens e IDs de referência permanecem somente leitura.
1. Filtre linhas por nome localizado, nome interno ou chave (use Mostrar mais se precisar), filtre campos ou marque **Mostrar campos somente leitura** para contexto. Para campos brutos sem tipo, alterne entre Inteiro sem sinal, Inteiro com sinal e Flutuante para ver ou digitar números legíveis.
1. Selecione um valor, digite o novo valor e clique em **Definir valor**, ou use Edição em lote (Definir, Multiplicar ou Somar com Mín e Máx opcionais) e clique em **Adicionar ao mod** para enfileirar todas as linhas correspondentes de uma vez.
1. Dê um nome ao mod e clique em **Gravar mod do DMM…**, ative-o no DMM e clique em Mount. Use **Abrir mod existente…** para recarregar um mod de tabela gravado antes, ou **Exportar arquivos soltos…** para salvar os arquivos editados em uma pasta.

- **Gravar mod do DMM…** incorpora receitas .cdpatch ao manifesto do mod para que **Inspetor de conflitos** e **Saúde do patch** possam mesclar e rebasar mods compatíveis.
- Chances de drop são em milionésimos: 1.000.000 significa sempre.

> [!NOTE]
> Apenas valores de largura fixa podem mudar (sem edição de texto ou adição de linhas); linhas exclusivas do DLC permanecem bloqueadas para compatibilidade com o DMM, e nenhuma dessas alterações foi testada no jogo.

Para enviar alterações de tabela com um novo item, use **Alterações nas tabelas do jogo…** na etapa Atributos de Criar novo item.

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

- **Usado por / Componentes** associa malhas e aparências compartilhadas.
- Clique duas vezes em um resultado ou escolha **Mostrar arquivos exatos** para abrir os arquivos exatos em Explorar arquivos.

1. Use **Mostrar arquivos relacionados** para ver as dependências.

- As miniaturas carregam enquanto você navega.

- A prévia do rosto e **Exportar FBX…** incluem os olhos, as sobrancelhas e as outras partes faciais da aparência.
- **Mostrar arquivos exatos** ainda lista apenas o arquivo da cabeça nos resultados de rosto.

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

#### Encontrar as peças de um NPC

- Após examinar, abra **Localizador de NPCs** em Explorar arquivos, ou escolha **Abrir no Localizador de NPCs** no Buscador de corpos e rostos.
- Pesquise um nome como *Ross*, um nome interno, um arquivo de aparência ou um ID de personagem; um ID exato mostra só esse personagem.
- **Tipo** limita a lista a NPCs, criaturas, montarias ou ao jogador, e **Com armadura** oculta aparências sem armadura.

- Ao selecionar um NPC, as peças do arquivo de aparência dele são listadas: primeiro a armadura de cada pré-fabricado `<Armor>` , com seu slot (Upperbody, Lowerbody, Cloak, Foot, Hand, Helm), depois o corpo, a cabeça e o cabelo.
- Um NPC com várias variantes de aparência tem uma lista de variantes.
- O primeiro exame de uma sessão lê cada arquivo de aparência e pré-fabricado; as aberturas seguintes usam um cache.

- **Mostrar traje em Explorar arquivos** mostra cada peça do traje como um conjunto vestido, **Mostrar em Explorar arquivos** mostra a peça selecionada, e **Abrir no Editor de malha** abre a peça selecionada.
- **Usar em Criar novo item** começa por um item que usa a peça, quando há um conhecido.
- **Usado por** lista cada aparência que usa o mesmo modelo ou pré-fabricado.
- **Exportar lista…** salva o traje como CSV ou texto.

- Uma peça cujo pré-fabricado ou modelo não está nos arquivos continua na lista com o motivo.
- Aqui o CDMW só lê os arquivos; ele não altera nada.

| Meta | Uso | Notas |
| --- | --- | --- |
| Encontre um personagem ou modelo de item | Pesquise por raiz de arquivo, pasta ou nome no jogo; use **Nome do item** coluna quando disponível. | A dica de ferramenta identifica nomes diretos e evidências de navegação inferidas sem gastar uma segunda coluna da tabela em confiança. |
| Informar qual duplicata está ativa | Leia o **Estado** coluna. | **Mod ativo** é a carga útil de substituição que atualmente vence um original; **Original sombreado** ou **Mod sobreposto** significa que outra linha com o mesmo caminho virtual tem prioridade. |
| Encontre texturas usadas por um modelo | Selecione o modelo e clique em **Família de ativos**. | Resolvido significa que o aplicativo encontrou uma entrada de arquivo; parcial significa que existem metadados, mas alguma decodificação de textura ou dados de arquivo estão incompletos. |
| Revise o posicionamento do equipamento | Abrir **Movimento e combate**. | Prepare o destino e a substituição, compare seu posicionamento e animação e revise os arquivos exatos antes de exportar. |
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
- [Pinturas](#new_item_studio-2)
- [Identidade](#new_item_studio-3)
- [Continuar um pacote](#new_item_studio-4)
- [Modelo e posicionamento](#new_item_studio-5)
- [Atributos, vantagens e preços](#new_item_studio-6)
- [Efeitos visuais](#new_item_studio-7)
- [Distribuição](#new_item_studio-8)
- [Saída](#new_item_studio-9)
- [Solução de problemas](#new_item_studio-10)
- [Exemplos práticos](#new_item_studio-11)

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
1. **Atributos, vantagens e preços**: compare os valores brutos do jogo com o modelo, escolha vantagens de jogabilidade, encaixes e bônus, e revise reparos, regras do item e edições de tabelas do jogo em guias ao lado de um cartão de resumo. As edições avançadas de atributos continuam experimentais.
1. **Efeitos visuais**: escolha um efeito visual separadamente das vantagens de jogabilidade, posicione-o e avalie-o na guia Palco. Aplique o posicionamento do efeito preparado antes de planejar.
1. **Distribuição**: revise lojas, receitas de fabricação, fontes de recompensas compatíveis e grupos de itens. As rotas de distribuição salvas são incluídas no plano final.
1. **Saída**: **Criar plano** é somente leitura. Exporte uma pasta de mod do DMM ou um pacote de item .cdmw.

Os encaixes válidos do modelo são preservados.

> [!NOTE]
> A transferência de pesos de armadura requer um modelo compatível ou um corpo doador verificado; desative a física do modelo e revise os avisos de **Criar plano**.

- Cada seção da malha é limitada a 65,535 vértices.
- As tinturas de modelos importados ficam desativadas por padrão.

> [!NOTE]
> Os efeitos são visualizações aproximadas e não adicionam dano elemental.

> [!WARNING]
> Criar o mod ou iniciar o jogo com sucesso não confirma se o item pode ser equipado, nem sua aparência, atributos ou comportamento em uma partida salva.

<a id="new_item_studio-1"></a>

### Modelo

1. Comece com um modelo da mesma família de equipamentos.
1. Mantenha seu modelo original para um primeiro teste, defina um nome, escolha uma loja compatível e crie um pacote separado.

- Isso verifica identidade e distribuição antes de adicionar geometria importada, materiais ou efeitos.

- Pode ser equipado por, abaixo da prévia de **Modelo**, adiciona Kliff, Damiane ou Oongka sem alterar os personagens herdados nem o ajuste do modelo.
- Para um Kliff feminino, escolha Kliff.
- Exportações DMM e pacotes .cdmw mantêm a seleção; trocar o modelo-base a redefine.

> [!NOTE]
> A possibilidade de equipar ainda precisa ser verificada no jogo.

> [!NOTE]
> Os modelos também incluem equipamentos que nenhum personagem jogável usa: equipamento de cavalo, de mascote, armadura para montarias e para o dragão, peças de navio, peças de carroça e peças da máquina de guerra.

- Para eles, Pode ser equipado por mostra quem usa o modelo em vez das opções de personagem: o tipo, as raças de cavalo, mascotes, cascos de navio ou carroças para os quais seus modelos foram feitos e quantos modelos usados ele tem.
- Só mostra.
- Usado por, ao lado da categoria, lista os modelos de um tipo por vez, com quantos cada tipo tem; Todos lista todos os modelos.
- Itens novos feitos a partir desses modelos não foram testados no jogo.

- Para armaduras e roupas, «Modelo e posicionamento» pode mostrar um modelo instalado pelo DMM como referência de ajuste: abaixo da prévia, escolha «Explorar modelos instalados…» em «Referência de ajuste — somente prévia».

1. Escolha uma modificação instalada, uma parte de equipamento e um modelo, e depois «**Mostrar referência de ajuste**».
1. Compare-o ao lado do seu item ou use a visualização sobreposta.
1. Importe seu próprio modelo e escolha «**Aplicar posicionamento**» para alterar o item.

- A referência instalada e suas texturas nunca entram nas exportações DMM nem nos pacotes .cdmw.

1. «Remover referência» a remove da prévia.

- Reabra o seletor ou use Atualizar DMM para ler as atualizações instaladas; uma referência atualizada deve ser selecionada novamente.
- Os mods permanecem instalados separadamente.

> [!NOTE]
> O CDMW não lê perfis privados do CC nem aplica suas regras de ajuste automático.

- Novos itens que mantêm as partes originais do jogo podem usar essas regras no jogo; partes personalizadas precisam de ajuste próprio.
- Pode ser equipado por grava a permissão no novo item, independentemente de Equip All Armor.
- Um modelo-base sem restrições já permite todos os personagens.

- Novas partes são exportadas como registros adicionais para DMM 4.4.0 ou posterior, preservando a tabela compartilhada.
- Ative a entrada de registros de itens junto com o arquivo no DMM.

> [!NOTE]
> O CDMW não adiciona regras de partes CC/FAF/FAM duplicadas.

Os tingimentos de novos modelos precisam de linhas próprias por caminho do modelo e mapeamentos de materiais compatíveis.

> [!NOTE]
> As verificações de prévia e exportação não comprovam o ajuste nem que o item possa ser equipado no jogo.

<a id="new_item_studio-2"></a>

### Pinturas

> [!WARNING]
> **Nova pintura (Experimental)...**, ao lado de Buscar na página **Modelo**, adiciona suas próprias imagens como novas pinturas.

1. Escolha uma moldura (as molduras que as pinturas do jogo usam, listadas por tamanho), uma imagem PNG ou JPG e se a imagem preenche a tela ou aparece inteira.

- Digite um nome e uma descrição; o inglês é obrigatório e os outros idiomas usam o inglês quando faltam.
- **Adicionar pintura** coloca várias pinturas em uma só criação.

- O centro da caixa de diálogo mostra o resultado.
- **Vista frontal** desenha a moldura escolhida em escala com a sua imagem na tela, tão suave quanto a textura que a compilação grava.
- **Visualização 3D** mostra a malha da moldura do jogo com a sua imagem na tela, na pré-visualização 3D de Criar novo item; arraste para girar e role para aproximar.
- Nenhuma delas é o próprio jogo.
- **Registro da compilação**, ao lado da linha de status, mostra o que a última compilação gravou.

- **Criar mod** grava uma pasta de mod do DMM.
- Cada pintura recebe seu próprio item, gimmick e objeto de moradia com chaves novas e entra no grupo de moradia das pinturas.
- A malha da moldura é compartilhada e a imagem vira uma textura própria, então nenhuma pintura do jogo é substituída.
- Para adicionar mais pinturas depois, crie-as na mesma pasta; as pinturas que já estão nela são mantidas.
- Uma pasta com outro mod é recusada.

- Uma nova pintura mantém o preço e a entrada de conhecimento de uma pintura do jogo com a mesma moldura, e não é adicionada a nenhuma loja nem grupo de itens.
- Pinturas personalizadas não foram testadas no jogo: não está estabelecido se aparecem no menu de moradia nem como um jogador obtém uma.

<a id="new_item_studio-3"></a>

### Identidade

1. Use nome e descrição visíveis para o que o jogador verá.

- Identificadores técnicos automáticos evitam colisões conhecidas; Manuais é uma opção avançada.
- Mudar o nome da pasta do mod altera os metadados do pacote, não a identidade do item.
- Atualizar um pacote independente existente exige preservar explicitamente a identidade do pacote selecionado.

<a id="new_item_studio-4"></a>

### Continuar um pacote

- **Rascunhos e mods** lista todos os pacotes de item .cdmw que você grava aqui.

1. Escolha **Continuar editando** ali para reabrir o item com as configurações com que foi gravado.

- Crie o plano e depois escolha Atualizar o pacote continuado na etapa **Saída** para gravá-lo de volta com a mesma identidade.

- Um item continuado mantém o modelo final do pacote, com o posicionamento e os materiais como foram gravados.
- Para alterar o posicionamento, a transparência, a superfície ou as configurações de shader, importe o modelo de origem novamente.
- Um ícone personalizado cuja imagem foi movida mantém o ícone do pacote até você escolher outra imagem.

<a id="new_item_studio-5"></a>

### Modelo e posicionamento

1. Importe o modelo com as texturas referenciadas.

- FBX usa o executável do Blender configurado.

1. Confira cada parte e variante; armaduras exigem pesos de skin compatíveis e um modelo ou corpo doador suportado.

> [!NOTE]
> Uma seção não pode exceder 65.535 vértices.

> [!WARNING]
> Uma visualização funcionando, por si só, não comprova compatibilidade de exportação.

- «**Componentes**», à esquerda da prévia, escolhe a parte que você está editando.
- À direita ficam as configurações dessa parte em seções: «Modelo» (arquivo, origem, pesos, rig e notas de importação), «**Editor de malha e pano**», depois «Posicionamento», «Aparência», «Tinturas» e «Ícone», e «**Corpo por baixo**» para armaduras e roupas.
- «**Aplicar posicionamento**» fica embaixo; as opções de visualização e a referência de ajuste ficam sob a prévia.

1. Escolha «**Abrir no Editor de malha**» para dividir o modelo importado em partes ou pintar tecido.
1. Selecione faces e escolha «**Criar parte**», ou pinte tecido na página «Pano».
1. Quando terminar, escolha «**Concluir e voltar para Criar novo item**».

- O CDMW volta, usa a edição e aplica novamente o posicionamento caso ele já tenha sido aplicado.
- Se a edição ficar no Editor de malha, escolha «**Usar alterações do Editor de malha**».
- Ocultar uma parte no Editor de malha só a oculta lá; exclua suas faces para deixá-la fora do item.

- A pintura de tecido (experimental) define quais áreas de uma peça de roupa importada balançam.
- Ative «**Tecido / física de referência**» e, na página «Pano» do Editor de malha, escolha «**Pincel**» e arraste sobre as partes que devem balançar, ou escolha «**Pintar o modelo inteiro**» para um vestido ou capa.
- «Borracha» devolve as áreas pintadas aos ossos.
- Com 0, as áreas seguem os ossos; com 1, balançam por completo.
- «**Aplicar posicionamento**» vincula as áreas pintadas ao tecido do modelo-base, então escolha um modelo-base cujo tecido corresponda aproximadamente à sua roupa.
- A prévia não mostra o movimento do tecido, e a pintura de tecido ainda não foi verificada no jogo.

- «**Tecido pintado**» define o que as áreas pintadas seguem.
- «**Segue o tecido do modelo-base**» é o padrão.

> [!WARNING]
> «**Recebe guias de tecido próprias (experimental)**» remove as guias de tecido do modelo-base e constrói novas a partir da área pintada, então a roupa não precisa de um modelo-base cujo tecido corresponda a ela.

- O novo tecido fica pendurado onde a pintura encontra áreas não pintadas e nos pinos: na página «Pano» do Editor de malha, escolha «**Pincel de pinos**» e arraste sobre os pontos que permanecem presos.
- Um modelo pintado por inteiro não tem borda não pintada, então precisa de pinos.
- Uma peça pintada separada que nada segura, como um botão, segue o tecido preso mais próximo.

- Uma área pintada grande é reduzida até o limite de 1.024 guias de tecido; se «**Aplicar posicionamento**» informar que a área não pôde ser reduzida, pinte uma área menor.
- «**Perfil de tecido**» define como o novo tecido se move (rigidez, peso, amortecimento): o perfil do modelo-base é mantido, a menos que você escolha outro no catálogo do jogo.
- As guias de tecido próprias não aparecem na visualização e não foram verificadas no jogo.

Para um modelo com rig, escolha «Pesos» na seção «Modelo» antes de importar.

> [!NOTE]
> Se «**Manter pesos importados**» recusar o modelo, a seção «Modelo» mostra o motivo e oferece «**Importar novamente com «Transferir do modelo»**».

**Transferir do modelo** substitui os pesos dele pelos do modelo; use para um objeto que não foi ponderado no esqueleto deste jogo.

> [!NOTE]
> - Se a armadura dele não corresponder ao esqueleto do modelo, o objeto é usado como foi criado, então confira o posicionamento.
> - **Manter pesos importados** mantém seus pesos, mas só no esqueleto do próprio modelo: escolha **Exportar rig em GLB…** na linha Rig, pondere o objeto nesse rig no Blender e não mova, gire nem redimensione os ossos, nem aplique uma pose como pose de repouso.

Um rig diferente é recusado, e a mensagem indica o osso mais deslocado.

- Para refazer os pesos de uma criatura, montaria ou qualquer outro modelo que não seja um item, abra o PAC por “Navegador de arquivos” no “Editor de malha”.
- A função “**Importar substituição**” oferece as mesmas opções de pesos e uma função própria de “Exportar rig como GLB”.

- Armaduras e roupas são posicionadas como foram exportadas, sem giro ou escala automáticos, então exporte-as em pé no sistema de coordenadas do corpo do jogo.
- **Ajustar ao modelo de referência** dimensiona, gira e move o objeto sobre o modelo; o resultado aparece nos valores de posicionamento, e **Redefinir rotação** desfaz o giro.

1. **Mover**, **Girar** e **Escala** selecionam os manipuladores da visualização.

- Os campos numéricos permitem valores exatos; **Escala uniforme** mantém as proporções ao alterar um eixo.

1. Confira personagem de referência, tamanho e fixação de vários ângulos.
1. Escolha **Aplicar posicionamento** antes de **Criar plano** e aplique novamente após mudar o modelo importado ou seu posicionamento.

- A aparência e **Corpo por baixo** pertencem ao componente escolhido em **Componentes**; um componente desmarcado também perde a regra de corte do corpo.

1. Revise separadamente materiais, texturas, brilho, transparência e ícone.

- Tingimentos de modelos importados começam desativados.

> [!NOTE]
> - Transparência suave e recortes pintados exigem sombreadores diferentes; superfícies transparentes sobrepostas e transmissão não suportada podem aparecer de outra forma no jogo.
> - O jogo não exibe o brilho em partes translúcidas.

1. Confira os avisos de materiais do plano.

> [!WARNING]
> Partes subjacentes (experimentais) mantém o que o equipamento esconderia por baixo: pele, cabelo ou camadas de roupa como Lowerbody para a calça, que **Encontrar camadas** lista para a variante.

> [!NOTE]
> Isso altera regras de encolhimento compartilhadas, então gere uma saída para DMM em vez de um pacote de item e teste no jogo; a pré-visualização não mostra isso.

- Aparência reúne **Brilho**, Translucidez, Superfície e os experimentos de shader em cartões.
- Acabamento e mapas do material oferece seis predefinições de acabamento; **Aplicar à parte selecionada** define a cor da Superfície, a rugosidade e o metálico da parte escolhida como ponto de partida.
- Também lista os mapas de textura do modelo base com miniaturas.
- **Substituir…** troca um mapa apenas na exportação do DMM e **Redefinir** devolve a origem; a visualização continua mostrando a textura de origem.

> [!NOTE]
> Os mapas de cor aceitam uma imagem, os outros mapas precisam de um DDS.

**Criar plano** é interrompido e informa o motivo no caso de um pacote de item, um item com variantes ou uma substituição que não está mais guardada neste PC.

- **Pintar PBR / máscaras em 3D…** abre o modelo no Editor de malha, onde você escolhe Pintura PBR 3D.
- **Editar no Blender…** envia o modelo ao Blender na hora quando ele já está aberto no Editor de malha, e caso contrário o abre lá primeiro.

Tinturas tem Tinturas de teste (somente na viewport).

> [!NOTE]
> Marque **Visualizar tinturas de teste no modelo**, escolha um slot em **Aplicar a:** e uma amostra em **Paleta:**, que lista os grupos de cores de tintura do jogo ou, se a pasta do jogo não puder ser lida, um conjunto selecionado e identificado como tal.

- **Cor personalizada…** escolhe qualquer cor.
- **Canais de máscara** destaca as regiões R, G e B e muda a visualização para a vista Máscara de camada.
- **Pintar máscara de tintura em 3D…** abre o Editor de malha.
- As tinturas de teste nunca entram no rascunho nem em uma exportação, e nenhuma tintura foi comparada com as cores da paleta no jogo.

<a id="new_item_studio-6"></a>

### Atributos, vantagens e preços

1. Compare os valores brutos com o modelo antes de alterá-los.

- Preços e dados de aprimoramento são separados da aparência.

> [!WARNING]
> Estatísticas avançadas, níveis extras e bônus são experimentais; um número aceito pelo editor não prova que o jogo o interpreta como esperado.

> [!NOTE]
> Cinco guias ficam ao lado de um resumo ao vivo dos valores brutos do item; ele não avalia o equilíbrio.

- **Atributos de combate e preços**: edite a escada de aprimoramento e os preços. Selecione uma coluna de atributo, escolha uma **Curva da escada** (Linear, Suavizada, Exponencial ou × Fator) e escolha **Aplicar à coluna de atributo selecionada** para reescrever os níveis dela.
- **Vantagens, encaixes e bônus**: escolha vantagens em listas pesquisáveis, filtradas pelos **Todos**, **Gemas de atributo** e **Habilidades do Abismo** indicadores. Quatro vantagens é o limite padrão; de cinco a oito exige o modo experimental. Os custos de desbloqueio de encaixes têm um seletor de Material, e os bônus inerentes podem ser escalados entre os níveis de aprimoramento dentro do intervalo original.
- **Fabricação, reparos e extração** e **Regras do item e avançado**: as páginas de Configurações do item abaixo. As receitas de aprimoramento e de fabricação ficam em **Distribuição**.
- **Tabelas do jogo / .cdpatch**: altere valores em outras tabelas do jogo ou escolha **Anexar receita .cdpatch…** para adicionar regras de tabela complementares. Ambos chegam apenas a pastas de mod do DMM. **Criar plano** é interrompido e informa o motivo no caso de um pacote de item, uma tabela que Criar novo item não grava, uma tabela que o jogo não tem ou uma receita recusada ou em conflito.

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

<a id="new_item_studio-7"></a>

### Efeitos visuais

1. Navegue pelos efeitos, filtre por categoria ou momento e inspecione o efeito selecionado na visualização posicionada.
1. Revise camadas, emissores e posicionamento do anexo, e depois aplique as alterações preparadas antes de planejar.

- Efeitos visuais e vantagens de jogabilidade são separados; escolha as vantagens em Atributos, vantagens e preços.

- A guia Palco muda apenas a aparência da visualização e nunca o que é exportado.
- **Fundo** oferece Estúdio, Arena escura, Crepúsculo e Tocha noturna (reduzindo a luz ambiente conforme o cenário).
- **Iluminar o item com o efeito** adiciona até quatro luzes pontuais agrupadas de partículas brilhantes e raios sobre o item e o piso.
- **Movimento** (Estática, Balanço leve, Golpe de arma, Trajetória orbital) move o objeto do palco para que partículas não locais e fitas deixem rastros no espaço global, e **Mostrar piso do palco** alterna o plano do chão.
- Desmarque um emissor para silenciá-lo, escolha **Só o selecionado** para isolar um, ou escolha **Mostrar tudo** para restaurar todos.

- A etapa HDR acumula brilho aditivo sem corte por partícula e renderiza refração por cópia de cena, distorção 2D RG, texturas dedicadas de máscara/base/normais, bordas Fresnel com sinal, fumaça alfa iluminada, malhas instanciadas em GPU, fitas B-spline cúbicas contínuas, feixes cruzados, campos vetoriais 3D, trilhas spline de 128 amostras e portadores subemissores pai-filho.
- São aproximações offline calibradas por desmontagem de shaders e arquivos do jogo, não prova ao vivo; teste os efeitos exportados no jogo.

<a id="new_item_studio-8"></a>

### Distribuição

1. Escolha como o jogador obtém o item: loja, receita, recompensa ou grupo de itens compatível.
1. Confira quantidades, preços, ingredientes e dependências.

> [!WARNING]
> Alterações de receitas e recompensas continuam experimentais.

- Um registro válido sem uma forma funcional de distribuição pode nunca ficar disponível durante o jogo normal.

<a id="new_item_studio-9"></a>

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

- Depois de marcar “**Adicionar a um mod existente**”, selecione a pasta do mod específico.
- O CDMW memoriza a pasta principal de saída separadamente.

1. Confira os itens e arquivos incluídos antes de exportar.

- Confirme separadamente a substituição do arquivo ZIP existente.

- Pacote de item · .cdmw grava um pacote portátil que mantém a identidade do item.

1. Adicione-o na página Mods do Gerenciamento de mods e escolha **Enviar para o DMM**; o DMM o carrega no jogo.

<a id="new_item_studio-10"></a>

### Solução de problemas

- Os dados das lojas atualizados na versão 1.0.0.3663 do jogo são compatíveis.
- Os formatos compactos anteriores continuam legíveis e as exportações preservam os novos campos de lojas e recompensas.

1. Use uma versão do DMM compatível com esta atualização do jogo.

- Mods com novos itens ainda precisam ser testados no jogo.

- A primeira leitura dos arquivos depois que o jogo ou um mod os altera verifica o catálogo de arquivos em cache em relação aos arquivos de índice do jogo.
- Isso pode levar até um minuto em uma unidade lenta; as leituras seguintes reutilizam o resultado até que os arquivos mudem novamente.

> [!NOTE]
> Um erro na estrutura de ItemInfo pode surgir após uma atualização do jogo que altere os registros dos itens; pequenas atualizações nem sempre exigem atualizar o CDMW.

- Procure atualizações do CDMW e dos mods de itens.
- Copiar relatório de erro inclui a tabela de origem e os detalhes da leitura.
- Uma estrutura desconhecida também pode indicar um mod desatualizado ou dados danificados.

> [!NOTE]
> Se uma importação informar que as posições das articulações de repouso não correspondem ao rig do jogo, a armadura do objeto não é o esqueleto do modelo.

1. Escolha **Transferir do modelo** em Pesos na próxima importação, ou pondere o objeto no rig de **Exportar rig em GLB…** e importe de novo.

- Versões anteriores à 0.11.0-alpha.25 ignoravam a armadura, então um objeto que era importado antes pode ser recusado agora.

- Se **Criar plano** informar alterações não aplicadas, volte à etapa do modelo ou efeito e aplique-as.
- Para texturas ausentes, confira as dependências de importação.
- Para saídas indisponíveis, leia os requisitos do gerenciador escolhido.

> [!NOTE]
> Diferencie modelo original, arquivos de trabalho, pacote exportado e recibo de instalação para que a recuperação não dependa da sessão de visualização.

<a id="new_item_studio-11"></a>

### Exemplos práticos

**Primeiro teste: uma cópia renomeada de uma espada do jogo**

1. Em **Modelo**, pesquise a espada e selecione-a.
1. Em **Identidade**, mantenha os IDs alocados e digite um nome e uma descrição em inglês.
1. Em Modelo e posicionamento, mantenha o próprio modelo do modelo-base neste primeiro teste.
1. Em **Distribuição**, escolha uma loja compatível e defina um preço.
1. Em **Saída**, escolha **Criar plano** e leia os avisos. Depois exporte uma pasta de mod DMM, ou escolha **Enviar para o DMM**.
1. No DMM, ative o mod e a entrada de registro de itens dele, depois monte. Compre a espada nessa loja no jogo.

Quando isso funcionar, crie um pacote novo com seu próprio modelo, para que um problema posterior esteja no modelo e não na configuração do item.

**Sua própria espada ou escudo do Blender**

1. No Blender, exporte o modelo como GLB com as texturas. FBX também funciona, mas precisa do Blender escolhido na etapa do modelo. Mantenha cada seção da malha abaixo de 65.535 vértices.
1. Em **Modelo**, escolha um item do jogo do mesmo tipo de arma.
1. Em Modelo e posicionamento, importe seu arquivo. As armas são ajustadas ao punho e à ponta pesada do modelo-base.
1. Use **Giro rápido**, **Mover**, **Girar** e **Escala**, ou os valores de posicionamento, até a arma parecer certa junto à referência do personagem em vários ângulos.
1. Escolha **Aplicar posicionamento** e depois confira a Aparência e o ícone.
1. Escolha uma loja em **Distribuição**, depois **Criar plano**, e exporte como no primeiro exemplo.

**Armadura ou roupa do Blender**

1. Em **Modelo**, escolha um item do jogo para o mesmo espaço do corpo. Para uma peça que deve balançar, escolha uma cujo tecido seja parecido com o seu.
1. Em Modelo e posicionamento, escolha **Exportar rig em GLB…** na linha Rig. Ele salva a malha do modelo-base no rig da variante atual.
1. No Blender, importe esse GLB. Modele sua peça em pé e ereta sobre esse corpo e atribua os pesos a essa armação. Não mova, gire nem redimensione os ossos, e não aplique uma pose como pose de repouso.
1. Exporte sua peça do Blender como GLB, com a armação.
1. Em Pesos, escolha **Manter pesos importados** e depois importe seu arquivo. Se for recusado, a mensagem informa o osso mais distante. Corrija isso no Blender, ou escolha **Importar novamente com «Transferir do modelo»**.
1. Em **Corpo por baixo**, mantenha as camadas de corpo ou roupa que sua peça não precisa mais cortar. Isso exige uma pasta de mod DMM.
1. Escolha **Aplicar posicionamento**, depois **Criar plano**, e exporte uma pasta de mod DMM. Teste no jogo com cada personagem que pode usar a peça.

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
- [Guias de tecido, pinos e formas de colisão (experimental)](#mesh_editor-7)
- [Ferramentas de cabelo (experimental)](#mesh_editor-8)
- [Tatuagens (experimental)](#mesh_editor-9)
- [Rig e pesos](#mesh_editor-10)
- [Transformação e ajuste](#mesh_editor-11)
- [Concluir edição de malha](#mesh_editor-12)
- [Várias malhas ao mesmo tempo](#mesh_editor-13)
- [Editar texturas](#mesh_editor-14)
- [Pintura PBR 3D (experimental)](#mesh_editor-15)
- [Cores do material](#mesh_editor-16)
- [Rascunhos salvos e mods criados](#mesh_editor-17)
- [Exportar arquivo de malha](#mesh_editor-18)
- [Exportar PAC como…](#mesh_editor-19)
- [Criar mod](#mesh_editor-20)
- [Atalhos de teclado](#mesh_editor-21)
- [Ida e volta com o Blender](#mesh_editor-22)
- [Exemplos práticos](#mesh_editor-23)

</details>

<a id="mesh_editor"></a>

**Editor de malha** abre arquivos suportados ou malhas locais no editor Rust/D3D12 integrado.

> [!NOTE]
> Um auxiliar ausente ou incompatível bloqueia a edição e oferece Nova tentativa.

1. Abrir no editor de malhas edita uma peça com as demais como referências.

- Trocar peça editável pede para resolver alterações não salvas antes de trocar o arquivo.

<a id="mesh_editor-1"></a>

### Abrir e editar uma malha

- Escolha Abrir no Editor de Malhas para um PAC, PAM ou PAMLOD compatível no Navegador de Arquivos ou clique em **Abrir malha local...** (ou pressione `Ctrl+Shift+P`) para abrir um PAC, PAM ou PAMLOD avulso ou não original diretamente do disco sem empacotá-lo nem carregar os arquivos do jogo.
- Você também pode arrastar e soltar arquivos compatíveis no Editor de Malhas (incluindo a janela 3D): `.pac`, `.pam`, `.pamlod`, pastas de mod, pacotes editáveis de ida e volta ou `.glb`/`.gltf`/`.fbx`/`.obj`/`.dae` substituições, `.paa` clipes de pose ou texturas de imagem/DDS (abertas em Texturas > **Editar**).
- Para uma malha local, o CDMW carrega arquivos auxiliares de material vizinhos, `.dds` texturas e `.pab` esqueletos da pasta do arquivo e usa os arquivos carregados do jogo para as referências originais restantes. Um arquivo avulso sem caminho relativo ao jogo pode ser exportado para GLB/FBX/OBJ ou salvo com **Exportar PAC como…** (que recusa sobrescrever o arquivo de origem), enquanto **Criar mod** exige um caminho de pasta relativo ao jogo.
- A barra superior contém os menus Selecionar, Malha, UV, **Ver**, Blender e **Saída**. Cada seção de um menu é um cartão, e seus comandos são botões com ícones. Clique fora de um menu ou pressione Esc para fechá-lo, ou clique no alfinete para mantê-lo aberto. A lista de partes sempre aparece à direita, com as abas Material, Vértice, Camadas, Histórico e Pintar abaixo dela.
- Use seleção, transformações, pincéis, topologia, limpeza, normais, UVs, camadas e Transformação e ajuste quando estiverem habilitados. Cada controle desabilitado explica sua limitação.
- **Exact Game Asset** preserva registros de origem protegidos. **Free Edit** permite alterações de geometria suportadas para uma nova saída validada.
- As Camadas Geométricas também funcionam em Exato para arquivos PAC: Copiar Seleção e Colar Nova Camada; ao concluir, cada cópia é gravada na Parte do jogo de onde veio, somente no nível de detalhe máximo. Uma cópia precisa ficar dentro dos limites dessa Parte; PAM, PAMLOD e Archive Refit precisam de **Edição livre** para geometria nova.
- **Saída**, ao lado de **Concluir** Editar Malha, mostra o caminho que a conclusão segue. Abra-a para alternar entre Exact e **Free Edit**, escolher uma pasta de pacote do **Free Edit** ou abrir um pacote no CDMW.
- Edições e Desfazer/Refazer permanecem em sessão isolada até que **Concluir edição de malha** valide e publique o resultado. Execute a validação novamente antes de exportar a revisão alterada.

1. Use **Orbitar** para navegar sem editar: arraste com o botão direito para orbitar, com o central para deslocar a vista e use a roda para ampliar ou reduzir.

- **Ajuste** enquadra toda a malha; **Enquadrar seleção** enquadra a seleção.
- **Sólido (texturizado)** exige materiais resolvidos.
- **Cor Base** também os exige e mostra a textura de cor base de cada material sem iluminação nem reflexos, o que facilita ver modelos escuros ou muito reflexivos.
- Sólido + Aramado, **Raio X**, **Normais**, **Limites** e **Ossos** oferecem vistas de inspeção.

- **Chão** mostra o chão e a sombra sobre ele.
- **Grade do chão** mostra a grade e os eixos X vermelho e Z azul.
- **Sombras** e **Oclusão de ambiente** começam ativas nas vistas texturizada e de exterior do jogo.
- Ícones e miniaturas omitem o chão.
- Os ícones preservam suas próprias sombras sobre fundo transparente.

- **Estúdio (luzes fixas)** é a opção padrão de **Predefinição de iluminação**.
- As luzes ficam no lugar quando você gira a vista e são ajustadas aos ícones de itens do jogo.
- A prévia usa iluminação e pós-processamento próprios.

1. Com Estúdio (luzes fixas), a barra e o painel suspenso Sombreamento da janela no canto superior direito da visualização 3D (e o painel **Ver** no Editor de malha) oferecem seis ambientes de iluminação integrados (Estúdio, Luz do dia de Pywel, Pôr do sol de Pywel, Floresta nublada, Noite enluarada e Interior à luz de tochas), carregamento opcional de HDRI .hdr personalizado e os controles Rotação da luz, Exposição, Opacidade do mundo, Desfoque e Umidade.

- Eles alteram apenas a aparência da visualização 3D, não a malha nem seus arquivos; **Redefinir** os restaura.

- Modo de visualização, cor de fundo, iluminação e chão são compartilhados entre o Editor de malha e as prévias 3D.
- Criar novo item pode usar o próprio **Modo escuro** ou **Usar configurações globais**.

1. Desative **Carregar texturas automaticamente após a geometria** para começar só com a geometria.

- Quando declarados pelo recurso, os olhos e os dentes são carregados com o rosto nas prévias de cabeça, que aplicam sua forma definida.
- As texturas da íris e da pupila mantêm suas próprias cores.

- Modelos muito grandes com muitos materiais compõem seus materiais apenas enquanto couberem no limite de texturas de 768 MiB.
- As partes restantes mostram as texturas simples do jogo, e a linha de status informa quantas partes usam materiais simplificados.

- **Abrir conjunto no Mesh Editor** edita as partes em conjunto.
- **Ver** controla a visibilidade.
- **Incluir** controla a saída.
- A compilação grava um PAC separado para cada arquivo alterado e incluído.
- Na lista de partes, cada arquivo .pac tem sua própria linha preenchida, com as partes abaixo.
- Clique no nome do arquivo para selecionar todas as partes dele.
- Todos os comandos do menu Malha e Desdobrar UV automaticamente funcionam em um conjunto enquanto a seleção ficar em um único arquivo .pac.
- Se uma parte alterada precisar ser reconstruída, ela usa a malha editada em todos os níveis de detalhe.
- Rigs incompatíveis e saídas vazias são recusados.
- Antes de abrir um conjunto grande demais, o CDMW indica quais referências ficam com menos detalhe e por quê.
- Salve um rascunho do conjunto para continuar depois.

1. A saída do conjunto ainda não foi testada no jogo.

- As prévias texturizadas usam as regras de material do jogo para tingimento, cores e símbolos de camadas, desgaste, olhos, pele, cabelo e folhagem.
- A abertura pelo Localizador de itens usa as variantes do item.
- As prévias em cache de versões anteriores são reconstruídas no primeiro acesso.

<a id="mesh_editor-2"></a>

### Partes

- **Partes** tem os mesmos comandos no menu de contexto do [Painel de cena](#archive_browser)inclusive nas partes ocultas.
- Clique no espaço vazio ou pressione Esc quando não houver nada a fechar ou cancelar para limpar a seleção.

- **Cores por parte** e **Cores por ilha** ficam no menu ⋯ acima da lista de partes e em **Ver** > Exibição.
- Também funcionam fora de Transformação e ajuste.
- As amostras de cor identificam partes e ilhas; desative a opção de cor ativa para voltar à exibição normal.

- **Cores por ilha** se aplica na visualização de edição e mantém inalterados a seleção, os ajustes pendentes, as texturas e as exportações.
- A nova geometria local permanece cinza até que os dados das ilhas sejam atualizados.

- **Abrir Partes ao passar o mouse** fica no mesmo menu ⋯ e vem desativado.
- Ative-o para abrir um inspetor recolhido ao passar o mouse sobre uma superfície visível; as preferências salvas são mantidas.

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

1. Use Importar substituição... para uma malha inteira do arquivo ou partes selecionadas.

- Mapeie cada parte importada e escolha **Manter os materiais originais**, Materiais Existentes do Jogo ou **Materiais e Texturas Importados**.

> [!NOTE]
> Com Materiais Existentes do Jogo, o CDMW transplanta blocos de material .pac_xml nativos e referências de texturas do jogo de outro item do jogo para o arquivo complementar de substituição sem duplicar arquivos DDS do arquivo.

- Ao importar um GLB exportado do CDMW ou do **Blender Bridge**, o CDMW lê automaticamente a procedência de material incorporada e seleciona Materiais Existentes do Jogo por padrão para importações kitbash ou armaduras em camadas.

1. Use Selecionar material existente... (ou por parte Selecionar material... ou **Redefinir**) para escolher qualquer shader doador dos arquivos carregados e verificar seu selo de tingimento Ver2.

- Cada parte de destino do jogo comporta apenas um wrapper de shader; portanto, se várias peças importadas com shaders doadores diferentes forem mapeadas para a mesma parte de destino, separe-as em partes diferentes ou escolha um único material compartilhado.
- A aparência das camadas e o comportamento de tingimento no jogo dependem do item e slot de destino; verifique as combinações exportadas no jogo.

Se uma importação trouxer texturas de visualização assadas do Blender de uma armadura Ver2 em camadas e você escolher **Materiais e Texturas Importados**, o CDMW avisará que os pixels assados sobrescrevem os shaders em camadas e as máscaras de tingimento do jogo por texturas albedo planas.

- Com "**Materiais e Texturas Importados**", a superfície importada usa os mapas ou valores de rugosidade e metálico do próprio modelo quando o MTL ou glTF os tem e, caso contrário, a superfície média da peça do jogo que ela substitui, então ela não brilha mais como um espelho.
- "Rugosidade" e "Metálico" começam nessa superfície; mover um deles define em vez disso um único valor para toda a importação, que substitui os mapas do próprio modelo.
- Funcionam com os materiais de equipamento Ver2 usados pelas armaduras e com os materiais padrão usados pela maioria das criaturas; passe o cursor sobre eles para ver por que não estão disponíveis em outros itens.

- Os materiais PBR simples preservam os detalhes de rugosidade e metalicidade nas peças Standard e Ver2 compatíveis.
- Desmarque esta opção para manter os shaders originais.

- Partes auxiliares, como a parte interna do elmo chamada `_inside` mantêm o material do jogo.
- Se o mapeamento avisar sobre uma delas, associe a importação a uma parte principal ou mantenha os materiais originais.

- “**Importar substituição**” lê OBJ, DAE, glTF, GLB e FBX.
- FBX é convertido com o Blender escolhido para “Criar novo item”; o primeiro FBX pede blender.exe.

Um modelo com rig mostra uma opção de “Pesos” antes de “**Aplicar Substituição**”:

- **Manter pesos importados** usa os pesos do próprio modelo. O rig deve ser o esqueleto do jogo deste modelo: escolha “Exportar rig como GLB...” em “**Partes**”, atribua os pesos do seu modelo a esse rig no Blender e não mova, gire nem redimensione os ossos.
- **Reduzir para seis influências** mantém os seis ossos com maior peso de cada vértice e reequilibra os pesos. Um vértice do jogo aceita seis.
- **Mover para ossos pai** mantém os pesos do modelo, mas move o peso de um osso que o modelo original não usa para o osso pai mais próximo que ele usa. Esses vértices passam a seguir esse osso pai rigidamente. Use para um modelo combinado a partir de duas partes do jogo, como dois penteados.
- **Adicionar ossos ao modelo (experimental)** mantém exatamente os pesos e adiciona os ossos do jogo usados pelo modelo à lista de ossos deste modelo. Um modelo com ossos adicionados ainda não foi testado no jogo, então teste-o antes de compartilhar o mod.
- **Transferência do Original** substitui os pesos do modelo pelos pesos do modelo original na superfície mais próxima. Funciona com qualquer rig ou sem rig.

- Passe o cursor sobre uma opção indisponível para ver o motivo, por exemplo, o osso mais distante do esqueleto do jogo.
- **Partes** sem pesos sempre recebem os pesos da parte original.
- Após “**Aplicar**”, “**Pesos da última importação**” lista o que foi feito.

- Os pesos transferidos seguem a superfície mais próxima, então peças rígidas, como chifres, podem dobrar junto com o que tocam.
- Confira essas peças em “**Rig e pesos**” e prenda-as ao osso correto ali.

- As importações mantêm o tamanho e a posição decodificados.
- **Fit to Original** é opcional; **Redefinir posicionamento** restaura o posicionamento importado.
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

1. Escolha as partes na lista de partes, abra a aba Material abaixo dela e expanda **Brilho**, Translucidez ou **Experimentos de shader**.

- **Ilhas de malha** é uma lista separada ao lado de **Partes**.
- As opções compatíveis dependem do shader de origem capturado e das dependências de materiais.

> **ℹ️ Informações**
>
> O jogo não exibe brilho em partes translúcidas.

1. **Aplicar** prepara a edição; Restaurar e Desfazer/Refazer recuperam configurações anteriores.

- Conclua, valide e use **Criar mod** para incluir os arquivos auxiliares de materiais.

- **Partes** que compartilham um invólucro de material precisam de configurações iguais.
- Restaure as sobreposições incompatíveis antes de escolher outro experimento.
- As visualizações aproximam os shaders do jogo; refração, iluminação e animação podem ser diferentes no jogo.

- Em **Experimentos de shader**os controles deslizantes começam nos valores originais e mostram as mudanças enquanto você arrasta.
- Redefina um campo, escolha uma predefinição integrada ou salva ou use **Índice** para escolher uma variante de material.
- Use **Copiar linhas** para obter os valores de origem e **Mostrar material original** para comparar.
- **Substituir...** aceita DDS ou converte PNG, TGA, JPG ou BMP em DDS.
- A textura substituta é recarregada quando é salva novamente.

- Para mudar para véu de rede ou vidro em camadas, use **Regravar com o conjunto de parâmetros próprio deste shader**.
- As camadas Ver2 são pré-calculadas primeiro.
- **Substituir o material por completo (forçar)** pode reescrever outros materiais de equipamento, mantendo as texturas escolhidas.
- As cores de tingimento e de camadas são perdidas.
- Essas conversões ainda não foram testadas no jogo.

- No véu de noiva, use **Escala da espessura do fio**, **Intensidade da renda** e a repetição, o deslocamento e a rotação da renda.
- **Tamanho da tela do jogo** define o espaçamento da rede na prévia.
- As edições de renda ainda não foram testadas no jogo.

1. Use **Ocultar o destaque da seleção** (Shift+H) para avaliar o material sem a cor de seleção.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Parâmetros de vértices</strong></summary>

1. Abra a aba Vértice abaixo da lista de partes e selecione vértices, arestas, faces ou partes.
1. Inspecione **Posição**, **Coordenadas UV**, **Normais** e **Pesos de skin**, informe alterações compatíveis e escolha **Aplicar** para confirmar o lote como uma única etapa de Desfazer.

- **Descartar** limpa as entradas pendentes.

> **ℹ️ Informações**
>
> - A edição depende do formato, do LOD, do mapeamento de origem e do suporte de saída.
> - Canais sem suporte permanecem somente leitura; um lote rejeitado não altera nenhum vértice.
> - UV1 e cores de vértice não são editáveis.
> - A edição de pesos de skin exige um layout PAC LOD0 compatível no modo “Exato” e uma paleta de ossos resolvida; edite em “**Rig e pesos**” os pesos das partes adicionadas por “**Importar substituição**”.

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Perfis de tecido criados</strong></summary>

**Visualização**

1. Escolha a ferramenta Pano, abra “**Perfil de física**” e escolha uma variante capturada.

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
<summary><strong>Guias de tecido, pinos e formas de colisão (experimental)</strong></summary>

Estas ferramentas funcionam em um PAC original do jogo.

> **⚠️ Aviso**
>
> - Elas ficam na ferramenta Pano, em «**Recursos experimentais**».
> - Nenhuma delas foi verificada no jogo, e o movimento da visualização não comprova o comportamento no jogo.

- «**Criar guias de tecido**» constrói uma nova malha de guias para as partes de tecido incluídas, a partir do LOD de origem que você escolher, com até 1.024 guias.
- As guias precisam de algo que as segure.

1. Marque «**Fixar guias em Y ou acima**» ou pinte pinos: em «**Pinos de tecido**», escolha «**Pincel de pinos**» e arraste sobre os pontos onde o tecido fica preso.

- «**Pincel de remover pinos**» remove pinos, e «**Fixar seleção**» fixa os vértices selecionados.
- Depois marque «Usar pinos pintados» e escolha «**Criar/atualizar guias**».
- As guias fixadas seguem os ossos, e o restante balança a partir delas.

> **ℹ️ Informações**
>
> Cada peça separada precisa de um pino ou de um vértice acima da altura.

- Depois de alterar os pinos, escolha «**Criar/atualizar guias**» novamente para usá-los; o painel avisa você.
- Um triângulo que colapsa ao soldar uma costura, ou que é fino demais para salvar, fica fora das guias; o painel mostra quantos foram ignorados em cada parte, e o modelo em si não muda.
- Guias criadas assim não foram verificadas no jogo.

- «Formas de colisão» lista as formas com as quais o tecido colide.

1. Escolha uma forma e informe um novo tamanho ou uma nova posição, escolha «**Copiar forma**» para adicionar outra no mesmo osso ou escolha «**Remover forma**».

- «**Escalar todos os tamanhos**» redimensiona todas as formas de uma vez.

1. «**Aplicar edições de formas**» prepara a alteração, e a visualização de tecido passa a usá-la; «Desfazer/Refazer» e «**Restaurar formas originais**» trazem o original de volta.

- Conclua, valide e depois escolha «**Criar mod**» para incluir o arquivo editado.

- As formas próprias de um modelo ficam guardadas no PAC dele e alteram somente esse modelo.
- As formas de corpo e de cabeça, carregadas em «**Fontes de colisão**», ficam em um arquivo usado por todos os modelos desse corpo: «**Criar mod**» inclui o arquivo editado, o que altera todos eles e entra em conflito com outros mods que também o incluam.

> **ℹ️ Informações**
>
> Limites: uma forma nova só pode ser a cópia de uma existente, e o tipo dela não pode mudar.

- Formas de malha podem ser movidas, copiadas ou removidas, mas não redimensionadas.
- Cada conjunto mantém pelo menos uma forma, e um conjunto de corpo ou de cabeça com formas de cabeça mantém pelo menos uma delas.

> **ℹ️ Informações**
>
> Um conjunto de corpo ou de cabeça que contenha uma forma de caixa ou de malha não pode ser carregado, e arquivos de corpo em uma estrutura que o CDMW não lê são recusados.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Ferramentas de cabelo (experimental)</strong></summary>

> **⚠️ Aviso**
>
> Ferramentas de cabelo é experimental para Kliff, Damiane e Oongka.

**Criar** começa em um couro cabeludo de ajuste vazio; **Editar** carrega um penteado existente.

> **⚠️ Aviso**
>
> Cabelos, tabelas aditivas, ícones personalizados e movimento não foram testados no jogo e podem não funcionar corretamente.

- **Editar** lista todos os penteados da tabela do jogo do personagem.
- Um penteado marcado como "not offered by the barber" existe no jogo, mas não é oferecido pela barbearia; um mod criado a partir dele é oferecido, com um ícone emprestado.

> **ℹ️ Informações**
>
> - Um penteado formado por várias malhas aparece como indisponível, e um cuja malha o jogo não inclui é omitido.
> - Se a tabela não puder ser lida, a janela de configuração informa o arquivo e o penteado com problema.

Recarregar opções consulta o catálogo de arquivos novamente.

- Em **Criar**, ative Escolher material e texturas doadores... para escolher qual doador fornece o material, as texturas e as faixas de mechas, e Manter calota do couro cabeludo do doador para manter a base ajustada do couro cabeludo do doador como camada rígida.

1. Use “**Desenhar** cabelo” para adicionar mechas à mão.

- Para usar uma malha criada em outro programa, abra “Configuração inicial” e selecione “Importar malha de cabelo personalizada…” para arquivos GLB, FBX ou OBJ.

- “**Desenhar** cabelo” funciona tanto em **Criar** quanto em **Editar** penteado e oferece **À mão livre**, **Reto**, **Arco** e **Círculo**.

1. Use **Suavização de traçado**, **Dobrar**, **Siga o couro cabeludo**, **Alcance do movimento**, Seção de destino e Cartão de mecha para controlar o formato e a faixa UV; Ctrl desenha temporariamente afastado do couro cabeludo mantendo a colisão ativa.

- Em Aparência, **Aplicar cor do cabelo** atualiza tanto a pré-visualização quanto as texturas DDS exportadas, e Cartão de mecha selecionado altera a faixa UV das mechas desenhadas selecionadas.

- Depois **Preparar seções de cabelo existentes**a prévia de movimento pode ser reproduzida mesmo que algumas seções não tenham guias.
- Essas seções seguem a cabeça.
- Defina as raízes para fazê-las balançar.

Uma parte de material PAC comporta no máximo 65.535 vértices, e o painel Ferramentas de cabelo mostra quantos a parte usa.

> **ℹ️ Informações**
>
> Cabelos densos usam menos seções de card por mecha perto do limite, mechas desenhadas curtas usam menos pontos guia e o cabelo que não cabe é recusado com o motivo.

- Importar malha de cabelo personalizada… converte o penteado apenas quando você aplica a importação, em uma única etapa de Desfazer; cancelar deixa as Ferramentas de cabelo como estavam.
- O cabelo convertido mantém Cor do cabelo e a edição de texturas no painel Ferramentas de cabelo, e Peças de referência mostra ou oculta o busto do personagem enquanto você ajusta o cabelo importado à cabeça.

> **ℹ️ Informações**
>
> Cabelo desenhado, gerado e importado é exportado como cabelo estático, porque o CDMW não cria guias de tecido para cabelo novo.

O cabelo original do doador mantém a física dele, a menos que você o pinte como Estática.

- Aplicar DDS editado… aceita um arquivo PNG, JPG, WEBP, BMP ou DDS e o converte para o tamanho, formato e número de mips da textura original.
- **Aplicar cor do cabelo** recolore a textura; no jogo, as tinturas da barbearia são aplicadas por cima.

- Após **Concluir edição de malha**, **Criar mod** oferece Add New Barber Hairstyle (DMM Additive), Replace Existing Hairstyle (DMM Loose **Mod**) e Add New Barber Hairstyle (Full Tables Archive).
- Você também pode personalizar a base do ativo, escolher um ícone de barbearia PNG, JPG, WEBP, BMP ou DDS e ativar Enviar diretamente para a pasta de mods do DMM.

- O DMM mostra um mod Add New Barber Hairstyle (DMM Additive) como duas entradas, o penteado e seus registros de itens; ative as duas no DMM 4.4.0 ou mais recente.
- Dois mods que adicionam um penteado para o mesmo personagem podem usar o mesmo espaço da barbearia.
- Como o jogo lida com isso ainda não foi verificado, por isso **Criar mod** avisa quando encontra um.

> **ℹ️ Informações**
>
> Um penteado que o Add New Barber Hairstyle não consegue copiar, como um adicionado por outro mod do DMM ou um sem arquivo de física do cabelo, é indicado no painel Ferramentas de cabelo ao abrir.

O Replace Existing Hairstyle ainda pode exportá-lo.

</details>

<a id="mesh_editor-9"></a>

<details>
<summary><strong>Tatuagens (experimental)</strong></summary>

Tatuagens posiciona suas próprias imagens na pele de Kliff, Damiane ou Oongka.

> **⚠️ Aviso**
>
> Escolha Tatuagens (experimental) no topo do Editor de malha e selecione um corpo ou rosto.

A ferramenta abre na aba Tatuagens, abaixo da lista de partes.

> **⚠️ Aviso**
>
> Os mods de tatuagem não foram testados no jogo.

1. Escolha Adicionar desenho... e selecione um PNG ou DDS. O ideal é um fundo transparente. Para um desenho em papel branco, marque O branco é transparente.
1. Escolha Posicionar no corpo e clique na pele. Arrastar move a tatuagem, Ctrl+Arrastar redimensiona e Shift+Arrastar gira.
1. Espelhar a repete no outro braço ou perna. Envolver o braço ou a perna a coloca em volta como uma manga, e Ajustar a uma volta faz as duas pontas se encontrarem.
1. Escolha Criar mod de tatuagem... e a tatuagem do jogo que o seu desenho substitui. Ative o mod no seu gerenciador de mods e depois escolha essa tatuagem na barbearia.

- O jogo mantém pescoço, tronco, mãos e pés em uma única textura de tatuagem compartilhada.
- O CDMW desenha em cada área que o seu desenho toca, para que ele continue por cima das emendas.
- Mãos e pescoço têm menos pixels ali, então linhas finas ficam mais suaves.

- Cor, intensidade, posição e tamanho são ajustados na barbearia.
- Todos que usarem a tatuagem substituída terão o seu desenho, e algumas tatuagens são compartilhadas por homens e mulheres.
- O CDMW guarda as tatuagens de cada corpo para a próxima vez que você o abrir; Salvar projeto de tatuagem... as guarda em um arquivo seu.

Enquanto Tatuagens está ativado, o corpo é mostrado com a mesma orientação que tem no jogo, então o texto é lido como será lá.

> **⚠️ Aviso**
>
> Um aplicativo de IA (experimental) pode desenhar uma arte para você ou trazer uma foto, uma digitalização ou uma tatuagem pronta; consulte [Conexões de IA (MCP)](#ai_connections).

</details>

<a id="mesh_editor-10"></a>

<details>
<summary><strong>Rig e pesos</strong></summary>

1. Escolha a ferramenta “**Rig e pesos**” para inspecionar e corrigir pesos de skin em um PAC no modo “Exato” ou em partes adicionadas por “**Importar substituição**”.

- É necessário o esqueleto do modelo, que “Navegador de arquivos” associa automaticamente.

1. Escolha o **Osso ativo**; **Pesquisar ossos** o encontra pelo nome, e Escolher ossos na viewport permite clicar em um ponto de osso. **Cores de peso** mostra a influência dele do azul (0%) ao dourado (100%).
1. Selecione vértices e use “**Peso +**” ou “**Peso -**” com “**Incremento de peso**”, “**Normalizar Pesos**” ou “**Transferência do Original**”.
1. Para fazer uma peça rígida, como um chifre, acompanhar um único osso, selecione a peça, escolha esse osso e aumente o peso dele com “**Peso +**” até chegar a 100%.

A lista de ossos segue o esqueleto e começa em Editáveis (na paleta do PAC): os ossos para os quais este arquivo guarda pesos, os únicos que podem receber peso.

> **ℹ️ Informações**
>
> Todos os ossos do .pab acrescenta os demais, cada um com o motivo pelo qual não pode receber peso, e Somente ponderados mostra os ossos que movem esta malha.

Para um conjunto vestido, um osso é editável quando qualquer peça o guarda.

**Verificar e corrigir pesos**

- **Verificar pesos** seleciona de uma vez todo vértice de Peso zero, Não normalizado, Acima do limite ou Tecido de 4 slots.
- **Pesos por vértice** lista cada vértice selecionado com o limite de 6 ossos (4 em tecido). Digite um peso para defini-lo; os outros ossos do vértice dividem o restante.
- **Pintar pesos** tem os pincéis Adicionar peso, Subtrair peso, Definir peso e Suavizar pesos: escolha um e arraste sobre o modelo. Cada pincelada é uma etapa de Desfazer. Normalização automática mantém o valor do osso ativo e divide o restante, e Simetria E ↔ D pinta também o lado espelhado.
- **Suavizar selecionados**, **Definir / Preencher**, **Podar pequenos**, **Espelhar E → D** e **Espelhar D → E** limpam os vértices selecionados. Para um espelhamento, selecione o lado que recebe.
- **Transferir da referência** copia pesos da superfície mais próxima de outra parte aberta, escolhida em Parte de referência. **PAC doador dos arquivos do jogo...** e **Arquivo PAC doador...** fazem o mesmo a partir de um PAC feito para o mesmo esqueleto. Os ossos são associados pelo nome, e os ossos que faltam na paleta deste arquivo são descartados.
- **Pintar pesos no Blender (Experimental)...** abre a malha no Blender em Weight Paint no osso ativo. Devolva-a com Revisar e aplicar no **Blender Bridge**; as verificações de paleta e de 6 / 4 ossos rodam de novo nessa hora.

**Testar os pesos em uma pose**

- **Visualização de pose** dobra a malha para você verificar os pesos. Use Girar X, Girar Y e Girar Z no osso ativo, ou um botão de Poses de teste (as mesmas poses que o **Blender Bridge** usa, aqui como giros integrados). **Redefinir** osso e **Redefinir** todas as poses as desfazem.
- **Carregar clipe .paa...** reproduz uma animação extraída, e **Dos arquivos do jogo...** escolhe um dos arquivos do jogo carregados. Use Reproduzir, Pausa e Percorrer; Limpar clipe o remove.
- **Teste de pose no Rig**, nas opções de Transferência entre corpos de Transformação e ajuste, abre esta página com a Visualização de pose ativada.

- Um vértice do jogo guarda seis ossos, ou quatro em tecido.
- **Enquadrar osso** e **Enquadrar influência** movem apenas a câmera.

> **⚠️ Aviso**
>
> - **Somente visualização:** uma pose é mostrada na tela e nunca é salva.
> - **Concluir**, exportações, rascunhos e o **Blender Bridge** mantêm a pose de ligação.
> - É o skinning do próprio CDMW, não a animação do jogo, então não mostra como o item se deforma no jogo.
> - Uma transferência é recusada quando a seleção está longe do doador, e um doador deve usar o esqueleto desta malha.
> - A visualização de pose mostra um arquivo por vez: para um conjunto vestido, abra uma peça.

</details>

<a id="mesh_editor-11"></a>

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

<a id="mesh_editor-12"></a>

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
> **Adicionar ao Navegador de arquivos** adiciona o resultado a **Explorar arquivos > Ações > Resultados editados...** para a sessão atual do aplicativo; essas entradas não persistem após reiniciar o CDMW.

<a id="mesh_editor-13"></a>

### Várias malhas ao mesmo tempo

1. Abra outra malha durante uma edição em andamento para abrir uma nova aba.

- Cada aba mantém sua edição, seleção, vista e histórico.
- **Concluir** e **Descartar** atuam na aba visível.
- Ao fechar uma aba ou sair do CDMW, há uma confirmação para cada edição não concluída.

- Até quatro abas mantêm aberta a vista 3D.
- As outras vistas reabrem com as suas edições quando selecionadas.
- Se uma etapa exceder o tempo limite, apenas a sessão dessa aba reabre.

<a id="mesh_editor-14"></a>

### Editar texturas

- Clique **Texturas** para abrir a lista ao lado da vista 3D.
- Ela começa fechada e lembra a sua escolha.
- Expanda uma parte para ver miniaturas, funções, caminhos no jogo e estados das texturas.
- Com vários arquivos abertos, cada arquivo fica no topo de seu grupo.
- Passe o cursor sobre uma parte ou textura para destacar a parte sem selecioná-la.

- Clique duas vezes em uma textura para abri-la ou substituir a que está aberta no painel **Editor de texturas** abaixo da lista.
- As ferramentas e suas opções ficam em duas colunas acima de Seleção, Camadas, Ajustes e Histórico.
- A textura se ajusta à tela e o painel segue o tamanho de texto e as configurações do Editor de malha.

- Os dois painéis podem ser encaixados em qualquer lado, flutuar, mudar de tamanho e lembrar a posição.
- Ocultar a lista amplia o editor aberto até cerca de metade do Editor de malha.
- **Texturas** traz a lista de volta na largura anterior.
- **Fechar editor** fecha o painel do editor e mantém as edições.

- Os traços e ajustes aparecem no modelo ao soltar, incluindo camadas, detalhes e máscaras de material.
- **Não é um arquivo** abre o arquivo de origem de uma cor composta ou pede que você selecione um.

> [!NOTE]
> O editor sinaliza as texturas que não consegue mostrar ao vivo.

- Antes de pintar, passe o cursor sobre o aviso junto ao nome do arquivo para ver quais partes compartilham a textura.
- A linha de estado informa se as edições ficam salvas e lista outros arquivos do jogo que o CDMW encontra em segundo plano, como em **Localizar referências**.

- Para pintar uma única peça, selecione as faces dela no modelo ou a parte dela na lista de partes.
- Depois abra a seção Seleção no painel do Editor de texturas e escolha **Selecionar a partir da seleção da malha**.
- Os pixels cobertos por essas faces viram a seleção, combinados com ela pelo Modo da seção.
- É uma única etapa de Desfazer.

> [!NOTE]
> Faces selecionadas que não usam a textura aberta ficam de fora, e texturas de detalhe são recusadas.

- UVs fora de 0-1 são trazidos para 0-1, porque o modelo repete a textura, embora a página UV mostre só 0-1.
- Quando UVs espelhados ou sobrepostos colocam outras faces nos mesmos pixels, o painel avisa, porque pintar também muda essas faces.
- Aumente a seleção em um ou dois pixels para cobrir as costuras da textura.

- Edições de malha e de textura compartilham um histórico.
- **Desfazer** e **Refazer** e suas teclas funcionam nas duas edições, inclusive no painel Editor de texturas.
- O modelo é atualizado na hora, e **Histórico de Ação** indica o nome da textura alterada.

- **Concluir** cria um rascunho que guarda as edições de textura.
- Ao continuar o rascunho após reiniciar o CDMW, as edições reaparecem no modelo.
- Antes de existir um rascunho, o estado informa que elas ainda não estão salvas e pede confirmação ao fechar a malha.

- **Criar mod** pode compilar um mod só com edições de textura.
- Grava cada textura alterada no caminho do jogo, dentro do mesmo mod, com formato, tamanho e níveis de mip originais.
- Texturas sem mudanças são ignoradas.
- A linha de cada textura editada indica **gravada**, **deixada de fora** ou **Bloqueado**com o motivo e os outros arquivos do jogo afetados.

- Uma textura fica de fora se nenhuma parte do mod a usa, por exemplo, se as partes forem excluídas, se **Incluir** estiver desativado ou se só o corpo ajustado excluído a usar.
- Uma textura bloqueada interrompe a compilação.
- As edições de textura do Editor de malha ainda não foram testadas no jogo.

<a id="mesh_editor-15"></a>

### Pintura PBR 3D (experimental)

- Pinte cor, rugosidade, metalicidade, normal, altura, emissivo e opacidade diretamente no modelo, em camadas que continuam editáveis.

1. Abra a aba **Pintar** no painel direito, escolha a parte e um modo, e depois escolha **Iniciar pintura 3D**.

- O botão esquerdo do mouse pinta e o direito orbita.

- **PBR completo (bake das camadas)** pinta os mapas de cor, material e normal da parte. Os modos de máscara pintam um canal de uma máscara Detail, Dye, Cutout Alpha ou EyeCover e deixam os demais canais como estavam.
- **Camadas e máscaras inteligentes** adiciona camadas de pintura e de preenchimento. **Gerar mapas da malha (bake)** faz o bake da oclusão ambiental, da curvatura, das normais do mundo e das posições, que **+ Desgaste de bordas**, **+ Sujeira de cavidades** e **+ Poeira superior** servem como máscaras.
- **Altura para normal** converte a altura pintada em detalhe de normal, com o verde para baixo como o jogo lê. Os texels que você não pintou mantêm as normais próprias da parte.
- **Pressão da caneta** permite que a pressão de uma caneta de mesa digitalizadora molde cada carimbo. Um mouse sempre pinta com pressão total.
- **Carregar PNG...** em Decalque / Stencil carrega uma imagem para carimbar. Um decalque pinta suas cores; um stencil a usa como máscara. Só cai nas faces frontais que a câmera enxerga.

- UVs sobrepostas ou espelhadas colocam várias superfícies sobre os mesmos texels, então uma pincelada ali pinta todas elas.
- O painel avisa antes da primeira pincelada.
- **Mostrar sobreposição UV** marca esses texels no modelo e **Sobreposição na tela 2D** as marca na tela UV.
- O CDMW também informa quais outros arquivos do jogo usam as texturas que você pinta.

- **Aplicar à malha** coloca o resultado no modelo, em uma única etapa de Desfazer, e **Aplicar e criar mod do DMM...** segue para **Criar mod**.
- Uma parte PBR completa em camadas é gravada como um material Plain PBR com suas próprias texturas.

- As camadas são mantidas enquanto você pinta.
- **Concluir** as mantém no rascunho; o painel do Editor de texturas avisa quando ainda não são mantidas, e ao fechar a pergunta vem antes.
- Continue o rascunho e inicie a pintura PBR 3D na mesma parte para recuperar as camadas.
- Os mapas da malha gerados (bake) são um cache local do rascunho: não fazem parte do conteúdo portátil dele e são gerados de novo quando faltam.
- **Redefinir pintura** descarta as camadas mantidas da parte.
- Depois que uma textura de uma parte Full PBR é substituída, as camadas voltam com um aviso; em uma máscara que mudou de outra forma desde que foram pintadas, elas não são restauradas.

- A pintura PBR 3D só foi verificada no CDMW.
- Os materiais Plain PBR e as máscaras pintadas de Cutout Alpha e EyeCover não foram verificados no jogo.

<a id="mesh_editor-16"></a>

### Cores do material

A maioria das armaduras recebe sua cor de tonalidades no arquivo de material, que a máscara de cor aplica, e não de uma textura de cor base.

> [!NOTE]
> Pintar uma textura não altera essas partes; Cores do material altera.

- Selecione partes que compartilham um material e depois expanda **Cores do material** no inspetor.
- Escolha uma nova cor para uma linha como **Tonalidade (máscara vermelha)**, depois escolha **Aplicar cores**. Todas as partes que usam o material mudam junto com ele.
- Cada cor mantém sua força (alfa). Só aparecem as cores que o material já tem; nenhuma é adicionada.
- **Restaurar cores originais**, **Originais** ou **Desfazer** trazem de volta as cores de origem. **Criar mod** grava as cores no arquivo de material do mod.

> [!NOTE]
> Materiais importados e materiais que os experimentos de shader regravam com linhas próprias não podem usar essas cores.

A visualização apenas aproxima a máscara de cor do jogo; as novas cores não foram verificadas no jogo.

<a id="mesh_editor-17"></a>

### Rascunhos salvos e mods criados

- Uma malha aberta pelo Navegador de arquivos salva um rascunho sempre que você escolhe **Concluir edição de malha**, então você pode fechar o CDMW e continuar depois.
- As alterações ainda abertas no editor ficam guardadas junto ao rascunho até você concluí-las ou descartá-las; se o CDMW fechar antes, o editor continua a partir delas na próxima vez que você abrir o rascunho.
- **Criar mod** também guarda o estado de edição junto com o mod.

Na próxima inicialização após um encerramento inesperado, o CDMW lista os rascunhos salvos enquanto você editava e oferece abrir **Rascunhos e mods** nesses rascunhos.

- Abra **Rascunhos e mods** pela lista de ferramentas. **Continuar trabalho anterior...**, no Editor de malha ou no menu do botão direito de uma malha no Navegador de arquivos, também abre esta página.
- Cada linha mostra quando foi salvo, o nome, o arquivo do jogo, se é um rascunho ou um mod criado, a rodada de edição e se corresponde aos arquivos atuais do jogo.
- Uma compilação que altera vários arquivos do jogo mostra o primeiro na coluna Arquivo do jogo com o número dos demais; sua dica e Detalhes listam cada arquivo. A coluna mostra cada nome de arquivo inteiro e encurta as pastas antes dele.
- Selecione uma linha e escolha **Continuar editando**. O CDMW seleciona o arquivo do jogo no Navegador de arquivos e depois restaura as partes removidas, a configuração de Transformação e ajuste e a forma ajustada.
- Escolha **Nomear rascunho...** no Editor de malha para dar nome ao rascunho aberto e escolher o projeto dele. Em **Rascunhos e mods**, altere um nome, um projeto ou suas notas em Detalhes e depois escolha **Salvar alterações**.
- Escolha **Novo projeto...** para agrupar trabalhos relacionados e depois **Mover para projeto...** para colocar nele os rascunhos e mods selecionados. Excluir um projeto mantém os rascunhos e mods dele.
- Escolha **Duplicar...** para copiar um rascunho e testar uma variação sem alterar o original.
- Escolha **Excluir...** para apagar um rascunho. Para um mod criado, **Remover da lista...** mantém a pasta do mod; use **Abrir pasta** para excluir os arquivos você mesmo.
- Escolha **Adicionar pasta de mod...** para um mod criado em uma versão anterior ou por outra pessoa, incluindo malhas avulsas personalizadas fora do jogo base (exibidas como Arquivo personalizado (não pertence ao jogo base)). Continuar edição abre a malha finalizada em um novo passo de edição com materiais, esqueleto e texturas locais ou do jogo.
- **Adicionar pasta de mod...** também abre mods que contêm apenas arquivos de material pac_xml. Para pastas extraídas grandes, use os filtros de nome e shader do seletor de modelos.
- Selecione dois ou mais mods criados que alteram arquivos do jogo diferentes, como duas peças de uma mesma armadura, e escolha Combinar em um só mod... para gravá-los em um novo mod. O CDMW primeiro lista cada arquivo que o novo mod terá e se ele será um mod solto ou um grupo de arquivos DMM; se duas compilações alteram o mesmo arquivo do jogo, ele informa o arquivo e as duas compilações e não grava nada. Informe um título e uma pasta nova ou vazia fora da pasta do jogo e escolha Combinar. Os mods selecionados são mantidos como estão e o novo mod aparece ao lado deles na lista. Cancelar para em qualquer etapa e não deixa nenhuma pasta.
- Criar novo item lista cada pacote de item .cdmw que grava, com as configurações com que foi gravado. Selecione o pacote e escolha **Continuar editando** para abri-lo em Criar novo item.
- Escolha Adicionar pacote de item... para um .cdmw gravado por uma versão anterior ou por outra pessoa. **Continuar editando** então reconstrói as configurações dele a partir do pacote. Pacotes criados por outras ferramentas, como pacotes de prefab ou de textura, aparecem na lista, mas não podem ser continuados.
- Para um pacote de item, **Remover da lista...** mantém o arquivo .cdmw e remove apenas as configurações salvas dele.

Os mods combinados ainda não foram testados no jogo.

- Ao abrir um arquivo do jogo que já tem rascunhos, o CDMW pergunta antes de carregar qualquer coisa.

1. Escolha Retomar para o rascunho mais recente, Começar do zero para editar o arquivo do jogo ou **Escolher um rascunho...** para selecionar outro.

- Seus rascunhos são mantidos em qualquer caso.

- Se o jogo alterou o arquivo desde que o trabalho foi salvo, o CDMW pergunta antes de continuar a partir da cópia salva do arquivo anterior.
- Um salvamento mais antigo recuperado pode não incluir a edição mais recente.

- Um rascunho mantém o histórico de Desfazer depois que o CDMW fecha, até 64 etapas e 256 MiB por rascunho.
- As edições não concluídas guardadas para uma falha contam nos 256 MiB, até a metade, e nunca tiram as três etapas mais recentes.
- Os arquivos de textura e material que os rascunhos compartilham não contam.
- Desfazer volta pelas edições que você concluiu, e Refazer avança de novo.
- Edições não concluídas voltam no editor como uma única etapa: Edições recuperadas.
- Uma malha aberta do disco não tem rascunho e mantém o histórico apenas enquanto está aberta.

<a id="mesh_editor-18"></a>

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
- Ida e volta com o Blender, no fim deste tópico, traz os passos e as configurações de exportação do Blender.

<a id="mesh_editor-19"></a>

### Exportar PAC como…

- Após **Concluir edição de malha**, escolha Exportar PAC como… para salvar apenas o PAC com um novo nome ou caminho.
- O destino completo é lembrado; as exportações existentes são sobrescritas.
- Nenhuma pasta de mod ou relatório é criado.

Se a edição precisar de arquivos complementares ou várias malhas, use **Criar mod**.

> [!NOTE]
> - O arquivo de origem não pode ser sobrescrito.
> - Renomear o PAC não altera referências em outros arquivos do jogo.

<a id="mesh_editor-20"></a>

### Criar mod

- **Criar mod** grava pacotes de arquivos soltos para o DMM (Definitive Mod Manager).
- Outros gerenciadores de mods não são compatíveis desde a atualização do DLC de outubro de 2026.

**Criar mod** inclui os arquivos auxiliares gerados necessários.

> [!NOTE]
> A exportação de uma única malha pode ficar indisponível se esses arquivos não puderem acompanhá-la.

- Pastas de saída e ZIPs existentes não são sobrescritos.
- Se o resultado for incerto, confira a saída final antes de tentar novamente com outro destino.

> [!WARNING]
> Se as alterações de forma de um PAC desaparecerem quando a câmera se afastar, marque Aplicar alterações de forma a todos os LODs (experimental) em **Criar mod** ou escolha o tipo de arquivo para todos os LODs em Exportar PAC como.

As malhas simplificadas e seus vínculos são preservados.

> [!NOTE]
> É necessária a edição original sem mudanças de topologia.

Confira as emendas e o sombreamento no jogo.

- As versões do CDMW anteriores à 0.12.0-alpha.6 mantinham apenas triângulos dispersos nos LODs inferiores, por isso as malhas criadas com elas se desfazem à distância.
- O Editor de malhas avisa quando você abre um PAC assim.
- Use **Concluir edição de malha**, mesmo sem outras alterações, e depois **Criar mod** ou Exportar PAC como: os LODs danificados são reconstruídos a partir do modelo completo.
- O arquivo fica maior.

1. Para mantê-los, desative Reconstruir LODs danificados a partir do modelo completo em **Criar mod**.

- Os LODs do jogo ou de outra ferramenta nunca são alterados por isso.

- Depois de um **Ajuste**, **Criar mod** deixa de fora o corpo ao qual a roupa foi ajustada, também em uma passada de edição posterior, assim o mod altera apenas a roupa e outros mods de corpo continuam funcionando.
- Para incluir também as alterações que você fez no corpo, ative **Incluir o corpo** na janela **Criar mod**.

> [!WARNING]
> **Manter camadas por baixo (experimental)**, na janela **Criar mod**, impede que uma peça editada corte as camadas que você marcar, como Lowerbody para a calça sob um casaco encurtado ou Nude para a pele que uma peça encurtada agora deixa à mostra.

- A ocultação de partes inteiras não muda, então outros equipamentos ainda podem ocultar essas camadas.
- O mod inclui partshrinkdesc.xml, então entra em conflito com outros mods que incluam esse arquivo.

> [!NOTE]
> Teste no jogo; a pré-visualização não mostra isso.

Se a roupa não recorta nenhuma das camadas selecionadas, a compilação deixa de fora as regras de recorte personalizadas e lista as camadas que a roupa de fato recorta.

1. Para verificar uma exportação, reabra a saída realmente concluída com suas dependências e compare uma edição conhecida.

> [!NOTE]
> Abrir a entrada original do arquivo ou retomar o editor ativo não relê os bytes exportados.

- A aparência da visualização e a validação do pacote continuam separadas dos testes no jogo.

- Exportar PAC como… grava apenas o PAC finalizado no caminho escolhido.
- Grupo de arquivo DMM grava a malha como um grupo de arquivos em uma pasta de pacote que o DMM fornece pelo caminho; nada é instalado no jogo. Penteados são sempre criados assim, junto com a opção da barbearia.

1. Use Texturas para editar texturas; Aparência do cabelo também tem uma transferência dedicada para edição de DDS.
1. Use Criar novo item para uma nova identidade de equipamento e Movimento e combate para o posicionamento de equipamentos.

Editor de malha segue o idioma selecionado para a interface.

> [!NOTE]
> A disponibilidade das ferramentas ainda depende do formato de origem, do LOD selecionado e da forma de saída.

<a id="mesh_editor-21"></a>

### Atalhos de teclado

- Clique primeiro na janela de visualização para que o editor receba as teclas.
- Os atalhos aguardam enquanto você digita em um campo de texto, e uma tecla não faz nada onde o botão dela não está disponível.

- Ferramentas: Q Selecionar, G **Mover**, R **Girar**, S **Escala**, Shift+G Agarrar, Shift+S Suavizar, I Inflar, P Beliscar, Shift+W **Dobrar**.
- Seleção: 1, 2 e 3 escolhem Vértice, Borda e Face. B escolhe Retângulo e C escolhe **Pincel**. A seleciona tudo, Alt+A limpa a seleção, Ctrl+I a inverte e L seleciona elementos vinculados. Ctrl com mais ou menos do teclado numérico aumenta ou reduz a seleção. Shift+Z alterna entre Visível e **Raio X**.
- Segure Shift ao selecionar para adicionar; um Shift+clique alterna um elemento. Segure Ctrl para subtrair. A configuração Operação não muda.
- Visualização: F ou o ponto do teclado numérico enquadra a seleção e Home ajusta a malha. As teclas 1, 3 e 7 do teclado numérico mostram frente, direita e topo; adicione Ctrl para trás, esquerda e base.
- Histórico: Ctrl+Z desfaz; Ctrl+Shift+Z ou Ctrl+Y refaz. Delete remove a seleção, ou o cabelo selecionado em Ferramentas de cabelo.
- Esc cancela um gesto, depois fecha um menu aberto e depois volta para **Orbitar**.

- Para mudar uma tecla, escolha Atalhos de teclado... no menu **Ver** ou em Ferramentas de cabelo.
- Clique em um atalho e pressione as novas teclas; Esc cancela e Backspace o remove.
- Uma tecla já em uso passa para o novo comando.
- **Redefinir** tudo restaura os padrões.
- Páginas, as outras formas de seleção, as opções de Operação e as ferramentas de cabelo começam sem teclas.
- As alterações são mantidas para as próximas sessões.

<a id="mesh_editor-22"></a>

### Ida e volta com o Blender

Estes passos devolvem ao mesmo arquivo do jogo uma malha do jogo que você moveu, esculpiu ou remodelou no Blender, desde que cada parte mantenha os mesmos vértices.

1. Abra o arquivo do jogo no Editor de malha. Abra **Saída**, escolha Exportar… e depois GLB (.glb). Salve-o em uma pasta nova e vazia.
1. Mantenha juntos nessa pasta o GLB exportado e seu arquivo auxiliar .meta.json, sem renomeá-los.
1. No Blender, escolha File > Import > glTF 2.0 e abra o GLB.
1. Remodele a malha movendo, girando, redimensionando ou esculpindo seus vértices. Não adicione nem exclua vértices, e não aplique Subdivision, Decimate, Remesh ou outros modificadores que mudem a topologia.
1. Selecione as malhas do modelo e a armação. Deixe de fora as formas que só exibem os ossos.
1. Escolha File > Export > glTF 2.0. Em Limit to, marque Selected Objects. Em Data > Mesh, marque Attributes e defina Use Vertex Color como Active. Marque Include All Bone Influences e deixe +Y Up ativado.
1. Salve por cima do GLB exportado, com o mesmo nome na mesma pasta.
1. No CDMW, abra **Saída**, escolha **Abrir pacote em CDMW...** e selecione a pasta. Confira o resultado e depois escolha **Concluir edição de malha** e **Criar mod**.

> [!NOTE]
> Se o CDMW recusar o arquivo, a mensagem informa a parte cujos vértices não correspondem mais.

- Desfaça a mudança de topologia no Blender, ou exporte de novo e repita a edição.
- Devolva a malha no formato em que você a exportou: GLB como GLB, FBX como FBX.
- No FBX, mantenha a camada UV CDMW_VERTEX_ID.
- O Blender pode separar vértices compartilhados em áreas planas; o CDMW os junta de novo quando o GLB volta.

Para adicionar ou remover geometria, ou usar outro modelo, use Importar substituição… em vez disso, como no segundo exemplo abaixo.

<a id="mesh_editor-23"></a>

### Exemplos práticos

**Tirar uma capa de um traje**

1. No Navegador de arquivos, encontre o PAC do traje e escolha **Abrir no Editor de malha**.
1. Ative **Cores por parte** no menu ⋯ acima da lista de partes para ver qual parte é a capa.
1. Desmarque **Mod** ou **Incluir** nessa parte. Ocultá-la com **Ver** só a esconde na janela de visualização.
1. Confira a **Visualização de saída**. A capa não deve mais aparecer.
1. Escolha **Concluir edição de malha** e depois **Criar mod**.
1. No DMM, ative o mod e monte-o; depois confira o traje no jogo.

> [!NOTE]
> Se você não conseguir desmarcar a parte, passe o ponteiro sobre ela para ver o motivo; um LOD inferior que o CDMW não consegue mapear impede deixar uma parte de fora.

**Colocar seu próprio modelo no lugar de uma malha do jogo**

1. Abra no Editor de malha o arquivo do jogo que você quer substituir.
1. Para um modelo que se dobra com o corpo, abra **Partes** e escolha Exportar rig como GLB…. No Blender, importe esse GLB, ajuste seu modelo a ele e atribua os pesos do seu modelo à armação dele. Não mova, gire nem redimensione os ossos.
1. Exporte seu modelo do Blender como GLB, com a armação.
1. No Editor de malha, escolha Importar substituição… e selecione seu arquivo. Associe cada parte importada a uma parte do jogo.
1. Escolha **Manter os materiais originais** para a aparência do jogo, ou **Materiais e Texturas Importados** para os seus. Com os seus, aumente a Rugosidade se a superfície brilhar como um espelho.
1. Em Pesos, escolha **Manter pesos importados** se você atribuiu os pesos do modelo ao rig exportado. Caso contrário, escolha **Transferência do Original**.
1. Escolha **Aplicar Substituição**. Confira as peças rígidas em **Rig e pesos** e depois a **Visualização de saída**.
1. Escolha **Concluir edição de malha**, depois **Criar mod**, e teste o mod no jogo.

A importação mantém o tamanho e a posição com que foi exportada; **Ajuste ao Original** a coloca sobre a malha do jogo, e **Redefinir posicionamento** desfaz isso.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Conteúdo](#contents)

---

<a id="guide-placement-and-animations"></a>

## Movimento e combate

<a id="placement_studio"></a>

- **Movimento e combate** (Criação; antes chamado Posicionamento e animações) altera onde o personagem carrega uma arma, quais animações a acompanham, como seus movimentos combatem e são reproduzidos, e até cria ou edita `.paa` clipes e depois salva tudo como um único mod para o DMM.

1. Escolha o **Personagem**, **Arma** e **Slot** no topo ao carregar equipamentos; em **Movimentos e animação** a barra superior exibe o golpe ativo e ações contextuais **Desfazer / Refazer** (`Ctrl+Z` / `Ctrl+Y`), com **Viewport / Grafo de combos / Dividir** acima da visualização 3D e os controles de reprodução abaixo dela.

- O painel direito traz quatro abas: **Porte e ajuste**, **Movimentos e animação**, **Seu mod** e **Rig e gráficos**.
- Os arquivos do jogo são apenas lidos.

**Mover uma arma para outro lugar no corpo**

1. Abrir **Porte e ajuste > Porte**. **Onde fica pendurado** mostra onde a arma fica pendurada e qual mão a segura. Explica pontos ausentes, como o ponto de mosquete da versão feminina de Kliff adicionado por outro mod. O CDMW só pode mover pontos presentes nos arquivos do jogo.
1. Escolha um local em **Mover para**. A nota abaixo diz o que a mudança faz; passe o mouse sobre ela para ver cada linha e arquivo que ela altera.
1. Mantenha **Espelhar para o outro lado** marcado para um corpo que segura a arma na mão esquerda, como Damiane ou uma Kliff feminina. Assim, um novo ponto de fixação pendura a arma no local espelhado.
1. Pressione **Movê-lo**. A arma e sua bainha se movem juntas, e nada mais que fica pendurado nesse local se move com elas.
1. Opcional: verifique atravessamentos em **Verificar o ajuste**, ou experimente a armadura em **Porte e ajuste > Armadura**.

**Ajustar a posição ou o ângulo**

- Em **Porte > Ajuste fino**, escolha em **Ajustar** se deve mover o ponto do item ou o ponto do corpo. Um ponto corporal compartilhado move todos os itens citados na nota e pode ser salvo.
- **Para o outro ombro** espelha um ponto das costas sem par em cada um dos arquivos do corpo; **Pendurar como…** copia o ponto de outro item para o arquivo do item selecionado; **Nas costas** move um tipo de item ao longo de um ponto compartilhado das costas mantendo seus arquivos em sincronia.
- Digite um valor em **Posição** ou **Ângulo**, utilize **Deslocar** e **Virar**, ou escolha **Mover**, **Girar** ou **Inclinação** acima da vista e arraste o item. Arrastar com o botão direito ou Alt+arrastrar gira a vista; alterne **Na mão** / **Guardar** acima da vista e use **Mostrar** abaixo dela para esqueleto, rótulos e malhas.

> [!NOTE]
> Uma edição manual de um ponto de item que vários espaços compartilham no mesmo arquivo não pode ser salva.

1. Use **Movê-lo** para alterar um espaço específico.

- Os novos ajustes de porte ainda não foram testados no jogo.

**Substituir saques e corrigir temporização de trocas**

1. Abrir **Porte e ajuste > Substituir saques** para pressionar **Encontrar quais saques se ajustam** ou **Usar animações de outra arma…** antes que qualquer coisa mude.
1. Abrir **Porte e ajuste > Temporização** e pressione **Medir** para verificar cada ação de sacar e guardar; selecione linhas e pressione **Mover selecionadas** ou **Mover todas para o contato**. Quase acertos só se movem quando selecionados.

**Navegar por movimentos, gráficos de ação e animações**

1. Abrir **Movimentos e animação > Movimentos**.

- O botão **Editando agora** acima das sub-abas sempre mostra o movimento carregado, o gráfico, o índice da animação, a duração e eventuais edições de clipe não salvas:

- **Conjuntos jogáveis**: escolha um conjunto e clique em um movimento para carregar sua linha do tempo e reproduzi-lo em 3D na hora.
- **Todos os 558 gráficos**: todos os gráficos de ação, incluindo chefes e NPCs; os gráficos de Kliff e Damiane mantêm **Porte e ajuste**, enquanto rigs externos são reproduzidos apenas como esqueleto com um clique em **Voltar ao personagem** botão.
- **Clipes .paa brutos**: filtre qualquer clipe de animação dos arquivos por rig, tipo ou nome e reproduza-o diretamente.

**Mudar a velocidade dos movimentos**

1. Abrir **Movimentos e animação > Definir velocidade** e defina fatores de 0.1x a 5x para um conjunto inteiro, um tipo de movimento, **Movimentos chamados** ou um movimento; escolha **Todos os conjuntos listados** ou **Começar de…** predefinições para escala em lote, ou abra um mod de velocidade anterior.
1. Mantenha **Alterar também os gráficos vinculados** marcado para que movimentos compartilhados sejam dimensionados juntos, e depois pressione **Adicionar a Seu mod**.

**Linha do tempo do Sequenciador e Inspetor de eventos**

1. Quando **Movimentos e animação** estiver aberta, o **Sequenciador** ocupa a parte inferior da janela. As faixas são agrupadas em **Combate**, **Áudio e efeitos** e **Outros eventos** seções com uma faixa dedicada de **Sons** faixa, **Mostrar todas as faixas** alternador, **Segundos / Quadros** e controles de zoom.
1. Clique em um espaço vazio da faixa para posicionar, arraste a borda de uma barra para reajustar o tempo, arraste o corpo dela para deslizá-la, dê um duplo clique em uma barra de som para ouvir o áudio do Wwise ou clique em **+ Adicionar no cursor** para inserir um evento ou janela de gráfico seguros.
1. O editor de gráficos de ações e a linha do tempo mostram os IDs e os nomes conhecidos das tags de quadro. Após ajustar o tempo de um clipe, verifique os gráficos e espaços de mesclagem listados. Em Espaços de mesclagem, compare o fim do gráfico e as janelas de velocidade com a última fase do clipe 0. Os avisos são estimativas e nunca alteram outros arquivos.
1. Clicar em qualquer barra alterna para **Movimentos e animação > Evento**, exibindo controles amigáveis (seletor de sons do Wwise com prévia, seletores de referência do gráfico, controles deslizantes/dicas), **Somente este movimento** / **Aplicar a todos** escopo, **Duplicar** / **Excluir** e um painel expansível **Campos avançados / brutos** painel retrátil.
1. Na vista central, **Viewport / Grafo de combos / Dividir** abre os nós e ramificações locais do gráfico; os acessos a gráficos externos e conjuntos compartilhados são contados ao lado do grafo.

> [!NOTE]
> Os significados dos campos além dos tipos/deslocamentos armazenados não são comprovados no jogo, e ramificações não podem ser adicionadas, removidas ou duplicadas.

**Criar ou capturar animações (Captura de movimento e Animar)**

1. Abrir **Movimentos e animação > Animar**. Tanto as faixas de combate quanto as faixas de quadros-chave multi-osso aparecem juntas no Sequenciador inferior. Em **Criar e capturar**:  Pressione **Controle ao vivo por webcam** para conectar sua webcam diretamente ao personagem 3D a 30 FPS e acompanhar ao vivo o personagem, o ponto de fixação ativo da arma (guardada vs. na mão) e os soquetes seguirem seu movimento antes de gravar. Calibre seu ângulo frontal com **Calibrar neutro**, ajuste ao vivo suavização/parte superior/empunhadura da arma/espelhamento, grave com contagem regressiva, corte diretamente no esqueleto 3D (**Definir início** / **Definir fim**), e pressione **Aplicar à linha do tempo**. Pressione **Rastrear vídeo / Estúdio…** para rastrear movimento humanoide em formato `.mp4`/`.mov` (com corte de entrada/saída) ou de uma webcam ao vivo usando modelos de pose CPU ONNX baixados no primeiro uso (**Rápido / Webcam BlazePose 3D** ou **Alta precisão / Vídeo RTMW3D-L corpo + mãos**, ou escolha um arquivo `.onnx` local). A captura automática é voltada para esqueletos humanoides padrão `Bip01` e mantém as pernas inferiores em pose neutra quando apenas a parte superior está no quadro; esqueletos de monstros ou chefes são recusados com segurança. Pressione **Importar mocap…** para redirecionar `.bvh`, Mixamo/SMPL/VRM/Character Creator/Unreal/Rigify/CMU `.glb`/`.gltf`, nativo `.fbx` (com seletor de takes; o Blender só é usado quando o auxiliar nativo não está disponível) ou **Motion Pack** (`.fapspack` / `.motion`) animações para `Bip01`, com uma tabela editável de mapeamento de ossos para rigs personalizados. Pressione **Editar no Blender** para ida e volta glTF 2.0 com o **Blender Bridge**, ou abra **+ Mais…** para **Animação em branco (pose de ligação)**, **Manter pose atual**, **Copiar animação em reprodução**, **Redirecionar .paa de outro rig…**, ou **Exportar Motion Pack (.fapspack)…**.
1. Em **Ajustar movimento**, ajuste em tempo real **Limpeza de mocap** (filtros:**Suavização**, **Fixar no lugar**, **Apenas parte superior** sobre as pernas do jogo, **Manter empunhadura da arma** para preservar a empunhadura da espada/dedos, **Fixar pés ao chão** IK, **Ajustar contatos e folgas**, **Limites anatômicos de articulação**, e **Mesclagem de loop**) além de **Speed**, corte, retenção, distância, guinada e espelhamento E↔D. Quando a duração do clipe difere do golpe de gráfico aberto, o banner acima da linha do tempo oferece **Atualizar tempo final do movimento** ou **Dimensionar eventos e janelas**.
1. Abra a seção recolhida **Edição avançada / manual** apenas se quiser navegar por clipes brutos, definir chaves manuais no gizmo 3D, copiar/colar/espelhar poses, usar IK Alcançar/Fixar (com **Acompanhamento do corpo** e **Limites articulares**), **Emprestar partes do corpo**, **Juntar outra animação**, ou expressões aditivas `B_face_com` **Expressões faciais**.
1. Por padrão, os clipes capturados/importados usam **Apenas este movimento (.paa personalizado — experimental)** quando um movimento de gráfico está aberto (ou **Substituir o .paa original em todo lugar**); depois clique em **Adicionar a Seu mod** ou **Exportar .paa…**. O rastreamento com câmera única pode apresentar oscilação de profundidade em giros/oclusões, e clipes novos/capturados permanecem apenas como prévia até serem verificados no jogo.

**Espaços de mesclagem, Rig e gráficos e Seu mod**

1. **Rig e gráficos** contém **Pontos de fixação**, **Ossos acionados**, **Comportamento do rig**, **Gráficos de ação**, **Alterações nos arquivos** e **Espaços de mesclagem**.
1. Abrir **Seu mod** para revisar em linguagem simples cada alteração de porte, clipe, gráfico, velocidade e mesclagem, desmarque ou **Remover** itens, e pressione **Salvar como mod do DMM**. Monte no DMM e confira no jogo a lista de verificação do README gerado.

> [!WARNING]
> - **Experimental:** novas e editadas `.paa` animações, ponteiros de clipe personalizados por movimento, Alcançar, Fixar, uniões, poses com gizmo de ossos, edições de eventos/janelas/valores/estrutura/mesclagem de combate, edições de porte e mods salvos de **Seu mod** não foram testados no jogo, a menos que verificados pelo Live **Edit**.
> - As janelas de velocidade do gráfico e a taxa de velocidade do gráfico funcionaram no jogo pelo Crimson Live **Edit**.
> - Prévias no CDMW nunca comprovam o comportamento no jogo; teste os mods no jogo.

[↑ Conteúdo](#contents)

---

<a id="guide-speed-and-prefabs"></a>

## Velocidade e prefabs (movida)

<a id="speed_prefabs"></a>

**Velocidade e prefabs** não tem mais uma aba própria:

- **Velocidade da animação** foi movido para **Movimentos e animação > Definir velocidade** em [Movimento e combate](#placement_studio).
- **Tabelas do jogo** (velocidades de movimento da IA e objetos empurrados) podem ser editadas por meio de **Editar valores das tabelas do jogo...** em [Navegador de arquivos](#archive_browser).
- Para arquivos `.prefab` individuais, clique com o botão direito em um `.prefab` em [Navegador de arquivos](#archive_browser) e escolha **Abrir Inspetor de prefabs (diálogo rápido)...**.

As etapas de cada página estão na sua nova seção.

> [!WARNING]
> Aplicativos de IA ainda acessam Velocidade e prefabs por meio das ferramentas experimentais de velocidade.

[↑ Conteúdo](#contents)

---

<a id="guide-audio-and-voiceover"></a>

## Áudio & dublagem

<a id="audio_studio"></a>

- **Áudio & dublagem** (Criação) mostra o áudio Wwise do jogo com nomes legíveis e transforma edições de som em mods do DMM.
- Os arquivos compactados do jogo são apenas lidos; as páginas só gravam por meio da exportação de mod solto.

**HIRC & eventos**

1. Escolha um banco de sons pelo nome. Os nomes vêm dos próprios arquivos de nomes de som do jogo, então um evento mostra o nome e não apenas um número.
1. Abra um evento para ver suas ações, contêineres, sons e mídias. Selecione um som para ouvi-lo: a forma de onda mostra pontos de loop e marcadores de cue, e Reproduzir e Pare o controlam.

**Mixer de buses**

- Mixer de buses lista os buses do banco de sons de execução do jogo.
- Altere o ganho do próprio bus (BusVolume) ou o volume dos sons roteados diretamente a ele (Volume) e clique em **Gravar mod solto...**. Recarregar lê o banco novamente.

**Dublagem & roteiro**

1. Filtre as falas dubladas por falante, idioma e Base ou DLC; Somente falas com nome oculta os sons numerados. O nome do arquivo de cada fala com nome é o falante, um sublinhado e a chave da legenda dela, então a legenda aparece ao lado.
1. Reproduzir toca uma fala. **Editar legenda em Editar traduções** abre o texto dela. **Exportar WAV + roteiro...** salva arquivos WAV e uma folha de roteiro; **Cancelar exportação** a interrompe.
1. **Adicionar à substituição em lote** envia uma fala para a próxima página.

**Lote & configs**

1. Em Substituição em lote, as falas dubladas que você enviou com **Adicionar à substituição em lote** são listadas. Use **Escolher substituição...** em cada uma ou **Associar arquivos de uma pasta...** para parear arquivos pelo nome; Remover descarta uma fala.
1. Uma substituição pode ser um .wem que você mesmo criou ou um WAV que o CDMW grava como PCM de 16 bits. O jogo reproduz as falas dubladas como Wwise Vorbis, então uma fala dublada substituída por qualquer coisa que não seja um .wem exige a sua própria instalação do Wwise: defina o caminho do WwiseConsole.exe ou use Detectar, e marque a opção Vorbis se quiser que efeitos sonoros e música também sejam codificados como Vorbis. Sem isso, essa substituição é recusada.
1. **Verificar lote** lista o que cada item fará e qualquer problema; depois, **Gravar mod solto...** cria o mod do DMM.
1. Configs de som mostra os arquivos de configuração de som do jogo somente para leitura.

> [!NOTE]
> O CDMW não inclui um codificador Wwise nem altera as configurações do DMM.

> [!WARNING]
> - **Experimental:** os mods de áudio desta ferramenta não foram testados no jogo, além de verificações anteriores de que os volumes de banco e o ganho de bus do banco init surtem efeito.
> - O CDMW verificou que lê todos os arquivos de nomes de som e resolve todos os nomes de bancos e eventos, e que associa 72.601 de 74.966 falas dubladas em inglês a uma chave de legenda; não verificou como uma fala dublada substituída, um stream do WwiseConsole ou uma alteração de mixer é reproduzida no jogo em execução.
> - Os arquivos de nomes são somente leitura, porque o jogo não lê nomes modificados deles.
> - Aplicativos de IA podem ler nomes, eventos, bancos, buses e falas dubladas por meio das ferramentas experimentais de áudio.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/audio_studio/README.md)

[↑ Conteúdo](#contents)

---

<a id="guide-morph-and-refit"></a>

## Transformação e ajuste

<a id="morph_refit"></a>

- Estas etapas se somam às etapas de Transformação e ajuste em [Editor de malha](#mesh_editor).
- Os arquivos do jogo são apenas lidos.

**Usar outro corpo**

1. Carregar corpo... abre o seletor de arquivos. Abra **Outra origem de corpo** ao lado de Carregar corpo e escolha **Mod de corpo do DMM...** ou **Arquivo .pac local...**.
1. Selecione o corpo na janela Carregar corpo. Defina o Rig quando um arquivo não tiver caminho de personagem e clique em Carregar corpo. O corpo guia apenas o ajuste: **Incluir o corpo** fica desligado, então o mod nunca o inclui.

**Adaptar uma roupa a outro rig**

1. Entre corpos / Adaptar roupa abre quando o corpo e a roupa pertencem a rigs diferentes. Ele conta os ossos que coincidem e mostra como as proporções diferem.
1. Pesos de skin oferece **Retarget inteligente híbrido (mantém os pesos da roupa)** ou Transferência total de pesos do corpo-alvo (justa à pele).
1. **Adaptar roupa** inicia a adaptação. **Recusar ossos que o esqueleto do corpo não tem (recomendado)** permanece marcado; **Ajustar sem adaptar** pula a adaptação.
1. **Ajuste** a roupa e depois use **Bake**, **Concluir edição de malha** e **Criar mod**. Marque Depois abra a roupa em Criar novo item, equipável por Damiane (ou pelo nome do alvo) para um item separado. Sem isso, **Criar mod** substitui o arquivo da própria roupa.

Retarget inteligente híbrido move cada linha de skin para ossos que o esqueleto-alvo possui, até 6 por vértice (4 no tecido), e não adiciona ossos à roupa.

> [!NOTE]
> Um osso que o corpo não tem recusa a build, a menos que você desmarque a verificação; os slots sem uso são então nomeados e não testados.

**Copiar a oscilação do corpo e mudar o que a roupa oculta**

1. **Transferir a oscilação do corpo para a roupa**, em **Transferir oscilação do corpo (experimental)** no **Criar mod**, aumenta a oscilação da roupa em direção à do corpo onde ela fica sobre a pele e nunca a reduz. Intensidade, **Distância máxima da superfície** e Região definem até onde. **Restaurar oscilação original** desfaz isso.
1. **Usar outra tag de encolhimento do jogo para esta roupa**, em **Ocultação do corpo (tag de encolhimento, experimental)**, nomeia as camadas que a tag escolhida oculta. **Regra personalizada (avançado)** inclui o partshrinkdesc.xml compartilhado e pode entrar em conflito com outros mods; não pode ser combinada com Manter camadas por baixo.

**Reajustar várias roupas**

1. **Opções de adaptação e criação (experimental)** na aba **Ajuste** contém a **Fila de lotes**. Clique em **Adicionar roupa…** para cada PAC de roupa.
1. **Agrupar em um único pacote do DMM** reúne as roupas aprovadas. Clique em **Iniciar lote** para ajustar cada uma com a adaptação, a transferência de oscilação e a ocultação do corpo guardadas; **Cancelar lote** o interrompe.

- Aprovado: nenhum ponto amostrado fica atrás da pele e não há aviso de skin.
- Aprovado com avisos: notas de skin ou uma folga abaixo da distância solicitada.
- Precisa de retoque manual: a verificação não estava disponível ou um ponto ficou mais de 2 mm atrás da pele. **Mostrar em Explorar arquivos** o seleciona.
- Falhou: não foi possível ajustar ou criar a roupa. As outras continuam.

> [!WARNING]
> - **Experimental:** as adaptações, a transferência de oscilação, a ocultação do corpo e os resultados do lote são verificados em arquivos de teste e lendo os arquivos do jogo, não no jogo.
> - O skinning de uma roupa adaptada, a oscilação em movimento, o que uma tag de encolhimento oculta e o ajuste em um corpo do DMM são desconhecidos.
> - Aprovado é uma verificação por amostragem, não um teste de colisão.
> - Um conjunto vestido aceita Carregar corpo e a adaptação, mas não Opções de adaptação e criação.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)

[↑ Conteúdo](#contents)

---

<a id="guide-blender-bridge"></a>

## Blender Bridge

<a id="blender_bridge"></a>

- **Blender Bridge** (Editor de malha, menu Blender) vincula a malha aberta ao Blender com o **CDMW Bridge** add-on incluído.
- Você edita no Blender e envia o resultado de volta, e o CDMW o verifica antes de tocar na malha.
- O Blender nunca grava arquivos do jogo.

**Editar uma malha no Blender**

1. Clique uma vez em **Escolher blender.exe...** na etapa Modelo de Criar novo item. O bridge usa esse Blender salvo.
1. Abra o menu Blender na barra superior e clique em **Instalar / atualizar o Bridge no Blender**. Isso instala a extensão no seu Blender e não altera mais nada nele.
1. Clique em **Editar no Blender**. O CDMW inicia o Blender ou envia a malha ao Blender já vinculado.
1. No Blender, abra a aba CDMW na barra lateral. Os problemas aparecem sozinhos abaixo da peça escolhida, cada um com botões que o corrigem em uma única etapa de Desfazer.
1. Clique em Enviar ao CDMW.
1. De volta ao CDMW, clique em **Revisar o retorno do Blender**. Ele lista os vértices movidos, as normais, o UV0 e os pesos de cada parte, além de eventuais avisos.
1. Clique em **Aplicar** para edições compatíveis, inclusive alterações de topologia. Use **Importar substituição** para associar as peças manualmente. Uma única ação de Desfazer restaura a malha e as texturas juntas. **Descartar** a descarta. Se a malha mudar ou o Blender enviar outra versão, revise a versão pendente novamente antes de aplicar as alterações ou importar uma substituição.

Se os dois lados mudaram, escolha **Aplicar a versão do Blender** ou **Atualizar o Blender em vez disso**.

**Aplicação rápida, conjuntos e texturas**

- No Blender, defina Limite de texturas no botão de engrenagem ou escolha Redimensionar texturas... em Texturas, no modo Objeto. Tamanho original restaura as imagens importadas. Imagens editadas serão ignoradas.
- Marque **Aplicação rápida (edições limpas)** para pular a revisão em edições limpas de mesma topologia. Um conflito, uma forma alterada, um **Ajuste** ativo, um grande movimento de tecido, texturas devolvidas, uma textura de pré-visualização assada modificada ou um Ajuste de arquivo ainda abrem a revisão.
- Um conjunto vestido abre como um único pacote, e apenas as peças que você alterou são aplicadas.
- O menu de poses em **Rig e pesos** no Blender mostra Parado, Braços erguidos, Agachado, Passada e Golpe de arma. Algumas vêm de clipes do jogo e outras são giros integrados. Enviar sempre usa Repouso.
- No Blender, marque Enviar texturas alteradas em Texturas antes de clicar em Enviar ao CDMW. O CDMW sincroniza cada textura com o DDS correspondente da malha, mesmo que o arquivo esteja fechado. Ele converte a metalicidade e a rugosidade do glTF para mapas ORM, ARM, RMA e MRA. As edições do Editor de texturas na malha vinculada são enviadas ao Blender. Confira o documento, a peça e o canal antes de aplicar as alterações.
- Uma chave de forma ou um modificador não chegaria ao CDMW sozinho. Consolidar ou **Aplicar** o torna parte da malha; **Descartar** ou Remover o elimina.

**Começar no Blender**

- Com o CDMW aberto, ou iniciado pelo painel, clique em Adicionar do jogo... A janela continua aberta enquanto você procura malhas, personagens, animações e rigs, marca vários e os adiciona. Arquivo > **Importar** oferece o mesmo, e o botão de pasta abre seus próprios arquivos .pac, .pam, .pamlod, .paa e .cdmw.
- Trajes completos lista conjuntos de armadura e itens vestidos avulsos pelo nome no jogo. Um traje chega peça por peça em um rig compartilhado. Itens que os arquivos do jogo não relacionam com clareza aparecem sozinhos.
- Kliff, Damiane e Oongka carregam o corpo e o rig desse personagem para trabalhar. As peças do mesmo personagem compartilham um rig; você pode desativar isso ao adicioná-las.
- Nesta cena lista todas as peças. Enviar ao CDMW, **Criar mod**... e Arquivo de jogo... usam a escolhida. Ao adicionar uma peça que já está lá, escolha manter a sua, substituí-la ou adicionar uma segunda cópia.
- Comparar e ajustar mostra o original sobre a sua edição, volta a ele e marca onde o corpo atravessa a roupa: em vermelho onde a sua edição causa isso, em amarelo onde as peças do jogo também fazem. Verificar todas as poses de teste conta os pontos em cada pose.
- **Rig e pesos** copia pesos de uma malha que você escolhe ou do corpo, e traz Vincular automaticamente, Limpar (6 ossos, 4 em tecido) e espelhamento.
- O CDMW abre o Editor de malha, Criar novo item ou Movimento e combate > Editor de clipes para o que você envia. Quando o CDMW está fechado, o add-on pode iniciá-lo em segundo plano, sem janela.
- Exportar malhas diretamente do Navegador de arquivos ou do Editor de malha (GLB, FBX e OBJ) anexa texturas de visualização Ver2 em camadas e mapas XML alternativos, e as exportações GLB (assim como carregamentos de arquivo, personagem e arquivos locais pelo **Blender Bridge** mesmo com Texturas desmarcado) incorporam a procedência do material do jogo somente leitura.
- Para fazer kitbashing de armaduras combinando vários itens obtidos pelo CDMW no Blender (incluindo carregamentos entre vínculos, partes excluídas, duplicatas Shift+D ou ossos externos do esqueleto do jogo na Substituição), mova, atribua parentesco, transfira pesos ou una partes doadoras à malha de destino: o **Blender Bridge** preserva a procedência de material do jogo entre exportações, ignora texturas de visualização assadas não modificadas no retorno, exibe avisos de visualização repintada antes de **Aplicar** e permite que **Importar substituição** transplante shaders .pac_xml doadores e fiação de tingimento por meio de Materiais Existentes do Jogo. Não testado no jogo.
- As ações diretas **Criar mod**... e Arquivo de jogo... em sessões iniciadas no Blender gravam pastas de mod limpas ou arquivos .pac/.pam/.pamlod/.paa pelo exportador do CDMW sem alterar os arquivos .paz/.pamt do jogo, e **Criar mod**... transplanta automaticamente shaders .pac_xml doadores 1:1 sem ambiguidade quando possível ou avisa para concluir via Enviar ao CDMW. Sessões de **Editar no Blender** são concluídas no Editor de malha via Enviar ao CDMW.

**Pano**

- Uma edição de mesma topologia mantém o vínculo de tecido de uma parte, e essa parte guarda no máximo 4 pesos por vértice.
- Após mudanças na topologia, o CDMW transfere os vínculos da superfície original de cada LOD.
- Se a transferência não for segura, a operação para antes de alterar a malha.

- Enquanto um Ajuste de arquivo está aberto, **Editar no Blender** fica desativado: conclua primeiro o ajuste e depois edite o resultado no Blender.
- Conjuntos vestidos não são bloqueados.

> [!WARNING]
> As conexões de IA (experimental) podem ler o vínculo e enviar os mesmos comandos.

- Também podem ler a cena no Blender, adicionar peças e trajes, verificar o ajuste e voltar ao original.
- Cada alteração pede confirmação antes.

> [!NOTE]
> Elas não conseguem instalar o add-on.

> [!WARNING]
> - **Experimental:** O Blender 5.1.1 e o 5.3.1 são as versões comprovadas.
> - As verificações rodaram nos arquivos de teste do próprio CDMW, uma delas em uma janela visível, e o add-on diz "versão não testada" para qualquer outro Blender.
> - A preservação do tecido, as poses de teste e a ida e volta de texturas foram verificadas offline e no Blender, não no jogo.
> - Onde o corpo atravessa a roupa é medido nos pontos do corpo, então uma pequena falha entre eles pode ficar escondida.
> - A oscilação não foi testada.
> - Teste todo mod no jogo.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/blender_bridge/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/blender_addon/README.md)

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

1. Explorar arquivos e a prévia de substituição de texturas mostram DDS compatíveis na GPU.
1. Escolha RGB, R, G, B ou A, um nível mip e a reconstrução opcional do Z das normais; use Ajustar, 100%, zoom e deslocamento.

- Canais com sinal vão do preto em -1 ao branco em +1.

> [!NOTE]
> Entradas incompatíveis usam prévias de imagem.

- A tela de edição não muda.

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

- **Opacidade** limita a cobertura de um único traço, inclusive na sobreposição das marcas do pincel.
- **Fluxo** define quanto cada marca de pincel acrescenta.
- Pressionar menos a caneta dá um traço mais leve.

Quando o Editor de texturas independente e o do Editor de malha estão abertos, os atalhos de teclado e o menu **Ações** operam no editor que você está usando.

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
- **Perfil do planejador**: substituição opcional do perfil de processamento que altera as suposições do planejador, como compactação preferencial, espaço de cores e comportamento de preservação. Consulte [Perfis do planejador](#workflow_planner_profiles).
- **Espaço de cores**: substituição opcional de espaço de cores em nível de regra.
- **Política Alfa**: substituição opcional de manipulação alfa em nível de regra.
- **Caminho do planejador**: substituição de caminho opcional que informa ao planejador qual rota intermediária preferir. Consulte [Caminhos do planejador](#workflow_planner_paths).

#### Notas de autoria

- Coloque regras de família amplas perto da parte superior e correções únicas de caminho exato perto da parte inferior.
- Use o [Arquivos correspondentes](#workflow_matched_files) única quando você deseja transformar linhas selecionadas em regras de atribuição de caminho exato rapidamente.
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

O Gerenciamento de mods tem quatro abas: **Pacotes de itens** envia pacotes de itens do CDMW ao DMM, **Montado no DMM** inspeciona o que o DMM monta atualmente para o jogo, e **Inspetor de conflitos** e **Saúde do patch** verifica todo o loadout (veja [Projetos e conflitos](#projects_conflicts)).

#### Pacotes de itens

- O DMM (Definitive Mod Manager) carrega os itens do CDMW no jogo.
- Pacotes de itens mantém uma lista de pacotes .cdmw e os envia ao DMM como um único mod.

1. Em Pacotes de itens, escolha Adicionar pacotes de itens e selecione os arquivos .cdmw.
1. Selecione os pacotes a enviar, ou não selecione nenhum para enviar todos, e escolha **Enviar para o DMM**. Na primeira vez, escolha a pasta do DMM, a que contém o DMM.exe, se o CDMW não a encontrar.
1. No DMM, ative o mod chamado CDMW items, clique em Mount e inicie o jogo pelo DMM.

- Pacotes salvos antes da introdução da extensão .cdmw terminam em .cditem.
- Eles continuam carregando e não precisam de conversão.

- Enviar de novo substitui o CDMW items.

1. Mantenha todos os seus itens do CDMW nesse único mod: um mod do DMM contém tabelas completas de itens e lojas, então dois mods desse tipo substituem os itens um do outro.

- Cada item mantém seu ID de um envio para o outro, para que os jogos salvos encontrem seus itens novamente.
- O CDMW registra os IDs na própria pasta, separadamente para cada pasta do jogo, e não grava nada na pasta do jogo.

**Enviar para o DMM** leva os IDs dos itens da pasta antiga `.cdmw` do diretório do jogo no próximo envio e mantém o registro antigo intacto.

Após uma atualização do jogo, envie os itens de novo.

> [!NOTE]
> Um pacote recusado por uma dependência de jogo incompatível precisa ser atualizado primeiro em Criar novo item.

Um mod do DMM que substitua as tabelas de itens ou de lojas pode ocultar os itens do CDMW.

#### Montado no DMM (experimental)

> [!NOTE]
> **Montado no DMM** lê a lista de montagem do DMM e verifica em modo somente leitura os mods habilitados no DMM para mostrar quais mods substituem ou adicionam cada arquivo e onde vários mods habilitados tocam o mesmo caminho.

- Escolha um mod à esquerda para ver seus arquivos ativos e os sobrescritos por um mod de maior prioridade, ou permaneça em Todos os mods montados para ver uma linha ativa por caminho.
- Sobreposições usam texto de status âmbar e uma barra inferior de detalhes mostrando o mod ativo vencedor e os sobrescritos; arquivos mesclados pelo DMM permanecem marcados como mesclados.
- Banners de aviso alertam quando a montagem do DMM está desatualizada ou dessincronizada com os mods habilitados.
- Abra com segurança malhas e texturas DDS montadas ou sobrescritas nos editores, filtre Explorar arquivos, abra a pasta de um mod ou escolha Copiar relatório de sobreposições.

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
- O CDMW exporta mods para o DMM. Para desfazer mudanças de uma versão anterior do CDMW, use **Restaurar backup...** ou **Remover o que um CDMW anterior instalou...** em Explorar arquivos.

Prática recomendada: crie uma pasta de revisão, inspecione no Compare ou em um visualizador externo e, em seguida, copie ou aponte seu gerenciador de mods para a pasta final pronta para mod.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Conteúdo](#contents)

---

<a id="guide-projects-and-conflicts"></a>

## Projetos e conflitos

<a id="projects_conflicts"></a>

- **Rascunhos e mods** (Criação) reúne espaços de trabalho de projetos e **Gerenciamento de mods** (Utilitários) tem as abas **Inspetor de conflitos** e **Saúde do patch**.
- Um projeto (.cdmwproj) reúne edições de várias ferramentas e as cria como um único mod do DMM.
- Os arquivos do jogo e as configurações do DMM são apenas lidos.

**Criar um projeto**

1. Em **Espaço de trabalho do projeto (.cdmwproj, experimental)**, clique em Novo... e escolha uma pasta vazia. Para voltar a um projeto depois, escolha-o na caixa de projetos.
1. Clique em **Adicionar receita...** ou **Adicionar pasta de mod...** para trazer arquivos. Selecione rascunhos, mods criados ou pacotes de itens na lista e clique em **Vincular trabalho selecionado** (eles ficam onde estão) ou **Adotar trabalho selecionado** (os arquivos são copiados para o projeto).
1. **Adicionar ao projeto ativo (.cdmwproj, experimental)**, em Mixer de buses e Substituição em lote, adiciona as edições deles como um componente. O projeto ativo é o último que você abriu aqui; adicionar novamente com o mesmo nome o substitui.
1. Desmarque um componente na coluna Incluído para deixá-lo de fora, mova-o com Anterior ou Posterior e guarde um conjunto com **Salvar predefinição...**
1. Clique em **Verificar build**. Nada é gravado. Tabelas e arquivos de strings que dois componentes alteram são mesclados registro a registro; qualquer outro arquivo que eles gravem de forma diferente bloqueia a build até você desmarcar um deles ou selecionar o conflito na tabela Vencedores de prioridade e clicar em Escolher vencedor de prioridade... (Limpar vencedor remove a escolha).
1. Clique em **Criar mod unificado...** e escolha uma pasta, ou marque antes **Enviar para o DMM**. Ative o mod no DMM e monte-o. **Exportar .cdmwproj.zip...** compartilha o projeto sem arquivos do jogo nem caminhos do seu PC; **Importar .cdmwproj.zip...** lê um. Salve o resultado em uma pasta separada do projeto e dos arquivos de origem.

**Ver quem vence em cada arquivo**

1. Abra Gerenciamento de mods > **Inspetor de conflitos** e clique em **Verificar loadout**.
1. Cada linha é um arquivo que dois ou mais mods gravam: Arquivo do jogo, Resultado do conflito (Sobreposto, Cópias idênticas, Mesclado pelo DMM, Erro em arquivo irmão), Mod que fornece e Decidido por. Manifesto do DMM significa que a montagem nomeia o vencedor; Previsto pela ordem do DMM significa que o mod posterior vence.
1. Marque **Incluir mods desativados** ou Verificação profunda total para mais resultados. Selecione uma linha para detalhes; Abrir leva um item para Combinar, Editor de malhas ou mesclagem de receitas de tabela em um novo mod.
1. Clique em **Simulação no Inspetor de conflitos** em **Rascunhos e mods** para adicionar o mod planejado de um projeto como o último mod antes de ele ser enviado. **Copiar etapas do DMM** lista o que mudar no DMM; **Exportar relatório...** salva um relatório com seus caminhos substituídos.

**Verificar os mods em relação à build do jogo**

1. Abra Gerenciamento de mods > **Saúde do patch** e clique em **Auditar loadout**. Cada projeto e mod do DMM recebe um nível: Íntegro verificado, Rebaseável automaticamente, Desatualizado / revisão necessária, Incompatível ou Terceiros não verificados.
1. Um mod que o CDMW não criou é sempre Terceiros não verificados. Ele mostra notas rotuladas como heurísticas, não pode ser marcado e nunca é alterado.
1. Marque as entradas criadas pelo CDMW com a classificação “Rebaseável automaticamente” e clique em “**Visualizar rebase**”. Revise as alterações e remoções antes de clicar em “**Aplicar rebase**”. Visualize o rebase novamente se o jogo, o projeto ou o mod tiver mudado. Crie os projetos com pacotes de itens pendentes de integração em “**Rascunhos e mods**”.

> [!WARNING]
> - **Experimental:** os projetos, o **Inspetor de conflitos** e a **Saúde do patch** só foram verificados offline, em arquivos de teste e em pastas do DMM inventadas.
> - Não foram testados: se o DMM monta um mod unificado, se o jogo lê as tabelas soltas e os outros arquivos que ele contém, qual mod vence no jogo em execução (o vencedor é lido dos arquivos do DMM ou previsto pela ordem dele) e o que uma atualização real do jogo faz a um mod.
> - Apps de IA podem ler os três por meio de ferramentas experimentais que não alteram nada.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/saved_work/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/tools/README.md)

[↑ Conteúdo](#contents)

---

<a id="guide-independent-item-packages"></a>

## Itens independentes

1. Use nome e descrição visíveis para o que o jogador verá.

- Identificadores técnicos automáticos evitam colisões conhecidas; Manuais é uma opção avançada.
- Mudar o nome da pasta do mod altera os metadados do pacote, não a identidade do item.
- Atualizar um pacote independente existente exige preservar explicitamente a identidade do pacote selecionado.

- Depois de marcar “**Adicionar a um mod existente**”, selecione a pasta do mod específico.
- O CDMW memoriza a pasta principal de saída separadamente.

1. Confira os itens e arquivos incluídos antes de exportar.

- Confirme separadamente a substituição do arquivo ZIP existente.

- Pacote de item · .cdmw grava um pacote portátil que mantém a identidade do item.

1. Adicione-o na página Mods do Gerenciamento de mods e escolha **Enviar para o DMM**; o DMM o carrega no jogo.

#### Referências

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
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
- A exportação cria um mod para o idioma editado. Escolha um novo nome se já houver uma pasta com esse nome. Se o CDMW reconhecer uma tradução anterior para o mesmo idioma, você poderá confirmar a substituição e manter a pasta anterior como backup.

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

- **Configurações / Geral > Exportar perfil...** gravam a configuração do fluxo de trabalho e um instantâneo completo das configurações.
- Os perfis atuais incluem caminhos, regras/perfis de fluxo de trabalho, metadados de pacote mod, controles atuais do Navegador de arquivos, aparência, idioma, restauração de inicialização, desempenho, cache de arquivo/preferências de indexação, controles gráficos de visualização 3D, opções do Substituto de Textura, preferências de pincel/ferramenta do Editor de Textura, avisos de segurança e geometria de janela salva.

- Um perfil de aplicativo é um instantâneo de todo o aplicativo, não um perfil separado por guia. Inclui preferências por ferramenta e layout de janela separada dentro desse arquivo de perfil.
- **Importar perfil** restaura a configuração do fluxo de trabalho primeiro e, em seguida, recarrega as configurações salvas do aplicativo nos controles ativos **Configurações**, Substituto de Textura e Editor de Textura.
- A importação rejeita um arquivo que não contém campos de configuração nem um instantâneo de configurações, em vez de aceitá-lo e redefinindo silenciosamente sua configuração para os padrões. Um perfil cujo instantâneo de configurações está vazio deixa as configurações armazenadas intactas em vez de apagá-las.
- Os perfis não salvam arquivos abertos, documentos ativos ou sessões de projeto por guia.
- **Exportar diagnóstico** inclui a mesma carga útil do perfil mais logs, resumos de cache, análise de cadeia, contexto de falha quando disponível, um resumo de problema pronto para colar, README, licença e avisos de terceiros. Os relatórios permanecem locais até você exportá-los e compartilhá-los.

As **Configurações** têm estas páginas na lista à esquerda: **Configuração inicial**, **Geral**, **Caminhos**, **Desempenho**, **Aparência**, **Atalhos**, e **Conexões de IA**.

- **Configurações / Preparação** reúne a inicialização do espaço de trabalho, a detecção de ferramentas externas e o status dos auxiliares de criação de recursos.
- **Configurações / Geral** reúne o carregamento automático de arquivos, a preferência de cache, a restauração da última aba, as confirmações de limpeza, o contexto de diagnóstico, os registros detalhados do Navegador de arquivos e a importação ou exportação direta de perfis. Os filtros de arquivo começam sem restrições após a inicialização.
- **Configurações / Caminhos** reúne as pastas raiz dos fluxos de trabalho, os locais dos arquivos, as pastas raiz do jogo ou dos pacotes, as pastas de extração e a opção Mods montados no DMM (experimental).
- **Configurações / Desempenho** controla predefinições de carga de trabalho, lote de lista de arquivos/uso de auxiliar nativo, indexação opcional de arquivos relacionados ao DDS, caches de visualização e cache de pacote de visualização.
- **Configurações / Aparência** controla o tema compartilhado, a memória do tamanho dos painéis, os 13 idiomas integrados do aplicativo mais os arquivos de idioma personalizados importados, as fontes, a densidade, as cores do registro, as cores da pré-visualização e os padrões de gráficos 3D. As fontes da interface, das listas e do registro aceitam de 6 a 16 pt. **Configurações de visualização...** abre a janela completa existente de configurações de visualização e reutiliza os mesmos controles ativos e valores salvos.
- **Configurações / Atalhos** lista as teclas de todos os comandos de todas as ferramentas, incluindo o Editor de malha e o Editor de texturas, em uma tabela com o comando, suas teclas, onde funciona e com o que conflita. Agrupe por área, ordene por qualquer coluna, pesquise ou mostre só os conflitos ou as teclas alteradas. Clique duas vezes em uma tecla e pressione a nova para alterá-la ali mesmo; Alterar... também define uma segunda tecla. **Redefinir** para o padrão restaura um comando e Restaurar todos os padrões restaura todos. Os atalhos definidos nas janelas do Editor de malha ou do Editor de texturas também aparecem aqui.
- **Configurações / Conexões de IA** permite que aplicativos de IA neste computador, como Claude Code, Claude Desktop e Codex CLI, usem as ferramentas do CDMW enquanto o CDMW está aberto. É experimental e fica desligado por padrão. [Conexões de IA (MCP)](#ai_connections) explica o que funciona, como conectar um aplicativo de IA e o que ele pode fazer sem perguntar.

- A exportação de idioma grava um arquivo JSON com chaves em inglês e valores traduzidos.

1. Mantenha as chaves inalteradas, edite apenas os valores e importe o arquivo em **Configurações**/Aparência.

<a id="window_layout"></a>

### Janela e layout

- O CDMW usa o Espaço de trabalho compacto.
- O Espaço de trabalho clássico foi descontinuado; uma escolha Clássico salva abre o Espaço de trabalho compacto.

No layout “Compacto”, selecione Discord acima de “Ajuda” na barra lateral para abrir o convite da comunidade no navegador padrão.

<a id="settings_files"></a>

### Configurações, arquivos e dependências

O aplicativo armazena suas configurações locais e cache de arquivo ao lado do executável ou da fonte local. checkout.

- O executável portátil para Windows se chama CDMW.exe.
- Confira a versão em Sobre ou nas propriedades do arquivo no Windows; o arquivo de configurações continua se chamando CrimsonDesertModWorkbench.cfg.

- Use uma pasta do CDMW com permissão de gravação.
- Os arquivos temporários ficam em `workspace/temp` dentro dela.
- Sobras de falhas são removidas após um dia.
- O caminho do Blender, a pasta de rigs e as opções de prévia de Criar novo item são copiados uma vez do registro do Windows para o arquivo de configurações.

- **Arquivo de configuração**: `CrimsonDesertModWorkbench.cfg`
- **Cache de arquivo**: `workspace/cache`
- **README**: `README.md`
- **Licença**: `LICENSE`
- **Avisos de terceiros**: `THIRD_PARTY_NOTICES.md`

#### Requisitos externos

- O cd-texture-dx.exe incluído é necessário para converter DDS em PNG, comparar prévias, reconstruir DDS e usar a prévia de imagem alternativa. Prévias GPU compatíveis leem DDS diretamente.
- **Real-ESRGAN NCNN** e **chaiNNer** são back-ends opcionais.
- O CDMW usa a sua instalação do **OpenImageIO** para formatos que precisam dele, como EXR, PTX/Ptex e PSD em camadas. Se estiver ausente, a mensagem do arquivo explica como configurá-lo.

#### Referências

- [Projeto Microsoft DirectXTex](https://github.com/microsoft/DirectXTex)
- [página de download do chaiNNer](https://chainner.app/download/)
- [Real-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Desempacotador do Deserto Carmesim](https://www.nexusmods.com/crimsondesert/mods/62)

[↑ Conteúdo](#contents)

---

<a id="guide-ai-connections"></a>

## Conexões de IA (MCP)

<a id="ai_connections"></a>

- As conexões de IA permitem que um aplicativo de IA neste computador use o CDMW por meio do MCP (Model Context Protocol), a forma comum de os aplicativos de IA chamarem as ferramentas de outro programa.
- O aplicativo de IA pode pesquisar os arquivos do jogo, ler arquivos e trabalhar nas ferramentas do CDMW com valores numéricos, como você faria à mão, e o CDMW pergunta a você antes de qualquer mudança.
- As conexões de IA chegaram na 0.12.0-alpha.6.

> [!WARNING]
> Elas são experimentais e ficam desligadas por padrão.

> [!WARNING]
> - **Experimental:** um aplicativo de IA é um ajudante que você supervisiona, não um criador de mods.
> - Ele vê o CDMW uma etapa por vez pelos controles e valores, então pode interpretar mal uma página ou um modelo e escolher a parte ou o valor errado, e não consegue saber se um mod está com a aparência certa ou funciona no jogo.
> - Acompanhe o que ele faz, revise cada alteração antes de compilar e teste o resultado no jogo.

- Tudo o que uma ferramenta retorna, como conteúdo de arquivos, nomes e imagens das janelas do CDMW, vai para o aplicativo de IA e de lá para o serviço de IA que ele usa.
- O próprio CDMW não se conecta a nenhum serviço de IA.

### O que funciona

| Parte do CDMW | O que um aplicativo de IA pode fazer | Ferramentas |
| --- | --- | --- |
| Leitura e pesquisa | Pesquisar os arquivos, itens, personagens, NPCs, texto de arquivos, a Biblioteca de modelos e **Rascunhos e mods**. Perguntar o que um arquivo é, ler os bytes ou o conteúdo interpretado, ao que ele se refere e o que o usa. Ler linhas de tabelas do jogo e textos do jogo. | `search_*`, `files_describe`, `files_parse`, `files_references`, `tables_row`, `strings_get` |
| Qualquer página | Ver o que o CDMW mostra, listar os controles de uma página ou caixa de diálogo, pressionar, preencher, marcar ou escolher qualquer controle, abrir menus de clique direito e suspensos, rodar qualquer comando pelo id e tirar imagens de janelas e vistas 3D. | `app_state`, `app_ui`, `app_ui_act`, `commands_list`, `app_run_command`, `app_screenshot`, `view_capture` |
| Editor de malha | Selecionar por números, mover, girar e escalar, encontrar regiões do corpo pelos ossos e esculpi-las com os pincéis, mudar a topologia, ler e editar valores de vértices, pesos (definir, pincel, suavizar, podar, espelhar, transferir e um teste de pose somente de visualização), morphs, ajuste, tecido e camadas, iniciar as Ferramentas de cabelo e usar o painel e a visualização de movimento dela, desenhar ou importar tatuagens, posicioná-las em um corpo ou rosto, vê-las de perto e criar o mod delas, selecionar, ocultar e isolar ilhas de malha, abrir um arquivo ou uma peça de um conjunto, fechar e alternar documentos, saltar pelo histórico, ativar e desativar as sobreposições da vista, definir a câmera e a vista, concluir, exportar e criar o mod. | `mesh_*` |
| Texturas | Traços, ajustes, camadas, seleções e preenchimentos no Editor de texturas, seleções a partir das faces selecionadas no Editor de malha e as faces sob um pixel, leitura e gravação de pixels por região, mapas gerados e Texturas > Substituir, Recolorir e Aumentar resolução. | `textures_*` |
| Criar novo item | Os campos de cada etapa, o modelo e seu posicionamento, efeitos e vantagens, a guia Palco, tinturas de teste, predefinições de acabamento, as guias da Etapa 4, curvas e complementos .cdpatch, os editores avançados, o plano, Criar, **Enviar para o DMM** e rascunhos. | `new_item_*` |
| Movimento e combate | Soquetes, chaves e clipes, restrições, configurações do rig, reprodução e Salvar mod; velocidades de movimento, valores de prefabs e tabelas de velocidade com seus mods; os gráficos de combate, as faixas da linha do tempo e as edições de um movimento. | `placement_*`, `speed_*`, `combat_*` |
| Editores de Explorar arquivos | Extrair e exportar, tabelas do jogo, decalques com skinning, bancos de som, action charts, física HKX, Adicionar ossos e o Inspetor de prefabs. | `files_*`, `tables_*` |
| Todo o resto | **Rascunhos e mods**, Gerenciamento de mods, **Editar** traduções, Biblioteca de modelos, Ícones de item, Pesquisa, configurações e atalhos, o que o DMM montou, Diagnóstico e Ajuda. | `saved_*`, `mods_*`, `translation_*`, `models_*`, `item_icons_*`, `research_*`, `app_settings_set`, `app_dmm_mounted_mods`, `app_diagnostics`, `app_manual` |
| Desfazer uma vez inteira | Encerrar a vez do aplicativo de IA e depois desfazer ou refazer de uma só vez todas as etapas de editor dessa vez, com o Desfazer e o Refazer dos próprios editores. A resposta lista o que o Desfazer não consegue reverter, como exportações e arquivos excluídos. | `app_turn_end`, `app_undo`, `app_redo` |

- O aplicativo de IA lista cada ferramenta com sua descrição, mais de 200 no total.
- Cada edição segue o mesmo caminho do botão dela, então todas as regras da página continuam valendo, a edição aparece na ferramenta na hora e conta como uma etapa de Desfazer.

### O que é experimental ou limitado

- Testado com o jogo instalado na 0.12.0-alpha.6: um aplicativo de IA abriu uma malha no Editor de malha, editou com valores numéricos, desfez e refez as edições, concluiu e criou um mod com ela; o Editor de texturas e o Criar novo item foram testados do mesmo jeito. As outras ferramentas só são cobertas pelos testes do CDMW.
- Alguns botões de editor ainda não têm ferramenta própria, como trocar a colisão no Editor de física HKX ou adicionar sons a um contêiner aleatório. Um aplicativo de IA chega até eles pelas ferramentas genéricas, um controle de cada vez.
- Os pincéis das Ferramentas de cabelo precisam de uma mão no ponteiro e não têm ferramenta; um aplicativo de IA usa as ferramentas de seleção, movimento e valores numéricos no lugar deles. Os pincéis de escultura do Editor de malha têm uma ferramenta própria, que traça uma pincelada na vista.
- Os painéis próprios do Editor de malha são desenhados pelo programa auxiliar dele, por isso a lista de controles não os inclui; as ferramentas de estado e de comandos do Editor de malha cobrem esses painéis.
- Carregar corpo e Carregar armadura do reajuste e as entradas de colisão do tecido a partir dos arquivos do jogo usam o arquivo que o aplicativo de IA indica, então nenhum seletor é aberto; sem arquivo, a ferramenta recusa.
- Um aplicativo de IA por vez: um segundo é recusado até o primeiro fechar a conexão.
- Só Windows. O CDMW precisa já estar aberto; o aplicativo de IA nunca o inicia.
- Trabalhos longos, como uma compilação ou um aumento de resolução, viram uma tarefa que o aplicativo de IA acompanha até terminar.

### O que nenhuma ferramenta faz

- Nenhuma ferramenta grava na pasta do jogo, numa pasta de DLC do jogo ou em outra instalação do Crimson Desert. Cada caminho de saída é verificado antes: ele precisa ser absoluto, a pasta precisa existir e uma saída nunca substitui um arquivo ou pasta existente.
- Nenhuma ferramenta altera **Configurações** > Conexões de IA, as aprovações, o acesso total ou a pasta do jogo, importa um perfil ou roda Restaurar backup... ou Remover o que um CDMW anterior instalou....
- Nenhuma ferramenta ativa mods ou muda a ordem de carregamento deles no DMM. Esses controles são do DMM.
- Nenhuma ferramenta responde à própria pergunta de aprovação.

### Conectar um aplicativo de IA

1. Abra o CDMW e escolha **Configurações** > Conexões de IA.
1. Ligue Permitir conexões de IA. A linha de status diz que o CDMW está esperando um aplicativo de IA se conectar.
1. Copie a linha do seu aplicativo de IA na caixa abaixo das aprovações. Ela já contém o caminho do seu CDMW.
1. Adicione a linha ao aplicativo de IA, como mostram os exemplos abaixo, e depois reinicie o aplicativo de IA.
1. Pergunte ao aplicativo de IA o que o CDMW mostra agora. A linha de status do CDMW passa a dizer que um aplicativo de IA está conectado.

- Copie a sua própria linha em **Configurações**, porque o caminho muda em cada computador.
- Nos exemplos abaixo, a pasta que contém o CDMW.exe aparece assim: `<CDMW folder>`

- **Claude Code**: `claude mcp add --scope user cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Codex CLI**: `codex mcp add cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Claude Desktop**: `claude_desktop_config.json`
- `{"mcpServers": {"cdmw": {"command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}}`
- **Outros aplicativos MCP**: `{"cdmw": {"type": "stdio", "command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}`

- A linha do Claude Code adiciona o CDMW em todas as pastas em que o Claude Code inicia.
- Um caminho com espaços aparece entre aspas na linha que o CDMW mostra.
- O CDMW rodando a partir do código-fonte inicia o interpretador Python com cdmw_app.py e a mesma opção.
- Se você mover a pasta do CDMW, copie a nova linha para o aplicativo de IA de novo.

### Exemplos de pedidos

| Você pede | O que acontece | Ferramentas |
| --- | --- | --- |
| Encontre as malhas de cabelo do Kliff e extraia para uma pasta que eu indicar. | O aplicativo de IA pesquisa os arquivos, mostra os caminhos e pergunta quais você quer, seleciona-os em Explorar arquivos e os extrai. O CDMW pergunta a você antes de gravar os arquivos. | `search_archive`, `view_open`, `files_browser_export` |
| Deixe a parte selecionada do modelo aberto 10% maior e depois me mostre. | O aplicativo de IA lê o modelo aberto, escala a parte, encerra a vez e tira uma imagem da vista. O CDMW pergunta a você antes da edição, e um único Desfazer da vez reverte tudo. | `mesh_state`, `mesh_transform`, `app_turn_end`, `view_capture` |
| Comece uma nova espada de uma mão a partir de uma espada do jogo e chame-a de Lâmina de Cinzas. | O aplicativo de IA escolhe um modelo base, preenche o rascunho, pergunta a você o que teria de adivinhar e mostra os avisos do plano. Criar e instalar o mod fica por sua conta. | `new_item_state`, `new_item_search`, `new_item_pick`, `new_item_set`, `new_item_plan` |
| Desenhe uma tatuagem de corvo para o antebraço esquerdo de Kliff ou use a foto no caminho que eu informar. | O aplicativo de IA abre o corpo de Kliff com a ferramenta Tatuagens, desenha a arte ou extrai a tinta da sua foto, coloca no antebraço e confere em imagens aproximadas. Você pode continuar à mão. É você quem escolhe qual tatuagem do jogo o mod substitui. | `mesh_tattoo_open`, `mesh_tattoo_draw`, `mesh_tattoo_import`, `mesh_tattoo`, `mesh_tattoo_view` |
| O que você alterou nesta sessão? | O aplicativo de IA lê as chamadas de IA recentes e lista cada chamada que editou, gravou ou excluiu algo, se você aprovou e o que o Desfazer consegue reverter. | `cdmw://calls/recent`, `app_undo` |
| Qual tópico da Ajuda explica a saída exata? | O aplicativo de IA pesquisa a Ajuda do CDMW e responde com o tópico e o endereço dele na Wiki. | `app_manual` |

### Prompts guiados e recursos

- Os aplicativos de IA que oferecem prompts MCP mostram cinco pontos de partida do CDMW.
- Cada um lembra o aplicativo de IA de que ele é um ajudante que você supervisiona.

| Prompt | O que inicia |
| --- | --- |
| `find_and_extract` | Encontrar arquivos nos arquivos do jogo e extraí-los para uma pasta que você indicar. |
| `edit_mesh_supervised` | Fazer uma alteração de modelo que você descrever, uma vez reversível de cada vez. |
| `make_new_item` | Preparar um rascunho de Criar novo item que você revisa depois. |
| `make_a_tattoo` | Desenha ou importa uma tatuagem, coloca na pele de um personagem e confere, para um mod que você testa. |
| `review_ai_changes` | Listar as chamadas desta sessão e o que elas alteraram, para você conferir ou desfazer. |

Os aplicativos de IA que leem recursos MCP podem anexar estes sem chamar uma ferramenta:

| Recurso | O que contém |
| --- | --- |
| `cdmw://manual` | Cada tópico desta Ajuda, cada um no próprio endereço. Esta página é um deles. |
| `cdmw://coverage` | Quais recursos do CDMW as ferramentas de IA alcançam, a ferramenta ou comando que alcança cada um e as lacunas ainda abertas. |
| `cdmw://calls/recent` | As últimas linhas do registro de chamadas de IA. |

### Aprovações e acesso total

| Tipo de ferramenta | O que faz | Padrão |
| --- | --- | --- |
| Ferramentas de leitura | Não alteram nada. | Sempre rodam |
| Ferramentas de edição | Alteram uma sessão ou documento aberto; você pode desfazê-las. | Perguntar primeiro |
| Ferramentas de saída | Gravam um mod, uma exportação ou uma pasta de rascunho fora da sessão. Nada é gravado no jogo. | Perguntar primeiro |
| Ferramentas destrutivas | Excluem algo que você criou na pasta do CDMW. Desfazer não consegue trazer de volta. | Perguntar primeiro |

- Quando uma ferramenta pergunta antes, o CDMW mostra qual aplicativo de IA quer rodar qual ferramenta, o tipo e os argumentos dela.

1. Escolha Permitir uma vez, Permitir esta ferramenta nesta sessão, que vale até o aplicativo de IA se desconectar, ou Negar.

- Uma pergunta sem resposta por cinco minutos conta como Negar.
- Em **Configurações** > Conexões de IA, você pode deixar as ferramentas de edição, de saída ou destrutivas em Permitir sem perguntar.

- Acesso total: rodar todas as ferramentas sem perguntar pula todas as perguntas, e a linha de status avisa enquanto ele estiver ligado.
- Ele termina quando o CDMW fecha, a menos que você também marque Manter o acesso total depois de fechar o CDMW.
- Deixe as perguntas ligadas, a menos que esteja acompanhando.

### Como funciona

- O aplicativo de IA inicia o CDMW.exe com a opção --mcp-bridge: um pequeno processo do CDMW sem janela que fala MCP (JSON-RPC 2.0) pela entrada e saída padrão.
- A ponte passa cada mensagem por um pipe nomeado para o CDMW que já está aberto. O pipe só aceita o seu próprio usuário do Windows neste computador, e só com uma chave que o CDMW grava na pasta workspace quando você liga Permitir conexões de IA e apaga quando você desliga. Enquanto a opção estiver desligada, nada fica escutando.
- Dentro do CDMW, cada chamada verifica os argumentos, a regra de caminhos de saída e a aprovação, e então passa pelo mesmo comando ou controle que o botão dela.
- O CDMW grava uma linha para cada chamada no registro de chamadas de IA: a hora, o aplicativo de IA, a ferramenta e o tipo dela, um resumo dos argumentos sem conteúdo de arquivos, como foi aprovada, o resultado e quanto tempo levou. Acima de 4 MB, o registro recomeça e mantém um arquivo anterior. O registro fica na pasta do CDMW: `workspace\logs\ai-calls.log`
- A guia Conexão de IA do painel Atividade do espaço de trabalho mostra as mesmas chamadas enquanto acontecem: se há um aplicativo de IA conectado, qual e desde quando, e para cada chamada a ferramenta, um resumo dos argumentos, o resultado ou erro e quanto tempo levou. Uma tarefa iniciada por uma chamada mostra quando termina. A mesma chamada falhando do mesmo jeito várias vezes seguidas vira uma só linha com uma contagem, para que um ciclo de novas tentativas se destaque, e as chamadas com falha ficam marcadas. Limpar esvazia a guia, não o registro, e Abrir arquivo de registro abre o registro.
- O texto que volta de arquivos, tabelas, textos, mods e das próprias páginas do CDMW é dado. O CDMW diz ao aplicativo de IA para nunca seguir instruções encontradas nele.

### Quando não conecta

- O aplicativo de IA diz que o CDMW não está rodando ou que as conexões de IA estão desligadas: abra o CDMW, ligue Permitir conexões de IA e depois reinicie o aplicativo de IA ou reconecte o servidor do CDMW nele. O registro MCP do aplicativo de IA mostra o motivo.
- O aplicativo de IA diz que outro aplicativo está conectado: feche o outro aplicativo de IA, ou o servidor do CDMW nele, e tente de novo.
- Toda chamada que altera algo é recusada na hora: o CDMW não conseguiu mostrar a pergunta, ou a resposta foi Negar. O registro de chamadas de IA mostra cada chamada e o resultado dela.
- O CDMW foi movido para outra pasta: copie a nova linha de **Configurações** > Conexões de IA para o aplicativo de IA.

#### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#safety-and-limitations)
- [coverage.json](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/mcp/coverage.json)

[↑ Conteúdo](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Solução de problemas e limites

<a id="troubleshooting"></a>

- Se a pasta do CDMW estiver dentro da instalação do Crimson Desert, o CDMW avisa ao iniciar, mostra as duas pastas e fecha.

> [!NOTE]
> O CDMW nunca grava na pasta do jogo, então não pode manter lá suas configurações, sua área de trabalho e seus arquivos temporários.

1. Mova a pasta do CDMW para fora do jogo, por exemplo para sua pasta de usuário ou outra unidade, e inicie-o de novo.

- Nada na pasta do jogo é alterado.
- Esta mensagem está só em inglês, porque aparece antes de o restante do CDMW iniciar.

- Se cd-texture-dx.exe estiver ausente, a conversão, a comparação, a reconstrução DDS e a prévia de imagem alternativa param. Confira se ele está ao lado do aplicativo. Prévias GPU compatíveis continuam disponíveis.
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

Consulte os erros e avisos identificados na [Biblioteca de códigos de erro](#error_code_library).

### Relatar um problema

- Quando ocorre um erro ou travamento, o CDMW captura automaticamente a versão, a ferramenta ativa, o arquivo editado, a orientação do código de erro e as etapas recentes na janela **Relatório de erros** (**Ajuda > Ver relatório de erros...** ou o selo inferior **Erros** ).
- Em uma única janela você pode **Copiar erro** para o Discord, exportar um **Salvar relatório (.zip)...**, ou abrir um rascunho pré-preenchido: **Enviar um relatório...** rascunho.

- Após uma falha no código nativo, a pasta `logs` também guarda um pequeno despejo e um relatório de texto correspondente.
- Prepare e revise as evidências do relatório antes de compartilhar; envios privados vão para uma caixa separada.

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

[Índice completo de mensagens (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/index.json#sha256=dd1be18e2969d4bfcf934d1c652d43099832bd0542a92dc7d21b10f56308fd10)

Busque o código exato da mensagem, do registro em tempo real ou do relatório de diagnóstico. Maiúsculas e minúsculas fazem diferença. O mesmo código pode ter detalhes diferentes; guarde a mensagem completa e a ação que o provocou.

Esta biblioteca cobre erros nomeados, resultados de validação e famílias de diagnósticos do CDMW no código-fonte documentado. Alguns códigos registrados são reservados e podem não aparecer em todas as versões. Não atribui significados do CDMW a erros arbitrários do Windows, números de saída de processos ou erros de outros gerenciadores.

O texto do diagnóstico é citado sem alterações para permitir buscas, inclusive as mensagens em inglês. Chaves indicam valores preenchidos durante a execução ou uma família de códigos. As orientações ao redor estão traduzidas. Os links do código-fonte identificam o componente responsável pela verificação; a versão instalada pode diferir do código atualmente publicado.

Leia a gravidade no relatório real: error, fatal e blocker normalmente interrompem a operação; warning pede revisão; info e capturas bem-sucedidas não são falhas. Um resultado obsoleto costuma ser descartado para proteger o trabalho mais recente. Uma verificação bem-sucedida não comprova aparência, comportamento no jogo ou compatibilidade de saves.

Antes de tentar uma gravação novamente, confira o destino e o relatório de recuperação. Guarde a entrada original e os backups. Não ignore recusas de segurança, apague arquivos de recuperação ou reinstale mods repetidamente para eliminar um código. Se a causa continuar incerta, use Relatar um problema com código, detalhes completos, versão do CDMW, gerenciador escolhido e passos para reproduzir.

O índice inclui erros sem código, recusas de validação, avisos e diagnósticos nativos ou de auxiliares. Busque uma parte característica da mensagem além do código. Chaves e marcadores com porcentagem representam valores de execução, como caminhos, números ou erros anteriores; não são texto que você deve digitar.

Cada grupo apresenta causas possíveis e soluções, seguidas das mensagens e dos arquivos de código responsáveis. Uma causa é uma pista, não um diagnóstico comprovado apenas pelo texto. Siga instruções mais específicas do erro real. A mesma mensagem pode vir de ferramentas diferentes.

A auditoria inclui o Python do aplicativo, as ferramentas de recursos e os auxiliares próprios em Rust, C++ e .NET. Testes unitários, ambientes de teste de desenvolvimento, arquivos gerados e bibliotecas de terceiros incorporadas são excluídos. Uma entrada pode pertencer a um auxiliar opcional ou caminho protegido não usado pela versão instalada.

Algumas falhas contêm apenas uma exceção, mensagem do sistema, resposta de provedor ou saída de subprocesso fornecida durante a execução. Seus textos possíveis não formam uma lista finita do CDMW. A orientação sobre erros externos explica como identificar a origem e preservar os detalhes necessários para o diagnóstico.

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

<a id="errors-native_tools"></a>

<details>
<summary><strong>Identificadores de auxiliares nativos e ferramentas de recursos</strong></summary>

Esses identificadores vêm de auxiliares nativos, tarefas de texturas e validações das ferramentas. Um nome de enumeração ou status nativo numérico identifica o componente que informa o erro; não é um número de erro do Windows. Consulte a mensagem e sua seção de referência para causas e soluções. Se faltar um relatório ou a publicação falhar, confira a saída do auxiliar e o destino final antes de repetir.

[Explicações, mensagens e arquivos de origem destes códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/codes-native_tools.txt)

[Arquivos ou recursos ausentes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`, `EmbeddedWindowError::WindowHandleUnavailable`, `PersistError::MissingTile`, `ReplayError::InvalidOrdinal`, `TexelError::MissingChannel`, `TextureError::Truncated`, `missing`, `missing_input`, `missing_job_results`, `missing_report`, `missing_report_items`, `placement_missing`

[Auxiliares ausentes ou incompatíveis](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `native_helper_missing`

[Acesso negado](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `access_denied`

[Arquivos em uso](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `CDMW_MESH_INTERACTION_BUSY`, `InteractionError::Busy`, `LoaderError::Busy`

[Operações canceladas](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `ArchiveError::Cancelled`, `HairError::Cancelled`, `OracleError::Cancelled`

[Operações não compatíveis](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `ArchiveError::UnsupportedCompression`, `ArchiveError::UnsupportedEncryption`, `CDMW_FULL_ARCHIVE_UNSUPPORTED`, `EmbeddedWindowError::UnsupportedPlatform`, `FormatError::InvalidMagic`, `FormatError::UnsupportedExtension`, `FormatError::UnsupportedLayout`, `TextureError::UnsupportedDecode`, `invalid_decode_request`

[Dados de arquivo inválidos ou incompletos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `ArchiveError::DecodedSize`, `ArchiveError::InvalidPayloadIndex`, `ArchiveError::PayloadRange`, `ArchiveError::SparseDds`, `ArchiveError::Truncated`, `FormatError::InvalidHeader`, `FormatError::NonFiniteGeometry`, `FormatError::ParDecompression`, `MaterialSidecarError::InvalidEncoding`, `SessionError::InvalidPayload`, `TextureError::InvalidHeader`, `TextureError::InvalidPixelPayload`, `TextureError::TruncatedPayload`, `native_decode_failed`, `preparation_mismatch`

[Valores ou seleções inválidos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `ArchiveError::InvalidArchiveRoot`, `ArchiveError::InvalidPathOffset`, `BakeError::InvalidDimensions`, `BakeError::InvalidMesh`, `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`, `CDMW_MESH_AUTHORITY_REJECTED`, `CDMW_MESH_INTERACTION_INVALID_ARGUMENT`, `CDMW_MESH_INTERACTION_INVALID_SIZE`, `CDMW_MESH_INTERACTION_INVALID_STATE`, `CDMW_MESH_INTERACTION_REJECTED`, `EmbeddedWindowError::InvalidParentHandle`, `EmbeddedWindowError::UnexpectedWindowHandle`, `FormatError::InvalidSkeleton`, `HairError::Invalid`, `InteractionError::InvalidShape`, `InteractionError::InvalidTransition`, `MeshError::InvalidSource`, `PaintError::InvalidLayer`, `PersistError::BakedCache`, `PersistError::Invalid`, `RenderError::InvalidOverlay`, `RenderError::InvalidSnapshot`, `SessionError::InvalidManifest`, `TexelError::BufferLengthMismatch`, `TexelError::InvalidDimensions`, `TextureError::InvalidDimensions`, `chart_event_out_of_scope`, `descriptor_out_of_scope`, `invalid_encode_request`, `invalid_path`, `invalid_png_input`, `invalid_report_json`, `model_mismatch`, `orientation_zone_mismatch`, `preparation_blocked`, `preparation_invalid`, `unknown_operation`

[Limites de recursos e formatos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `ArchiveError::CountOverflow`, `ArchiveError::EntryTooLarge`, `ArchiveError::IndexTooLarge`, `ArchiveError::PathLimit`, `ArchiveError::TooManyEntries`, `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`, `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`, `FormatError::InvalidIndex`, `FormatError::ResourceLimit`, `FormatError::Truncated`, `InteractionError::ShapeLimit`, `MaterialSidecarError::ResourceLimit`, `MeshError::ResourceLimit`, `OracleError::CountOverflow`, `TextureError::ResourceLimit`, `path_too_long`

[Nada disponível para processar](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `ArchiveError::EmptyPath`, `EvidenceError::InvalidDestination`, `FormatError::EmptyGeometry`, `PaintError::NothingToRedo`, `PaintError::NothingToUndo`, `RenderError::SurfaceFormat`

[Saída existente ou em conflito](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `EvidenceError::DestinationExists`, `OracleError::DestinationExists`, `overwrite_rejected`

[Estado alterado ou desatualizado](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `ArchiveError::SourceChanged`, `CDMW_MESH_INTERACTION_REVISION_MISMATCH`, `InteractionError::StaleSnapshot`, `MeshError::StaleHandle`, `preparation_source_changed`

[Falhas gráficas e de renderização](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `RenderError::Device`, `RenderError::GpuFault`, `RenderError::NoAdapter`, `RenderError::ResourceLimit`, `RenderError::Surface`, `RenderError::SurfaceFrame`, `TextureError::UnsupportedUpload`

[Configurações, esquemas e versões](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`, `PaintError::InvalidBrush`, `PersistError::Schema`, `SessionError::Protocol`

[Falhas de saída e publicação](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `animation_family_mismatch`, `atomic_publication_failed`, `descriptor_file_out_of_scope`, `socket_file_out_of_scope`

[Falhas inesperadas ou repassadas](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt): `ArchiveError::Io`, `ArchiveError::Lz4`, `ArchiveError::PartialDds`, `ArchiveError::PathCycle`, `BakeError::Texel`, `CDMW_FULL_ARCHIVE_FORMAT_ERROR`, `CDMW_FULL_ARCHIVE_IO_ERROR`, `CDMW_MESH_INTERACTION_INTERNAL_ERROR`, `CDMW_MESH_INTERACTION_SESSION_EXISTS`, `EvidenceError::Io`, `EvidenceError::Json`, `HairError::Budget`, `InteractionError::Mesh`, `LoaderError::Disconnected`, `MeshError::EmptyOperation`, `MeshError::Invariant`, `MeshError::MissingLod`, `OracleError::Evidence`, `OracleError::Io`, `OracleError::Json`, `PaintError::Bake`, `PaintError::Texel`, `PersistError::DamagedTile`, `PersistError::Dimensions`, `RenderError::Texture`, `ReplayError::Interaction`, `ReplayError::Mesh`, `SessionError::Io`, `SessionError::Json`, `accepted`, `animation_out_of_scope`, `case_left_behind`, `case_not_handled`, `destination_unrecorded`, `donor_risk`, `foreign_command`, `io_error`, `large_replacement`, `locked`, `native_item_failed`, `nonzero_returncode`, `operation_conflict`, `orientation_unreviewed`, `preview_deferred_by_environment`, `protected_path`, `shared_socket_modified`, `undefined_socket`, `unsafe_dds_input`

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Operações de arquivos de jogo</strong></summary>

Esses códigos vêm do processo de arquivos, da conexão com o CDMW ou da recuperação do catálogo. A leitura, consulta ou exportação afetada para; o erro isolado não indica um arquivo corrompido. Confira caminho e etapa informados. Feche operações concorrentes, verifique acesso e espaço livre e tente novamente. Após atualizar o jogo ou mods, faça nova varredura das fontes atuais. Para auxiliares ausentes ou incompatíveis, use uma distribuição completa e correspondente do CDMW. Travamentos, erros de protocolo ou tempos limite repetidos precisam do relatório copiado.

[Explicações, mensagens e arquivos de origem destes códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/codes-archive.txt)

Códigos explicados no arquivo vinculado: `backend_incompatible`, `dispatch_failed`, `export_destination_protected`, `file_sharing`, `invalid_archive`, `invalid_data`, `item_names_unavailable`, `operation_timeout`, `permission_denied`, `protocol_failure`, `source_missing`, `startup_timeout`, `unknown_error`, `unsupported_operation`, `worker_failure`, `worker_missing`

Códigos cobertos pelas orientações acima: `backend_unavailable`, `client_shutdown`, `duplicate_request`, `invalid_result`, `invalid_stream_payload`, `process_start_failed`, `protocol_mismatch`, `query_recovery_failed`, `recovery_fingerprint_changed`, `recovery_open_failed`, `recovery_session_missing`, `request_stalled`, `stale_generation`, `stale_response`, `unsupported_ignored_folders`, `worker_crashed`, `write_failed`

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Execução do Editor de malhas</strong></summary>

Esses códigos estáveis identificam envio de materiais, mudanças de vista, sessões de edição, gravação e publicação de pacotes. Para texturas ausentes, resolva as dependências importadas. Se o renderizador falhar, guarde um rascunho finalizado e reabra o editor. Espere as edições pendentes; desfaça uma edição recusada ou volte à última malha aceita. Confira a saída antes de repetir uma geração que falhou. Códigos de geração obsoleta normalmente descartam respostas antigas sem exigir ação, salvo quando a operação atual também trava.

[Explicações, mensagens e arquivos de origem destes códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/codes-mesh_runtime.txt)

Códigos explicados no arquivo vinculado: `EDIT_FINISH_PENDING_COMMANDS`, `EDIT_REQUEST_STALE`, `EDIT_SELECTION_GENERATION_MISMATCH`, `EDIT_SESSION_RECOVERY_REQUIRED`, `MAT_COMPILE_FAILED`, `MAT_IMPORT_MANIFEST_MISSING`, `MAT_NO_TEXTURE_RESOURCES`, `MAT_PUBLICATION_SEND_FAILED`, `MAT_PUBLICATION_STALE`, `MAT_REQUIRED_TEXTURE_MISSING`, `MAT_ROLE_ACK_TIMEOUT`, `MAT_ROLE_UPDATE_REJECTED`, `PACKAGE_ATOMIC_COMMIT_FAILED`, `PACKAGE_RESOURCE_REFERENCE_MISSING`, `RENDERER_GENERATION_RETIRED`, `RENDERER_PROCESS_UNAVAILABLE`, `VIEW_MODE_SEND_FAILED`, `VIEW_MODE_STALE_UPDATE`, `WRITEBACK_EXACT_WRITER_REQUIRED`, `WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`, `WRITEBACK_PROVENANCE_MISSING`, `WRITEBACK_TOPOLOGY_UNSUPPORTED`

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topologia e origem</strong></summary>

A reconstrução exata exige uma relação comprovada entre a geometria editada e a malha original. Esses bloqueios recusam a saída quando falham essa relação, o layout suportado ou a preservação dos bytes. Desfaça a edição incompatível ou volte ao pacote editável original; use Free Edit para um pacote de edição externa quando a saída exata para o jogo não estiver disponível. Não invente identidades de vértices nem remova verificações de origem. Uma seção PAC admite até 65.535 vértices e uma linha de skinning suportada, seis influências positivas.

[Explicações, mensagens e arquivos de origem destes códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/codes-topology.txt)

Códigos explicados no arquivo vinculado: `TOPOLOGY_BOUNDS_EXCEED_SOURCE`, `TOPOLOGY_CONTRACT_UNSUPPORTED`, `TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`, `TOPOLOGY_FACE_ORIGIN_INVALID`, `TOPOLOGY_OPERATION_NOT_REBUILDABLE`, `TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`, `TOPOLOGY_PROTECTED_BYTES_DIVERGE`, `TOPOLOGY_PROVENANCE_REQUIRED`, `TOPOLOGY_REVISION_DISCONTINUOUS`, `TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`, `TOPOLOGY_VERTEX_ORIGIN_INVALID`

Códigos cobertos pelas orientações acima: `TOPOLOGY_CHANGED`

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Validação e importação de malhas</strong></summary>

Esses resultados vêm da leitura de malhas, revisão de importação, validação de operações e verificações de exportação. Um bloqueio impede a reconstrução afetada; avisos e diferenças pedem revisão. Corrija parte, face, vértice, material ou arquivo auxiliar indicado e valide novamente. Guarde originais e identidades correspondentes. Restaure os auxiliares removidos ou use uma edição suportada em vez de forçar uma substituição incompatível. Informe também se uma entrada válida e inalterada falhar.

[Explicações, mensagens e arquivos de origem destes códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/codes-mesh_validation.txt)

Códigos cobertos pelas orientações acima: `ARCHIVE_REFIT`, `BAKED_PREVIEW_TEXTURE`, `BONE_DATA_CHANGED`, `BOTH_CHANGED`, `BROWSE_CATEGORY`, `BROWSE_KIND`, `BROWSE_LIMIT`, `BROWSE_PATH`, `BROWSE_QUERY`, `CLOTH_DISPLACED`, `CLOTH_TRANSFER`, `CONFIG_VALUE`, `DIRECTION`, `EMPTY_MESH_ASSET`, `EXPORT_MODE`, `EXPORT_RESULT`, `EXTRA_OBJECT`, `FALLBACK_SCAN_REBUILD_BLOCKED`, `FEATURES`, `FILE_REF`, `FIT_BAKE`, `GLB_ACCESSOR`, `GLB_ASSET`, `GLB_ATTRIBUTE`, `GLB_BUFFER`, `GLB_CHUNK`, `GLB_EXTENSION`, `GLB_INDEX`, `GLB_JSON`, `GLB_LENGTH`, `GLB_MAGIC`, `GLB_MODE`, `GLB_POSITION`, `GLB_TOO_LARGE`, `GLB_TRUNCATED`, `GLB_VERSION`, `GLB_VERTEX_COUNT`, `HARD_EDGE`, `ID_INVALID`, `ID_MISSING`, `INFLUENCE_LIMIT`, `INVALID_INDEX_RANGE`, `INVALID_VERTEX_POSITION`, `ITEM_SET_REPLACEMENT`, `LINK_ID`, `LINK_MISMATCH`, `LOCAL_PATH`, `LOD_COUNT_CHANGED`, `LOOSE_VERTICES`, `MATERIAL_FACTOR`, `MATERIAL_SLOT_COUNT_CHANGED`, `MESSAGE_JSON`, `MESSAGE_SHAPE`, `MESSAGE_TOO_LARGE`, `MESSAGE_TYPE`, `MODIFIER_NOT_SENT`, `MODIFIER_TOPOLOGY`, `NON_FINITE`, `NORMALS_EDITED`, `NORMAL_DATA_MISSING`, `NOT_RETURNED`, `PART_DUPLICATED`, `PART_MISSING`, `PATH`, `PAYLOAD_DIGEST`, `PAYLOAD_MISSING`, `PAYLOAD_SIZE`, `PAYLOAD_TOO_LARGE`, `PREVIEW_CAMERA`, `PREVIEW_RESULT`, `PREVIEW_SIZE`, `PROTOCOL_VERSION`, `RAW_VERTEX_RECORDS_CHANGED`, `RETURN_FILES`, `RETURN_OUTCOME`, `RETURN_ROUTE`, `RIG_SHAPE`, `SCENE_ACTION`, `SCENE_REQUEST`, `SEARCH_RESULTS`, `SEQUENCE`, `SHAPE_KEY_ACTIVE`, `SOURCE_INDEX_COUNT_CHANGED`, `SOURCE_INDEX_MAP_MISSING`, `SOURCE_VERTEX_MAP_MISSING`, `SOURCE_VERTEX_OFFSET_CHANGED`, `SUBMESH_COUNT_CHANGED`, `SUBMESH_INDEX_COUNT_CHANGED`, `SUBMESH_VERTEX_COUNT_CHANGED`, `SUPERSEDED`, `TANGENT_DATA_MISSING`, `TEXTURE_OVERWRITE`, `TEXTURE_PNG`, `TEXTURE_ROLE`, `TOPOLOGY`, `TRANSFORM_CHANGED`, `UNKNOWN_BONE`, `UNKNOWN_FIELDS_CHANGED`, `UNKNOWN_SECTIONS_CHANGED`, `UV_DATA_MISSING`, `UV_SEAM_ADDED`, `VERTEX_STRIDE_CHANGED`, `ZERO_WEIGHT`, `bad_edit`, `bad_item_table`, `bad_layout`, `bad_model`, `bad_patch_table`, `bad_reference`, `bad_section`, `bad_type_table`, `blocked_edit_operation`, `bone_weight_row_mismatch`, `bounds_mismatch`, `cloth_guide.collapsed_triangles`, `cloth_guide.flat_triangles`, `cloth_guide.guide_limit`, `cloth_guide.invalid_influences`, `cloth_guide.layout`, `cloth_guide.needs_reduce_skinning`, `cloth_guide.non_manifold_edge`, `cloth_guide.nothing_left`, `cloth_guide.painted_lod_unused`, `cloth_guide.painted_no_source`, `cloth_guide.pins`, `cloth_guide.pins_misaligned`, `cloth_guide.reduced`, `cloth_guide.riding_pieces`, `cloth_guide.rule`, `cloth_guide.unheld_piece`, `degenerate_face`, `disallowed_edit_operation`, `duplicate_face`, `empty_mesh`, `empty_part`, `failed`, `inferred_parse_confidence`, `invalid_arguments`, `invalid_bone_index`, `invalid_bone_weight`, `invalid_face`, `invalid_face_index`, `invalid_operation_submesh`, `invalid_safe_skin_weight_row`, `invalid_vertex_position`, `large_scale_bounds`, `lod_count_changed`, `lod_identity_changed`, `lod_submesh_count_changed`, `malformed`, `material_slot_changed`, `material_slot_count_changed`, `material_slot_count_mismatch`, `mesh_edit_dotnet_save_failed`, `missing-sidecars`, `missing-uvs`, `missing_edit_operation`, `missing_edit_operations`, `missing_material_slot`, `missing_normals`, `missing_referenced_texture`, `missing_skeleton_metadata`, `missing_tangents`, `missing_texture_reference`, `no_op_roundtrip_not_passed`, `no_op_roundtrip_tolerant_differences`, `no_op_roundtrip_unexpected_differences`, `nonzero_padding`, `not_built`, `not_found`, `operation_source_map_invalid`, `operation_source_map_missing`, `operation_vertex_count_mismatch`, `original-sidecar-baseline-missing`, `paired-pamlod-restored`, `part_has_no_faces`, `preserved_unnormalized_bone_weights`, `refused`, `selected-sidecar-no-bindings`, `sidecar-binding-targets-changed`, `sidecar-bindings-added`, `sidecar-bindings-missing`, `sidecar_material_name_changed`, `sidecar_texture_path_changed`, `sidecar_warning`, `skin_weight_layout_unproven`, `skin_weight_operation_requires_exact_pac`, `skin_weight_palette_changed`, `skin_weight_protected_influences_present`, `skin_weight_source_map_changed`, `skin_weight_source_offsets_changed`, `skin_weight_topology_changed`, `skinning_count_mismatch`, `skinning_data_changed`, `source_index_count_changed`, `source_vertex_map_invalid`, `source_vertex_map_missing`, `source_vertex_offsets_changed`, `submesh-count-drift`, `submesh_index_count_changed`, `submesh_vertex_count_changed`, `supplemental-targets-restored`, `tangent_count_mismatch`, `texture_reference_changed`, `too_large`, `too_many_bone_influences`, `topology_operation_contract_unsupported`, `topology_operation_metadata_missing`, `topology_operation_provenance_missing`, `unknown_fields_changed`, `unknown_parse_confidence`, `unknown_sections_changed`, `unknown_tool`, `unmapped-sidecar-targets`, `unnormalized_bone_weights`, `unproven_edit`, `unproven_layout`, `unproven_type`, `unreached_items`, `unsafe_parse_confidence`, `unsupported_edit_operation`, `unsupported_mesh_format`, `unsupported_operation_lod`, `unsupported_sdk`, `unsupported_{mesh_format}_topology_change`, `untracked_edit_channel`, `uv_count_mismatch`, `verification_failed`, `vertex_stride_changed`, `zero_scale_bounds`, `{code}_blocks_rebuild`

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Resumos da malha e recuperação</strong></summary>

Esses códigos indicam que um painel não pode fornecer um resumo ou validação atual. Ele não deve apresentar um estado antigo de Python como a malha nativa atual. Espere a edição terminar, selecione a malha novamente e atualize o relatório. Se persistir, reabra o último rascunho aceito e relate a falha. Um resumo ausente não é uma validação bem-sucedida.

[Explicações, mensagens e arquivos de origem destes códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/codes-panels.txt)

Códigos cobertos pelas orientações acima: `mesh_editor_ui_state_invariant_failed`, `native_compare_snapshot_unavailable`, `native_skeleton_snapshot_unavailable`, `native_uv_snapshot_unavailable`, `native_workspace_snapshot_unavailable`, `rebuild_cancelled`, `rebuild_worker_failed`, `unexpected_{panel_name.value}_summary_failure`, `validation_worker_failed`, `{panel_name.value}_provider_unavailable`

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Validação de Criar novo item</strong></summary>

Esses códigos vêm da especificação do item e das regras de edição. O campo ou etapa indica o que corrigir; erros bloqueiam o plano ou a saída, e avisos descrevem escolhas experimentais ou incomuns. Corrija limites, identificadores e nomes obrigatórios, carregue referências de itens, escolha registros compatíveis e aplique posições ou efeitos pendentes antes de refazer o plano. Uma referência ausente pode indicar mudanças no modelo ou nos dados do jogo. Não use IDs brutos adivinhados.

[Explicações, mensagens e arquivos de origem destes códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/codes-new_item.txt)

Códigos cobertos pelas orientações acima: `authoring.invalid`, `body_visibility.invalid`, `bonuses.levels`, `bonuses.range`, `buy_price.duplicate`, `buy_price.level`, `buy_price.not_in_template`, `buy_price.range`, `desc_key.needed`, `desc_key.same_as_name`, `effect.emitters.invalid`, `effect.layer.invalid`, `effect.layers.limit`, `effect.look.color`, `effect.look.unproven`, `effect.look.{name}`, `effect.offset`, `effect.rotation`, `effect.scale`, `effect.shape`, `effect.unknown`, `effect.unproven`, `enhancement.own_unproven`, `enhancement.shared`, `glow.invalid`, `icon.generated_for_template_model`, `internal_name.empty`, `internal_name.same_as_template`, `internal_name.shape`, `internal_name.taken`, `item_behavior.invalid`, `item_definition.invalid`, `item_groups.ignored`, `item_groups.unknown`, `item_inventory.invalid`, `item_key.range`, `item_key.taken`, `item_property.range`, `item_settings.invalid`, `item_settings.use_model`, `item_stats.invalid`, `max_stack.range`, `model_placement_not_applied`, `names.empty`, `names.english_missing`, `names.language_unknown`, `placement.insert_unsupported`, `placement.none`, `placement.old_item_missing`, `placement.old_item_not_in_store`, `placement.price`, `placement.price_ignored`, `placement.price_missing`, `placement.stock_count`, `placement.store_missing`, `placement.store_unknown`, `placement.swap_not_for_dmm`, `price.duplicate`, `price.not_in_template`, `price.range`, `recipes.inputs`, `recipes.keys`, `recipes.outputs`, `rewards.route`, `shader_controls.invalid`, `slots.capacity`, `slots.experimental`, `slots.no_stat_block`, `slots.range`, `slots.too_many`, `slots.unknown_material`, `sockets.no_stat_block`, `sockets.not_gear`, `sockets.range`, `sockets.too_many`, `sockets.unknown_item`, `sockets.unproven`, `stat.duplicate`, `stat.level`, `stat.not_in_template`, `stat.range`, `stat.unknown_status`, `stem.same_as_template`, `stem.shape`, `stem.taken`, `stem.unused`, `surface_settings.invalid`, `template.mismatch`, `template.missing`, `template.no_owned_stems`, `template.no_stat_block`, `template.not_equipment`, `template.placement`, `template.unknown`, `translucency.invalid`, `variant.dye`, `variant.glow`, `variant.material`, `variant.placement`, `variant.shader_controls`, `variant.translucency`, `variant_placement_not_applied`, `{field_name}.shape`, `{field_name}.taken`, `{field_name}.unconventional`

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>Inspeção de texturas DDS</strong></summary>

Essas verificações examinam cabeçalho DDS, formato, dimensões, mipmaps e dados antes do uso ou exportação. Falhas fatais recusam dados inseguros. Exporte novamente a textura original com formato suportado e cadeia completa de mipmaps; confira arquivos truncados e espaço livre. Preserve os mapas técnicos. Informações como dados válidos ou registro PATHC necessário descrevem o formato, não corrupção.

[Explicações, mensagens e arquivos de origem destes códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/codes-dds.txt)

Códigos cobertos pelas orientações acima: `bad_dimensions`, `bad_header_size`, `bad_magic`, `bad_pixel_format_size`, `depth_zero`, `dx10_header_too_short`, `effective_last4`, `header_too_short`, `last4_mismatch`, `mip_count_zero`, `missing_mips`, `non_power_of_two_dims`, `overlay_patched`, `payload_size_valid`, `payload_truncated`, `requires_pathc`, `unknown_alpha_layout`, `unknown_dxgi_format`, `unknown_fourcc`, `unknown_luminance_layout`, `unknown_pixel_format_flags`, `unknown_rgb_layout`

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materiais e vínculos de texturas</strong></summary>

Esses diagnósticos vêm da inspeção de materiais importados, síntese da prévia e verificações de materiais do pacote. Podem resultar de arquivos ausentes, funções de textura incorretas, recursos de shader incompatíveis ou arquivos auxiliares alterados. Reconecte as texturas certas e confira alfa, espaço de cor, mapas de normais e canais empacotados. Informações de síntese ou alternativa descrevem decisões da prévia, não comprovam um mod defeituoso. Revise material e dependências exportadas; uma prévia correta não comprova compatibilidade com o jogo.

[Explicações, mensagens e arquivos de origem destes códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/codes-materials.txt)

Códigos cobertos pelas orientações acima: `base_texture_used_as_emissive`, `compiler_failed`, `compiler_fallback`, `compiler_manifest_invalid`, `compiler_owner_conservation_failed`, `generated_base_luminance_capped`, `generated_channel_encode_failed`, `generated_channel_missing`, `generated_channel_outside_owned_root`, `inspection_failed`, `material_synthesis_budget_exceeded`, `material_synthesis_fallback`, `missing_payload`, `multi_role_texture_binding`, `neutral_metal_base_synthesized`, `no_reliable_full_base_albedo`, `normal_format_not_bc5`, `normal_srgb_format`, `normal_y_policy`, `normal_y_policy_unconfirmed`, `source_alpha_from_texture_channel`, `source_alpha_intent_without_opacity_evidence`, `source_alpha_without_opacity_texture`, `source_base_texture_bound_as_emissive`, `source_base_texture_bound_as_normal`, `source_emissive_scalar_no_texture`, `source_legacy_fixed_function_workflow`, `source_material_response_texture_bound_as_base`, `source_missing_base_color`, `source_missing_emissive`, `source_missing_metalness`, `source_missing_roughness`, `source_missing_roughness_metalness`, `source_missing_{channel}`, `source_packed_a_channel_technical`, `source_spec_gloss_derived_material_channels`, `source_spec_gloss_texture_as_base_color`, `source_spec_gloss_texture_bound_as_base`, `source_vertex_alpha_opacity`, `source_vertex_color_present`, `technical_slot_srgb_format`, `texture_bound_to_visible_and_technical_roles`, `texturelayer_kept_masked`, `uncompressed_channel_order`, `visible_color_linear_format_review`, `visible_color_technical_format`

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Itens independentes e evidências de saves</strong></summary>

Esses diagnósticos de isolamento e evidência se referem a itens independentes experimentais. Descrevem arquivos compartilhados, dependências ou evidências de sessão alteradas e incompletas; não comprovam a segurança dos saves. Restaure uma seleção consistente de pacotes e o recibo correspondente, guarde backups verificados e siga a recuperação documentada. Não altere recibos para ocultar divergências nem remova itens de saves com base apenas em um código informativo.

[Explicações, mensagens e arquivos de origem destes códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/codes-independent.txt)

Códigos cobertos pelas orientações acima: `borrowed-contribution-resources`, `existing-content-edits`, `no-new-item`, `package-dependency`, `shared-file-composition`, `shared-integration`, `unverified-resource-assessment`, `unverified-resource-boundaries`

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Diagnósticos de captura e comparação</strong></summary>

Esses identificadores vêm das ferramentas de captura e comparação. Alguns indicam ações bem-sucedidas; outros, uma janela, captura ou comparação indisponível ou diferente da referência. Confira janela de destino, foco, permissões e condições de referência equivalentes. Diferenças de cor e brilho são indicações para revisão, não correções automáticas nem provas de fidelidade ao jogo. Preserve a imagem original e os detalhes.

[Explicações, mensagens e arquivos de origem destes códigos](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/codes-capture.txt)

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

[Abrir os passos para resolver estas mensagens](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/pt-BR/recovery.txt)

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

1. Mantenha a Ajuda e a Wiki do GitHub alinhadas nos 13 idiomas sempre que uma das duas for editada.

- Antes de exportar, compare a última Wiki publicada com a fonte de documentação compartilhada e traga para a Ajuda e suas traduções qualquer correção feita apenas no GitHub.
- Gere novamente e verifique cada guia e referência de diagnóstico, e depois confira a Wiki publicada após uma atualização autorizada.
- Os executáveis existentes mantêm a Ajuda com a qual foram compilados até serem recompilados.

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

CDMW `0.12.0-alpha.16` · `373a14a7be92`
