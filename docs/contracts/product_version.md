# Contrato de Dados — Product Version

**Contrato:** `product_version`  
**Versão do contrato:** 1\
**Status:** Aprovado\
**Schema:** `schemas/product_version.schema.json`\
**Entidade relacionada:** `product`

## 1. Finalidade

`product_version` representa uma edição identificável de um produto.

O produto mantém seu identificador permanente, enquanto cada edição recebe um identificador próprio. Isso permite preservar o histórico de versões, rastrear o que foi comercializado e distinguir alterações entre edições.

Uma versão publicada não pode ser modificada silenciosamente. Alterações que constituam uma nova edição devem gerar um novo registro de `product_version`.

## 2. Estrutura de dados

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---:|---|
| `schema_version` | integer | Sim | Versão do contrato; valor atual `1`. |
| `product_version_id` | string | Sim | Identificador único da versão, com prefixo `pvr_` e UUIDv7. |
| `product_id` | string | Sim | Identificador do produto ao qual a versão pertence. |
| `version_number` | integer | Sim | Número sequencial da edição dentro do produto. |
| `version_label` | string | Não | Nome legível da edição. |
| `change_summary` | string | Não | Resumo das alterações da edição. |
| `status` | string | Sim | Estado atual da versão. |
| `created_at` | string | Sim | Data e hora de criação. |
| `updated_at` | string | Sim | Data e hora da última atualização. |
| `released_at` | string | Não | Data e hora da publicação. |

## 3. Identificadores

O campo `product_version_id` utiliza o prefixo `pvr_`, seguido de um UUIDv7 em formato canônico.

Exemplo ilustrativo:

`pvr_019b2f4a-7c31-7a12-8b41-123456789abc`

O campo `product_id` utiliza o identificador permanente da entidade `product`, com prefixo `prd_`.

Identificadores são permanentes, não podem ser reutilizados e não devem conter dados pessoais.

## 4. Numeração das versões

- `version_number` deve ser um inteiro positivo.
- A numeração é sequencial dentro de cada produto.
- Um mesmo produto não pode possuir duas versões com o mesmo número.
- Números já utilizados não podem ser reutilizados.
- A numeração é independente entre produtos.

A unicidade e a sequência devem ser verificadas pela aplicação, pois o JSON Schema não garante essas regras entre registros.

## 5. Estados da versão

Os estados permitidos são:

| Estado | Significado |
|---|---|
| `draft` | Versão em desenvolvimento, ainda não publicada. |
| `published` | Versão publicada e disponível conforme as regras comerciais. |
| `superseded` | Versão substituída por uma edição posterior, preservada para histórico. |
| `withdrawn` | Versão retirada de distribuição, com registro histórico preservado. |

Uma versão nos estados `published` ou `superseded` deve possuir `released_at`.

A retirada de uma versão não significa exclusão do registro.

## 6. Regras de integridade

1. O `product_id` deve referenciar um produto existente.
2. O `product_version_id` deve ser único.
3. O número da versão deve ser único dentro do produto.
4. A numeração não pode ser reutilizada.
5. `created_at` não pode ser posterior a `updated_at`.
6. As datas devem utilizar o formato ISO 8601, com fuso horário explícito. O padrão operacional é UTC.
7. Versões publicadas não podem sofrer alterações silenciosas em seu conteúdo ou identidade editorial.
8. Uma nova edição deve receber um novo `product_version_id` e um novo `version_number`.
9. Registros substituídos ou retirados devem preservar seu histórico.
10. Campos não definidos neste contrato devem ser rejeitados.

As regras que dependem de outros registros, da sequência histórica ou do comportamento da aplicação devem ser verificadas pela camada de validação do sistema.

## 7. Separação de responsabilidades

`product_version` não representa o arquivo físico da edição nem o processo de entrega.

- `product`: identidade permanente do produto.
- `product_version`: edição identificável do produto.
- `asset`: arquivo ou recurso digital associado.
- `delivery`: processo de disponibilização ou entrega ao comprador.

Um produto pode possuir várias versões, e uma versão pode estar associada a vários arquivos.

As regras comerciais de acesso às versões — como atualização gratuita, atualização paga ou acesso somente à edição adquirida — pertencem à lógica comercial, não a este contrato.

## 8. Compatibilidade e evolução

O contrato utiliza JSON Schema Draft 2020-12.

Alterações incompatíveis exigem uma nova versão do schema e um procedimento de migração.

Campos desconhecidos devem ser rejeitados. Dados inválidos não devem ser corrigidos silenciosamente.

## 9. Exemplos de interpretação

- Um guia publicado pela primeira vez pode ser registrado como versão `1`.
- Uma revisão substancial do guia pode gerar a versão `2`.
- A versão `1` pode passar para `superseded`, preservando sua data de publicação e seu histórico.
- Uma edição retirada de distribuição pode passar para `withdrawn`, sem apagar seu registro.

Esses exemplos ilustram o ciclo de vida da entidade, não constituem registros reais do sistema.
