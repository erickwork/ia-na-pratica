# Módulo 3: Ferramentas e MCP

> 📝 **Rascunho para revisão.** Fatos conferidos na documentação oficial listada em [Fontes](#fontes), em dezembro de 2026. Comandos e versões mudam: confira a documentação atual antes de executar qualquer comando.

Um modelo de IA sozinho só produz texto. O que o transforma em agente é a capacidade de **agir**: e isso acontece por meio de **ferramentas**. Neste módulo você vai entender como elas funcionam e o que é o **MCP**, o padrão que conecta o Claude ao mundo externo.

**Você vai aprender:**
1. o que é uma ferramenta e como o modelo decide usá-la;
2. o que é o MCP e para que serve;
3. como o Claude Code se conecta a servidores MCP;
4. como avaliar se uma conexão é segura.

---

## 1. O que é uma ferramenta

Uma **ferramenta** é uma função que o modelo pode pedir para executar: ler um arquivo, buscar na web, consultar um banco de dados, criar um ticket. O fluxo é este:

1. Você pede uma tarefa.
2. O modelo decide se precisa de uma ferramenta e **pede** para usá-la.
3. A aplicação (por exemplo, o Claude Code) **executa** a ferramenta, normalmente após uma permissão sua.
4. O resultado volta para o contexto do modelo, que decide o próximo passo.

Esse ciclo, repetido até a tarefa terminar, é o que a Anthropic descreve como um agente: *modelos de linguagem usando ferramentas de forma autônoma, em um ciclo* ([fonte 1](#fontes)).

> **Ponto importante:** o resultado de cada ferramenta entra no **contexto**. Ferramentas que devolvem muito texto ocupam muito espaço (veja o [Módulo 2](02-contexto-e-memoria.md)).

---

## 2. O que é o MCP

O **Model Context Protocol (MCP)** é um padrão aberto para conectar aplicações de IA a sistemas externos. Foi criado na Anthropic e publicado como código aberto em novembro de 2024. A documentação oficial o compara a uma **porta USB-C**: um encaixe padrão, em vez de uma integração sob medida para cada par de ferramenta e aplicação ([fonte 2](#fontes)).

### Quem é quem

- **Host:** a aplicação de IA que você usa (por exemplo, o Claude Code).
- **Cliente:** a parte do host que fala com o servidor.
- **Servidor MCP:** o programa que expõe capacidades de um sistema externo (um serviço de tarefas, uma base de dados, um sistema de arquivos).

### O que um servidor pode oferecer

- **Ferramentas:** funções que o modelo pode executar.
- **Recursos:** dados e contexto.
- **Prompts:** modelos de instrução.

### Por que isso importa

Antes de um padrão, cada integração era feita sob medida. Com o MCP, um mesmo servidor pode funcionar com diferentes aplicações que o suportem. A documentação lista Claude, ChatGPT, VS Code e Cursor entre as aplicações compatíveis ([fonte 2](#fontes)).

---

## 3. Conectando servidores MCP no Claude Code

> ⚠️ A sintaxe abaixo foi conferida na documentação, mas **não foi executada pelo autor**. Teste em um ambiente sem dados importantes e confira a página atual: [fonte 3](#fontes).

Segundo a documentação do Claude Code, um servidor remoto é adicionado com um comando como:

```
claude mcp add --transport http <nome> <url>
```

Existem três **escopos** de configuração:

| Escopo | Onde fica | Quem usa |
|---|---|---|
| **Local** (padrão) | Configuração do usuário, só para o projeto atual | Só você, neste projeto |
| **Projeto** | Arquivo `.mcp.json` na raiz do projeto | Quem compartilha o repositório |
| **Usuário** | Configuração do usuário, em todos os projetos | Só você, em tudo |

Para servidores que exigem login, o comando `/mcp` dentro do Claude Code guia a autenticação pelo navegador. Os nomes das ferramentas aparecem no formato `mcp__<servidor>__<ferramenta>`, útil para escrever regras de permissão ([fonte 3](#fontes)).

---

## 4. Segurança: pense antes de conectar

A especificação do MCP afirma que **ferramentas representam execução arbitrária de código** e devem ser tratadas com cautela, com consentimento do usuário para acesso a dados e uso de ferramentas ([fonte 2](#fontes)).

### Checklist antes de conectar um servidor

- [ ] **Quem criou?** Prefira servidores oficiais do próprio serviço ou de fontes que você consegue verificar.
- [ ] **O que ele pode fazer?** Ler apenas, ou também alterar e apagar?
- [ ] **Quais dados ele alcança?** Dados de clientes, de pessoas ou da empresa exigem autorização.
- [ ] **A conta usada tem o mínimo de acesso?** Prefira credenciais só de leitura.
- [ ] **Sua organização permite?** Em ambiente de trabalho, confirme com TI ou segurança.
- [ ] **Escopo mínimo.** Use o escopo local antes de compartilhar com o time.

### Riscos reais

- **Instruções escondidas (*prompt injection*):** o resultado de uma ferramenta, como uma página web ou um ticket, pode conter texto tentando manipular o agente. Trate qualquer conteúdo externo como não confiável.
- **Acúmulo de permissões:** conectar muitas ferramentas amplia o que um erro (ou um ataque) pode atingir.
- **Vazamento de segredos:** nunca coloque senhas ou chaves de API em arquivos que vão para o repositório. O `.mcp.json` do escopo de projeto pode ser compartilhado.

O [Módulo 4](04-seguranca-e-revisao.md) aprofunda esses pontos.

---

## 5. Exercício prático

Este exercício **não exige conectar nada**.

1. Liste 3 sistemas que você usa no trabalho (por exemplo, gestão de tarefas, documentação, repositório).
2. Para cada um, responda: o que um agente poderia **fazer** ali? O que seria **perigoso** deixar fazer?
3. Para cada ação perigosa, escreva a regra: "somente leitura", "pedir aprovação" ou "nunca".
4. Guarde a lista. Ela é a base de uma política de permissões para quando você de fato conectar um servidor.

---

## Resumo

- **Ferramenta** é o que permite ao modelo agir; o resultado volta ao contexto.
- **MCP** é o padrão aberto que conecta aplicações de IA a sistemas externos.
- O Claude Code adiciona servidores MCP em três escopos: local, projeto e usuário.
- Conectar uma ferramenta é **dar poder**. Verifique origem, alcance e permissões antes.

## Fontes

Consultadas em dezembro de 2026.

1. Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
2. Model Context Protocol, [What is MCP?](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) e [Specification](https://modelcontextprotocol.io/specification/2026-07-28); Anthropic, [Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)
3. Claude Code Docs, [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)
