# Campaign — Contrato de Dados

**Versão do contrato:** 1  
**Entidade:** `campaign`  
**Status:** Pré-aprovado para implementação

## 1. Objetivo

Representar uma iniciativa de marketing ou aquisição vinculada a uma marca do Sistema Autônomo de Renda (SAR).

Uma campanha pode utilizar canais orgânicos, pagos ou mistos. O contrato é independente das plataformas utilizadas.

Uma campanha pode promover um ou mais produtos. Também pode existir sem associação direta a um produto, por exemplo, uma iniciativa institucional de reconhecimento de marca.

## 2. Estrutura de dados

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `schema_version` | integer | Sim | Versão do contrato; valor atual `1`. |
| `campaign_id` | string | Sim | Identificador `cmp_` + UUIDv7 |
| `brand_id` | string | Sim | Marca responsável |
| `name` | string | Sim | Nome da campanha |
| `description` | string | Não | Descrição e contexto |
| `objective` | string | Sim | Objetivo principal |
| `status` | string | Sim | Situação da campanha |
| `channels` | array | Sim | Canais utilizados |
| `product_ids` | array | Não | Produtos promovidos |
| `start_at` | string | Não | Início planejado ou efetivo |
| `end_at` | string | Não | Encerramento planejado ou efetivo |
| `external_references` | array | Não | Identificadores em plataformas externas |
| `created_at` | string | Sim | Data de criação |
| `updated_at` | string | Sim | Última atualização |

## 3. Identificação

- `campaign_id` utiliza o prefixo `cmp_` seguido de UUIDv7.
- `brand_id` utiliza o prefixo `brd_` seguido de UUIDv7.
- O identificador interno é permanente e não pode ser reutilizado.
- Cada campanha pertence a uma única marca.
- Uma campanha pode estar associada a vários produtos da mesma marca.
- O nome não precisa ser globalmente exclusivo.

## 4. Objetivos

Valores permitidos:

- `awareness`: reconhecimento de marca.
- `traffic`: geração de tráfego.
- `leads`: captação de contatos interessados.
- `sales`: geração de vendas.
- `engagement`: interação e relacionamento com o público.
- `retention`: retenção e relacionamento com clientes.
- `other`: objetivo não contemplado nas opções anteriores.

O objetivo representa a finalidade principal da campanha. Indicadores e resultados serão registrados em estruturas próprias de análise.

## 5. Status

Valores permitidos:

- `draft`: campanha em planejamento.
- `active`: campanha em execução.
- `paused`: campanha temporariamente interrompida.
- `completed`: campanha concluída.
- `archived`: campanha arquivada.

As transições de estado devem ser controladas pela aplicação.

O arquivamento preserva o histórico e não representa exclusão.

## 6. Canais

O campo `channels` aceita um ou mais canais:

- `instagram`
- `facebook`
- `tiktok`
- `youtube`
- `website`
- `email`
- `whatsapp`
- `other`

Uma campanha pode utilizar mais de um canal simultaneamente.

A classificação do canal não determina se a divulgação é orgânica ou paga. Essa informação, quando necessária, deverá ser registrada em estruturas específicas de publicação ou aquisição.

## 7. Produtos associados

`product_ids` contém identificadores dos produtos promovidos pela campanha.

Regras:

- Cada identificador deve utilizar o prefixo `prd_` seguido de UUIDv7.
- Não são permitidos identificadores duplicados no mesmo array.
- Os produtos devem existir e pertencer à mesma marca da campanha.
- A associação de produtos é opcional.

## 8. Período

- `start_at` e `end_at` são opcionais.
- Quando informados, devem utilizar ISO 8601 com fuso horário explícito.
- O padrão operacional é UTC.
- Quando ambas as datas existirem, `start_at` não pode ser posterior a `end_at`.
- A aplicação deve distinguir datas planejadas de datas efetivas quando necessário.

## 9. Referências externas

O campo `external_references` permite relacionar a campanha a registros de plataformas externas.

Cada referência contém:

- `provider`: identificação da plataforma.
- `external_campaign_id`: identificador da campanha na plataforma.

O identificador externo não substitui `campaign_id`.

Uma campanha pode possuir várias referências externas, desde que as associações sejam legítimas e rastreáveis.

## 10. Validação e integridade

- O contrato utiliza JSON Schema Draft 2020-12.
- `additionalProperties` é `false`.
- Campos desconhecidos devem ser rejeitados.
- `schema_version` deve ser igual a `1`.
- `brand_id` deve referenciar uma marca existente.
- Produtos associados devem pertencer à marca da campanha.
- `campaign_id` deve ser único.
- Datas devem ser coerentes.
- Canais e objetivos devem respeitar os valores permitidos.
- Referências externas devem ser validadas pela aplicação.

## 11. Limites de responsabilidade

Este contrato não representa:

- Publicações individuais.
- Anúncios ou peças criativas.
- Métricas e resultados detalhados.
- Despesas e pagamentos de publicidade.
- Orçamentos financeiros.
- Leads ou cadastros de clientes.
- Pedidos ou vendas individuais.

Essas responsabilidades pertencem às entidades e módulos específicos do SAR.

Uma publicação pode ser associada a uma campanha por meio da entidade `publication`. Os gastos devem ser registrados em estrutura financeira própria, respeitando as autorizações de despesas previstas na política de autonomia.

## 12. Evolução

Alterações incompatíveis exigem nova versão do contrato e procedimento de migração.

O contrato deve permanecer independente de fornecedores e plataformas específicas.
