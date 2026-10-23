# Editor de malha

[⌂ Início](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [☰ Índice da documentação](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pt-BR) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Índice da documentação</summary>

- [Abrir e editar uma malha](#mesh_editor-1)
- [Peças](#mesh_editor-2)
- [Importar substituições](#mesh_editor-3)
- [Experimentos de materiais](#mesh_editor-4)
- [Parâmetros de vértices](#mesh_editor-5)
- [Perfis de tecido criados](#mesh_editor-6)
- [Ferramentas de cabelo (experimental)](#mesh_editor-7)
- [Plataforma e pesos](#mesh_editor-8)
- [Transformação e ajuste](#mesh_editor-9)
- [Concluir Editar Malha](#mesh_editor-10)
- [Rascunhos](#mesh_editor-11)
- [Exportar arquivo de malha](#mesh_editor-12)
- [Criar mod](#mesh_editor-13)

</details>

<a id="mesh_editor"></a>

**Editor de malha** abre arquivos suportados ou malhas locais no editor Rust/D3D12 integrado. Um auxiliar ausente ou incompatível bloqueia a edição e oferece Nova tentativa.

<a id="mesh_editor-1"></a>

## Abrir e editar uma malha

- Escolha Abrir no Mesh Editor para um PAC, PAM ou PAMLOD compatível. A geometria importada usa a rota Free Edit disponível.
- Use seleção, transformações, pincéis, topologia, limpeza, normais, UVs, camadas e Morph & Refit quando estiverem habilitados. Cada controle desabilitado explica sua limitação.
- Exact Game Asset preserva registros de origem protegidos. Free Edit permite alterações de geometria suportadas para uma nova saída validada.
- Edições e Desfazer/Refazer permanecem em sessão isolada até que Finish Edit Mesh valide e publique o resultado. Execute a validação novamente antes de exportar a revisão alterada.

Use Orbit para navegar sem editar: arraste com o botão direito para orbitar, com o central para deslocar a vista e use a roda para ampliar ou reduzir. Fit enquadra toda a malha; Frame Selected enquadra a seleção. Solid (Textured) exige materiais resolvidos. Solid + Wire, X-Ray, Normals, Bounds e Bones oferecem vistas de inspeção.

<a id="mesh_editor-2"></a>

## Peças

Ver oculta a geometria apenas na prévia; Mod ou Incluir controlam sua inclusão na saída. Use Visualização de saída para conferir o resultado preparado. Ilhas de malha trata partes desconectadas dentro de uma peça. Correspondências de LODs inferiores não suportadas bloqueiam a exclusão em vez de adivinhar quais triângulos devem desaparecer.

<a id="mesh_editor-3"></a>

## Importar substituições

Use Import Replacement... para uma malha inteira do arquivo ou partes selecionadas. Mapeie cada parte importada e escolha os materiais originais ou os materiais e texturas importados.

As importações mantêm o tamanho e a posição decodificados. Fit to Original é opcional; Reset Placement restaura o posicionamento importado. Mod controla o que será exportado, independentemente da visibilidade.

Malhas com aparência neutra mostram um aviso Experimental; as importações e a inclusão no mod ficam disponíveis sem um botão adicional de ativação. A posição, a escala ou a animação podem estar incorretas no jogo. Os modelos importados mantêm seu posicionamento; a exportação inverte a transformação de exibição neutra usando os pesos de deformação transferidos. Geometria inválida e dependências ausentes continuam bloqueando a saída.

Output Preview mostra o resultado preparado. Finalize, valide e use Build Mod para incluir os arquivos complementares necessários. Os rascunhos preservam geometria, partes incluídas, materiais e posicionamento.

A substituição aceita um arquivo PAC, PAM ou PAMLOD compatível por vez. Remova primeiro os vínculos ativos de Morph & Refit; estruturas incompatíveis ou dependências ausentes bloqueiam Apply.

<a id="mesh_editor-4"></a>

## Experimentos de materiais

Selecione partes e abra Brilho, Translucency ou Experimentos de shader nos respectivos títulos do Inspetor. Peças pode permanecer recolhido durante a edição dos materiais. Ilhas de malha começa recolhido dentro de Peças. As opções suportadas dependem do sombreador de origem capturado e das dependências de materiais. Apply prepara a edição; Restore e Undo/Redo recuperam configurações anteriores. Conclua, valide e use Criar mod para incluir os arquivos complementares de materiais.

Partes que compartilham um invólucro de material precisam de configurações iguais. Restaure as sobreposições incompatíveis antes de escolher outro experimento. As prévias aproximam os shaders do jogo; refração, iluminação e animação podem ser diferentes no jogo.

<a id="mesh_editor-5"></a>

## Parâmetros de vértices

Abra Dados da malha > Parâmetros de vértices e selecione vértices, arestas, faces ou partes. Inspecione Posição, Coordenadas UV, Normais e Pesos de deformação, informe alterações compatíveis e escolha Aplicar para confirmar o lote como uma única etapa de Desfazer. Descartar limpa as entradas pendentes.

A edição depende do formato, LOD, mapeamento de origem e suporte à saída. Canais não compatíveis são somente leitura; um lote rejeitado não altera vértices. UV1 e cores de vértices não são editáveis. Editar pesos exige uma estrutura PAC LOD0 Exata compatível e uma paleta óssea resolvida; a ferramenta separada Rig & Weights continua oculta.

<a id="mesh_editor-6"></a>

## Perfis de tecido criados

Abra Dados da malha > Tecido > Perfil de tecido criado e escolha uma variante capturada. Usar perfil na prévia carrega os valores iniciais compatíveis; os controles da prévia não alteram o mod.

Em Editar perfil para mod, escolha o grupo de atribuição compartilhado e o perfil de origem; selecione os valores brutos a sobrescrever. Aplicar edição de perfil e Restaurar atribuição de perfil aceitam Desfazer/Refazer. Finalizar e Criar mod incluem o perfil clonado, o catálogo e a atribuição do arquivo complementar; uma exportação PAC única não pode conter esses arquivos.

A variante ativa do jogo não é inferida. Editar perfis não cria guias de tecido nem vínculos ósseos, e o movimento da prévia não comprova o comportamento no jogo.

<a id="mesh_editor-7"></a>

## Ferramentas de cabelo (experimental)

As ferramentas de cabelo para Kliff, Damiane e Oongka são experimentais. Criar começa com um couro cabeludo vazio de referência; Editar carrega um penteado existente. O cabelo e o movimento não foram testados no jogo e podem não funcionar corretamente.

Draw oferece Freehand, Straight, Arc e Circle. Use Stroke smoothing, Bend, Follow scalp e Move reach para controlar a forma. Ctrl permite desenhar temporariamente longe do couro cabeludo enquanto as colisões continuam ativas.

<a id="mesh_editor-8"></a>

## Plataforma e pesos

Rig & Weights está temporariamente oculto na barra de ferramentas. Sua implementação foi mantida.

<a id="mesh_editor-9"></a>

## Transformação e ajuste

Para um item existente, comece por Modificar original. Carregue ou atribua o corpo controlador, carregue as roupas, selecione suas partes e vincule-as. Confira o ajuste em punhos, axilas, cintos e detalhes finos. Redefinir descarta a prévia; Assar a mantém. Refit altera a geometria, não o esqueleto nem a animação.

Fit to body mostra uma prévia de todas as roupas vinculadas no modo Surface com 100% de intensidade e pelo menos 0.1% de folga. Não é necessário um controle deslizante corporal. Reset descarta a prévia; Bake a mantém.

Ajustes grandes e alterações nos controles deslizantes corporais podem levar até 90 segundos. Verifique punhos, axilas, cintos e detalhes finos antes de usar Bake; dobras complexas ainda podem precisar de ajustes manuais. Desfaça uma aplicação ruim ou recarregue as malhas originais antes de ajustar novamente.

Ao ajustar e remover partes, uma sequência confiável é ajustar, conferir, Assar, Concluir Editar Malha e depois Start next edit pass. Exclua as partes indesejadas nessa próxima etapa e gere o mod. Topologia não suportada continua não suportada após reabrir. Corpo e roupas mantêm separados seus caminhos originais de arquivo.

<a id="mesh_editor-10"></a>

## Concluir Editar Malha

> [!IMPORTANT]
> Finish aceita uma revisão validada no CDMW. Não grava uma pasta de mod, não instala uma sobreposição e não garante que um rascunho recuperável tenha sido salvo. Criar mod pode reutilizar essa validação até outra edição mudar a revisão. Edição Gratuita usa sua própria exportação de pacotes.

Resume current edit continua a sessão aceita mantendo a origem original como referência. Start next edit pass reconstrói os dados de jogo aceitos como nova base. Add to Archive Browser prepara Edited results para a sessão atual; essas entradas não persistem após reiniciar o CDMW.

<a id="mesh_editor-11"></a>

## Rascunhos

A recuperação de rascunhos exige um projeto associado e dados de origem correspondentes. Mantenha juntos o descritor do projeto, o manifesto da área de trabalho e as gerações salvas. Uma origem diferente impede a recuperação. Recuperar uma geração antiga não prova que a edição mais recente ou o pacote exportado foi recuperado.

<a id="mesh_editor-12"></a>

## Exportar arquivo de malha

Para editar em outro aplicativo, mantenha o GLB, FBX ou OBJ exportado junto dos arquivos complementares do CDMW. O retorno exato exige identidade estável de vértices e juntas; modificadores que alteram a topologia podem invalidá-lo. No Blender, preserve os atributos _CDMW_VERTEX_ID para GLB ou a camada UV CDMW_VERTEX_ID para FBX, exporte as malhas e a armação pretendidas e inclua todas as influências dos ossos. Siga o guia de intercâmbio editável para configurações específicas de cada formato.

<a id="mesh_editor-13"></a>

## Criar mod

Criar mod inclui os arquivos complementares gerados necessários. A exportação de uma única malha pode ficar indisponível se esses arquivos não puderem acompanhá-la. Pastas de saída e ZIPs existentes não são sobrescritos. Se o resultado for incerto, confira a saída final antes de tentar novamente com outro destino.

Para verificar uma exportação, reabra a saída realmente concluída com suas dependências e compare uma edição conhecida. Abrir a entrada original do arquivo ou retomar o editor ativo não relê os bytes exportados. A aparência da prévia e a validação do pacote continuam separadas dos testes no jogo.

- Exportar arquivo de malha grava um ativo reconstruído separado. Build Mod grava um pacote de gerenciador solto ou um pacote de grupo de arquivos DMM.
- Instalar como sobreposição requer revisão, confirmação, jogo fechado e recuperação verificada. Restaurar a última instalação de sobreposição usa o recibo salvo.

Use Texturas para editar texturas; Aparência do cabelo também oferece um fluxo dedicado à edição DDS. Use Criar novo item para uma nova identidade de equipamento e Posicionamento e animações para posicionar equipamentos.

Mesh Editor segue o idioma selecionado para a interface. A disponibilidade das ferramentas ainda depende do formato de origem, do LOD selecionado e da forma de saída.

### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)
