# Criar novo item

[⌂ Início](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [☰ Índice da documentação](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pt-BR) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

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

**Criar novo item** cria uma identidade de equipamento separada a partir de um modelo enviado.

1. **Modelo**: pesquisa nomes internos, chaves de itens, tipos de equipamentos ou qualquer nome de linguagem de jogo disponível. A tabela exibe nomes em inglês quando disponíveis.
1. **Identidade**: mantenha os IDs alocados ou escolha Manual. Nomes em inglês são obrigatórios; entradas de idioma de item ausentes voltam para o inglês.
1. **Modelo e posicionamento**: mantenha o modelo ou importe glTF, GLB, OBJ, DAE, FBX ou um ZIP. FBX precisa do conversor configurado. Revise o posicionamento, os materiais, as variantes, as tinturas e o ícone.
1. **estatísticas e preços**: compare os valores brutos do jogo com o modelo. As edições avançadas de estatísticas permanecem experimentais.
1. **Efeitos e vantagens**: escolha vantagens de jogabilidade separadamente dos efeitos visuais. Quatro vantagens é o limite padrão; cinco a oito requer modo experimental. Aplique a colocação de efeito encenado antes de planejar.
1. **Distribuição**: revise lojas, receitas de fabricação, fontes de recompensas compatíveis e grupos de itens. As rotas de distribuição salvas são incluídas no plano final.
1. **Saída**: Criar plano é somente leitura. Exporte um pacote de mod ou revise e confirme uma instalação como sobreposição. Criar novo item não instala nos arquivos originais do jogo.

Os pontos de encaixe válidos do modelo são preservados. A transferência de pesos de armadura requer um modelo compatível ou um corpo doador verificado; desative a física do modelo e revise os avisos de Criar plano. Cada seção da malha é limitada a 65,535 vértices. As tinturas de modelos importados ficam desativadas por padrão.

Sobreposições instaladas remove uma instalação do CDMW selecionada e preserva as demais. Conflitos em arquivos compartilhados e dependências de receitas podem impedir a remoção.

Mesclar mods grava um pacote DMM separado a partir de pastas de mods compatíveis. Conflitos bloqueiam a exportação. Use o pacote mesclado no lugar dos pacotes de origem.

Verificar mods após atualizações do jogo compara os originais registrados com o jogo atual. Revise os conflitos antes de gravar um pacote DMM atualizado separado; os mods de origem e os arquivos do jogo permanecem inalterados.

Os efeitos são prévias aproximadas e não adicionam dano elemental. Gerar o mod ou iniciar o jogo com sucesso não confirma se o item pode ser equipado, nem sua aparência, atributos ou comportamento em uma partida salva.

<a id="new_item_studio-1"></a>

## Modelo

Comece com um modelo da mesma família de equipamentos. Mantenha seu modelo original para um primeiro teste, defina um nome, escolha uma loja compatível e gere um pacote separado. Isso verifica identidade e distribuição antes de adicionar geometria importada, materiais ou efeitos.

<a id="new_item_studio-2"></a>

## Identidade

Use nome e descrição visíveis para o que o jogador verá. Identificadores técnicos automáticos evitam colisões conhecidas; Manuais é uma opção avançada. Mudar o nome da pasta do mod altera os metadados do pacote, não a identidade do item. Atualizar um pacote independente existente exige preservar explicitamente a identidade do pacote selecionado.

<a id="new_item_studio-3"></a>

## Modelo e posicionamento

Importe o modelo com as texturas referenciadas. FBX usa o executável do Blender configurado. Confira cada parte e variante; armaduras exigem pesos de deformação compatíveis e um modelo ou corpo doador suportado. Uma seção não pode exceder 65.535 vértices. Uma prévia funcionando, por si só, não comprova compatibilidade de exportação.

Mover, Girar e Escala selecionam os manipuladores da prévia. Os campos numéricos permitem valores exatos; Escala uniforme mantém as proporções ao alterar um eixo. Confira personagem de referência, tamanho e fixação de vários ângulos. Escolha Aplicar posicionamento antes de Montar plano e aplique novamente após mudar o modelo importado ou seu posicionamento.

A aparência pertence à variante de modelo selecionada. Revise separadamente materiais, texturas, brilho, transparência e ícone. Tingimentos de modelos importados começam desativados. Transparência suave e recortes pintados exigem sombreadores diferentes; superfícies transparentes sobrepostas e transmissão não suportada podem aparecer de outra forma no jogo. Confira os avisos de materiais do plano.

<a id="new_item_studio-4"></a>

## estatísticas e preços

Compare os valores brutos com o modelo antes de alterá-los. Preços e dados de aprimoramento são separados da aparência. Estatísticas avançadas, níveis extras e bônus são experimentais; um número aceito pelo editor não prova que o jogo o interpreta como esperado.

Grau, Nível necessário e Durabilidade máx. herdam o modelo até serem alterados. Redefinir restaura a herança. São valores brutos do jogo; estruturas desconhecidas ficam desativadas e os efeitos no jogo continuam sem verificação. Alterações explícitas usam .cditem v2 e exigem um leitor compatível com item.properties; receitas sem elas mantêm a compatibilidade com v1.

<a id="new_item_studio-5"></a>

## Efeitos e vantagens

Explore os efeitos, filtre por categoria ou comportamento temporal e confira o efeito selecionado na prévia posicionada. Revise camadas, emissores e pontos de fixação, depois aplique as alterações pendentes antes de planejar. Efeitos visuais e vantagens de jogabilidade são separados. Mantenha o limite padrão de quatro vantagens, salvo para testar intencionalmente o limite experimental maior.

<a id="new_item_studio-6"></a>

## Distribuição

Escolha como o jogador obtém o item: loja, receita, recompensa ou grupo de itens compatível. Confira quantidades, preços, ingredientes e dependências. Alterações de receitas e recompensas continuam experimentais. Um registro válido sem uma forma funcional de distribuição pode nunca ficar disponível durante o jogo normal.

<a id="new_item_studio-7"></a>

## Saída

Escolha o gerenciador, o destino e qualquer mod existente usado como base antes de Montar plano. Leia as adições previstas, dependências, avisos e erros que bloqueiam a operação. Alterar essas entradas invalida o plano. Montar plano apenas lê; exportar uma pasta, gravar um pacote e instalar uma sobreposição são ações separadas.

> [!WARNING]
> Pasta do mod oferece CDUMM, JMM e, dependendo da compilação, DMM, com ZIP opcional. DMM foi reativado para testes com um gerenciador atualizado; a preservação de novos itens e texturas ainda precisa de verificação no jogo. Compilações antigas desativam essa opção. Confira versões instaladas e notas de versão antes de escolhê-la.

Adicionar a um mod existente amplia deliberadamente um pacote selecionado. Incluir itens montados em um novo mod copia itens compatíveis das sobreposições instaladas para um pacote separado. Confira todos os itens e arquivos incluídos e siga as instruções geradas de substituição e reversão, em vez de ativar os pacotes originais e o combinado ao mesmo tempo.

Independent item package grava um pacote portátil de autoria .cditem, não um arquivo do jogo. Adicione-o em Gerenciamento de mods, confira Aplicar alterações e use a forma experimental de inicialização documentada. A instalação física é uma ação avançada separada. Conflitos de propriedade não resolvidos, dependências ausentes e módulos não suportados continuam bloqueados.

<a id="new_item_studio-8"></a>

## Solução de problemas

Se Montar plano informar alterações não aplicadas, volte à etapa do modelo ou efeito e aplique-as. Para texturas ausentes, confira as dependências de importação. Para saídas indisponíveis, leia os requisitos do gerenciador escolhido. Diferencie modelo original, arquivos de trabalho, pacote exportado e recibo de instalação para que a recuperação não dependa da sessão de prévia.

### Referências

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant)
