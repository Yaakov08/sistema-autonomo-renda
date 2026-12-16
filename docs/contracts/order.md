# Order — Contrato de Dados

**Versão do contrato:** 1  
**Entidade:** `order`  
**Status:** Aprovado

## 1. Objetivo

Representar um pedido comercial dentro do Sistema Autônomo de Renda (SAR), independentemente da plataforma de checkout utilizada.

O pedido registra a aquisição de produtos e preserva as condições comerciais praticadas no momento da compra.

O pedido é independente dos registros de pagamento e entrega.

## 2. Estrutura de dados

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `schema_version` | integer | Sim | Versão do contrato; valor atual `1`. |
| `order_id` | string | Sim | Identificador interno do pedido |
| `brand_id` | string | Sim | Marca responsável |
| `customer_id` | string | Não | Cliente associado ao pedido |
| `status` | string | Sim | Situação comercial |
| `currency` | string | Sim | Código da moeda ISO 4217 |
| `subtotal_cents` | integer | Sim | Soma dos valores brutos dos itens |
| `discount_cents` | integer | Sim | Soma dos descontos dos itens |
| `total_cents` | integer | Sim | Valor final do pedido |
| `items` | array | Sim | Produtos e versões adquiridos |
| `external_references` | array | Não | Referências em plataformas externas |
| `created_at` | string | Sim | Data de criação |
| `updated_at` | string | Sim | Data da última atualização |

## 3. Identificação

- `order_id` utiliza o prefixo `ord_` seguido de UUIDv7.
- `brand_id` utiliza o prefixo `brd_` seguido de UUIDv7.
- `customer_id`, quando informado, utiliza o prefixo `cus_` seguido de UUIDv7.
- O identificador interno é permanente e não pode ser reutilizado.
- O pedido pertence a uma única marca.
- Um pedido pode existir sem um cadastro de cliente associado, por exemplo, em uma compra como convidado.

## 4. Status

Valores permitidos:

- `pending`: pedido criado, aguardando confirmação comercial.
- `confirmed`: pedido comercial confirmado.
- `cancelled`: pedido cancelado.
- `refunded`: pedido integralmente reembolsado.

Um reembolso parcial não altera automaticamente o status para `refunded`.

As transições de estado devem ser controladas pela lógica de negócio e pelos eventos recebidos das integrações.

## 5. Itens do pedido

Cada item deve conter:

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `product_id` | string | Sim | Identificador do produto |
| `product_version_id` | string | Sim | Versão adquirida |
| `product_name` | string | Sim | Nome comercial no momento da compra |
| `quantity` | integer | Sim | Quantidade adquirida |
| `unit_price_cents` | integer | Sim | Preço unitário praticado |
| `discount_cents` | integer | Sim | Desconto aplicado ao item |
| `total_cents` | integer | Sim | Total do item após desconto |

O pedido deve conter pelo menos um item.

O nome e o preço são preservados como registros históricos. Alterações posteriores no cadastro do produto não devem modificar pedidos anteriores.

A versão adquirida deve pertencer ao produto informado.

## 6. Valores monetários

- Todos os valores são inteiros expressos em centavos.
- A moeda utiliza código ISO 4217, como `BRL`.
- Valores monetários não podem ser negativos.
- Quantidades devem ser inteiros positivos.

Regras de cálculo:

1. Valor bruto do item = quantidade × preço unitário.
2. Total do item = valor bruto do item − desconto do item.
3. Subtotal do pedido = soma dos valores brutos dos itens.
4. Desconto do pedido = soma dos descontos dos itens.
5. Total do pedido = subtotal − desconto.

O desconto é registrado nos itens para que sua distribuição seja rastreável. Não há desconto adicional independente no nível do pedido nesta versão do contrato.

A aplicação deve validar todos os cálculos e impedir inconsistências entre os valores registrados.

## 7. Referências externas

O campo `external_references` permite relacionar o pedido interno a registros de plataformas externas.

Cada referência contém:

- `provider`: identificação da plataforma.
- `external_order_id`: identificador do pedido na plataforma.

O identificador externo não substitui `order_id`.

Um pedido pode possuir referências de mais de uma plataforma ao longo de sua existência, desde que a associação seja legítima e rastreável.

A deduplicação de eventos externos pertence à entidade `event`, seguindo a identificação por provedor e identificador externo do evento.

## 8. Integridade e validação

- O contrato utiliza JSON Schema Draft 2020-12.
- `additionalProperties` é `false`.
- Campos desconhecidos devem ser rejeitados.
- `schema_version` deve ser igual a `1`.
- `brand_id` deve referenciar uma marca existente.
- `customer_id`, quando informado, deve referenciar um cliente da mesma marca.
- Cada item deve referenciar um produto e uma versão existentes.
- A versão deve pertencer ao produto informado.
- `created_at` não pode ser posterior a `updated_at`.
- Os cálculos monetários devem ser validados pela aplicação.
- A moeda deve ser válida segundo ISO 4217.
- Identificadores e referências devem ser únicos conforme as regras de integridade da aplicação.

## 9. Limites de responsabilidade

Este contrato não representa:

- Pagamentos e tentativas de pagamento.
- Reembolsos como transações financeiras individuais.
- Dados bancários ou de cartão.
- Credenciais
