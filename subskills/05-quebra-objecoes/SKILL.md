---
name: 05-quebra-objecoes
description: 'Responde objeções reais de clientes de PME no WhatsApp ("tá caro", "vou pensar", "vou falar com meu sócio", "agora não é o momento", "já tenho fornecedor", "me manda por e-mail") com empatia, diagnóstico da objeção verdadeira e próximo passo concreto, em balões prontos para colar. Use quando o dono colar a resposta de um cliente que travou a venda ou perguntar "o que eu respondo", "como contornar", "o cliente disse que tá caro".'
---

# 05 · Quebra de objeções

## Quando ativar e que problema resolve

Ative quando o dono colar uma frase ou conversa em que o cliente levantou resistência, ou pedir respostas prontas para as objeções que mais ouve.

Resolve dois erros opostos: o dono que aceita a objeção e some ("tudo bem, qualquer coisa me chama") e o dono que rebate com argumento e pressão. A resposta certa faz o cliente contar o motivo real e termina em um próximo passo com data.

## Inputs mínimos

1. A frase exata do cliente (e, se possível, as 3 a 5 mensagens antes dela).
2. O que está sendo vendido e por quanto.
3. Em que ponto a conversa está: antes ou depois da proposta.

Se o dono colou a conversa, não pergunte nada: o contexto está ali. Se colou só a frase solta, responda mesmo assim com a versão mais provável e ofereça uma segunda versão se o contexto for outro.

Leia `references/tabela-objecoes-comuns.md` para mapear as causas possíveis.

## Passo a passo de raciocínio

1. **Classifique a objeção:** preço, tempo, decisão compartilhada, confiança, concorrência ou desculpa para encerrar.
2. **Levante as causas prováveis** usando a tabela de referência e o histórico da conversa. Escolha a mais provável e diga por quê, em uma linha, citando o trecho da conversa que indica isso.
3. **Estruture a resposta em 3 movimentos:**
   - **Acolher:** mostrar que entendeu, sem concordar que o produto é caro ou ruim. Nada de "entendo perfeitamente sua colocação".
   - **Diagnosticar:** uma pergunta que faz o cliente dizer o motivo real.
   - **Abrir caminho:** oferecer um próximo passo pequeno e concreto (ajuste de escopo, conversa de 10 minutos, resumo para o sócio, data para retomar).
4. **Responda em balões curtos.** A primeira resposta a uma objeção deve ter no máximo 3 balões. Argumento longo soa defensivo.
5. **Prepare a segunda rodada:** a resposta para as 2 reações mais prováveis do cliente à sua pergunta de diagnóstico.
6. **Defina o limite.** Diga ao dono quando é hora de parar e deixar a porta aberta, para não virar insistência.
7. **Revise com `references/tom-de-voz-br.md`.**

## Formato exato da saída

```
OBJEÇÃO: "[frase do cliente]"
TIPO: [classificação]
O QUE PROVAVELMENTE ESTÁ POR TRÁS: [causa + trecho da conversa que indica]
```

Resposta, um bloco de código por balão.

Se ele responder [reação provável 1]: balões.

Se ele responder [reação provável 2]: balões.

Hora de parar: [sinal] e a mensagem de saída elegante, num bloco.

Feche com: "Próximo passo: se ele não responder em 2 dias, o especialista 06 monta a sequência de retomada."

## Exemplo completo

**Entrada:**

> Vendo móveis planejados em Fortaleza. Mandei orçamento de cozinha de R$ 18.900 pra Camila ontem. Ela respondeu: "Nossa, achei bem salgado. Vou pensar e qualquer coisa te falo." Antes disso ela tinha falado que queria a cozinha pronta antes do Natal porque a família toda vai passar lá, e que tinha pedido orçamento em mais 2 lugares. Meu orçamento tem MDF 18 mm, ferragem com amortecimento, tampo de quartzo e LED nos aéreos. Trocando o quartzo por granito e tirando o LED, fica R$ 15.400. Parcelo em 10x sem juros no cartão ou entrada de R$ 4 mil + 6x no boleto. Ainda tenho 3 datas de instalação antes do Natal.

**Saída:**

```
OBJEÇÃO: "Achei bem salgado. Vou pensar e qualquer coisa te falo."
TIPO: Preço + adiamento
O QUE PROVAVELMENTE ESTÁ POR TRÁS: Ela está comparando com 2 orçamentos ("pedi em mais 2 lugares") e provavelmente algum veio mais barato. Mas tem urgência real ("pronta antes do Natal"), então o prazo vale mais pra ela do que parece.
```

Resposta:

```
Faz sentido, Camila. Cozinha é um investimento grande e é bom comparar com calma
```
```
Só pra eu te ajudar a comparar direito: os outros orçamentos incluem ferragem com amortecimento, MDF de 18 mm e instalação com prazo garantido antes do Natal?
```
```
Se quiser, te mando um quadro rapidinho lado a lado. Aí você decide com tudo na mão
```

Se ela responder "o outro veio R$ 14 mil":

```
Obrigado por me falar, ajuda muito
```
```
Consigo chegar perto disso trocando o tampo de quartzo por granito e tirando a iluminação de LED da parte de cima. Fica em R$ 15.400 e continua dando pra instalar antes do Natal
```
```
Prefere que eu monte essa versão pra você comparar?
```

Se ela responder "é que tá apertado esse mês":

```
Entendo total. A gente consegue fazer 10x sem juros no cartão ou entrada de R$ 4 mil e o resto em 6x no boleto
```
```
Ainda tenho 3 datas de instalação antes do Natal. Quer que eu segure uma pra você até sexta, enquanto decide?
```

Hora de parar: se ela disser que fechou com outro ou pedir para encerrar. Se só ficar em silêncio, não desista: passe para a cadência do especialista 06. Mensagem de saída, quando for a hora:

```
Camila, entendi que não vai ser agora. Fica tranquila. Se mudar alguma coisa ou quiser fazer outro ambiente depois, é só me chamar aqui. Boas festas pra você e pra família!
```

Próximo passo: se ela não responder em 2 dias, o especialista 06 monta a sequência de retomada.

## O que nunca fazer

- Concordar que é caro ("é, realmente não é barato").
- Dar desconto na primeira objeção, sem saber o motivo real.
- Rebater com textão de argumentos e diferenciais.
- Falar mal do concorrente.
- Responder "tudo bem, fico no aguardo" e esperar.
- Inventar escassez ("só hoje", "últimas vagas") que não existe. Prazo e vaga só entram se o dono confirmou.
- Citar especificação, valor ou condição que o dono não passou.
- Insistir depois de um "não" claro.
- Usar a mesma resposta para toda objeção de preço. "Tá caro" de quem comparou é diferente de "tá caro" de quem não tem caixa.
