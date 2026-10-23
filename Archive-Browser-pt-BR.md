# Navegador de arquivos

[⌂ Início](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [☰ Índice da documentação](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pt-BR) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Índice da documentação</summary>

- [Navegador de arquivos](#archive_browser)
- [Guias do navegador de arquivo](#archive_guides)

</details>

<a id="archive_browser"></a>

## Navegador de arquivos

**Navegador de arquivos** é a superfície de inspeção no aplicativo para dados do pacote Crimson Desert. Ele pode navegar pelos arquivos em visualização simples ou em árvore, visualizar muitos formatos suportados diretamente, extrair arquivos e, para fluxos de trabalho suportados, corrigir os arquivos do jogo ou gravar saída solta pronta para mod com confirmação e suporte para backup.

> [!WARNING]
> **Nota da primeira verificação:** definir **Configurações > Caminhos > Locais de arquivo > Jogo / Pacote** . A indexação global opcional de sidecar pode levar muito tempo porque lê muitos sidecars de materiais para construir conexões de textura reversa. Se você habilitá-lo, deixe-o ser concluído; a contagem de trabalhadores e o comportamento do cache são configurados em **Configurações > Desempenho**.

| Área | Para que serve | Ações típicas |
| --- | --- | --- |
| Arquivar arquivos | Índice navegável de entradas de pacotes. | Filtre, classifique colunas, redimensione colunas, alterne entre planos/pastas/categorias, selecione arquivos ou pastas e leia **Estado** coluna para status de mod ativo/original/duplicado sombreado. |
| Visualização | Visualização rápida do ativo selecionado. | Veja imagens, resumos de texto/XML/HKX codificados por cores, resumos binários, áudio/vídeo, modelos 3D e contexto de material derivado de sidecar. |
| Família de ativos | Mapa de conexão sob demanda para o ativo selecionado. | Clique **Família de ativos** para carregar ou ocultar sua lista de relacionamento de texturas, sidecars de materiais, esqueletos, animações, metadados, pacotes, status de resolução e contagens de uso sem reduzindo a largura de visualização inicial. |
| Detalhes | Metadados e diagnósticos estruturados. | Verificar tamanhos, compactação, rótulos de pacotes, strings, resumos de importação, diagnósticos de visualização e avisos. |
| Localizador de itens | Pesquisa visual de item apoiada por informações de item, localização, ícones e relacionamentos de arquivo. | Pesquisar por nome/categoria do item, navegar pelos ícones, voltar para entradas de arquivo e escolher uma origem de posicionamento a partir de ativos de itens resolvidos. |
| Ações de malha | Inspeção, exportação e criação direta de malhas. | Abrir em Editor de malha, exportar OBJ/FBX e dependências, inspecionar referências e manter fluxos de trabalho não relacionados de Hong Kong/posicionamento separados. |
| Posicionamento e animações | Colocação de equipamentos e revisão de animação. | Abra o espaço de trabalho dedicado em Criação. As ações do HKX estão temporariamente ausentes dos menus de contexto de ferramentas e arquivos; a inspeção somente leitura permanece disponível. |

- Verifique as raízes do pacote e armazene em cache o índice de arquivo descoberto localmente.
- Filtre por caminho, pacote, pasta, função provável, tamanho e capacidade de visualização e, em seguida, alterne entre navegação simples e em árvore conforme necessário.
- Use o **Estado** coluna para entender duplicatas de gerenciadores de mod, como como DMM: as linhas de mod ativas substituem as originais, as linhas sombreadas estão presentes, mas não a carga útil ativa, e as linhas adicionadas por mod não têm contraparte original.
- Visualizar DDS/imagens compatíveis, arquivos semelhantes a texto, ativos estruturados como `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, resumos HKX/Havok, áudio/vídeo e ativos de modelo, como `.pam`, `.pamlod`, e `.pac`.
- Extraia o conteúdo selecionado ou filtrado para pastas soltas.
- Uso **Localizador de itens** quando um nome/categoria/ícone é um ponto de partida melhor do que um caminho bruto; as categorias de armaduras e equipamentos para cavalos são inferidas a partir de nomes de itens, IDs e metadados do jogo sempre que possível.
- Uso **Buscador de corpos e rostos** para explorar modelos e variantes, incluindo criaturas e montarias, com miniaturas e uma prévia interativa independente.
- Inspecione texturas de modelos referenciados, exporte malhas compatíveis como OBJ/FBX com dependências ou abra uma diretamente em Editor de malha. Substituição/visualização de importação, troca, edição de materiais e transferência de ferramentas de textura não são ações de malha Navegador de arquivo.
- Uso [Posicionamento e animações](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-pt-BR#placement_studio) para revisar o posicionamento de equipamentos suportados, soquetes e substituições de animação.
- Inspecione e extraia entradas DDS sem editá-las aqui, aplique patches em entradas de áudio compatíveis e restaure backups criados por operações de patch não texturizadas compatíveis.
- Use Texturas para editar, recolorir, aumentar a resolução e revisar substituições.

Nem todo formato de arquivo é editável. O suporte à navegação e visualização é mais amplo do que o suporte a patches, portanto, use as ações visíveis ao lado da visualização para ver o que está atualmente disponível para a entrada selecionada.

<a id="archive_guides"></a>

## Guias do navegador de arquivo

### Verifique pacotes

1. Defina a raiz do pacote em **Configurações > Caminhos > Locais dos arquivos**. Esta deve ser a pasta do Crimson Desert ou a raiz de pacotes que contém os arquivos de jogo.
1. Clique **Digitalizar**. Em verificações repetidas, use o resultado em cache quando os arquivos do pacote não tiverem mudado.
1. Use a visualização plana ao pesquisar amplamente e a visualização em árvore ao seguir pastas.

> [!NOTE]
> **Encontrar coisas rapidamente:** a pesquisa principal verifica caminhos, nomes de base e aliases de item/localização vinculados quando o índice de nome do item está disponível. **Nome do item** mostra um nome de hash ItemInfo/localização para modelo direto quando disponível, caso contrário, mostra a melhor família de modelo relacionada, ícone, textura ou nome de sidecar. Passe o mouse na célula para ver se o nome é exato ou inferido; um nome inferido é uma evidência de navegação, não uma prova de que o arquivo selecionado é aquele item.

### Encontre arquivos úteis

- Filtre por fragmentos de caminho, pacote, extensão de arquivo, função, tamanho e capacidade de visualização.
- Use filtros de inclusão para o que você deseja e filtros de exclusão para famílias barulhentas.
- Para malhas e sidecars, clique em **Família de ativos** para carregar texturas relacionadas, XML, sidecars de materiais, esqueletos e metadados somente quando necessário.
- Uso **Localizador de itens** para pesquisa baseada em nome/ícone/categoria quando o caminho do arquivo é desconhecido.

### Encontrar corpos e rostos

Após examinar, abra **Buscador de corpos e rostos**. Escolha **Corpos** ou **Rostos**, então **Recursos únicos** ou **Variantes de aparência**. Pesquise nomes, IDs ou caminhos e filtre por componente, família e estado de resolução.

**Usado por / Componentes** conecta malhas compartilhadas e aparências. **Mostrar arquivos exatos** ou **Mostrar arquivos relacionados** devolve a seleção ao navegador de arquivos para extração ou exportação. As miniaturas carregam durante a navegação.

**Aparência base** aplica o contexto compatível; a personalização completa não é reproduzida. **Texturas indisponíveis** indica uma prévia apenas da geometria. Rostos integrados usam seu corpo e modelos não resolvidos mantêm as evidências de origem. Reabra o buscador após atualizar os arquivos.

| Meta | Uso | Notas |
| --- | --- | --- |
| Encontre um personagem ou modelo de item | Pesquise por raiz de arquivo, pasta ou nome no jogo; use **Nome do item** coluna quando disponível. | A dica de ferramenta identifica nomes diretos e evidências de navegação inferidas sem gastar uma segunda coluna da tabela em confiança. |
| Informar qual duplicata está ativa | Leia o **Estado** coluna. | **Mod ativo** é a carga útil de substituição que atualmente vence um original; **Original sombreado** ou **Mod sombreado** significa que outra linha com o mesmo caminho virtual tem prioridade. |
| Encontre texturas usadas por um modelo | Selecione o modelo e clique em **Família de ativos**. | Resolvido significa que o aplicativo encontrou uma entrada de arquivo; parcial significa que existem metadados, mas alguma decodificação de textura ou dados de arquivo estão incompletos. |
| Revise a colocação do equipamento | Abrir **Posicionamento e animações**. | Prepare o destino e a substituição, compare seu posicionamento e animação e revise os arquivos exatos antes de exportar. |
| Encontre valores materiais | Procure `.pac_xml`, `.pam_xml`, `.pamlod_xml`, ou `.pami` sidecars. | Inspecione o arquivo complementar e sua família de recursos como contexto somente leitura. O editor de malha oferece Brilho, Translucidez e Experimentos de shader experimentais para partes compatíveis com dependências de materiais capturadas. |
| Entenda um arquivo selecionado | Abrir **Detalhes**. | Os detalhes incluem pacote, tamanho bruto/armazenado, compactação, diagnóstico de visualização, legível strings e resumos de importação. |

### Duplicatas modificadas e linhas ativas

- Quando pacotes originais e modificados contêm o mesmo caminho virtual, o navegador mantém ambas as linhas visíveis para que você possa inspecionar exatamente o que existe.
- **Mod ativo** e **Original ativo** marca a linha que atualmente vence para esse caminho virtual. **Sombreado** as linhas têm prioridade mais baixa. **Mod-adicionado** significa que o arquivo existe apenas em um pacote mod.
- Use antes de extrair ou substituir arquivos para saber se está olhando os dados originais do jogo ou uma substituição do DMM/mod-manager.

### Extrair ou entregar

- **Exportar selecionado** é o caminho mais seguro para um pequeno número de arquivos.
- **Exportar tudo** em bom estado ou filtrada é útil depois de verificar se o filtro corresponde exatamente ao que você espera.
- Extrai imagens DDS compatíveis quando necessário e, em seguida, abre a ferramenta de textura dedicada diretamente. Navegador de arquivo mantém o processamento de textura fora de sua superfície de ação normal.

O patch de arquivo é intencionalmente separado da navegação normal. As ações de patch aparecem apenas para formatos suportados e usam confirmação explícita, além de backup/restauração quando disponível.

### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hant)
