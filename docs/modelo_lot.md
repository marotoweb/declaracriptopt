# Especificação técnica: modelo de sub-lotes e inventário (`Lot`)

Este modelo representa a estrutura de dados utilizada pelo motor analítico em tempo de execução para gerir o inventário de criptoativos em conformidade com o Artigo 43.º, n.º 9 do CIRS. Este modelo suporta a agregação de frações provenientes de transferências neutras através de um histórico de proveniência (`provenance_history`).

| Campo | Tipo | Descrição | Obrigatório |
| :--- | :--- | :--- | :--- |
| `id` | String | Identificador único do lote (ex: UUID). | Sim |
| `entity_id` | String | O identificador da entidade (o nome da exchange ou a constante global de self-custody). | Sim |
| `asset` | String | O símbolo do criptoativo (ex: "BTC", "ETH"). | Sim |
| `acquisition_date` | String | Data em que o lote macro consolidado entrou na carteira atual (ISO 8601). | Sim |
| `amount` | Double | A quantidade total acumulada deste ativo no lote (somatório das sub-frações). | Sim |
| `is_aggregated` | Boolean | Flag que indica se este lote resultou da fusão de múltiplas frações em transferências. | Sim |
| `provenance_history` | List\<Object\> | Histórico detalhado que rastreia a linhagem e as sub-frações originais para efeitos de FIFO e auditoria. | Sim |
| `is_security_token` | Boolean | Sinaliza se o ativo é um valor mobiliário (reitera a perda automática de isenção de 365 dias). | Sim |

---

### Regra de mapeamento de entidades

Para cumprir a legislação fiscal portuguesa, o motor não cria pilhas FIFO isoladas por endereço ou chave pública. Os lotes são associados ao `entity_id` definido pelo `type` da carteira de destino:

1. **Exchanges (uma entidade por plataforma):** Se a carteira for `type: 'Exchange'`, o `entity_id` assume o nome da plataforma de origem.
   * *Exemplo:* Uma compra na Kraken gera um lote com `entity_id: "Kraken"`.
2. **Self-custody (entidade global):** Se a carteira for `type: 'Cold Wallet'` ou `'Hot Wallet'`, o motor ignora o nome individual (Ledger, MetaMask, etc.) e usa a constante **`"SELF_CUSTODY_GLOBAL"`**.
3. **Terceiros (sem entidade):** Se for `type: 'Other'`, o motor ignora as operações nativas e nunca cria um lote para essa carteira.

---

### Estrutura de objetos em `provenance_history`

Cada item da lista representa a aquisição original de um sub-lote:

| Campo | Tipo | Descrição |
| :--- | :--- | :--- |
| `original_acquisition_date` | String | A data real de compra ou receção inicial do ativo (usada para a contagem estrita dos 365 dias de isenção). |
| `amount` | Double | A fração exata associada a esta compra ou custo histórico específico. |
| `cost_per_unit` | Double | O preço unitário do ativo em Euros (`EUR`) no timestamp original de aquisição. |

---

### Comportamento analítico no _pipeline_ (gestão de pilhas)

O motor ordena a lista de lotes (`List<Lot>`) pela data de aquisição dentro de cada entidade, com duas regras:

#### 1. Fusão neutra (agregação de lotes)
Ao transferir frações de ativos entre carteiras titulares do mesmo utilizador, o evento é classificado como fiscalmente neutro. O motor localiza a entidade de destino através do `entity_id`:
* Se os ativos forem consolidados (ex: transferência de várias exchanges para uma Ledger), o motor cria um único `Lot` macro.
* A flag `is_aggregated` é marcada como `true`.
* O `amount` total passa a ser o somatório das partes.
* As sub-frações individuais são injetadas em `provenance_history`, preservando intactas as suas `original_acquisition_date` e `cost_per_unit` originais.

#### 2. Consumo FIFO fracionado (cisão de lotes)
Numa alienação onerosa (venda por euros, permuta ou transferência para uma carteira `'Other'`), o motor localiza a pilha da entidade e ordena os elementos de `provenance_history` pela data mais antiga. Se a venda for parcial:
* O motor abate o `amount` do sub-lote interno que está no topo do FIFO.
* Deduz proporcionalmente o `amount` do lote macro principal.
* Se um sub-lote for totalmente consumido, é removido da lista `provenance_history`.
* O histórico de mutações mantém-se em memória para auditoria.

---

### Exemplo de Payload `Lot` (JSON)

#### Cenário A: Lote consolidado (agregado)
Representa um lote de Bitcoin na entidade global de *self-custody*, resultante da fusão de duas frações compradas em momentos e preços diferentes:

```json
{
  "id": "LOT-DEST-001",
  "entity_id": "SELF_CUSTODY_GLOBAL",
  "asset": "BTC",
  "acquisition_date": "2024-06-01T00:00:00.000Z",
  "amount": 0.01603501,
  "is_aggregated": true,
  "provenance_history": [
    {
      "original_acquisition_date": "2024-01-15T00:00:00.000Z",
      "amount": 0.00498500,
      "cost_per_unit": 40000.00
    },
    {
      "original_acquisition_date": "2024-02-10T00:00:00.000Z",
      "amount": 0.01105001,
      "cost_per_unit": 45000.00
    }
  ],
  "is_security_token": false
}

```

#### Cenário B: Lote direto (não agregado)
Representa uma compra direta e isolada numa exchange. Como não houve fusão de frações, a propriedade `is_aggregated` é false e o `provenance_history` contém apenas o registo da aquisição original:

```json
{
  "id": "LOT-DIRECT-002",
  "entity_id": "Kraken",
  "asset": "BTC",
  "acquisition_date": "2024-03-20T14:30:00.000Z",
  "amount": 0.00500000,
  "is_aggregated": false,
  "provenance_history": [
    {
      "original_acquisition_date": "2024-03-20T14:30:00.000Z",
      "amount": 0.00500000,
      "cost_per_unit": 62500.00
    }
  ],
  "is_security_token": false
}
```

[Voltar](../README.md)