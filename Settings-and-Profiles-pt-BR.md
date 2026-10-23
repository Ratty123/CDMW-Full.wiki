# Perfil e configurações

[⌂ Início](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [☰ Índice da documentação](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-pt-BR) · [🌐 Idioma](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Índice da documentação</summary>

- [Perfil e configurações](#profile_settings)
- [Janela e layout](#window_layout)

</details>

<a id="profile_settings"></a>

## Perfil e configurações

**Perfil > Exportar perfil** gravam a configuração do fluxo de trabalho e um instantâneo completo das configurações. Os perfis atuais incluem caminhos, regras/perfis de fluxo de trabalho, metadados de pacote mod, controles atuais do Archive Browser, aparência, idioma, restauração de inicialização, desempenho, cache de arquivo/preferências de indexação, controles gráficos de visualização 3D, opções de substituição de textura, preferências de pincel/ferramenta do Texture Editor, avisos de segurança e geometria de janela salva.

- Um perfil de aplicativo é um instantâneo de todo o aplicativo, não um perfil separado por guia. Inclui preferências por ferramenta e layout de janela separada dentro desse arquivo de perfil.
- **Importar perfil** restaura a configuração do fluxo de trabalho primeiro e, em seguida, recarrega as configurações salvas do aplicativo nos controles ativos Configurações, Substituidor de textura e Editor de textura.
- A importação rejeita um arquivo que não contém campos de configuração nem um instantâneo de configurações, em vez de aceitá-lo e redefinindo silenciosamente sua configuração para os padrões. Um perfil cujo instantâneo de configurações está vazio deixa as configurações armazenadas intactas em vez de apagá-las.
- Os perfis não salvam arquivos abertos, documentos ativos ou sessões de projeto por guia.
- **Exportar diagnóstico** inclui a mesma carga útil do perfil mais logs, resumos de cache, análise de cadeia, contexto de falha quando disponível, um resumo de problema pronto para colar, README, licença e avisos de terceiros. Os relatórios permanecem locais até você exportá-los e compartilhá-los.

As Configurações têm cinco páginas na lista à esquerda: **Configuração inicial**, **Geral**, **Caminhos**, **Desempenho**, e **Aparência**.

- **Configurações / Preparação** reúne a inicialização do espaço de trabalho, a detecção de ferramentas externas e o status dos auxiliares de criação de recursos.
- **Configurações / Geral** reúne o carregamento automático de arquivos, a preferência de cache, a restauração da última aba, as confirmações de limpeza, o contexto de diagnóstico, os registros detalhados do Navegador de arquivo e a importação ou exportação direta de perfis. Os filtros de arquivo começam sem restrições após a inicialização.
- **Configurações / Caminhos** reúne as pastas raiz dos fluxos de trabalho, os locais dos arquivos, as pastas raiz do jogo ou dos pacotes e as pastas de extração.
- **Configurações / Desempenho** controla predefinições de carga de trabalho, lote de lista de arquivos/uso de auxiliar nativo, indexação opcional de arquivos relacionados ao DDS, caches de visualização e cache de pacote de visualização.
- **Configurações / Aparência** controla o layout, o tema compartilhado, a memória do tamanho dos painéis, todos os 14 idiomas integrados do aplicativo e os arquivos de idioma personalizados importados, as fontes, a densidade, as cores do registro e da visualização e os padrões de gráficos 3D. **Configurações de visualização...** abre a janela completa existente de configurações de visualização e reutiliza os mesmos controles ativos e valores salvos.

A exportação de idioma grava um arquivo JSON com chaves em inglês e valores traduzidos. Mantenha as chaves inalteradas, edite apenas os valores e importe o arquivo em Configurações/Aparência.

<a id="window_layout"></a>

## Janela e layout

Escolha Compacto ou Clássico em Configurações > Aparência > Layout e reinicie.

Compacto é o padrão; sua escolha de layout salva é preservada.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hant)
