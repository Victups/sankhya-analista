# Operar o Sankhya pelo navegador (skill `operar-no-chrome`)

Decidido em dez/2026. Complementa o [desenho](desenho.md).

## Objetivo

Deixar o agente trabalhar nas **telas** do Sankhya pelo navegador (extensão Claude in Chrome, ou o navegador do Claude
Desktop), além do banco. Ele vê o que a pessoa vê: a tela, o erro, o estado do registro. A pessoa continua sendo
quem grava.

## Decisão: autonomia

O agente **lê tudo, preenche como rascunho e a pessoa salva**. Salvar, aprovar, cancelar, gerar ou excluir pela tela
grava no banco como um SQL, então o plugin trata esses botões como escrita:

| Pode sozinho | Só a pessoa |
|---|---|
| Abrir tela, filtrar, navegar, ler campos e grades, tirar print | Salvar, Gravar, Aprovar, Liberar, Confirmar, Cancelar, Enviar, Gerar, Faturar, Baixar, Estornar, Excluir |
| Preencher campos (rascunho) e mostrar o estado | Digitar senha, mexer em permissão, alteração em lote |
| Conferir a tela contra o banco (`consultar_sql`) | Chamar serviço do Sankhya fora da tela (`service.sbr`, `DbExplorerSP`...) |

Gravar sozinho, nem na base de teste, **não faz parte** desta versão.

## Peças

- **Skill** `skills/operar-no-chrome/SKILL.md`: o procedimento (reconhecer o ambiente, navegar e ler, preencher, parar
  antes do botão que grava, conferir no banco depois, investigar o erro).
- **Hook** `hooks/travas.mjs` (modo `pre`, também nas ferramentas do navegador): barra endereço ou script que chame os
  serviços do Sankhya, digitação de senha e clique em botão que grava. O matcher cobre `mcp__claude-in-chrome__*` e
  `mcp__Claude_Browser__*`.
- **Regras da sessão** (`conhecimento-geral/REGRAS.md`): a skill entra na lista de comandos.

## Limites

- O hook só vê o que a ferramenta do navegador entrega (texto, referência do elemento, endereço). **Clique por
  coordenada passa**, porque o hook não sabe qual botão está ali. Por isso a regra principal é a da skill, e o hook é
  rede de proteção.
- A extensão do Chrome precisa estar ligada e conectada ao Claude Desktop. O plugin não instala nem liga a extensão.
- Testado com casos simulados (`npm run teste`). O uso real, com o Chrome, é conferido pela pessoa.

## Fluxo de trabalho

1. Pessoa pede (abrir tela, conferir, preencher, ou manda print de erro).
2. Agente diz o ambiente, navega e lê.
3. Se for preencher: digita campo por campo, mostra o resultado e para.
4. Pessoa clica no botão que grava.
5. Agente consulta o banco e compara com o esperado; se não bateu, diz a diferença e a hipótese.

## Fora desta versão

Gravação autônoma (inclusive em teste), rotinas automáticas, vários usuários ao mesmo tempo e leitura de tela por
coordenada com identificação do botão.
