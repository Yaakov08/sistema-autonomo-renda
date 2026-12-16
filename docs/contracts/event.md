# Contrato de Dados — Event

## 1. Finalidade

A entidade `event` registra acontecimentos relevantes para o Sistema Autônomo de Renda (SAR), sejam eles originados internamente ou recebidos de serviços externos.

Exemplos:
- `payment.confirmed`
- `payment.refunded`
- `publication.failed`
- `customer.created`
- `integration.webhook_received`

O evento representa o acontecimento, não a execução das ações decorrentes dele.

## 2. Identificação

- Prefixo: `evt_`
- Formato: `evt_` + UUIDv7.
- O identificador é permanente e não reutilizável.

## 3. Campos

| Campo | Obrigatório | Descrição |
|---|---|---|
| `schema_version` | Sim | Versão do contrato (inteiro); valor atual `1`. |
| `event_id` | Sim | Identificador interno do evento. |
| `brand_id` | Não | Marca relacionada. Ausente para eventos globais do SAR. |
| `event_type` | Sim | Tipo do acontecimento, em formato hierárquico. |
| `source_type` | Sim | Origem interna (`internal`) ou externa (`external`). |
| `provider` | Condicional | Provedor externo que originou o evento. Obrigatório quando `source_type` for `external`. |
| `external_event_id` | Condicional | Identificador fornecido pela origem externa. Obrigatório quando `source_type` for `external`. |
| `occurred_at` | Sim | Momento em que o acontecimento ocorreu. |
| `received_at` | Sim | Momento em que o SAR recebeu ou registrou o evento. |
| `processed_at` | Não | Momento da conclusão do processamento. |
| `status` | Sim | Estado atual do processamento. |
| `correlation_id` | Não | Identificador para correlacionar operações e eventos relacionados. |
| `payload` | Sim | Dados necessários para interpretar o acontecimento. |

## 4. Status

- `received`: evento recebido e ainda não processado.
- `processing`: processamento em andamento.
- `processed`: processamento concluído.
- `failed`: processamento falhou.
- `ignored`: evento deliberadamente descartado, sem execução das ações correspondentes.

Um evento com status `processed` deve possuir `processed_at`.

## 5. Origem e deduplicação

`source_type` diferencia eventos internos de eventos externos.

`provider` identifica o provedor externo de origem, por exemplo `kiwify` ou `instagram`. Eventos internos (`source_type = internal`) não exigem `provider` nem `external_event_id`.

Eventos externos (`source_type = external`) devem informar `provider` e `external_event_id`; o schema rejeita eventos externos sem esses campos. O `provider` segue o mesmo formato do campo homônimo do contrato `integration`.

A deduplicação deve utilizar a combinação de `provider` e `external_event_id`, considerando também o escopo da integração quando necessário.

A aplicação deve impedir que o mesmo evento externo seja processado mais de uma vez. Não se deve presumir que eventos com payloads iguais sejam necessariamente duplicados.

## 6. Payload e segurança

O `payload` armazena um objeto JSON com os dados necessários para interpretar o evento.

Não deve conter:
- Senhas ou tokens de autenticação.
- Chaves privadas ou credenciais.
- Dados completos de cartões de pagamento.
- Dados pessoais desnecessários para a finalidade do evento.

A aplicação deve validar, filtrar e minimizar os dados recebidos antes de persistir o payload. O contrato estrutural não substitui essa validação.

## 7. Processamento e tentativas

O contrato registra o estado atual do evento, mas não mantém histórico de tentativas.

Tentativas, agendamentos de retry, mensagens de erro, logs e resultados de execução devem pertencer a uma estrutura própria de processamento.

Falhas recuperáveis podem gerar novas tentativas sem criar um novo evento. Eventos já processados não devem produzir efeitos novamente.

## 8. Regras de integridade da aplicação

A aplicação deve garantir:

1. `event_id` único.
2. `brand_id`, quando informado, deve referenciar uma marca existente.
3. Eventos externos devem identificar corretamente a origem.
4. A combinação de origem e identificador externo deve ser deduplicada no escopo apropriado.
5. `processed_at` deve existir quando o status for `processed`.
6. `occurred_at`, `received_at` e `processed_at` devem ser datas ISO 8601 com fuso explícito, armazenadas em UTC.
7. `processed_at` não pode anteceder `received_at`.
8. O payload deve passar por validação de segurança e minimização.

## 9. Lim
