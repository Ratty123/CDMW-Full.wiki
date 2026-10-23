# Texturas

[⌂ Início](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [☰ Índice da documentação](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pt-BR) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Índice da documentação</summary>

- [Texturas](#workflow_overview)
- [Guias Texture Workflow](#texture_workflow_guides)
- [Texturas: Editar](#texture_editor)
- [Texturas: Substituir](#replace_assistant)
- [Texturas: Recolorir](#texture_recolor)
- [Revisar e exportar](#compare_review)
- [Perfis de fluxo de trabalho](#workflow_profiles)
- [Regras ordenadas](#workflow_rules)
- [Arquivos correspondentes](#workflow_matched_files)
- [Saída e preparação de DDS](#dds_output)
- [Upscaling e back-ends](#upscaling_backends)
- [Perfis do planejador](#workflow_planner_profiles)
- [Caminhos do planejador](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

## Texturas

**Texturas** mantém os mesmos documentos, camadas, histórico, seleção e vínculos com os DDS originais ao editar, substituir, recolorir e ampliar.

- **Editar**: adicione imagens ou abra um projeto existente e use o editor em camadas.
- **Substituir**: abra uma pasta de arquivos PNG/DDS editados externamente, encontre os originais automaticamente e crie um mod. Recarregar pasta atualiza o lote; Remover selecionados e Limpar tudo o gerenciam sem editar cada arquivo.
- **Recolorir**: adicione uma pasta de mod ou ZIP, selecione texturas ou cores de materiais compatíveis e revise um modelo.
- **Aumentar resolução**: examine a raiz de DDS originais configurada ou use os recursos atuais, configure caminhos de saída, perfis, regras e um mecanismo e visualize a política.
- **Revisar e exportar**: escolha exportação de imagens editadas, correspondências de substituição, pacotes recoloridos ou saída ampliada. Originais ambíguos exigem uma associação explícita.

As tarefas em lote preparam as saídas e só as publicam após o sucesso. Cancelamentos ou falhas preservam a saída anterior. Essas exportações não modificam os mods de origem nem os arquivos do jogo.

<a id="texture_workflow_guides"></a>

## Guias Texture Workflow

### Reconstruir DDS sem aumento de escala

1. Conjunto **Raiz DDS original**, **Raiz PNG**, e **Raiz de saída**. O auxiliar DDS nativo incluído é selecionado automaticamente.
1. Definir back-end para **Desativado**.
1. Coloque os arquivos PNG editados em **Raiz PNG** usando caminhos relativos correspondentes.
1. Uso **Digitalizar**, então **Política de visualização**, então **Começar**.

### Teste de upscale Direct NCNN

1. Configure o executável NCNN e a pasta do modelo.
1. Comece apenas com conteúdo colorido/IU/emissivo ou atribua regras de caminho exato para os arquivos que você deseja testar.
1. Use um valor de bloco modesto se a VRAM for limitada. Se o back-end falhar, reduza o tamanho do bloco antes de alterar os modelos.
1. Revise em Comparar e só então expanda o filtro.

### Use perfis para uma pasta mista

1. Crie ou duplique perfis de fluxo de trabalho para cores visíveis, mapas técnicos somente de preservação e quaisquer necessidades especiais de saída DDS.
1. Adicione regras glob amplas para famílias de sufixos comuns perto do topo.
1. Uso **Arquivos correspondentes** para criar regras de caminho exato para exceções próximas à parte inferior.
1. Abrir **Política de visualização** e confirme a coluna de ação final antes de executar.

<a id="texture_editor"></a>

## Texturas: Editar

**Texturas > Editar** oferece camadas, máscaras, seleções, bloqueio de canais, pincéis, clonagem/correção, borrão, nitidez e suavização.

Ao alternar para Recolorir ou Aumentar resolução, as sessões, o histórico, os DDS originais e os vínculos de destino são mantidos. Use **Revisar e exportar** para saída DDS, PNG, projeto ou pacote de substituição. O envio ao Criador de ícones continua disponível. As restrições de mapas técnicos continuam válidas.

<a id="replace_assistant"></a>

## Texturas: Substituir

Abrir **Texturas > Substituir**. **Abrir pasta** substitui o trabalho compartilhado de texturas por arquivos PNG/DDS de uma pasta e suas subpastas. **Recarregar pasta** lê novamente essa pasta após edições externas; **Adicionar arquivos** adiciona arquivos. Carregamentos de pastas cancelados, malsucedidos ou vazios mantêm o lote atual.

Selecione linhas para **Remover selecionado**, ou use **Limpar tudo**. As caixas de seleção controlam o que será exportado. O fechamento dos documentos do editor pede confirmação apenas uma vez; os arquivos de origem e os pacotes anteriores são preservados.

Em **Originais para correspondência automática**, escolha **Arquivos do jogo** para buscar correspondências no arquivo carregado, ou **Pasta DDS local** e **Escolher pasta...** para buscar correspondências em uma pasta e nas subpastas. Clique em **Correspondência automática** novamente após adicionar originais. A **Arquivo selecionado** linha oferece **Escolher DDS local...** e **Escolher DDS do arquivo...** para atribuir um original a uma substituição.

Resolva os originais ausentes ou ambíguos, escolha um perfil de pacote e crie um pacote de substituição descompactado. Os arquivos importados não são abertos no editor. **Abrir no editor** abre uma textura de forma intencional, e suas edições atuais continuam disponíveis para criar pacotes.

<a id="texture_recolor"></a>

## Texturas: Recolorir

**Texturas > Recolorir** aceita uma pasta de mod descompactada ou ZIP. Seus destinos aparecem na lista de recursos compartilhada.

Escolha um modelo e os destinos, visualize o tratamento de cor na tela compartilhada e abra texturas editáveis em Editar quando necessário. As edições atuais do documento alimentam prévias e exportações de recoloração. Os destinos de cores de materiais mantêm a identidade do arquivo auxiliar.

Uso **Revisar e exportar > Pacote de recoloração** para escolher os perfis de gerenciador e a saída. As fontes permanecem inalteradas; tarefas malsucedidas preservam a saída anterior.

<a id="compare_review"></a>

## Revisar e exportar

**Revisar e exportar** usa os recursos selecionados e o estado atual do documento.

- **Textura editada**: exporte DDS ou PNG ou salve o projeto em camadas.
- **Correspondências de substituição**: abre a aba Substituir para importar pastas, associar originais e criar pacotes. Escolha explicitamente as correspondências ambíguas.
- **Pacote de recoloração**: escolha um perfil de gerenciador e um local de saída para o modelo de recoloração atual.
- **Pacote com resolução aumentada**: revise o progresso do lote e as configurações de saída.

A tela compartilhada oferece visualizações do original e dividida. Os resultados exportados continuam disponíveis ao alternar os modos; lotes com falha ou cancelados preservam a saída anterior utilizável.

<a id="workflow_profiles"></a>

## Perfis de fluxo de trabalho

<details>
<summary>Perfis de fluxo de trabalho</summary>

**Perfis de fluxo de trabalho** são conjuntos de substituição nomeados reutilizáveis. Eles são atribuídos por regras ordenadas e substituem apenas os campos preenchidos. Os campos em branco herdam as configurações globais atuais do fluxo de trabalho.

### Perfil selecionado campos

- **Nome**: nome de exibição usado na tabela de regras e arquivos correspondentes tabela.
- **Ação**: força um modo de ação para arquivos correspondentes. `Herdar planejador` permite que o planejador decida; `Aprimorar e reconstruir`, `Reconstruir a partir de PNG`, `Preservar original`, e `Pular` forçar esse resultado.
- **Formato DDS / Tamanho DDS / Mipmaps**: substituições de saída DDS opcionais aplicadas após a correspondência do arquivo.
- **Modelo Direct NCNN / Escala / Bloco / Args extras / Correção posterior**: substituições opcionais de NCNN diretas por arquivo. Isso importa apenas quando o back-end selecionado é direto **Real-ESRGAN NCNN**.

### Perfis iniciais

- **Cor inicial / Albedo**: linha de base de upscale em lote para texturas de estilo de cores visíveis.
- **Normal inicial**: preservar a primeira linha de base para mapas normais.
- **Altura / deslocamento inicial**: preservar a primeira linha de base para mapas escalares de altura/deslocamento.
- **Especular inicial**: preservar a primeira linha de base para máscaras escalares do tipo especular.

Os iniciadores devem ser padrões sensatos, não universais “melhores” respostas. Se uma família de arquivos realmente precisar ser reconstruída ou NCNN direta, duplique o iniciador e crie uma variante mais agressiva.

</details>

<a id="workflow_rules"></a>

## Regras ordenadas

<details>
<summary>Regras ordenadas</summary>

**Regras ordenadas** são avaliados de cima para baixo com **última partida vence**. Regras de caminho exato e regras glob compartilham uma única lista.

### Campos de regras selecionados

- **Habilitado**: regras desabilitadas permanecem na lista, mas são ignoradas.
- **Partida**: `Padrão glob` corresponde ao nome base ou padrões de caminho relativo; `Caminho exato` tem como alvo um caminho relativo exato.
- **Padrão**: o glob ou caminho relativo exato a ser correspondido.
- **Perfil de fluxo de trabalho**: atribui um dos perfis de fluxo de trabalho reutilizáveis acima.
- **Semântico**: substituição semântica manual opcional, como as `normal:normal` ou `height:displacement`.
- **Perfil do planejador**: substituição opcional do perfil de processamento que altera as suposições do planejador, como compactação preferencial, espaço de cores e comportamento de preservação. Consulte [Perfis do planejador](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR#workflow_planner_profiles).
- **Espaço de cores**: substituição opcional de espaço de cores em nível de regra.
- **Política Alfa**: substituição opcional de manipulação alfa em nível de regra.
- **Caminho do planejador**: substituição de caminho opcional que informa ao planejador qual rota intermediária preferir. Consulte [Caminhos do planejador](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR#workflow_planner_paths).

### Notas de autoria

- Coloque regras de família amplas perto da parte superior e correções únicas de caminho exato perto da parte inferior.
- Use o [Arquivos correspondentes](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR#workflow_matched_files) única quando você deseja transformar linhas selecionadas em regras de atribuição de caminho exato rapidamente.
- Se não tiver certeza, inspecione o resultado em **Política de visualização** antes de executar **Começar**.

</details>

<a id="workflow_matched_files"></a>

## Arquivos correspondentes

<details>
<summary>Arquivos correspondentes</summary>

**Arquivos correspondentes** é uma tabela ativa para o conjunto de correspondências de fluxo de trabalho atual: arquivos DDS em **Raiz DDS original** que também correspondem ao filtro de pasta/arquivo atual.

### Colunas

- **Caminho**: caminho relativo dentro da raiz DDS original atual.
- **Semântico**: tipo/subtipo semântico atual inferido ou substituído.
- **Regra**: a última regra ordenada correspondente.
- **Fluxo de trabalho**: o perfil de fluxo de trabalho atribuído, se houver.
- **Saída DDS**: resumo de substituição de saída DDS efetiva.
- **NCNN**: resumo efetivo de NCNN direto para esse arquivo.
- **Ação**: ação final planejada após o planejador, a regra, o perfil, o back-end e a lógica de segurança serem combinados.

**Atribuir perfil** cria novas regras de caminho exato para as linhas selecionadas. Como as regras ordenadas são as que vencem na última partida, essas regras de atribuição únicas são anexadas ao final da lista de regras atual.

</details>

<a id="dds_output"></a>

## Saída e preparação de DDS

<details>
<summary>Saída e preparação de DDS</summary>

**Saída DDS** define os padrões globais de reconstrução para arquivos que não recebem uma substituição de perfil de fluxo de trabalho.

- **Formato**: corresponde ao DDS original ou força um formato DDS nativo compatível.
- **Tamanho**: reconstruir para PNG tamanho, tamanho DDS original ou tamanho personalizado.
- **Mipmaps**: manter a contagem original, gerar uma cadeia completa, usar um único mip ou forçar uma contagem personalizada.
- **Estadiamento DDS**: quando ativado com um back-end de upscaling, o aplicativo primeiro converte os arquivos DDS correspondentes em uma raiz PNG de teste antes da execução do back-end.

Os perfis de fluxo de trabalho podem substituí-los por arquivo. É por isso que DDS Output deve ser pensado como a camada padrão global, nem sempre o resultado final.

</details>

<a id="upscaling_backends"></a>

## Upscaling e back-ends

<details>
<summary>Upscaling e back-ends</summary>

O aplicativo suporta três modos de alto nível em **Aumento de escala**.

- **Desativado**: sem back-end sofisticado. O fluxo de trabalho ainda pode reconstruir o DDS a partir de entradas PNG existentes.
- **Real-ESRGAN NCNN**: back-end direto no aplicativo com modelo global, escala, bloco, argumentos extras, comportamento de nova tentativa/fallback e pós-correção opcional.
- **chaiNNer**: back-end externo baseado em cadeia. A cadeia continua sendo a fonte da verdade para o que realmente acontece.

### Notas importantes

- As substituições diretas de NCNN por arquivo só se aplicam quando o back-end selecionado for direto **Real-ESRGAN NCNN**.
- As regras de textura automáticas e o comportamento do planejador ainda são importantes mesmo quando um back-end sofisticado está ativado.
- **Resumo da execução** é a visualização de comprovação somente leitura para fontes atuais, back-end, predefinição de textura e comportamento de exportação.
- **Política de visualização** é a visualização do plano por arquivo para o conjunto de correspondências de fluxo de trabalho atual.

</details>

<a id="workflow_planner_profiles"></a>

## Perfis do planejador

<details>
<summary>Perfis do planejador</summary>

**Perfil do planejador** é um perfil de processamento de baixo nível usado pelo planejador. Ele influencia o formato de textura preferido, espaço de cores, política alfa, dica mip, tipos de caminho permitidos e comportamento de preservação primeiro.

- `color_default`: texturas de cores visíveis. Prefere manipulação de cores com reconhecimento de sRGB e tratamento mip de estilo de cor.
- `color_cutout_alpha`: texturas visíveis com recorte alfa onde a cobertura alfa deve ser preservada com mais cuidado.
- `ui_alpha`: texturas visíveis no estilo UI com alfa.
- `normal_bc5`: mapas normais. Linear, orientado para BC5, preservar primeiro.
- `scalar_bc4`: dados escalares/máscaras genéricos de canal único. Linear, orientado a BC4, preservar primeiro.
- `scalar_high_precision_bc4`: mapas técnicos escalares elegíveis que podem usar o caminho técnico de alta precisão em vez do caminho PNG visível genérico.
- `packed_mask_preserve_layout`: máscaras de canais compactados e mapas de resposta. Preserve primeiro para evitar desvios de canal.
- `premultiplied_alpha_review_required`: conteúdo alfa pré-multiplicado que deve ser revisado manualmente.
- `float_or_vector_preserve_only`: dados flutuantes, vetoriais ou outros dados técnicos sensíveis à precisão que devem permanecer somente para preservação.

Na prática, use perfis de fluxo de trabalho para o comportamento em lote voltado ao usuário e use perfis de planejador somente quando você precisar alterar especificamente o suposições técnicas do planejador para um arquivo ou família de arquivos correspondente.

</details>

<a id="workflow_planner_paths"></a>

## Caminhos do planejador

<details>
<summary>Caminhos do planejador</summary>

**Caminho do planejador** escolhe a rota intermediária que o planejador deve preferir para um arquivo correspondente.

- `visible_color_png_path`: Caminho PNG de cor visível: imagens intermediárias genéricas de 8 bits para texturas de cor.
- `technical_preserve_path`: Caminho técnico de preservação: mantém o DDS original inalterado porque o fluxo atual não é considerado confiável para esta textura.
- `technical_high_precision_path`: Caminho técnico de alta precisão: usa PNGs intermediários com alta profundidade de bits para texturas técnicas escalares elegíveis, em vez do caminho genérico de cor visível.

### Comportamento de back-end

- **Backend desativado**: caminho de cor visível é reconstruído a partir de entradas PNG atuais. O caminho de alta precisão pode ser reconstruído a partir de dados PNG válidos com alta profundidade de bits, se presentes.
- **Direto Real-ESRGAN NCNN**: caminho de cor visível é suportado. O caminho técnico de alta precisão não é suportado na tranche atual, portanto, o comportamento de preservação vence quando esse caminho é escolhido.
- **chaiNNer**: somente o caminho da cor visível é confiável na tranche atual. Os caminhos técnicos de preservação/alta precisão permanecem em primeiro lugar.

Use as substituições do caminho do planejador com cuidado. Forçando texturas técnicas `visible_color_png_path` é tratado intencionalmente como uma escolha de alto risco.

</details>

### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Textures) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant)
