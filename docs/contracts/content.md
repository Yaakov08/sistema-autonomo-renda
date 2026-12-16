# Content — Contrato de Dados

**Versão do contrato:** 1  
**Entidade:** `content`  
**Status:** Pré-aprovado para implementação

## 1. Objetivo

Representar materiais editoriais produzidos, planejados ou mantidos pelo Sistema Autônomo de Renda (SAR).

O conteúdo é independente dos canais de distribuição e pode ser reutilizado em diferentes publicações e campanhas.

Exemplos:
- Artigos.
- Guias e materiais educativos.
- Roteiros de vídeo.
- Publicações para redes sociais.
- E-mails.
- Textos comerciais.
- Materiais institucionais.

## 2. Estrutura de dados

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `schema_version` | integer | Sim | Versão do contrato; valor atual `1`. |
| `content_id` | string | Sim | Identificador `cnt_` + UUIDv7 |
| `brand_id` | string | Sim | Marca responsável |
| `title` | string | Sim | Título do conteúdo |
| `slug` | string | Não | Identificador textual auxiliar |
| `content_type` | string | Sim | Tipo de material |
| `status` | string | Sim | Situação editorial |
| `locale` | string | Sim | Idioma do conteúdo |
| `body` | string | Não | Conteúdo textual principal |
| `summary` | string | Não | Resumo ou descrição |
| `product_ids` | array | Não | Produtos relacionados |
| `campaign_ids` | array | Não | Campanhas relacionadas |
| `created_at` | string | Sim | Data de criação |
| `updated_at` | string | Sim | Última atualização |

## 3. Identificação

- `content_id` utiliza o prefixo `cnt_` seguido de UUIDv7.
- `brand_id` utiliza o prefixo `brd_` seguido de UUIDv7.
- O identificador interno é permanente e não pode ser reutilizado.
- Cada conteúdo pertence a uma única marca.
- O slug é auxiliar, pode mudar e não substitui o identificador interno.

## 4. Tipos de conteúdo

Valores permitidos:

- `article`: artigo ou texto editorial.
- `social_post`: conteúdo destinado a redes sociais.
- `video_script`: roteiro de vídeo.
- `email`: conteúdo de e-mail.
- `guide`: guia ou material educativo.
- `landing_page`: conteúdo de página de conversão.
- `advertisement`: material publicitário.
- `other`: outro tipo de conteúdo.

O tipo identifica a finalidade editorial do material, não seu formato de arquivo.

## 5. Status editorial

Valores permitidos:

- `draft`: conteúdo em elaboração.
- `review`: aguardando revisão.
- `approved`: aprovado para uso ou publicação.
- `archived`: conteúdo arquivado.

A aprovação editorial não representa autorização automática para publicação em qualquer canal.

A aplicação deve respeitar as políticas de autonomia e publicação do SAR.

## 6. Idioma

O campo `locale` utiliza identificadores de idioma compatíveis com BCP 47.

Exemplos:
- `pt-BR`
- `en-US`
- `es-ES`

## 7. Corpo do conteúdo

`body` armazena o conteúdo textual principal.

O formato estruturado, quando necessário, deverá ser definido pelo módulo editorial. Nesta versão, o contrato não impõe um editor específico ou uma linguagem de marcação.

O corpo pode estar ausente quando o conteúdo ainda estiver em planejamento ou for mantido externamente por uma integração.

## 8. Relacionamentos

### Produtos

`product_ids` contém identificadores de produtos relacionados ao conteúdo.

Cada produto deve pertencer à mesma marca.

### Campanhas

`campaign_ids` contém identificadores de campanhas relacionadas ao conteúdo.

Cada campanha deve pertencer à mesma marca.

Os relacionamentos são opcionais e não substituem o registro de publicação.

## 9. Datas

- `created_at` e `updated_at` são obrigatórios.
- Devem utilizar ISO 8601 com fuso horário explícito.
- O padrão operacional é UTC.
- `created_at` não pode ser posterior a `updated_at`.

## 10. Validação e integridade

- O contrato utiliza JSON Schema Draft 2020-12.
- `additionalProperties` é `false`.
- Campos desconhecidos devem ser rejeitados.
- `schema_version` deve ser igual a `1`.
- `brand_id` deve referenciar uma marca existente.
- Produtos e campanhas relacionados devem pertencer à mesma marca.
- `content_id` deve ser único.
- O idioma deve respeitar BCP 47.
- As datas devem ser coerentes.
- Os estados editoriais devem respeitar as transições permitidas pela aplicação.

## 11. Limites de responsabilidade

Este contrato não representa:

- Publicações efetivas em plataformas.
- Agendamentos de publicação.
- Métricas de alcance ou engajamento.
- Arquivos de imagem, vídeo ou áudio.
- Direitos autorais e licenças de ativos.
- Histórico detalhado de revisões editoriais.

Essas responsabilidades pertencem às entidades e módulos específicos do SAR.

A publicação será representada pela entidade `publication`. Arquivos e materiais binários serão representados pela entidade `asset`.

## 12. Evolução

Alterações incompatíveis exigem nova versão do contrato e procedimento de migração.

O conteúdo deve permanecer independente dos canais e fornecedores de distribuição.
