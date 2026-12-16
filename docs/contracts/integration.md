# Contrato de Dados — Integration

**Entidade:** `integration`  
**Versão do contrato:** 1\
**Identificador:** `integration_id`  
**Prefixo:** `int_`  
**Localização do schema:** `schemas/integration.schema.json`

## 1. Objetivo

Representar uma conexão configurada entre o Sistema Autônomo de Renda e um serviço externo.

Exemplos:
- Plataforma de checkout e pagamentos.
- Rede social.
- Serviço de armazenamento de arquivos.
- Plataforma de e-mail.
- Serviço de análise de métricas.
- API de terceiros.

A entidade registra a configuração administrativa e operacional da integração. Não implementa a comunicação com o provedor nem armazena credenciais.

## 2. Estrutura de dados

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---:|---|
| `schema_version` | integer | Sim | Versão do contrato; valor atual `1`. |
| `integration_id` | string | Sim | Identificador interno único, com prefixo `int_` e UUIDv7. |
| `brand_id` | string | Não | Marca atendida. Ausente para integração global do SAR. |
| `provider` | string | Sim | Nome identificador do provedor. |
| `integration_type` | string | Sim | Categoria funcional da integração. |
| `name` | string | Sim | Nome administrativo da conexão. |
| `description` | string | Não | Descrição da finalidade. |
| `environment` | string | Sim | Ambiente utilizado. |
| `status` | string | Sim | Estado administrativo da integração. |
| `external_account_id` | string | Não | Identificador da conta no provedor, quando disponível. |
| `credential_reference` | string | Não | Referência a credencial armazenada em sistema seguro. |
| `configuration` | object | Sim | Configurações não secretas e específicas do provedor. |
| `created_at` | string | Sim | Data de criação. |
| `updated_at` | string | Sim | Data da última atualização. |
| `last_verified_at` | string | Não | Última verificação bem-sucedida da conexão. |

## 3. Categorias (`integration_type`)

Valores permitidos:
- `payment`
- `social_media`
- `storage`
- `email`
- `analytics`
- `checkout`
- `automation`
- `other`

Uma integração pode atender a mais de uma finalidade funcional no futuro. Na versão 1, cada cadastro terá uma categoria principal.

## 4. Ambientes

- `production`: ambiente de produção.
- `sandbox`: ambiente de testes.
- `development`: ambiente de desenvolvimento.

Credenciais e dados de ambientes diferentes devem permanecer isolados.

## 5. Estados (`status`)

| Estado | Significado |
|---|---|
| `draft` | Cadastro criado, ainda não configurado. |
| `active` | Integração habilitada para uso. |
| `disabled` | Integração desativada administrativamente. |
| `error` | Integração apresenta falha que impede seu funcionamento normal. |
| `revoked` | A autorização ou conexão foi revogada. |

O estado `active` não garante que cada chamada ao provedor terá sucesso. Falhas individuais devem ser registradas nos eventos e logs correspondentes.

## 6. Regras de integridade

1. `integration_id` é único, permanente e não reutilizável.
2. `provider` deve identificar o serviço externo de forma estável e padronizada.
3. `brand_id`, quando informado, deve referenciar uma marca existente.
4. Integrações globais não devem acessar automaticamente dados de todas as marcas.
5. Cada integração deve possuir escopo de acesso mínimo.
6. Credenciais não podem ser armazenadas em `configuration`, `description` ou qualquer outro campo deste contrato.
7. `credential_reference` deve apontar para um mecanismo seguro de gerenciamento de segredos.
8. A referência não deve conter o próprio segredo nem permitir sua recuperação sem autorização.
9. `external_account_id` não substitui `integration_id`.
10. A desativação ou revogação não deve apagar os eventos e registros históricos relacionados.
11. `updated_at` deve ser atualizado quando os dados administrativos forem modificados.
12. `last_verified_at` só deve ser atualizado após verificação efetivamente bem-sucedida.

## 7. Configuração

`configuration` permite armazenar parâmetros não secretos necessários à integração, por exemplo:
- Identificador de versão de API.
- Preferências de comunicação.
- Endpoints públicos documentados.
- Identificadores não secretos de recursos.
- Opções operacionais específicas do provedor.

A aplicação deverá validar o conteúdo de `configuration` conforme o provedor e a integração. O contrato genérico não permite presumir que qualquer configuração seja segura.

## 8. Limites do contrato

Este contrato não define:
- Armazenamento ou rotação de credenciais.
- Autenticação e autorização.
- Implementação dos adaptadores de API.
- Webhooks e validação de assinaturas.
- Política de retentativas.
- Limites de requisições.
- Monitoramento e alertas.
- Custos e faturamento dos provedores.
- Permissões específicas de cada plataforma.

Esses assuntos serão definidos nos módulos de integração, segurança e automação.

## 9. Segurança e privacidade

O SAR deve utilizar credenciais com privilégios mínimos, separadas por ambiente e, quando apropriado, por marca.

Credenciais devem ser revogáveis e armazenadas fora do repositório. Arquivos `.env`, tokens, chaves privadas e senhas não podem ser versionados.

Integrações não devem receber acesso irrestrito ao banco de dados ou aos dados de outras marcas.

## 10. Validações da aplicação

Além do JSON Schema, a aplicação deverá validar:
- UUIDv7 e prefixo do identificador.
- Existência da marca, quando informada.
- Padronização do nome do provedor.
- Compatibilidade entre provedor e categoria.
- Escopo de acesso e isolamento entre marcas.
- Existência e autorização da referência de credencial.
- Ausência de segredos na configuração.
- Coerência dos horários.
- Unicidade administrativa conforme as regras do provedor.

## 11. Evolução

Alterações incompatíveis exigem nova versão do contrato e estratégia de migração. Configurações específicas devem evoluir sem comprometer a estrutura central da entidade.
