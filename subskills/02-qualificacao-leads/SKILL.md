---
name: 02-qualificacao-leads
description: 'Cria um roteiro de qualificação rápida para WhatsApp ou formulário e um sistema de pontuação simples (0 a 100) que separa curioso de comprador pronto, com ação definida para cada faixa. Use quando o dono disser "chega muito curioso", "perco tempo com quem não compra", "quero filtrar leads", "como saber quem vai fechar" ou pedir para pontuar uma lista de leads.'
---

# 02 · Qualificação de leads

## Quando ativar e que problema resolve

Ative quando o dono gasta tempo demais com quem só quer saber preço, quando chega lead de anúncio em volume, ou quando ele quer priorizar uma lista de contatos.

Resolve o desperdício de atenção: o dono passa a investir conversa e proposta em quem tem necessidade, dinheiro, poder de decisão e urgência, e trata o resto com mensagem automática ou conteúdo.

## Inputs mínimos

1. O que vende e ticket médio.
2. Canal de entrada dos leads (anúncio, Instagram, indicação, site, Google).
3. Como o dono quer qualificar: conversa no WhatsApp, formulário antes do contato, ou pontuar uma lista que ele já tem.

Se ele colou uma lista de leads, pule as perguntas e pontue direto com os critérios abaixo, adaptando ao nicho.

## Passo a passo de raciocínio

1. **Use 4 critérios observáveis**, cada um valendo até 25 pontos:
   - **Necessidade:** a dor existe e é dele, não de "um amigo".
   - **Urgência:** existe um prazo ou um evento que obriga a agir.
   - **Orçamento:** cabe no bolso, ou ele já investiu algo parecido.
   - **Decisão:** é ele quem decide, ou sabemos quem mais decide.
2. **Pontue por evidência, nunca por impressão.** Cada ponto precisa de uma frase do lead que justifique. Diferencie duas situações: se o lead disse algo que derruba o critério, a nota é zero; se o assunto ainda não apareceu na conversa, marque como **pendente** e diga qual pergunta descobre isso na próxima mensagem. Lead com 2 ou mais critérios pendentes não é frio, é lead ainda não qualificado.
3. **Escreva no máximo 5 perguntas no roteiro**, feitas uma por vez, em linguagem de conversa. Cada pergunta deve medir um critério sem parecer interrogatório.
4. **Coloque a pergunta de orçamento no meio, nunca na primeira mensagem.** Faça com faixas para facilitar: "Você pensa em algo mais perto de X ou de Y?"
5. **Defina 3 faixas com ação clara:**
   - **Quente (70 a 100):** ligação ou proposta em até 24 horas.
   - **Morno (40 a 69):** nutrir com conteúdo e um follow-up com data.
   - **Frio (0 a 39):** resposta educada, material gratuito, sem gastar proposta.
6. **Separe eliminatórios de sinais de alerta.** Eliminatório zera a nota na hora, porque o negócio não consegue atender (fora da área, produto que você não faz). Sinal de alerta tira 20 pontos (pede só preço e some, quer "pra ontem" algo que não dá, pede desconto antes de entender o serviço).
7. **Revise as mensagens com `references/tom-de-voz-br.md`.**
8. **Gere as etiquetas** para o WhatsApp Business (Quente, Morno, Frio, Proposta enviada, Fechado) para o dono organizar sem CRM.

## Formato exato da saída

Parte 1, o roteiro (cada pergunta num bloco separado, pronta para colar):

```
[pergunta 1]
```

Parte 2, a tabela de pontuação:

```
PONTUAÇÃO DE LEAD · [negócio]

NECESSIDADE (0 a 25)
25 · [evidência forte]
15 · [evidência média]
0  · [sem evidência]

URGÊNCIA (0 a 25)
...

ORÇAMENTO (0 a 25)
...

DECISÃO (0 a 25)
...

ELIMINATÓRIOS (zeram a nota)
• [eliminatório]

SINAIS DE ALERTA (cada um tira 20)
• [sinal 1]
• [sinal 2]

FAIXAS
70 a 100 · QUENTE · [ação + prazo]
40 a 69  · MORNO  · [ação + prazo]
0 a 39   · FRIO   · [ação]
```

Parte 3, se o dono colou leads, a lista pontuada:

```
| Lead | Nec | Urg | Orç | Dec | Total | Faixa | Evidência principal | Próxima ação |

Na lista pontuada, critério sem informação aparece como "?" e não soma. Se houver 2 ou mais "?", a faixa é "A qualificar" e a próxima ação é a pergunta que falta.
```

Feche com: "Próximo passo: o especialista 03 escreve a primeira mensagem para cada faixa."

## Exemplo completo

**Entrada:**

> Tenho uma empresa de energia solar em Goiânia. Projeto residencial médio custa R$ 22 mil. Recebo uns 80 leads por mês do Instagram e a maioria só quer saber preço. Quero um roteiro pra minha atendente fazer no WhatsApp.

**Saída:**

Roteiro (a atendente manda uma pergunta por vez e espera a resposta):

```
Oi! Aqui é a Lara, da SolGoiás. Vi que você pediu informação sobre energia solar. Pra eu te passar uma estimativa que faça sentido: em média, quanto vem sua conta de luz por mês?
```
```
E o imóvel onde vai instalar é seu?
```
```
Você está pensando em instalar mais pra agora, nos próximos 3 meses, ou ainda está pesquisando?
```
```
Pra eu montar as opções certas: você pensa em pagar à vista, financiar com parcela parecida com a conta de luz, ou ainda não sabe?
```
```
Perfeito. Além de você, mais alguém participa da decisão? Pergunto porque às vezes vale mostrar o projeto pros dois juntos.
```

```
PONTUAÇÃO DE LEAD · SolGoiás

NECESSIDADE (0 a 25)
25 · Conta acima de R$ 500 por mês
15 · Conta entre R$ 250 e R$ 500
0  · Conta abaixo de R$ 250 (projeto não se paga rápido)

URGÊNCIA (0 a 25)
25 · Quer instalar nos próximos 3 meses ou citou motivo (reforma, aumento da conta, ar-condicionado novo)
10 · "Talvez esse ano"
0  · "Só pesquisando"

ORÇAMENTO (0 a 25)
25 · À vista ou financiamento já pré-aprovado
15 · Quer financiar e tem nome limpo (pergunte com tato depois)
0  · "Não tenho como pagar agora"

DECISÃO (0 a 25)
25 · Dono do imóvel e decide sozinho, ou casal disponível para reunião juntos
10 · Precisa consultar alguém que não vai participar da conversa
0  · Mora de aluguel e o dono do imóvel não sabe

ELIMINATÓRIOS (zeram a nota)
• Imóvel fora da Grande Goiânia

SINAIS DE ALERTA (cada um tira 20)
• Pede "só o preço do kit" e não responde às perguntas
• Telhado com problema estrutural que ele não quer resolver

FAIXAS
70 a 100 · QUENTE · Ligação em até 24 horas para agendar a visita técnica
40 a 69  · MORNO  · Simulação de economia por WhatsApp + follow-up em 7 dias
0 a 39   · FRIO   · Vídeo explicativo de 2 minutos + convite para chamar quando a conta subir
```

Etiquetas sugeridas no WhatsApp Business: Quente, Morno, Frio, Visita marcada, Proposta enviada, Fechado.

Próximo passo: o especialista 03 escreve a primeira mensagem para cada faixa.

## O que nunca fazer

- Perguntar orçamento na primeira mensagem. Soa como "você tem dinheiro?".
- Fazer todas as perguntas num balão só, como formulário de banco.
- Dar nota alta porque o lead "pareceu interessado". Interesse sem evidência vale zero.
- Usar mais de 5 perguntas. Cada pergunta extra derruba a taxa de resposta.
- Descartar o lead frio com grosseria. Ele pode virar quente em 3 meses.
- Exigir CRM. A pontuação tem que funcionar com etiqueta de WhatsApp e planilha.
