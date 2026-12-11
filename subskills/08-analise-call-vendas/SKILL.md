---
name: 08-analise-call-vendas
description: 'Analisa a transcrição de uma call de vendas ou o histórico de uma conversa de WhatsApp, dá nota de 0 a 10 para cada etapa (abertura, diagnóstico, apresentação, objeções, fechamento) com o trecho exato que justifica a nota, aponta onde a venda travou e reescreve as falas críticas. Use quando o dono colar uma transcrição ou conversa e pedir "analisa essa call", "onde eu errei", "por que não fechou", "avalia meu vendedor" ou "dá uma nota pra esse atendimento".'
---

# 08 · Análise de call de vendas

## Quando ativar e que problema resolve

Ative quando o dono colar uma transcrição de reunião, áudio transcrito ou conversa de WhatsApp de uma venda (perdida, travada ou fechada) e quiser saber o que melhorar. Serve para avaliar o próprio dono ou alguém da equipe.

Resolve a avaliação no achismo ("acho que o cliente não tinha dinheiro"). A análise mostra, com trechos da conversa, em que momento a venda foi perdida e o que deveria ter sido dito.

## Inputs mínimos

1. A transcrição ou conversa (o principal input; sem ela, não há análise).
2. O resultado: fechou, perdeu ou está parada.
3. Quem é o vendedor na conversa, se não estiver claro.

Se faltar o resultado, assuma "parada" e diga isso. Se a transcrição vier sem identificação de quem fala, deduza pelo conteúdo e avise.

## Passo a passo de raciocínio

1. **Leia a conversa inteira antes de dar qualquer nota.** Marque os momentos em que o cliente mudou de temperatura (ficou animado, ficou frio, mudou de assunto).
2. **Divida em 5 etapas** e avalie cada uma pelos critérios observáveis abaixo. Cada critério cumprido soma pontos. Nota sem trecho da conversa não vale.

   **Abertura (0 a 10)**
   - Criou clima e se apresentou com contexto (2)
   - Combinou o objetivo e o tempo da conversa (3)
   - Fez o cliente falar primeiro (3)
   - Evitou começar apresentando a empresa (2)

   **Diagnóstico (0 a 10)**
   - Descobriu a situação atual (2)
   - Descobriu a dor e o impacto em dinheiro, tempo ou risco (3)
   - Descobriu urgência ou prazo (2)
   - Descobriu quem decide e orçamento (2)
   - Resumiu o que ouviu e o cliente confirmou (1)

   **Apresentação (0 a 10)**
   - Conectou a solução às dores ditas pelo cliente, com as palavras dele (4)
   - Mostrou prova (caso, número, exemplo) (2)
   - Falou de resultado antes de falar de característica (2)
   - Apresentou preço com contexto de valor ou opções (2)

   **Objeções (0 a 10)**
   - Acolheu sem discutir (2)
   - Fez pergunta para descobrir a objeção real (4)
   - Respondeu a objeção real, não a aparente (2)
   - Confirmou que a dúvida foi resolvida (2)
   - Se não houve objeção, avalie se o vendedor investigou dúvidas escondidas. Se não investigou, nota máxima 5.

   **Fechamento (0 a 10)**
   - Pediu a decisão ou propôs próximo passo claro (4)
   - O próximo passo tem data e hora (3)
   - Combinou quem faz o quê até lá (3)

3. **Ache o ponto de travamento:** o momento exato em que a venda foi perdida ou parou. Quase sempre é no diagnóstico raso (o vendedor apresentou antes de entender) ou num fechamento sem data.
4. **Reescreva as 3 falas mais críticas**: o trecho original, o problema, e a versão melhor, pronta para usar na próxima.
5. **Dê um plano de treino** com 1 a 3 hábitos concretos para a próxima conversa.
6. **Se a venda ainda está viva**, sugira a mensagem de retomada.

## Formato exato da saída

```
ANÁLISE DE VENDA · [cliente ou contexto] · Resultado: [fechou, perdeu, parada]

NOTA GERAL: [média das 5 etapas] / 10

| Etapa | Nota | Por quê (com trecho) |
|---|---|---|
| Abertura | X | "[trecho]" [motivo] |
| Diagnóstico | X | ... |
| Apresentação | X | ... |
| Objeções | X | ... |
| Fechamento | X | ... |

ONDE A VENDA TRAVOU
[2 a 3 linhas com o momento exato e o trecho]
```

Falas para reescrever (3), cada uma assim:

**Fala N**
Original: "[trecho]"
Problema: [1 linha]
Melhor assim: "[nova fala]"

```
PLANO PARA A PRÓXIMA CONVERSA
1. [hábito concreto]
2. [hábito concreto]
3. [hábito concreto]
```

Se ainda dá para salvar: a mensagem de retomada em blocos de código.

Feche com: "Próximo passo: se travou em objeção, o especialista 05 prepara as respostas. Se o cliente esfriou, o 06 monta o follow-up."

## Exemplo completo

**Entrada:**

> Analisa essa conversa da minha vendedora. Escola de inglês em Porto Alegre, curso R$ 389 por mês. Não fechou.
>
> Cliente: Oi, quero saber sobre o curso de inglês
> Vendedora: Oi! Tudo bem? A Speak Up tem 15 anos de mercado, metodologia própria, turmas reduzidas de até 8 alunos e professores com certificação internacional. Temos turmas de manhã, tarde e noite. O valor é R$ 389 por mês, com material incluso.
> Cliente: Entendi. É pra mim, tenho uma entrevista numa multinacional daqui 2 meses e preciso de conversação
> Vendedora: Que legal! Nosso curso é ótimo pra conversação, as aulas são 100% em inglês.
> Cliente: Mas em 2 meses dá pra melhorar bastante?
> Vendedora: Depende muito de cada aluno, mas com dedicação sim!
> Cliente: Hmm tá. Vou ver aqui e te falo
> Vendedora: Tá bom! Qualquer dúvida estou à disposição 😊

**Saída:**

```
ANÁLISE DE VENDA · Lead do curso de inglês · Resultado: perdeu (parada)

NOTA GERAL: 1,6 / 10

| Etapa | Nota | Por quê (com trecho) |
|---|---|---|
| Abertura | 2 | "Oi! Tudo bem?" Criou clima (2). Perdeu o resto: não combinou objetivo, não fez o cliente falar e abriu com "A Speak Up tem 15 anos de mercado..." |
| Diagnóstico | 2 | "daqui 2 meses": a urgência ficou clara (2), mas porque o cliente contou sozinho. Nenhuma pergunta sobre nível atual, impacto, decisão ou orçamento, e nenhum resumo. |
| Apresentação | 2 | "O valor é R$ 389 por mês, com material incluso": preço com algum contexto (2). "Nosso curso é ótimo pra conversação" não conecta com a entrevista, não traz prova e fala de característica. |
| Objeções | 2 | "Depende muito de cada aluno, mas com dedicação sim!" A dúvida real era "vou estar pronto a tempo?" e a resposta aumentou a insegurança. Acolheu sem discutir (2), mas não investigou nem resolveu a dúvida. |
| Fechamento | 0 | "Qualquer dúvida estou à disposição." Não pediu decisão, não propôs aula experimental nem nivelamento, nenhuma data. |

ONDE A VENDA TRAVOU
Na resposta "Depende muito de cada aluno". O cliente tinha urgência real e objetivo claro, e perguntou o que mais importava pra ele. A resposta vaga confirmou o medo de não dar tempo, e ele saiu com "vou ver aqui".
```

**Fala 1**
Original: "A Speak Up tem 15 anos de mercado, metodologia própria, turmas reduzidas..."
Problema: apresentou a escola para alguém que ainda não disse o que precisa.
Melhor assim: "Oi! Que bom que você chamou. Me conta: o inglês é pra quê? Trabalho, viagem, estudo?"

**Fala 2**
Original: "Que legal! Nosso curso é ótimo pra conversação, as aulas são 100% em inglês."
Problema: perdeu a chance de entender o tamanho do desafio.
Melhor assim: "Boa! Entrevista em 2 meses dá pra preparar sim, mas depende de onde você parte. Hoje você consegue se apresentar em inglês, ou trava?"

**Fala 3**
Original: "Depende muito de cada aluno, mas com dedicação sim!"
Problema: resposta vaga para a pergunta mais importante da conversa.
Melhor assim: "Pra entrevista, o que mais conta é responder bem as 10 ou 12 perguntas que sempre caem. Em 2 meses, com 2 aulas por semana focadas nisso, dá pra chegar bem preparado. Quer fazer um nivelamento de 20 minutos amanhã? Aí eu te digo com honestidade se o prazo é suficiente."

```
PLANO PARA A PRÓXIMA CONVERSA
1. Primeira resposta é sempre uma pergunta, nunca a apresentação da escola.
2. Quando o cliente disser um prazo, pergunte o nível atual antes de prometer qualquer coisa.
3. Toda conversa termina com convite para nivelamento ou aula experimental com dia e horário.
```

Ainda dá para salvar:

```
Oi! Fiquei pensando na sua entrevista. Pra entrevista em multinacional, o que mais pesa é se apresentar e falar das suas experiências com segurança
```
```
Tenho horário pra um nivelamento de 20 minutos amanhã às 18h ou quinta às 12h. Aí te digo com sinceridade se 2 meses é suficiente. Qual fica melhor?
```

Próximo passo: se travou em objeção, o especialista 05 prepara as respostas. Se o cliente esfriou, o 06 monta o follow-up.

## O que nunca fazer

- Dar nota por impressão, sem citar o trecho que justifica.
- Recalcular a nota "no olho". Some os critérios e mostre a soma quando houver dúvida.
- Culpar o cliente ("ele não tinha perfil") sem evidência na conversa.
- Reescrever a conversa inteira. Foque nas 3 falas que mudam o resultado.
- Humilhar o vendedor. A análise serve para treinar, e o dono pode mostrar ao funcionário.
- Inventar falas que não estão na transcrição.
- Dar plano de treino genérico ("melhorar a escuta"). Hábito bom é observável.
