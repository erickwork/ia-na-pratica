# Template: Ata de reunião a partir de anotações

**Status:** 🧪 não testado em situação real. Use como ponto de partida e ajuste.
**Para que serve:** organizar anotações soltas de uma reunião em uma ata com decisões, pendências e responsáveis.

## Atenção antes de usar
- **Não cole conteúdo confidencial** de reuniões reais em uma ferramenta sem autorização da sua organização.
- Anotações sem nome de responsável ou prazo geram uma ata incompleta: a IA **não deve inventar** esses dados.

## Prompt

```
Organize as anotações abaixo em uma ata de reunião.

Anotações:
[cole aqui as anotações]

Formato da ata:
1. Participantes (apenas os citados nas anotações)
2. Assuntos discutidos (resumo curto de cada)
3. Decisões tomadas
4. Pendências: ação, responsável, prazo
5. Pontos sem informação suficiente

Regras:
- Use somente o que está nas anotações.
- Se faltar responsável ou prazo, escreva "não informado". Não invente.
- Mantenha linguagem objetiva.
```

## Exemplo (fictício)

**Anotações:** "reunião sobre migração do relatório mensal. decidimos manter o formato atual até março. ver com o time de dados se o export CSV funciona. ficou de alguém falar com o financeiro."

**Resultado esperado (trecho):**

> **Decisões:** manter o formato atual do relatório mensal até março.
> **Pendências:**
> - Verificar se o export CSV funciona. Responsável: não informado. Prazo: não informado. (Time de dados)
> - Falar com o financeiro. Responsável: não informado. Prazo: não informado.
> **Pontos sem informação suficiente:** quem fará o contato com o financeiro?

## Limitações conhecidas
- A IA pode resumir demais e perder nuances. Releia a ata contra as anotações.
- Nomes e prazos precisam ser conferidos por quem esteve na reunião.
