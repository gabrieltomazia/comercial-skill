# Comercial Skill

**10 especialistas em vendas dentro de 1 única skill do Claude, feita para dono de pequena e média empresa brasileira que vende pelo WhatsApp.**

Você cola a conversa do cliente, a lista de leads bagunçada ou a anotação da reunião. A skill descobre qual especialista chamar e devolve a resposta pronta para copiar e colar no WhatsApp, na proposta ou na planilha.

Sem curso, sem CRM, sem corporativês. Só o que um bom diretor comercial faria se estivesse do seu lado.

## O que tem dentro

| # | Especialista | Você cola ou pede | Você recebe |
|---|---|---|---|
| 01 | Diagnóstico de cliente ideal | "Não sei quem é meu cliente" | Cliente ideal, dor urgente, gatilhos de compra, promessa e diferencial em 1 página |
| 02 | Qualificação de leads | "Chega muito curioso" | Roteiro de perguntas para WhatsApp + pontuação de 0 a 100 com ação por faixa |
| 03 | Abordagem no WhatsApp | Um lead novo de anúncio, indicação ou prospecção | Primeira mensagem em balões curtos, 2 variações e roteiro de áudio |
| 04 | Proposta e orçamento | Notas soltas da reunião | Proposta com custo do problema, 3 opções, escopo, prazo e mensagem de envio |
| 05 | Quebra de objeções | "Tá caro", "vou pensar", "vou ver com meu sócio" | Diagnóstico da objeção real + resposta pronta + plano para a resposta dele |
| 06 | Follow-up inteligente | Proposta sem resposta há dias | Cadência de 5 a 7 toques, cada um com motivo novo. Proibido "sumiu?" |
| 07 | Reativação de base | Lista de clientes antigos e orçamentos parados | Sequências por segmento + ritmo de envio seguro para não bloquear o número |
| 08 | Análise de call | Transcrição de call ou conversa de WhatsApp | Nota de 0 a 10 por etapa com trecho que justifica, onde travou e falas reescritas |
| 09 | Pós-venda e indicação | "Acabei de fechar" | Onboarding, pedido de depoimento no pico de satisfação e indicação com mensagem pronta |
| 10 | Painel de pipeline | Lista bagunçada de negociações | Relatório da semana, 5 prioridades do dia, gargalo e previsão realista do mês |

### Como os especialistas conversam entre si

```
01 Diagnóstico → 02 Qualificação → 03 Abordagem → 04 Proposta → 05 Objeções → 06 Follow-up → 09 Pós-venda
                                                                                     ↓
                                    10 Painel (toda semana)              07 Reativação (todo mês)
                                    08 Análise de call (sempre que perder uma venda boa)
```

Se você chegar com um pedido amplo ("quero vender mais", "meu comercial está travado"), a skill faz no máximo 3 perguntas (o que vende, ticket médio e onde trava) e te diz a sequência certa de especialistas, já executando o primeiro.

## Estrutura

```
comercial-skill/
├── README.md
├── LICENSE
├── SKILL.md                      ← roteador que escolhe o especialista
├── subskills/
│   ├── 01-diagnostico-icp/SKILL.md
│   ├── 02-qualificacao-leads/SKILL.md
│   ├── 03-abordagem-whatsapp/SKILL.md
│   ├── 04-proposta-orcamento/SKILL.md
│   ├── 05-quebra-objecoes/SKILL.md
│   ├── 06-followup-inteligente/SKILL.md
│   ├── 07-reativacao-base/SKILL.md
│   ├── 08-analise-call-vendas/SKILL.md
│   ├── 09-pos-venda-indicacao/SKILL.md
│   └── 10-painel-pipeline/SKILL.md
└── references/
    ├── tom-de-voz-br.md
    ├── tabela-objecoes-comuns.md
    └── template-proposta.md
```

O Claude só reconhece o `SKILL.md` da raiz como skill. Ele lê o especialista certo dentro de `subskills/` na hora em que precisa, sem carregar os 10 de uma vez. Por isso a pasta precisa ir inteira.

## Instalação

### Claude Code

Para usar em todos os seus projetos:

```bash
git clone https://github.com/gabrieltomazia/comercial-skill.git ~/.claude/skills/comercial-skill
```

No Windows (PowerShell):

```powershell
git clone https://github.com/gabrieltomazia/comercial-skill.git "$env:USERPROFILE\.claude\skills\comercial-skill"
```

Para usar só num projeto, clone dentro de `.claude/skills/comercial-skill` na pasta do projeto.

Abra o Claude Code e digite qualquer pedido de vendas. Para chamar direto: `/comercial-skill`.

### Claude Desktop e claude.ai (app)

1. Baixe este repositório como ZIP (botão **Code → Download ZIP** no GitHub).
2. Descompacte e confira que a pasta se chama `comercial-skill` e tem o `SKILL.md` na raiz dela.
3. Compacte de novo **a pasta** `comercial-skill` (o ZIP deve conter a pasta, com tudo dentro).
4. No Claude, vá em **Configurações → Capacidades** (ou **Skills**), ative a execução de código se pedir, clique em **Enviar skill** e escolha o ZIP.
5. Ative a skill na lista e abra uma conversa nova.

### Projetos do Claude

Se a sua conta não tiver skills ou você quiser um projeto só de vendas:

1. Crie um Projeto, por exemplo "Comercial da minha empresa".
2. Os 10 especialistas se chamam todos `SKILL.md`, e o Projeto não tem pastas. Antes de enviar, renomeie cada um com o nome da pasta dele: `subskills/01-diagnostico-icp/SKILL.md` vira `01-diagnostico-icp.md`, e assim por diante até `10-painel-pipeline.md`.
3. Em **Conhecimento do projeto**, envie os 14 arquivos `.md`: o `SKILL.md` da raiz, os 10 especialistas renomeados e os 3 de `references/`.
4. Nas **Instruções do projeto**, cole:

```
Você é o time comercial da minha empresa. Siga o arquivo SKILL.md da raiz (o que tem "name: comercial-skill") como roteador. Quando ele mandar ler subskills/NN-nome/SKILL.md, leia o arquivo NN-nome.md do conhecimento deste projeto. As referências têm o mesmo nome.
```

5. Dica: crie um arquivo `ficha-do-negocio.md` com o que você vende, ticket médio, cidade e diferencial, e envie também. Assim você nunca precisa repetir o contexto.

## Teste em 30 segundos

Copie um destes prompts e cole numa conversa nova. Cada um aciona um especialista diferente.

**1. Objeção na hora (especialista 05)**

```
Vendo móveis planejados em Fortaleza. Mandei orçamento de cozinha de R$ 18.900 e a cliente respondeu: "Nossa, achei bem salgado. Vou pensar e qualquer coisa te falo." Ela quer a cozinha pronta antes do Natal e pediu orçamento em mais 2 lugares. O que eu respondo?
```

**2. Análise de conversa (especialista 08)**

```
Analisa essa conversa da minha vendedora. Escola de inglês, R$ 389 por mês, não fechou.
Cliente: Oi, quero saber sobre o curso de inglês
Vendedora: Oi! Temos 15 anos de mercado, turmas de até 8 alunos e professores certificados. O valor é R$ 389 por mês.
Cliente: É pra uma entrevista numa multinacional daqui 2 meses, preciso de conversação
Vendedora: Que legal! Nosso curso é ótimo pra conversação.
Cliente: Mas em 2 meses dá pra melhorar?
Vendedora: Depende de cada aluno, mas com dedicação sim!
Cliente: Hmm tá. Vou ver e te falo
Vendedora: Qualquer dúvida estou à disposição 😊
```

**3. Pedido amplo, o roteador em ação**

```
Tenho uma clínica de estética em Goiânia e meu comercial está travado. Chega lead do Instagram todo dia, mas quase ninguém fecha depois que eu mando o preço.
```

## Regras que a skill segue

- Português do Brasil de verdade: "tá", "pra", "a gente". Nada de "prezado", "venho por meio desta" ou "estamos à disposição".
- Mensagem de WhatsApp em balões curtos, um bloco por balão, pronto para copiar no celular.
- Entrega primeiro, pergunta depois. No máximo 3 perguntas, e só quando faltar algo essencial.
- Notas e pontuações sempre com o trecho da conversa que as justifica.
- Ética: sem lista comprada, sem escassez falsa, sem depoimento inventado. Pediu para parar, para.

## Contribuindo

Achou uma objeção que não está na tabela? Um nicho com regras próprias? Abra uma issue ou um pull request. Exemplos reais (com nomes trocados) são as contribuições mais valiosas.

## Licença

MIT. Use, adapte e venda serviços com ela à vontade.
