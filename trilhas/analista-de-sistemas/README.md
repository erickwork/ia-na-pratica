# Trilha: Analista de Sistemas

**Autor:** [Erick Silva](https://github.com/erickwork), analista de sistemas
**Status:** 🚧 estrutura publicada; exemplos reais do autor **ainda serão adicionados**
**Pré-requisito:** ter lido os [Fundamentos](../../fundamentos/README.md)

Esta trilha mostra como aplicar IA e agentes às tarefas do dia a dia de quem faz análise de sistemas. Ela segue o [modelo de trilha](../_modelo-de-trilha/README.md) do projeto.

> **Transparência:** os cenários abaixo são **genéricos e fictícios**. Os campos "Registro do autor" ficam vazios até que o autor execute e documente cada exercício. Nada nesta página é resultado medido.

---

## 1. Tarefas do dia a dia onde a IA pode ajudar

| # | Tarefa | Nível de autonomia | Template |
|---|---|---|---|
| 1 | Transformar necessidades em user stories | Chatbot | [User story](../../templates/requisitos/user-story-com-criterios-de-aceite.md) |
| 2 | Organizar anotações em ata de reunião | Chatbot | [Ata](../../templates/documentacao/ata-de-reuniao.md) |
| 3 | Manter padrões em todo o projeto de documentação | Agente com `CLAUDE.md` | [`CLAUDE.md`](../../templates/claude-md/analista-de-sistemas.md) |
| 4 | Investigar uma inconsistência lendo vários documentos | Agente | (a criar) |
| 5 | Revisar um documento procurando lacunas e contradições | Chatbot ou agente | (a criar) |

O nível de autonomia segue o [Módulo 1](../../fundamentos/01-do-chatbot-ao-agente.md): comece pelo mais simples que resolve.

---

## 2. Exercícios

Faça com **dados fictícios ou públicos**. Em cada um, você compara o resultado com e sem apoio da IA e registra o que precisou corrigir.

### Exercício 1: user stories
1. Escolha uma necessidade fictícia (por exemplo, "o usuário precisa recuperar a senha").
2. Use o template de user story.
3. Liste as **dúvidas** que a IA levantou. Eram perguntas boas? Faltou alguma?
4. **Registro do autor:** _(a preencher)_

### Exercício 2: ata de reunião
1. Escreva anotações soltas de uma reunião inventada, incluindo falhas de propósito (sem responsável ou prazo).
2. Use o template de ata.
3. Verifique se a IA escreveu "não informado" ou se **inventou** responsáveis.
4. **Registro do autor:** _(a preencher)_

### Exercício 3: `CLAUDE.md` do projeto
1. Monte uma pasta de projeto fictícia com 2 ou 3 documentos curtos.
2. Crie o `CLAUDE.md` com o template.
3. Peça a mesma tarefa com e sem o arquivo e compare, como no exercício do [Módulo 1](../../fundamentos/01-do-chatbot-ao-agente.md).
4. **Registro do autor:** _(a preencher)_

### Exercício 4: investigação com agente
1. Prepare 3 documentos fictícios com uma contradição escondida entre eles.
2. Peça a um agente que encontre inconsistências e **cite o trecho** de cada uma.
3. Confira se cada citação existe de verdade.
4. **Registro do autor:** _(a preencher)_

---

## 3. Cuidados e limites

O que **não** delegar integralmente à IA em análise de sistemas:

- **Decisões de regra de negócio.** A IA sugere; quem conhece o negócio decide.
- **Levantamento direto com pessoas.** Entrevistas e validações com usuários não se substituem.
- **Conteúdo confidencial.** Documentos reais de clientes e de empresas só com autorização expressa. Veja o [Módulo 4](../../fundamentos/04-seguranca-e-revisao.md).
- **Aprovação final.** Todo documento gerado por IA precisa de revisão humana antes de circular.

Erros típicos a observar: regras inventadas, critérios de aceite incompletos, resumos que perdem exceções, citações de documentos que não existem.

---

## 4. Fontes

As fontes técnicas estão nos módulos de [Fundamentos](../../fundamentos/README.md). Boas práticas de análise de requisitos devem ser confrontadas com as referências da sua organização.
