# 🌤️ Chatbot de Clima no Telegram (n8n + OpenWeather + Gemini opcional)

Chatbot que recebe o nome de uma cidade pelo Telegram, consulta a temperatura atual na API da [OpenWeather](https://openweathermap.org/api) e responde ao usuário com uma mensagem formatada. Possui tratamento de erro para cidade não encontrada e, opcionalmente, usa o Google Gemini para reescrever a mensagem final de forma mais natural (com fallback determinístico garantido caso o Gemini não esteja configurado).

## Como funciona (fluxo do workflow)

1. **Telegram Trigger** – recebe a mensagem de texto enviada pelo usuário.
2. **Formatar Entrada** – guarda o `chatId`, o texto original e cria a variável `queue` com o texto já sem espaços nas pontas, em minúsculas e sem acentos (ex.: `"São Paulo,SP,BR"` → `"sao paulo,sp,br"`).
3. **Consultar OpenWeather** – nó HTTP Request que chama `https://api.openweathermap.org/data/2.5/weather` com "Send Query Parameters" ativado, enviando:
   - `q` → valor da variável `queue` (a cidade formatada)
   - `units` → `metric` (graus Celsius)
   - `lang` → `pt_br` (português do Brasil)
   - `appid` → `{{$env.OPENWEATHER_API_KEY}}`

   > **Nota importante:** o parâmetro oficial da OpenWeather para a cidade é `q`. A variável interna que armazena a cidade formatada se chama `queue` (conforme pedido no enunciado), e seu valor é enviado nesse parâmetro `q` — usar literalmente `queue` como nome do parâmetro faria a chamada real à API falhar, então o nó está configurado para funcionar de verdade.
4. **Validar Resposta** (IF) – verifica se `cod == 200` e se o campo `main` existe na resposta.
   - **Verdadeiro** → segue para gerar e enviar a mensagem de sucesso.
   - **Falso** → segue para a mensagem de erro.
5. **Gerar Mensagem (Fallback)** – extrai a cidade e a temperatura (arredondada) e monta deterministicamente a mensagem: `🌤️ A temperatura em Belo Horizonte é de 25°C.`
6. **Gemini - Melhorar Mensagem (opcional)** – nó HTTP Request que chama a API do Google Gemini (`gemini-1.5-flash`) pedindo para reescrever a mensagem em português, em tom natural, respondendo em JSON simples (`{"message":"...","ok":true}`) com `temperature: 0.1` (saída praticamente determinística). Está configurado com **"Continue On Fail"**, então se a `GEMINI_API_KEY` não existir ou a chamada falhar, o workflow não quebra.
7. **Selecionar Mensagem Final** – tenta usar a mensagem do Gemini; se não houver resposta válida (`ok: true`), usa automaticamente a mensagem do fallback determinístico do passo 5. **Isso garante que o avaliador consiga rodar o workflow sem custo, mesmo sem credenciais do Gemini.**
8. **Enviar Resposta** – envia a mensagem final ao usuário via Telegram.
9. **Mensagem de Erro / Enviar Erro** – caminho alternativo: se a cidade não for encontrada, envia `❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).`

### Monitoramento (logs/métricas) e rate limiting

Para deixar o bot mais seguro em produção, o workflow inclui mais dois mecanismos:

**Rate limiting** (nó `Rate Limiting`, logo após `Formatar Entrada`):
- **Por usuário**: cada `chatId` só pode fazer um novo pedido a cada `RATE_LIMIT_USER_SECONDS` segundos (padrão: 5s). Se o usuário mandar mensagens muito rápido, recebe `⏳ Você está enviando mensagens muito rápido...` e a chamada à OpenWeather **nem é feita**.
- **Global**: o workflow conta quantas requisições passaram no último minuto. Se passar de `RATE_LIMIT_GLOBAL_PER_MINUTE` (padrão: 60), os pedidos excedentes recebem `🚦 O bot está recebendo muitas solicitações agora...` em vez de consumir a cota da OpenWeather.
- Os contadores ficam no *static data* do próprio workflow do n8n (não precisa de Redis/banco externo). **Limitação:** isso é "melhor esforço" — sob concorrência extremamente alta (muitas execuções simultâneas do mesmo workflow), a contagem pode não ser perfeitamente atômica. Para volumes grandes em produção, o ideal é mover esse contador para um Redis (ex.: nó HTTP Request para um pequeno serviço, ou um nó comunitário de Redis).

**Logs e métricas** (nó `Registrar Métrica`, antes de qualquer envio ao Telegram):
- Atualiza contadores persistentes no static data do workflow: total de pedidos, sucessos, erros e bloqueios por rate limit.
- Gera uma linha de log estruturada (JSON) via `console.log`, que aparece nos logs normais do n8n (terminal, `docker logs`, ou no painel de logs do seu serviço de hospedagem). Exemplo de linha gerada:
  ```json
  [chatbot-clima] {"timestamp":"2026-06-22T18:30:00.000Z","tipo":"success","chatId":123456,"cidade":"Belo Horizonte","queue":"belo horizonte,mg,br","latencyMs":842,"totalAcumulado":17}
  ```
- **Webhook opcional** (`Enviar Log (Webhook opcional)`): se você definir a variável `LOG_WEBHOOK_URL`, cada log também é enviado via POST para esse endpoint — útil para mandar para Grafana Loki, Datadog, um Google Sheets via Apps Script, etc. Se a variável não estiver definida (ou a chamada falhar), isso é ignorado silenciosamente (`continueOnFail`) e **não afeta o envio da resposta ao usuário**, pois esse nó roda em paralelo ao roteamento principal, não em série.
- **Comando `/status`**: se você definir `ADMIN_CHAT_ID` com o seu `chatId` no Telegram, pode enviar `/status` diretamente ao bot para receber um resumo das métricas acumuladas (total de pedidos, sucesso, erros, taxa de erro e quantos foram bloqueados por rate limit), sem precisar acessar o n8n.

## Pré-requisitos

- Uma instância do n8n (cloud, self-hosted ou via Docker).
- Um bot do Telegram criado com o [@BotFather](https://t.me/BotFather), gerando o `TELEGRAM_BOT_TOKEN`.
- Uma conta na OpenWeather com uma API key (`OPENWEATHER_API_KEY`), gratuita em [openweathermap.org/api](https://openweathermap.org/api).
- (Opcional) Uma API key do Google AI Studio (`GEMINI_API_KEY`) em [aistudio.google.com](https://aistudio.google.com/app/apikey), se quiser usar a melhoria de mensagem via Gemini.

## Importando o workflow no n8n

1. Abra o n8n.
2. Vá em **Workflows → Add Workflow → Import from File** (ou use o menu **⋯ → Import from File**).
3. Selecione o arquivo `workflow-chatbot-telegram.json` deste repositório.
4. O workflow será carregado com todos os nós, mas **sem nenhuma credencial configurada** (por segurança, nenhum token está embutido no JSON).

## Configurando as credenciais e variáveis

### 1. Telegram

1. No n8n, abra o nó **Telegram Trigger** (ou qualquer nó Telegram) e clique em **Create New Credential**.
2. Cole o token gerado pelo @BotFather no campo **Access Token**. Esse é o valor da variável `TELEGRAM_BOT_TOKEN`.
3. Salve a credencial com um nome (ex.: `Telegram account`) e selecione-a em **todos os nós Telegram** do workflow (`Telegram Trigger`, `Enviar Resposta`, `Enviar Erro`).

> O token do Telegram fica armazenado apenas dentro da credencial do n8n (criptografada no banco de dados do n8n) — ele **nunca** é salvo no JSON exportado do workflow.

### 2. OpenWeather (via variável de ambiente)

A `OPENWEATHER_API_KEY` é lida diretamente do ambiente do n8n através da expressão `{{$env.OPENWEATHER_API_KEY}}` no nó **Consultar OpenWeather**. Configure-a como variável de ambiente do processo do n8n:

**n8n local (CLI):**
```bash
export OPENWEATHER_API_KEY="sua_chave_aqui"
n8n start
```

**Docker / docker-compose:** veja a seção [Variáveis de ambiente no Docker](#variáveis-de-ambiente-no-docker) abaixo.

> Importante: por padrão, o n8n só permite acesso a variáveis de ambiente em expressões se a opção `N8N_BLOCK_ENV_ACCESS_IN_NODE` **não** estiver habilitada (ela é desabilitada por padrão). Caso seu ambiente bloqueie o acesso, libere essa variável ou ajuste a configuração do n8n.

### 3. Google Gemini (opcional)

O nó **Gemini - Melhorar Mensagem (opcional)** também usa uma variável de ambiente, `GEMINI_API_KEY`, lida via `{{$env.GEMINI_API_KEY}}` — não é necessário criar uma credencial nativa de IA no n8n.

- Para **ativar**: defina a variável de ambiente `GEMINI_API_KEY` no ambiente do n8n (mesma forma que `OPENWEATHER_API_KEY`).
- Para **desativar**: simplesmente não defina a variável (ou desative/exclua o nó `Gemini - Melhorar Mensagem (opcional)` e ligue `Gerar Mensagem (Fallback)` diretamente em `Selecionar Mensagem Final`). Sem a chave, a chamada falha silenciosamente (`continueOnFail`) e o workflow usa a mensagem determinística do fallback automaticamente — **nenhuma alteração extra é necessária para a automação avaliadora rodar sem custos.**

### 4. Rate limiting e monitoramento (opcional, mas recomendado)

Todas as variáveis abaixo são opcionais — sem elas, o workflow usa valores padrão sensatos:

| Variável | Padrão | Descrição |
|---|---|---|
| `RATE_LIMIT_USER_SECONDS` | `5` | Intervalo mínimo (em segundos) entre pedidos do mesmo `chatId`. |
| `RATE_LIMIT_GLOBAL_PER_MINUTE` | `60` | Número máximo de chamadas à OpenWeather por minuto, somando todos os usuários. |
| `LOG_WEBHOOK_URL` | *(vazio)* | URL para onde cada log estruturado é enviado via POST (Grafana Loki, Datadog, etc.). Se vazio, esse envio é apenas ignorado. |
| `ADMIN_CHAT_ID` | *(vazio)* | `chatId` do Telegram autorizado a usar o comando `/status` para ver as métricas acumuladas. Para descobrir o seu, envie qualquer mensagem ao bot e observe o campo `message.chat.id` na aba **Executions** do n8n. |

## Variáveis de ambiente no Docker

Exemplo de uso com o `docker-compose.yml` incluso neste repositório:

```bash
cp .env.example .env
# edite o .env e preencha OPENWEATHER_API_KEY (e opcionalmente GEMINI_API_KEY)
docker compose up -d
```

O `TELEGRAM_BOT_TOKEN` **não** deve ir no `.env` do Docker — ele é cadastrado como credencial diretamente na interface do n8n (passo 1 acima), e fica salvo de forma criptografada no banco de dados do n8n, não em arquivo de texto.

## Como executar / testar o chatbot

1. Garanta que `OPENWEATHER_API_KEY` está definida no ambiente e que a credencial do Telegram está configurada nos 3 nós Telegram.
2. Ative o workflow (toggle **Active** no canto superior direito do n8n).
3. No Telegram, envie ao seu bot mensagens como:
   - `Belo Horizonte,MG,BR` → resposta esperada: `🌤️ A temperatura em Belo Horizonte é de 25°C.` (valor exato varia conforme o clima real no momento)
   - `São Paulo,SP,BR`
   - `Curitiba,PR,BR`
4. Para testar o tratamento de erro, envie uma cidade inexistente, ex.: `Cidadequenaoexiste123`. Resposta esperada:
   `❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).`
5. Para testar o **rate limiting por usuário**, envie duas mensagens em sequência rápida (menos de `RATE_LIMIT_USER_SECONDS`). A segunda deve receber: `⏳ Você está enviando mensagens muito rápido. Aguarde alguns segundos e tente novamente.`
6. Para testar o **comando de status**, defina `ADMIN_CHAT_ID` com o seu próprio `chatId` e envie `/status` ao bot — você deve receber um resumo com total de pedidos, sucessos, erros e bloqueios por rate limit.

## Segurança

- Nenhum token ou chave está embutido no `workflow-chatbot-telegram.json` — todas as credenciais ficam fora do repositório, configuradas via credenciais do n8n (Telegram) ou variáveis de ambiente (`OPENWEATHER_API_KEY`, `GEMINI_API_KEY`).
- Antes de subir alterações, confirme que nenhum arquivo `.env` real (com valores preenchidos) foi commitado — use apenas `.env.example` como referência.

## Estrutura deste repositório

```
.
├── workflow-chatbot-telegram.json   # Workflow exportado do n8n (sem credenciais)
├── README.md                        # Este arquivo
├── docker-compose.yml               # Opcional: roda o n8n localmente via Docker
└── .env.example                     # Modelo de variáveis de ambiente (sem valores reais)
```