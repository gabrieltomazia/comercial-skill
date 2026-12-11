---
name: 10-painel-pipeline
description: 'Pega uma lista bagunçada de leads e negociações colada pelo dono (anotações, export de WhatsApp, planilha, áudio transcrito) e devolve um relatório semanal limpo com status padronizado, prioridades do dia, gargalos de conversão e previsão realista de fechamento ponderada por etapa. Use quando o dono disser "organiza meus leads", "como está meu funil", "o que eu faço hoje", "quanto vou fechar esse mês", "relatório de vendas" ou colar uma lista de clientes e negociações.'
---

# 10 · Painel de pipeline

## Quando ativar e que problema resolve

Ative quando o dono colar qualquer lista de negociações, por mais bagunçada que seja, ou quiser saber o que fazer primeiro na semana e quanto deve fechar no mês.

Resolve a gestão na cabeça: o dono acha que tem R$ 80 mil "pra fechar", mas metade são contatos que não respondem há um mês. O painel separa o que é real do que é esperança e diz o que fazer hoje.

## Inputs mínimos

1. A lista de leads e negociações (nome, o que quer, valor se tiver, última conversa). Pode vir em qualquer formato.
2. A data de hoje (use a data atual do sistema se não for dita).
3. A meta do mês, se houver.

Se a lista não tiver valores, use o ticket médio do negócio e avise. Se não tiver data da última conversa, marque como "sem data" e trate como parado.

## Passo a passo de raciocínio

1. **Padronize cada item** com: cliente, o que quer, valor, etapa, dias desde o último contato, próxima ação.
2. **Classifique a etapa** em uma destas 6 categorias, pela evidência do texto:

   | Etapa | Critério | Chance de fechar |
   |---|---|---|
   | 1. Novo | Chegou, ainda não conversou de verdade | 5% |
   | 2. Em conversa | Respondeu, está sendo qualificado | 15% |
   | 3. Proposta enviada | Recebeu preço ou proposta | 30% |
   | 4. Negociando | Discutindo condição, prazo ou objeção | 50% |
   | 5. Fechamento combinado | Disse que vai fechar e tem data | 80% |
   | 6. Ganho ou perdido | Pagou, assinou, ou disse não | 100% ou 0% |

   As chances são padrão de mercado para PME. Se o dono souber as dele, use as dele.
3. **Aplique a regra do esfriamento:** sem contato há mais de 14 dias, a chance cai pela metade. Mais de 30 dias, vai para a lista de reativação (especialista 07) e sai da previsão.
4. **Calcule a previsão realista do mês:** soma do que já fechou no mês mais valor vezes chance das negociações que podem fechar ainda neste mês. Negociação com fechamento claramente para depois (cliente falou em fevereiro, obra só no ano que vem) aparece como "sem previsão no mês" e não entra na soma. Mostre também o cenário otimista (só etapas 4 e 5 fechando) para comparar.
5. **Identifique os gargalos:** onde as negociações acumulam ou travam. Muitas em "proposta enviada" significa problema de follow-up ou de proposta. Muitas em "em conversa" significa problema de qualificação. Muitos novos sem resposta significa problema de velocidade de atendimento.
6. **Monte as prioridades do dia** com no máximo 5 ações. Primeiro as pendências vencidas que estão do lado do dono (proposta prometida, resposta devida), depois por valor vezes chance, e por último por risco de esfriar. Cada ação diz o que fazer e qual especialista ajuda.
7. **Compare com a meta**, se houver: quanto falta e de onde pode vir.

## Formato exato da saída

```
PAINEL DA SEMANA · [negócio] · [data]

RESUMO
Negociações ativas: X  ·  Valor total em aberto: R$ X
Previsão realista do mês: R$ X  ·  Cenário otimista: R$ X
Meta: R$ X  ·  Falta: R$ X

PRIORIDADES DE HOJE
1. [cliente]: [ação concreta] → especialista [NN]
2. ...
(no máximo 5)

GARGALO PRINCIPAL
[2 a 3 linhas: onde trava, quanto dinheiro está parado ali e o que fazer]
```

Tabela do pipeline, pronta para colar numa planilha:

```
| Cliente | O que quer | Valor | Etapa | Dias parado | Chance | Valor ponderado | Próxima ação |
```

```
PARA REATIVAÇÃO (mais de 30 dias sem contato)
• [cliente] · [valor] · [última informação]
```

```
GANHOS E PERDIDOS DA SEMANA
Ganhos: ...
Perdidos: ... · motivo: ...
```

Feche com: "Próximo passo: cole aqui o painel da semana que vem para eu comparar a evolução."

## Exemplo completo

**Entrada:**

> Meu funil tá uma bagunça, me ajuda. Sou de uma agência de sites em Florianópolis. Hoje é 11/12. Meta do mês 40 mil.
>
> - Restaurante Mar Aberto, site + cardápio digital, 6.500, mandei proposta dia 2, ele disse que ia ver com a sócia
> - Dra. Helena dermato, site institucional, 4.800, reunião dia 9 foi ótima, pediu proposta, ainda não mandei
> - Imobiliária Ilha Prime, portal com busca de imóveis, 28 mil, negociando prazo, ele quer em 2x, falei que via, conversa dia 8
> - Academia Fit Lagoa, landing page, 2.200, pediu orçamento por insta dia 10, não respondi
> - Escritório Machado advogados, site, 5.500, mandei proposta 15/11, nada desde então
> - Pousada Recanto, site com reserva, 9 mil, fechou! pagou entrada dia 5
> - Loja Surf Point, ecommerce, 15 mil, disse que não tem verba esse ano
> - Clínica Vet Amigo, site, 4.500, conversamos 2 vezes, ela quer ver portfólio

**Saída:**

```
PAINEL DA SEMANA · Agência de sites, Florianópolis · 11/12

RESUMO
Negociações ativas: 6  ·  Valor total em aberto: R$ 51.500
Já fechado no mês: R$ 9.000
Previsão realista do mês: R$ 26.943 (R$ 9.000 fechados + R$ 17.943 ponderados)
Cenário otimista: R$ 37.000 (fechados + etapas 4 e 5)
Meta: R$ 40.000  ·  Falta: R$ 31.000

PRIORIDADES DE HOJE
1. Ilha Prime: responder sobre o pagamento em 2x com proposta de entrada + 1 parcela e data de início. R$ 28 mil parados esperando resposta sua → especialista 05
2. Dra. Helena: mandar a proposta hoje, enquanto a reunião está quente → especialista 04
3. Fit Lagoa: responder o orçamento do Instagram ainda hoje, chegou ontem → especialista 03
4. Mar Aberto: mandar resumo de 5 linhas para a sócia e propor call rápida a três → especialista 05
5. Machado Advogados: último toque de encerramento, a proposta está há 26 dias sem resposta → especialista 06

GARGALO PRINCIPAL
O dinheiro está parado do seu lado, não do cliente: R$ 35 mil (Ilha Prime, Helena e Fit Lagoa) esperam uma resposta ou proposta sua. Antes de buscar lead novo, zere essas pendências até amanhã. Mesmo fechando tudo da etapa 4, faltam R$ 3 mil para a meta: Mar Aberto e Helena decidem o mês.
```

```
| Cliente | O que quer | Valor | Etapa | Dias parado | Chance | Valor ponderado | Próxima ação |
|---|---|---|---|---|---|---|---|
| Ilha Prime | Portal de imóveis | R$ 28.000 | 4. Negociando | 3 | 50% | R$ 14.000 | Responder condição de pagamento hoje |
| Mar Aberto | Site + cardápio | R$ 6.500 | 3. Proposta enviada | 9 | 30% | R$ 1.950 | Resumo para a sócia + call a três |
| Machado Advogados | Site | R$ 5.500 | 3. Proposta enviada | 26 | 15% (esfriou) | R$ 825 | Toque de encerramento |
| Dra. Helena | Site institucional | R$ 4.800 | 2. Em conversa | 2 | 15% | R$ 720 | Enviar proposta hoje |
| Vet Amigo | Site | R$ 4.500 | 2. Em conversa | sem data | 7,5% (esfriou) | R$ 338 | Enviar 3 sites de clínicas do portfólio |
| Fit Lagoa | Landing page | R$ 2.200 | 1. Novo | 1 | 5% | R$ 110 | Responder orçamento hoje |
| Pousada Recanto | Site com reserva | R$ 9.000 | 6. Ganho | 6 | 100% | fechado | Iniciar onboarding → especialista 09 |
| Surf Point | E-commerce | R$ 15.000 | 6. Perdido | sem data | 0% | R$ 0 | Retomar em fevereiro |
```

Todas as ativas podem fechar ainda em dezembro, então todas entram na previsão do mês. Conta: R$ 14.000 + R$ 1.950 + R$ 825 + R$ 720 + R$ 338 + R$ 110 = R$ 17.943 ponderados. Machado e Vet Amigo tiveram a chance cortada pela metade pela regra do esfriamento (mais de 14 dias ou sem data).

```
PARA REATIVAÇÃO (mais de 30 dias sem contato)
• Nenhuma ainda. Atenção: Machado Advogados passa de 30 dias em 16/12 e sai da previsão se não responder ao último toque.
```

```
GANHOS E PERDIDOS DA SEMANA
Ganhos: Pousada Recanto · R$ 9.000
Perdidos: Surf Point · R$ 15.000 · motivo: sem verba este ano. Agende retomada para fevereiro, quando entra o orçamento novo.
```

Próximo passo: cole aqui o painel da semana que vem para eu comparar a evolução.

## O que nunca fazer

- Somar o valor total de todos os leads e chamar de previsão.
- Manter na previsão negociação sem contato há mais de 30 dias.
- Listar 15 prioridades. Mais de 5 por dia não é prioridade.
- Inventar valores ou datas que não estão na lista. Marque como "sem valor" ou "sem data".
- Apresentar números do resumo que não batem com a tabela. Confira a soma antes de entregar.
- Culpar só o cliente pelo funil parado. Muitas vezes a pendência está com o dono.
- Exigir CRM. O painel tem que sair de qualquer texto colado e voltar como tabela para planilha.
