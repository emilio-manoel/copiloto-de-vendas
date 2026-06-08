# 💄 Copiloto De Vendas com IA — Estúdio BeautyFlow

> Um copiloto inteligente para consultoras de cosméticos naturais, desenvolvido como parte do desafio DIO de IA aplicada a vendas.

---

## 🎯 Tema Escolhido

**Cosméticos naturais e skincare** — representado pela marca fictícia **Estúdio BeautyFlow**.

O tema foi escolhido por ser um segmento onde o atendimento personalizado faz toda a diferença: clientes têm dúvidas específicas sobre tipo de pele, ingredientes, rotinas e compatibilidade de produtos. Um copiloto que apoie a consultora nessas situações tem impacto direto nas vendas e na satisfação do cliente.

---

## ❗ Problema Que o Copiloto Resolve

Consultoras de beleza que atendem por WhatsApp ou DM do Instagram lidam com dezenas de perguntas por dia:

- "Qual produto é bom para pele oleosa?"
- "Esse sérum serve para pele sensível?"
- "Tá caro, não tem mais barato?"
- "Deixa eu pensar..."

Responder tudo com qualidade, rapidez e sem erros é difícil — especialmente para quem está sozinha no negócio.

O **Copiloto BeautyFlow** funciona nos bastidores: a consultora cola a mensagem do cliente e recebe uma sugestão de resposta pronta, a indicação do produto mais adequado e o próximo passo ideal para avançar no atendimento.

---

## 🤖 Abordagem Utilizada: Copiloto com base em Agente

O projeto foi estruturado como um **agente** com comportamento definido no arquivo `AGENTS.md`, alimentado por uma **base de conhecimento** com produtos, dúvidas frequentes e objeções.

Na prática, funciona assim:

```
Cliente → mensagem para a consultora
Consultora → cola a mensagem no Copiloto
Copiloto → analisa + sugere resposta + indica produto + propõe próximo passo
Consultora → usa a sugestão (adaptando se quiser) e envia ao cliente
```

O copiloto **não substitui a consultora** — ele amplifica sua capacidade de atendimento.

---

## 📁 Estrutura Do Projeto

```
copiloto-vendas-ia/
│
├── README.md                         # Este arquivo
├── AGENTS.md                         # Definição do agente (comportamento, tom, formato)
│
├── prompts/
│   └── prompt-principal.md          # Prompt completo com fluxo de atendimento
│
└── knowledge/
    ├── produtos.md                   # Catálogo completo com preços e indicações
    ├── perguntas-frequentes.md       # FAQ com respostas prontas
    └── objecoes.md                   # Guia para lidar com objeções de venda
```

---

## 💬 Exemplo De Conversa Gerada

### Cenário 1 — Cliente com pele ressecada

**Mensagem do cliente:**
> "Oi! Tô com a pele muito ressecada ultimamente, especialmente no rosto. Vocês têm alguma coisa boa?"

**Copiloto sugere para a consultora:**

```
💬 SUGESTÃO DE RESPOSTA:
Oi! Que bom que você veio falar com a gente! 😊 Pele ressecada a gente 
resolve! Me conta: essa sensação de repuxamento acontece o dia todo ou 
mais em algum momento específico? E você já tem alguma rotina de skincare 
ou tá começando do zero?

🛍️ PRODUTO(S) INDICADO(S):
• Creme Nutritivo Noturno (R$ 97,00) — rico em karité e esqualano vegetal, 
  ideal para restaurar a barreira da pele seca durante o sono
• Hidratante Gel Aquoso (R$ 72,00) — se a pele for seca mas não muito, 
  essa opção mais leve pode ser suficiente para uso diário
• Kit Skincare Iniciante (R$ 149,90) — ótimo custo-benefício se ela ainda 
  não tem uma rotina montada

➡️ PRÓXIMO PASSO:
Perguntar o tipo de pele e se já tem algum produto em uso, para afunilar 
a indicação antes de mostrar o catálogo completo.
```

---

### Cenário 2 — Objeção de preço

**Mensagem do cliente:**
> "Achei bonito, mas tá um pouco caro pra mim agora..."

**Copiloto sugere para a consultora:**

```
💬 SUGESTÃO DE RESPOSTA:
Entendo demais! Faz todo sentido pensar nisso. Deixa eu te mostrar duas 
opções: você pode parcelar em até 6x sem juros no cartão, ou pagar via 
Pix e já ganhar 5% de desconto na hora. Além disso, compras acima de 
R$ 150 têm frete grátis — o que já é uma boa economia. Quer que eu 
calcule como ficaria parcelado? 😊

🛍️ PRODUTO(S) INDICADO(S):
• Manter os produtos já discutidos, destacar o Kit como melhor custo-benefício
• Se o orçamento for muito limitado, sugerir começar pelo Hidratante Gel 
  Aquoso (R$ 72) como produto de entrada

➡️ PRÓXIMO PASSO:
Oferecer o cálculo do parcelamento ou apresentar o kit como alternativa 
mais econômica. Se ainda houver resistência, perguntar se pode enviar 
um catálogo para ela consultar com calma.

📝 NOTA INTERNA:
Não pressionar. Se o cliente não quiser agora, oferecer enviar o catálogo 
e retomar contato em 3 a 5 dias.
```

---

### Cenário 3 — Dúvida sobre entrega

**Mensagem do cliente:**
> "Quanto tempo demora pra chegar? Preciso pra semana que vem."

**Copiloto sugere para a consultora:**

```
💬 SUGESTÃO DE RESPOSTA:
Boa pergunta! O prazo pelos Correios é de 5 a 10 dias úteis, mas 
pela transportadora costuma chegar em 2 a 5 dias úteis. Se você 
fechar o pedido hoje, há uma boa chance de chegar até o fim da semana 
que vem pela transportadora! Quer que eu verifique a disponibilidade 
para o seu CEP? 📦

🛍️ PRODUTO(S) INDICADO(S):
Não aplicável neste caso — dúvida logística.

➡️ PRÓXIMO PASSO:
Perguntar o CEP para confirmar o prazo com mais precisão e criar 
urgência positiva para fechar o pedido hoje.
```

---

## 🔮 Possíveis Melhorias Futuras

| Melhoria | Impacto |
|----------|---------|
| Integração com WhatsApp Business API | A consultora recebe a sugestão automática ao lado da mensagem do cliente |
| Memória de conversas | O copiloto lembra o histórico do cliente e personaliza ainda mais as respostas |
| Análise de sentimento | Identificar se o cliente está frustrado, animado ou indeciso e adaptar o tom |
| Dashboard de vendas | Mostrar quais objeções aparecem mais e quais produtos são mais perguntados |
| Sugestão de upsell/cross-sell | Após uma compra, sugerir produtos complementares de forma natural |
| Multilíngue | Atender clientes que falam inglês ou espanhol sem esforço extra |

---

## 🛠️ Como Usar Este Projeto

### Opção 1 — Com Claude, ChatGPT ou outro LLM
1. Abra o arquivo `prompts/prompt-principal.md`
2. Cole o conteúdo como **prompt de sistema** (system prompt) da IA
3. Adicione os arquivos da pasta `knowledge/` como contexto adicional
4. Comece a conversa com a mensagem de um cliente fictício

### Opção 2 — Com o arquivo AGENTS.md
1. Use em ferramentas que suportam agentes com arquivos `AGENTS.md` (como Claude Code)
2. O agente lerá automaticamente as instruções e a base de conhecimento

### Exemplo de prompt para iniciar:
```
Você é o Copiloto BeautyFlow. A consultora recebeu esta mensagem de um cliente:

"Oi! Quero presentear minha mãe com alguma coisa boa para o rosto, mas 
não sei por onde começar. Tem alguma sugestão? O orçamento é até R$ 200."

Sugira uma resposta para a consultora enviar, indique os produtos mais 
adequados e proponha o próximo passo no atendimento.
```

---

## 📚 Ferramentas e Referências

- [Claude (Anthropic)](https://claude.ai) — IA usada para desenvolvimento e testes
- [ChatGPT (OpenAI)](https://chat.openai.com) — alternativa para rodar o copiloto
- [Desafio DIO — Copiloto de Vendas com IA](https://dio.me)
- Referência de estrutura: aula do Felipão na DIO

---

<div align="center">

**Feito com 💚 para o desafio DIO**

*"O objetivo não é substituir a pessoa vendedora — é fazer ela vender melhor."*

</div>
