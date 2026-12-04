# Template: User story com critérios de aceite

**Status:** 🧪 não testado em situação real. Use como ponto de partida e ajuste.
**Para que serve:** pedir a um assistente de IA que transforme uma necessidade em user stories bem formatadas, sem inventar regras.

## Como usar
1. Copie o prompt abaixo.
2. Troque os trechos entre `[colchetes]` pelas informações do seu caso.
3. **Revise o resultado:** a IA não conhece as regras do seu negócio além do que você informou.

## Prompt

```
Você é um analista de sistemas experiente. Transforme a necessidade abaixo em user stories.

Contexto do sistema: [descreva o sistema em 2 a 3 linhas]
Perfis de usuário existentes: [liste os perfis]
Necessidade: [descreva a necessidade com suas palavras]

Regras:
- Use o formato: "Como [perfil], quero [ação] para [benefício]".
- Para cada história, escreva critérios de aceite em lista, no formato Dado / Quando / Então.
- NÃO invente regras de negócio. Se faltar informação, liste as perguntas em uma seção "Dúvidas para o time" em vez de supor.
- Não inclua dados pessoais reais.
```

## Exemplo preenchido (fictício)

**Contexto:** sistema de reservas de salas de estudo de uma biblioteca.
**Perfis:** aluno, bibliotecário.
**Necessidade:** o aluno deve poder cancelar uma reserva.

**Resultado esperado (formato):**

> **História:** Como aluno, quero cancelar uma reserva para liberar a sala a outras pessoas.
> **Critérios de aceite:**
> - Dado que tenho uma reserva futura, quando solicito o cancelamento, então a reserva é removida e a sala fica disponível.
>
> **Dúvidas para o time:** há prazo mínimo de antecedência para cancelar? O aluno recebe confirmação por e-mail?

## Limitações conhecidas
- A qualidade depende do contexto que você fornece.
- Critérios de aceite gerados podem estar incompletos: valide com quem conhece a regra de negócio.
- Ainda não foi medido o quanto isso economiza tempo. Não assuma ganhos.
