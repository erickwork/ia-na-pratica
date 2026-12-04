# Módulo 1: Do chatbot ao agente

> 📝 **Rascunho para revisão.** Os fatos abaixo foram conferidos na documentação oficial listada em [Fontes](#fontes) em dezembro de 2026. Ferramentas de IA mudam rápido: se algo estiver desatualizado, abra uma *issue*.

Neste módulo você vai entender, usando o **Claude** como exemplo, o que muda quando saímos de um chatbot e chegamos a um agente de IA.

**Você vai aprender:**
1. a diferença entre chatbot, fluxo automatizado e agente;
2. o que é o *contexto* e por que ele limita tudo;
3. o que são *ferramentas* e o que é o MCP;
4. como instruções de projeto (como o arquivo `CLAUDE.md`) dão memória a um agente;
5. quais cuidados tomar.

---

## 1. Chatbot, fluxo e agente

Pense em três níveis de autonomia.

| | O que faz | Quem decide os passos | Exemplo com Claude |
|---|---|---|---|
| **Chatbot** | Responde a uma mensagem por vez | Você, a cada pergunta | Conversar com o Claude em uma janela de chat |
| **Fluxo (workflow)** | Executa etapas em uma ordem **fixa**, definida de antemão | O código que alguém escreveu | Um script que sempre resume um e-mail, depois classifica e depois salva |
| **Agente** | Escolhe sozinho quais passos dar e quais ferramentas usar, em repetição, até terminar | O próprio modelo | O Claude Code recebendo "corrija este erro" e decidindo ler arquivos, rodar testes e editar |

A Anthropic, criadora do Claude, descreve a diferença assim: em **fluxos**, o modelo e as ferramentas são orquestrados por caminhos de código predefinidos; em **agentes**, o modelo dirige dinamicamente o próprio processo e o uso de ferramentas. Em um texto posterior, a empresa resume agente como *"modelos de linguagem usando ferramentas de forma autônoma, em um ciclo"* ([fontes 1 e 2](#fontes)).

**Ideia-chave:** a diferença não é "inteligência", é **quem decide o próximo passo**. No chatbot é você. No fluxo é um roteiro fixo. No agente é o modelo.

### Qual usar?

A própria Anthropic recomenda começar pela solução **mais simples** e só aumentar a complexidade quando necessário. Fluxos dão previsibilidade para tarefas bem definidas. Agentes valem a pena quando a tarefa exige flexibilidade e o caminho não dá para prever ([fonte 1](#fontes)).

> Para um analista: gerar user stories a partir de uma lista é tarefa de **chatbot**. Aplicar sempre o mesmo formato de ata em toda reunião é um **fluxo**. Investigar por que uma integração falha, lendo logs e documentos até achar a causa, aproxima-se de um **agente**.

---

## 2. Contexto: a memória de trabalho

O Claude não "lembra" de tudo o que você já disse. Ele trabalha com o que cabe na **janela de contexto**: o espaço onde ficam, ao mesmo tempo, a conversa, os arquivos lidos, os resultados de comandos e as instruções.

Na documentação do Claude Code, a janela de contexto contém o histórico da conversa, o conteúdo de arquivos, as saídas de comandos, as instruções do projeto e a memória automática ([fonte 3](#fontes)).

Consequências práticas:

- **Cada sessão começa com um contexto novo.** O que você não escreveu em um arquivo de instruções não passa de uma sessão para outra.
- **Contexto cheio piora o resultado.** Quando o espaço acaba, o Claude Code *compacta* a conversa e detalhes do início podem se perder.
- **Dá para ver o que está ocupando espaço**, no Claude Code, com o comando `/context`.

---

## 3. Ferramentas e MCP

Um chatbot só produz texto. Um agente **usa ferramentas**: ler arquivos, buscar na web, consultar um banco, criar um ticket, rodar um comando.

O **MCP (Model Context Protocol)** é um padrão aberto, criado na Anthropic e publicado como código aberto em novembro de 2024, para conectar aplicações de IA a sistemas externos. A documentação o compara a uma porta USB-C: um encaixe padrão, em vez de uma conexão feita sob medida para cada ferramenta ([fonte 4](#fontes)).

Um servidor MCP pode oferecer:
- **Ferramentas**: funções que o modelo pode executar;
- **Recursos**: dados e contexto;
- **Prompts**: modelos de instrução.

> ⚠️ **Cuidado:** a própria especificação do MCP afirma que ferramentas representam execução arbitrária de código e devem ser tratadas com cautela, exigindo consentimento do usuário. Veja a seção de cuidados abaixo.

---

## 4. Instruções de projeto: dando memória ao agente

No Claude Code, o arquivo **`CLAUDE.md`** é onde você escreve, em texto comum, o que o agente deve saber sobre o seu projeto: padrões, convenções, o que evitar. Ele é lido no início de cada sessão e entra no contexto ([fonte 3](#fontes)).

Pontos importantes, segundo a documentação:

- O `CLAUDE.md` é **contexto, não regra rígida**. O Claude tenta segui-lo, mas a redação das instruções influencia o quanto ele obedece.
- Arquivos **curtos funcionam melhor**. A orientação oficial é mirar em menos de 200 linhas por arquivo, porque arquivos longos consomem contexto e reduzem a aderência.
- Existe também uma **memória automática**, em que o Claude Code registra aprendizados entre sessões.
- O comando `/memory` abre e edita esses arquivos.

> Mesmo princípio fora do Claude Code: nos chats, as "instruções de projeto" ou "preferências" cumprem papel parecido, dizendo ao modelo quem você é e como quer as respostas.

### Exemplo mínimo (analista de sistemas)

```markdown
# Contexto do projeto
Sistema de gestão de matrículas de uma instituição de ensino.

# Como escrever requisitos
- Use o formato: "Como [perfil], quero [ação] para [benefício]".
- Todo requisito precisa de critérios de aceite em lista.
- Quando faltar informação, faça perguntas em vez de supor.

# Não faça
- Não invente regras de negócio que não estejam nos documentos.
- Não inclua dados pessoais reais nos exemplos.
```

---

## 5. Cuidados essenciais

Agentes ganham poder porque agem. Por isso o erro também custa mais.

1. **Revise o que o agente fez.** Ele pode errar com confiança. Confira resultados, não só a explicação.
2. **Dê o mínimo de permissão necessário.** Comece com acesso de leitura. Libere ações que alteram coisas aos poucos.
3. **Cuidado com dados sensíveis.** Não envie dados de clientes, senhas ou chaves de API para uma ferramenta sem saber para onde eles vão e quais são as regras da sua empresa.
4. **Desconfie de conteúdo externo.** Textos de páginas, e-mails ou documentos podem conter instruções escondidas tentando manipular o agente (*prompt injection*).
5. **Custo e tempo.** Mais autonomia significa mais passos e, em geral, mais consumo. A documentação da Anthropic observa que usar muitos subagentes consome substancialmente mais tokens ([fonte 5](#fontes)).

---

## 6. Exercício prático

Faça com uma tarefa **sua**, sem dados reais de clientes ou empresas.

1. Escolha uma tarefa de trabalho que você hoje faz em um chatbot, em várias idas e vindas.
2. Classifique: é tarefa de **chatbot**, de **fluxo** ou de **agente**? Por quê?
3. Escreva um `CLAUDE.md` (ou instruções de projeto) de 5 a 10 linhas que ajudaria o Claude nessa tarefa.
4. Execute a tarefa duas vezes: uma sem as instruções e outra com elas.
5. Anote o que melhorou, o que não mudou e o que precisou corrigir à mão.

Seu registro dessa comparação é o material mais valioso para a trilha da sua profissão.

---

## Resumo

- **Chatbot:** você decide cada passo. **Fluxo:** um roteiro fixo decide. **Agente:** o modelo decide, usando ferramentas em ciclo.
- O **contexto** é a memória de trabalho e é limitado.
- **Ferramentas** e o **MCP** conectam a IA ao mundo externo.
- **`CLAUDE.md`** e instruções de projeto dão memória entre sessões.
- Mais autonomia exige **mais cuidado**: revisão, permissões mínimas e atenção com dados.

## Fontes

Todas consultadas em dezembro de 2026.

1. Anthropic, [Building effective AI agents](https://www.anthropic.com/engineering/building-effective-agents)
2. Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
3. Claude Code Docs, [How Claude remembers your project](https://code.claude.com/docs/en/memory) e [Explore the context window](https://code.claude.com/docs/en/context-window)
4. Model Context Protocol, [What is MCP?](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) e Anthropic, [Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)
5. Claude Agent SDK Cookbook, [Orchestrate subagents at scale with dynamic workflows](https://platform.claude.com/cookbook/claude-agent-sdk-08-dynamic-workflows)
