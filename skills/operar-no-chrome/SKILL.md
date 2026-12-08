---
name: operar-no-chrome
description: Trabalhar nas telas do Sankhya pelo navegador (extensão Claude in Chrome ou navegador do Claude Desktop): navegar, ler, preencher como rascunho e conferir no banco depois que a pessoa salvar. Use quando a pessoa pedir para abrir, conferir ou preencher algo numa tela do Sankhya, ou mandar um print de uma tela com erro.
---

# Operar o Sankhya pelo navegador

O navegador é uma segunda forma de **olhar** o Sankhya, ao lado do banco. Você lê, navega e prepara. **Quem grava é
a pessoa.** Salvar um registro pela tela grava no banco do mesmo jeito que um SQL: por isso o botão que grava nunca é
clicado por você.

## Antes de começar

1. **Há navegador?** Se as ferramentas do Claude in Chrome (ou do navegador do Claude Desktop) não estiverem
   disponíveis, diga isso e peça para a pessoa ligar a extensão. Não procure outro caminho para chegar à tela.
2. **Qual ambiente?** Leia o endereço da aba e diga em uma linha qual é (produção ou teste, empresa). Na dúvida,
   pergunte. Em produção, vale tudo o que vem abaixo; só leitura e rascunho.
3. **Sessão e VPN.** Tela de login, "sessão expirada" ou erro de rede: avise e espere a pessoa entrar. **Nunca digite
   senha**, não leia cofre de senhas e não tente contornar o login.

## O que você faz sozinho

- Abrir telas, filtrar, navegar entre registros e abas, ler campos, grades e mensagens, tirar print.
- Conferir um valor de tela contra o banco (`consultar_sql`, só leitura).
- **Preencher como rascunho:** digitar nos campos, um por vez, e dizer o que digitou. Depois de preencher, mostre o
  estado da tela (print ou leitura dos campos) e pare.

## O que é só da pessoa

Botões que gravam, aprovam, cancelam, geram ou apagam: **Salvar, Gravar, Aprovar, Liberar, Confirmar, Cancelar,
Enviar, Gerar (pedidos, notas, títulos), Faturar, Baixar, Estornar e a lixeira (Excluir)**. Diga qual botão, em qual
tela, e espere a pessoa clicar e avisar.

Também não faça pelo navegador:

- abrir endereço de serviço do Sankhya (`service.sbr`, `DbExplorerSP`, `CRUDServiceProvider`), nem rodar script na
  página que chame esses serviços: eles executam SQL e gravam por fora da tela;
- alterar permissão, usuário, parâmetro ou cadastro de segurança;
- mexer em várias linhas de uma vez (alteração em lote, importação, ação agendada).

O hook do plugin barra parte disso, mas ele nem sempre enxerga o nome do botão. A regra vale mesmo quando o hook
deixar passar.

## Depois que a pessoa salvar

1. Peça o número do registro (ou leia da tela).
2. Consulte o banco, só leitura, e **compare com o que era esperado**: a linha existe, no local certo, com os valores
   certos, sem duplicata. Mostre o que viu, não só "ok".
3. Se não bateu, diga a diferença e a hipótese. Não peça para a pessoa repetir às cegas.

## Quando a tela der erro

1. Copie o **texto exato** da mensagem e o código (`CORE_E…`, `ORA-…`). Print com dado pessoal: trabalhe com códigos.
2. Siga a skill `investigar`. Mensagem com chave `PK[...]` mostra os campos da chave do registro, na ordem da chave
   primária da tabela: compare com as linhas do banco (um campo diferente, como versão ou local, costuma ser a causa).
3. A correção é uma proposta de passos pela tela: caminho, campo, valor, como conferir. Não tente consertar clicando.

## Registrar

O que se confirmou na tela e no banco vai para a nota da área (skill `registrar`). Padrão novo do produto, sem dado
da empresa, vira proposta com a skill `propor-conhecimento`.
