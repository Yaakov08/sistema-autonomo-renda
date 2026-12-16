# Publication — Contrato de Dados

**Versão do contrato:** 1  
**Entidade:** `publication`  
**Status:** Pré-aprovado para implementação

## 1. Objetivo

Representar uma publicação de conteúdo em um canal de distribuição, independentemente da plataforma utilizada.

Uma publicação relaciona um conteúdo editorial a um canal, preservando seu estado, agendamento, data efetiva e referência externa.

Um mesmo conteúdo pode possuir várias publicações.

## 2. Estrutura de dados

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `schema_version` | integer | Sim | Versão do contrato; valor atual `1`. |
| `publication_id` | string | Sim | Identificador `pub_` + UUIDv7 |
| `brand_id` | string | Sim | Marca responsável |
| `content_id` | string | Sim | Conteúdo associado |
| `campaign_id` | string | Não | Campanha relacionada |
| `channel` | string | Sim | Canal de distribuição |
| `status` | string | Sim | Estado da publicação |
| `scheduled_at` | string | Não | Data planejada |
| `published_at` | string | Não | Data efetiva |
| `external_reference` | object | Não | Referência na plataforma |
| `created_at` | string | Sim | Data de criação |
| `updated_at` | string | Sim | Última atualização |

## 3. Identificação

- `publication_id` utiliza o prefixo `pub_` seguido de UUIDv7.
- `brand_id` utiliza o prefixo `brd_` seguido de UUIDv7.
- `content_id` utiliza o prefixo `cnt_` seguido de UUIDv7.
- `campaign_id`, quando informado, utiliza o prefixo `cmp_` seguido de UUIDv7.
- O identificador interno é permanente e não pode ser reutilizado.
- Cada publicação pertence a uma única marca.

## 4. Canais

Valores permitidos:

- `instagram`
- `facebook`
- `tiktok`
- `youtube`
- `website`
- `email`
- `whatsapp`
- `other`

O canal identifica o destino da publicação, não a modalidade de aquisição.

## 5. Status

Valores permitidos:

- `draft`: publicação ainda em preparação.
- `scheduled`: publicação agendada.
- `published`: publicação efetivamente realizada.
- `failed`: tentativa de publicação que falhou.
- `cancelled`: publicação cancelada.
- `removed`: publicação anteriormente realizada, mas removida do canal externo.

A aplicação deve controlar as transições permitidas entre os estados.

Uma publicação só pode ser marcada como `published` quando houver confirmação da publicação efetiva.

## 6. Agendamento e datas

- `scheduled_at` é opcional.
- `published_at` é opcional.
- Ambas devem utilizar ISO 8601 com fuso horário explícito.
- O padrão operacional é UTC.
- Uma publicação agendada deve possuir `scheduled_at`.
- Uma publicação confirmada deve possuir `published_at`.
- `created_at` não pode ser posterior a `updated_at`.

## 7. Referência externa

`external_reference` permite registrar a publicação na plataforma de destino.

Campos:

- `provider`: nome ou identificador da plataforma.
- `external_publication_id`: identificador atribuído pela plataforma.
- `url`: endereço público da publicação, quando disponível.

A referência externa não substitui `publication_id`.

A aplicação deve validar URLs e preservar os identificadores externos para rastreabilidade.

## 8. Relacionamentos

- O conteúdo associado deve existir e pertencer à mesma marca.
- A campanha, quando informada, deve existir e pertencer à mesma marca.
- Uma campanha pode possuir diversas publicações.
- Um conteúdo pode originar diversas publicações.

## 9. Validação e integridade

- O contrato utiliza JSON Schema Draft 2020-12.
- `additionalProperties` é `false`.
- Campos desconhecidos devem ser rejeitados.
- `schema_version` deve ser igual a `1`.
- `publication_id` deve ser único.
- Os estados devem respeitar as regras de transição.
- Datas devem ser coerentes.
- Referências externas devem ser rastreáveis.
- A publicação deve respeitar a aprovação editorial e a política de autonomia do SAR.

## 10. Limites de responsabilidade

Este contrato não representa:

- O conteúdo editorial em si.
- Métricas de alcance, visualização ou engajamento.
- Despesas de publicidade.
- Credenciais de plataformas.
- Comentários e interações do público.
- Histórico completo de tentativas técnicas.

Essas responsabilidades pertencem às respectivas entidades e módulos do SAR.

## 11. Evolução

Alterações incompatíveis exigem nova versão do contrato e procedimento de migração.

O contrato deve permanecer independente de fornecedores e plataformas específicas.
