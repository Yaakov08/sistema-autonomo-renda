# Customer — Contrato de Dados

**Versão do contrato:** 1  
**Entidade:** `customer`  
**Status:** Aprovado

## 1. Objetivo

Representar um cliente associado a uma marca do Sistema Autônomo de Renda (SAR).

O cadastro é independente das plataformas de checkout e deve armazenar somente os dados necessários para identificação e contato comercial.

Um visitante não se torna automaticamente um cliente. O registro representa uma pessoa que estabeleceu uma relação comercial com a marca, como após uma compra confirmada.

## 2. Estrutura de dados

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `schema_version` | integer | Sim | Versão do contrato; valor atual `1`. |
| `customer_id` | string | Sim | Identificador permanente do cliente |
| `brand_id` | string | Sim | Identificador da marca associada |
| `name` | string | Não | Nome do cliente |
| `email` | string | Não | E-mail de contato |
| `phone` | string | Não | Telefone de contato |
| `status` | string | Sim | Situação do cadastro |
| `created_at` | string | Sim | Data de criação |
| `updated_at` | string | Sim | Data da última atualização |

É obrigatório fornecer pelo menos um meio de contato: `email` ou `phone`.

## 3. Identificação

- `customer_id` utiliza o prefixo `cus_` seguido de um UUIDv7.
- `brand_id` utiliza o prefixo `brd_` seguido de um UUIDv7.
- O identificador do cliente é permanente e não pode ser reutilizado.
- Cada cadastro pertence a uma única marca.
- Uma mesma pessoa pode possuir cadastros independentes em marcas diferentes.
- O identificador interno não deve conter dados pessoais.

## 4. Status

Valores permitidos:

- `active`: cadastro ativo.
- `blocked`: cadastro impedido de participar de operações comerciais.
- `archived`: cadastro arquivado.

O arquivamento preserva o histórico. O bloqueio não implica exclusão dos dados.

## 5. Dados de contato

- Nome, e-mail e telefone são opcionais individualmente.
- Pelo menos um dos campos `email` ou `phone` deve estar presente.
- E-mails devem ser armazenados normalizados.
- Telefones devem utilizar o formato internacional E.164.
- A normalização deve ocorrer antes do armazenamento.
- Dados inválidos devem ser rejeitados, sem correções silenciosas.
- Não se deve impor unicidade global ao e-mail ou telefone.

## 6. Privacidade e proteção de dados

Este contrato adota o princípio da minimização de dados.

Não devem ser armazenados nesta entidade:

- CPF ou documentos pessoais.
- Endereço residencial.
- Data de nascimento.
- Senhas ou credenciais.
- Dados bancários ou de cartões.
- Informações completas de pagamento recebidas do checkout.

O registro de cliente não representa consentimento para marketing.

Consentimentos, preferências de comunicação e respectivas evidências devem possuir estrutura própria, com rastreabilidade e possibilidade de revogação.

Retenção, anonimização e exclusão de dados devem obedecer a uma política específica de proteção de dados, considerando obrigações legais e registros comerciais que precisem ser preservados.

## 7. Datas

- `created_at` e `updated_at` são obrigatórios.
- Devem utilizar o formato ISO 8601 com indicação explícita de fuso horário.
- O padrão operacional é UTC.
- `created_at` não pode ser posterior a `updated_at`.

## 8. Validação e integridade

- O contrato utiliza JSON Schema Draft 2020-12.
- `additionalProperties` é `false`.
- Campos desconhecidos devem ser rejeitados.
- `schema_version` deve ser igual a `1`.
- O cliente deve referenciar uma marca existente.
- `customer_id` deve ser único.
- A aplicação deve validar a coerência das datas e os identificadores UUIDv7.
- A aplicação deve garantir o isolamento dos cadastros por marca.

## 9. Limites de responsabilidade

Este contrato não representa:

- Pedidos ou histórico de compras.
- Transações financeiras.
- Dados de checkout.
- Consentimentos de marketing.
- Preferências de comunicação.
- Políticas de retenção e exclusão.

Essas responsabilidades pertencem às respectivas entidades e módulos do SAR.

## 10. Evolução

Alterações incompatíveis exigem nova versão do contrato e procedimento de migração.

Campos não previstos nesta versão não podem ser adicionados silenciosamente.
