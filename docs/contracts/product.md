# Contrato da Entidade Product

**Entidade:** `product`  
**Versão do contrato:** 1\
**Status:** Aprovado  
**Schema:** `schemas/product.schema.json`

## 1. Finalidade

Representar um produto comercializado por uma marca administrada pelo SAR.

O produto possui identidade permanente, independente de alterações de preço, versões, arquivos de entrega ou plataformas comerciais.

## 2. Identificação

- O identificador utiliza o prefixo `prd_` seguido de UUIDv7.
- O identificador é permanente e não pode ser reutilizado.
- Todo produto pertence a uma marca identificada por `brand_id`.
- O slug é um identificador auxiliar legível.
- O slug deve ser único dentro da mesma marca.
- Marcas diferentes poderão utilizar o mesmo slug.

## 3. Tipos de produto

| Tipo | Significado |
|---|---|
| `digital` | Produtos entregues digitalmente, como e-books, cursos e planilhas. |
| `physical` | Produtos físicos, como camisetas, livros impressos e objetos. |
| `service` | Serviços especializados, consultorias e atividades profissionais. |

O modelo de assinatura será tratado como uma condição comercial, não como um tipo independente de produto.

## 4. Estado operacional

| Estado | Significado |
|---|---|
| `draft` | Produto em preparação. |
| `active` | Produto habilitado para operações comerciais. |
| `paused` | Operações temporariamente suspensas. |
| `archived` | Produto arquivado, sem operação comercial normal. |

O arquivamento não implica exclusão de pedidos ou registros históricos.

## 5. Relacionamentos

- Cada produto pertence a uma única marca.
- Um produto poderá possuir várias versões.
- Um produto poderá possuir diferentes condições comerciais ao longo do tempo.
- Um produto poderá estar associado a vários pedidos.
- Um produto poderá utilizar diferentes arquivos e recursos de entrega.

## 6. Validações adicionais

Além do JSON Schema, a aplicação deverá verificar:

- Unicidade do `product_id`.
- Existência da marca referenciada por `brand_id`.
- Unicidade do slug dentro da respectiva marca.
- Consistência cronológica das datas.
- Validade dos identificadores UUIDv7.

## 7. Responsabilidades e limites

O cadastro principal do produto não deverá armazenar diretamente:

- Preços e condições comerciais.
- Versões específicas do produto.
- Arquivos de entrega.
- Credenciais ou configurações de checkout.
- Registros de vendas.
- Configurações específicas de entrega.

Essas informações pertencem a outras entidades e módulos.

## 8. Evolução

Alterações incompatíveis exigirão uma nova versão do esquema e uma estratégia de migração documentada.

Campos desconhecidos deverão ser rejeitados.

A versão atual é `1`.
