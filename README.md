# datawarehouse-n8n

Workflows n8n para processamento de pedidos de warehouse com notificação via Discord.

---

## Workflows

### `processamento-pedidos.json`

Pipeline de leitura e processamento de pedidos da API do warehouse, com bifurcação por status, persistência em DataTable e envio de resumo semanal no Discord.

---

## Arquitetura

```
[Agendamento (a cada 1s)]  [Gatilho Manual]
            │                      │
            └──────────┬───────────┘
                       ▼
          [Buscar Dados do Warehouse]
                (GET + Header Auth)
                       │
                       ▼
          [Verificar Status do Pedido]
              (orderStatus == "processing"?)
                /              \
           SIM (true)        NÃO (false)
              │                  │
    ┌─────────┴──────┐    [Calcular Total Booked]
    │                │           │
[Extrair Dados   [Calcular     [Enviar Resumo
 de Proc.]       Total         no Discord]
    │           Processing]
    ▼
[Upsert Pedidos
 em Processamento]
```

---

## Descrição dos Nós

| Nó | Tipo | Descrição |
|---|---|---|
| **Agendamento (a cada 1s)** | Schedule Trigger | Dispara o workflow automaticamente a cada segundo. Ideal para polling contínuo da API. |
| **Gatilho Manual** | Manual Trigger | Permite execução manual via botão no canvas do n8n. Útil para testes. |
| **Buscar Dados do Warehouse** | HTTP Request | GET na API do warehouse com autenticação via header `x-assessment-id`. Retorna lista de pedidos. |
| **Verificar Status do Pedido** | IF | Bifurca o fluxo: `true` para pedidos com `orderStatus == "processing"`, `false` para os demais (booked etc.). |
| **Extrair Dados de Processamento** | Set | Isola apenas `orderID` e `employeeName` dos pedidos em processamento para persistência. |
| **Calcular Total Processing** | Code (JS) | Conta e soma `orderPrice` de todos os pedidos em processamento. |
| **Upsert Pedidos em Processamento** | DataTable | Insere ou atualiza registros na tabela `processingOrders` usando `orderID` como chave de deduplicação. |
| **Calcular Total Booked** | Code (JS) | Conta e soma `orderPrice` de todos os pedidos com status diferente de "processing". |
| **Enviar Resumo no Discord** | Discord Webhook | Envia mensagem no canal Discord com total de pedidos booked e valor acumulado da semana. |

---

## Fluxo de Dados

### Branch Processing (true)
```
{ orderID, employeeName, orderStatus: "processing", ... }
  → Extrair Dados de Processamento → { orderID, employeeName }
  → Upsert Pedidos em Processamento (dedup por orderID)

  → Calcular Total Processing → { totalBooked, bookedSum }
     (nó calculado, sem saída conectada — pode ser usado para métricas futuras)
```

### Branch Booked (false)
```
{ orderID, orderStatus: "booked", orderPrice, ... }
  → Calcular Total Booked → { totalBooked, bookedSum }
  → Enviar Resumo no Discord
     "This week we've X booked orders with a total value of Y"
```

---

## Credenciais Necessárias

| Credencial | Tipo | Uso |
|---|---|---|
| `Header Auth account` | HTTP Header Auth | Autenticação na API do warehouse (`x-assessment-id`) |
| `Discord Bot account` | Discord Webhook | Envio de mensagens no canal |

Configure em **Settings → Credentials** no n8n antes de executar.

---

## Como Importar

1. Acesse seu n8n
2. Vá em **Workflows → Import from file**
3. Selecione `workflows/processamento-pedidos.json`
4. Configure as credenciais
5. Ative o workflow (toggle verde)

---

## Observações

- O nó **Calcular Total Processing** não possui conexão de saída na versão atual — foi mantido para uso futuro ou extensão do fluxo.
- O agendamento está configurado para **1 segundo** — ajuste conforme a necessidade da operação para evitar sobrecarga na API.
- O `Upsert` usa `orderID` como chave de deduplicação, garantindo que o mesmo pedido não seja inserido mais de uma vez.
