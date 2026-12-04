# Template: `CLAUDE.md` para trabalho de análise de sistemas

**Status:** 🧪 não testado em situação real. Este é um ponto de partida: adapte ao seu projeto e teste antes de confiar.
**Para que serve:** dar ao Claude Code o contexto e as regras de um projeto de documentação e análise, para não repetir as mesmas instruções a cada sessão.

Lembretes do [Módulo 2](../../fundamentos/02-contexto-e-memoria.md):
- O `CLAUDE.md` é **contexto, não regra rígida**.
- Mantenha curto (a orientação oficial é menos de 200 linhas).
- Inclua apenas o que o Claude não adivinharia sozinho.

## Como usar
1. Crie um arquivo chamado `CLAUDE.md` na raiz da pasta do projeto.
2. Cole o modelo abaixo e substitua os `[colchetes]`.
3. Apague o que não se aplica.

## Modelo

```markdown
# Contexto do projeto
[Nome do sistema]: [uma frase sobre o que faz e para quem].

# Como trabalhar aqui
- Documentos de requisitos ficam em `[pasta]`.
- Escreva requisitos no formato "Como [perfil], quero [ação] para [benefício]".
- Todo requisito tem critérios de aceite em lista (Dado / Quando / Então).

# Regras importantes
- Não invente regras de negócio. Quando faltar informação, pergunte.
- Cite o documento de origem de cada regra usada.
- Não inclua dados pessoais reais nem credenciais em nenhum arquivo.

# Estilo
- Português do Brasil, linguagem objetiva.
- Termos do domínio: [liste 3 a 5 termos e o significado no seu contexto].

# Antes de concluir uma tarefa
- Liste as suposições feitas.
- Liste as dúvidas para o time.
```

## Limitações conhecidas
- Não foi medido o efeito real em um projeto. O que se sabe, pela documentação oficial, é que instruções curtas e específicas funcionam melhor que longas e vagas.
- Teste comparando a mesma tarefa com e sem o arquivo (exercício do [Módulo 1](../../fundamentos/01-do-chatbot-ao-agente.md)).
