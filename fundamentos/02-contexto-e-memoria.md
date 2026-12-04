# Módulo 2: Contexto, memória e como estender o Claude

> 📝 **Rascunho para revisão.** Fatos conferidos na documentação oficial listada em [Fontes](#fontes), em dezembro de 2026. As páginas consultadas tinham alguns meses; detalhes de versão e limites podem ter mudado. Em caso de dúvida, vale a documentação atual.

No [Módulo 1](01-do-chatbot-ao-agente.md) vimos que o contexto é a memória de trabalho do modelo. Aqui vamos aprofundar: o que entra nele, como dar memória duradoura ao Claude e quais recursos permitem **estendê-lo** (instruções, skills, subagentes e hooks).

**Você vai aprender:**
1. o que ocupa a janela de contexto e como gerenciá-la;
2. a diferença entre instruções permanentes e memória automática;
3. quando usar cada recurso: `CLAUDE.md`, skill, subagente ou hook.

---

## 1. O que ocupa o contexto

Segundo a documentação do Claude Code, a janela de contexto contém, ao mesmo tempo: o histórico da conversa, o conteúdo dos arquivos lidos, as saídas de comandos, o `CLAUDE.md`, a memória automática, as skills carregadas e as instruções do sistema ([fonte 1](#fontes)).

Isso explica comportamentos comuns:

- **Uma conversa muito longa piora as respostas.** O espaço enche com coisas que talvez nem sejam mais relevantes.
- **Ler arquivos grandes "custa" contexto.** Peça só o trecho necessário.
- **Cada sessão começa do zero.** O que não está em um arquivo de memória não atravessa sessões.

### Boas práticas

- Comece tarefas diferentes em **sessões novas**, em vez de misturar assuntos.
- No Claude Code, use `/context` para ver o que está ocupando espaço.
- Dê instruções **específicas e curtas**. Texto desnecessário consome espaço e dilui o que importa.

### Compactação

Quando o contexto está enchendo, o Claude Code **compacta** a conversa, resumindo o histórico. A documentação avisa que instruções detalhadas do começo da conversa podem se perder. O `CLAUDE.md` da raiz do projeto, por outro lado, é relido do disco depois da compactação ([fonte 1](#fontes)). Conclusão prática: **o que é importante deve estar escrito em arquivo, não só dito no chat.**

---

## 2. Duas formas de memória

| | `CLAUDE.md` | Memória automática |
|---|---|---|
| Quem escreve | **Você** | O **Claude**, durante o uso |
| Conteúdo típico | Padrões, convenções, regras do projeto | Aprendizados que ele anotou sobre o projeto |
| Carregamento | Início de cada sessão | Início de cada sessão (parte inicial do arquivo) |
| Como editar | Qualquer editor de texto | Comando `/memory` |

Como o `CLAUDE.md` funciona, segundo a documentação ([fonte 1](#fontes)):

- O Claude Code lê arquivos `CLAUDE.md` do diretório de trabalho e dos diretórios acima dele. Todos os encontrados são **somados** ao contexto, sem sobrescrever uns aos outros.
- É tratado como **contexto, não como configuração obrigatória**. A forma como você redige as instruções afeta o quanto elas são seguidas.
- A orientação é mirar em **menos de 200 linhas** por arquivo. Arquivos longos consomem contexto e reduzem a aderência.

### Como escrever um bom `CLAUDE.md`

- **Específico em vez de vago.** "Use o formato Como/Quero/Para" funciona melhor que "escreva bem".
- **Diga o que fazer e o que evitar**, com o motivo quando ajudar.
- **Só o que o Claude não adivinharia sozinho.** Não repita o óbvio.
- **Revise de tempos em tempos.** Instruções velhas ou contraditórias atrapalham.

---

## 3. Estendendo o Claude: qual recurso usar?

O Claude Code oferece vários recursos de extensão. A tabela resume a função de cada um, com base na documentação ([fonte 2](#fontes)):

| Recurso | O que é | Use quando |
|---|---|---|
| **`CLAUDE.md`** | Instruções sempre carregadas | A regra vale em **todo** trabalho no projeto |
| **Skill** | Conjunto de instruções e materiais que o Claude carrega **quando relevante** ou quando você invoca | Existe um procedimento que só se aplica a certas tarefas |
| **Subagente** | Um agente auxiliar com **contexto próprio** | Uma subtarefa gera muita informação que você não quer no contexto principal |
| **Hook** | Ação que roda **automaticamente** em pontos fixos do ciclo de vida | Algo **precisa** acontecer sempre, sem depender de o modelo lembrar |
| **MCP** | Conexão com ferramentas e dados externos | O agente precisa agir fora dos arquivos locais (veja o [Módulo 3](03-ferramentas-e-mcp.md)) |

Dois detalhes que ajudam a escolher:

- **Hooks são determinísticos.** Disparam em pontos fixos, não por decisão do modelo. Por isso servem para o que não pode falhar. Já o `CLAUDE.md` é orientação, não garantia.
- **Subagentes protegem o contexto principal.** O contexto de um subagente é separado. A contrapartida, segundo a documentação da Anthropic, é que muitos subagentes consomem substancialmente mais *tokens* ([fonte 3](#fontes)).

> A documentação também observa que o termo "comandos personalizados" (*slash commands*) hoje está unificado com as skills; arquivos antigos continuam funcionando. Nomes de recursos mudam, então confira a documentação atual.

### Exemplo: quando usar cada um (analista de sistemas)

- *"Todo requisito deve ter critérios de aceite."* → vale sempre: **`CLAUDE.md`**.
- *"Passo a passo para montar a especificação de uma integração."* → procedimento específico: **skill**.
- *"Ler 40 páginas de documentação e me devolver só um resumo das regras de negócio."* → muita informação, resultado pequeno: **subagente**.
- *"Antes de salvar qualquer arquivo, rodar a verificação de formato."* → precisa acontecer sempre: **hook**.

---

## 4. Exercício prático

1. Pegue o `CLAUDE.md` (ou as instruções de projeto) que você escreveu no exercício do Módulo 1.
2. Classifique cada linha: é regra de **sempre** (fica no `CLAUDE.md`), procedimento **ocasional** (candidata a skill) ou algo que **precisa ser garantido** (candidata a hook)?
3. Corte o que for óbvio ou repetido. Quanto sobrou?
4. Teste a versão enxuta em uma tarefa real e anote o que mudou.

---

## Resumo

- O **contexto** é limitado e enche; ele inclui conversa, arquivos, saídas e instruções.
- **Escreva em arquivo o que importa**: a compactação pode perder o que ficou só no chat.
- **`CLAUDE.md`** é memória que você controla; a **memória automática** é a que o Claude anota.
- **Skill** para procedimentos ocasionais, **subagente** para isolar tarefas pesadas, **hook** para garantir ações.

## Fontes

Consultadas em dezembro de 2026.

1. Claude Code Docs, [How Claude remembers your project](https://code.claude.com/docs/en/memory), [Explore the context window](https://code.claude.com/docs/en/context-window) e [Glossary](https://code.claude.com/docs/en/glossary)
2. Claude Code Docs, [Extend Claude Code](https://code.claude.com/docs/en/features-overview), [Extend Claude with skills](https://code.claude.com/docs/en/skills), [Create custom subagents](https://code.claude.com/docs/en/sub-agents) e [Hooks reference](https://code.claude.com/docs/en/hooks)
3. Claude Agent SDK Cookbook, [Orchestrate subagents at scale with dynamic workflows](https://platform.claude.com/cookbook/claude-agent-sdk-08-dynamic-workflows)
