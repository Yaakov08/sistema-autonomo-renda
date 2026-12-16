# Contrato da Entidade Brand

**Entidade:** `brand`  
**Versão do contrato:** 1\
**Status:** Aprovado  
**Schema:** `schemas/brand.schema.json`

## 1. Finalidade

Representar uma marca administrada pelo Sistema Autônomo de Renda (SAR).

Cada marca possui identidade própria e constitui uma unidade de organização e isolamento dos dados comerciais e operacionais.

## 2. Identificação

- O identificador utiliza o prefixo `brd_` seguido de UUIDv7.
- O identificador é permanente e não pode ser reutilizado.
- O nome e o slug não substituem o identificador interno.
- O slug deve ser único entre as marcas.

## 3. Estado operacional

| Estado | Significado |
|---|---|
| `draft` | Marca cadastrada, ainda não operacional. |
| `active` | Marca em operação. |
| `paused` | Operações temporariamente suspensas. |
| `archived` | Marca arquivada, sem operação normal. |

O arquivamento não implica exclusão dos registros históricos.

## 4. Configurações regionais

- `default_locale` identifica o idioma e a região padrão.
- `timezone` utiliza identificadores da base IANA.
- `default_currency` utiliza códigos ISO 4217.

## 5. Datas

- `created_at` registra a criação da marca.
- `updated_at` registra sua última atualização.
- Ambos utilizam ISO 8601 e UTC.
- `created_at` não pode ser posterior a `updated_at`.

## 6. Validações adicionais

Além do JSON Schema, a aplicação deverá verificar:

- Unicidade do `brand_id`.
- Unicidade do slug entre marcas.
- Validade real do identificador de fuso horário.
- Existência do código de moeda na lista ISO 4217.
- Conformidade de `default_locale` com a especificação BCP 47.
- Consistência cronológica das datas.

## 7. Responsabilidades e limites

O cadastro da marca não deverá armazenar:

- Senhas e tokens.
- Credenciais de plataformas externas.
- Configurações de checkout.
- Informações bancárias.
- Dados pessoais de clientes.
- Configurações específicas de publicidade.

Essas informações pertencem a outros contratos e módulos.

## 8. Evolução

Alterações incompatíveis exigirão uma nova versão do esquema e uma estratégia de migração documentada.

Campos desconhecidos deverão ser rejeitados.

A versão atual é `1`.
