# Glossário

Termos de IA explicados de forma simples, em ordem alfabética. Os exemplos usam o **Claude** quando faz sentido.

> Ferramentas de IA mudam rápido. Termos ligados a produtos específicos (como o Claude Code) refletem a documentação oficial consultada em dezembro de 2026. Se algo estiver desatualizado, abra uma *issue*.

---

### Agente
Sistema em que o modelo de IA **escolhe os próprios passos** e usa ferramentas em ciclo até concluir uma tarefa. A Anthropic o resume como "modelos de linguagem usando ferramentas de forma autônoma, em um ciclo". Veja o [Módulo 1](fundamentos/01-do-chatbot-ao-agente.md).

### Alucinação
Quando o modelo produz uma informação **falsa com aparência de verdadeira**: um dado inventado, uma fonte que não existe, uma regra que ninguém definiu. Por isso a revisão humana é essencial, principalmente em fatos, números e citações.

### Chatbot
Programa que conversa com você, respondendo a uma mensagem por vez. Quem decide o próximo passo é a pessoa. É o nível mais simples de uso de IA.

### Compactação (*compaction*)
No Claude Code, o processo de **resumir a conversa** quando a janela de contexto está enchendo. Ajuda a continuar trabalhando, mas detalhes do início da conversa podem se perder. Instruções guardadas em arquivos do projeto são relidas do disco depois da compactação.

### Contexto
Tudo o que o modelo "tem diante dos olhos" em um momento: a conversa, os arquivos lidos, os resultados de ferramentas e as instruções. É a memória de trabalho do modelo e tem tamanho limitado.

### `CLAUDE.md`
Arquivo de texto onde você escreve instruções e informações sobre o seu projeto para o Claude Code. É lido no início de cada sessão e entra no contexto. É **contexto**, não regra rígida: o Claude tenta segui-lo, mas não há garantia de obediência.

### Ferramenta (*tool*)
Função que o modelo pode acionar para agir no mundo: ler um arquivo, pesquisar na web, consultar um banco, criar um registro. É o que diferencia um agente de um chatbot que só gera texto.

### Fluxo (*workflow*)
Sequência de etapas em **ordem fixa**, definida de antemão por quem escreveu o código. É mais previsível que um agente e adequado para tarefas bem definidas.

### Janela de contexto
O limite de quanto contexto o modelo consegue considerar de uma vez. Quando enche, é preciso resumir, descartar ou recomeçar. Veja *Contexto* e *Compactação*.

### LLM (modelo de linguagem de grande porte)
Sigla de *Large Language Model*. É o tipo de modelo por trás de chatbots como o Claude: treinado com muito texto para entender e gerar linguagem.

### MCP (Model Context Protocol)
Padrão aberto, criado na Anthropic, para conectar aplicações de IA a sistemas externos (dados, ferramentas, fluxos). A documentação o compara a uma porta USB-C: um encaixe padrão em vez de uma conexão sob medida para cada ferramenta.

### Memória
Informação que sobrevive de uma conversa ou sessão para outra. Em geral, **o modelo não lembra sozinho**: a memória vem de arquivos de instruções, de recursos de memória da ferramenta ou de resumos guardados.

### Modelo
O "cérebro" de IA em si, como as versões do Claude. O mesmo modelo pode aparecer em vários produtos (chat, Claude Code, API).

### Permissão
Autorização para o agente executar certa ação (ler um arquivo, rodar um comando, acessar um serviço). Princípio de segurança: **dar o mínimo necessário** e liberar mais aos poucos.

### Prompt
O texto que você envia ao modelo: pergunta, instrução, exemplos, contexto. A qualidade do prompt influencia muito a qualidade da resposta.

### *Prompt injection*
Ataque em que um texto externo (uma página, um e-mail, um documento) contém **instruções escondidas** para manipular o modelo. É um risco real quando o agente lê conteúdo de fontes que você não controla.

### RAG (*Retrieval-Augmented Generation*)
Técnica em que o sistema **busca informações relevantes** em uma base de documentos e as coloca no contexto antes de o modelo responder. Ajuda o modelo a responder com base em material específico, sem precisar tê-lo "decorado".

### Sessão
Uma conversa ou execução contínua com a ferramenta. No Claude Code, cada sessão começa com um contexto novo.

### Subagente
Um agente auxiliar, chamado por outro agente para cuidar de uma parte da tarefa, com contexto próprio. Útil para dividir trabalho, mas costuma consumir mais *tokens*.

### Token
Pedaço de texto (uma palavra, parte de uma palavra ou pontuação) que o modelo usa como unidade para ler e escrever. Limites de contexto e custos de uso são medidos em tokens.
