# SAR — Architecture Decision Records
**Versão:** 1.0.0  
**Estado:** ADR-001 a ADR-015 ratificadas; ADR-016 a ADR-019 aprovadas

## ADR-001 — Modelo de negócio

**Decisão:** Produtos digitais.

**Motivo:** Permitem distribuição repetida, baixo custo marginal e potencial de escala.

## ADR-002 — Primeiro empreendimento

**Decisão:** O Custo do Estado.

**Motivo:** Projeto editorial já definido, com missão, público e identidade visual estabelecidos.

## ADR-003 — Primeiro produto

**Decisão:** Guia digital em PDF.

**Nome provisório:** Entendendo a Economia do Brasil.

**Preço experimental:** R$ 19,90.

**Condição:** Sujeito a validação comercial.

## ADR-004 — Canal inicial de aquisição

**Decisão:** Instagram.

**Estratégia:** Dois carrosséis e um vídeo narrado por semana.

**Motivo:** Formato compatível com a identidade editorial e produção sem exposição pessoal.

## ADR-005 — Investimento inicial

**Decisão:** R$ 0.

**Consequência:** Utilização de recursos gratuitos e adiamento de integrações pagas.

## ADR-006 — Linguagem de programação

**Decisão:** Python.

**Motivo:** Compatibilidade com o ambiente existente e facilidade de automação.

## ADR-007 — Agendamento

**Decisão:** GitHub Actions.

**Motivo:** Permite executar rotinas sem manter o computador pessoal ligado.

## ADR-008 — Banco inicial

**Decisão:** SQLite.

**Motivo:** Simplicidade, portabilidade e ausência de infraestrutura de banco de dados dedicada.

## ADR-009 — Checkout

**Decisão:** Plataforma externa especializada.

**Candidata inicial:** Kiwify.

**Estado:** Seleção definitiva pendente de verificação operacional e comercial.

## ADR-010 — Entrega

**Decisão:** Delegar à solução mais simples, confiável e economicamente viável.

**Critérios:** Entrega automática, confirmação de pagamento, suporte a PDF, experiência do comprador e tratamento de reembolsos.

## ADR-011 — Inteligência artificial

**Decisão:** ChatGPT como ferramenta principal durante o desenvolvimento.

**Integração programática:** Adiada até existir orçamento e justificativa econômica.

## ADR-012 — Autonomia

**Decisão:** Autonomia controlada.

**Regra:** Operações rotineiras automatizadas; exceções financeiras, editoriais e de segurança submetidas aos limites definidos.

## ADR-013 — Separação entre marca e infraestrutura

**Decisão:** O SAR será independente de O Custo do Estado.

**Motivo:** Permitir adicionar outras marcas e produtos sem duplicar o mecanismo central.

## ADR-014 — Segurança

**Decisão:** Princípio do menor privilégio, proteção de credenciais e registros auditáveis.

## ADR-015 — Expansão

**Decisão:** Não iniciar um segundo produto antes de validar o primeiro fluxo comercial.

## Histórico de decisões

| ID | Estado |
|---|---|
| ADR-001 a ADR-015 | Ratificadas |
| ADR-016 a ADR-019 | Aprovadas |

Toda alteração deverá registrar justificativa, impacto e versão.



## ADR-016 — Estrutura de Diretórios do Projeto

**Status:** Aprovada  
**Data:** 2026-12-16

### Contexto

O SAR deverá administrar múltiplas marcas e produtos digitais utilizando uma infraestrutura compartilhada.

A organização dos arquivos precisa preservar a separação entre o código central, os módulos funcionais, as marcas administradas, a documentação e os dados operacionais.

### Decisão

Adotar uma estrutura modular de diretórios, organizada em três áreas principais:

1. Infraestrutura e código compartilhado, em `src/sar/`.
2. Marcas e seus respectivos recursos, em `brands/`.
3. Dados operacionais e temporários, em `var/`.

A estrutura completa aprovada está definida na proposta de diretórios da Etapa 1C.1.

### Regras arquiteturais

- O código central não poderá depender de informações específicas de uma marca.
- Cada marca deverá possuir identificação e configuração próprias.
- Os módulos deverão ser reutilizáveis entre diferentes marcas.
- Integrações externas ficarão separadas da lógica central.
- Esquemas de validação deverão ser centralizados em `schemas/`.
- Testes automatizados deverão permanecer em `tests/`.
- Documentação técnica deverá ser organizada em `docs/`.
- Dados operacionais, bancos locais, logs, exportações e arquivos temporários deverão permanecer em `var/`.
- O conteúdo de `var/` não deverá ser versionado no Git.
- A criação de diretórios e módulos ocorrerá progressivamente, conforme sua necessidade real.

### Consequências

**Benefícios esperados:**
- Separação entre infraestrutura e empreendimentos.
- Reutilização de funcionalidades.
- Facilidade para adicionar novas marcas.
- Maior organização e manutenção do código.
- Redução do risco de mistura entre dados de diferentes negócios.

**Custos e limitações:**
- Necessidade de estabelecer contratos entre os módulos.
- Maior disciplina na organização dos arquivos.
- Necessidade de validar o isolamento de dados entre marcas.

### Escopo

Esta decisão define a organização lógica do projeto. Não representa a implementação dos diretórios, módulos ou funcionalidades descritos.

## ADR-017 — Sistema de Identificadores

**Status:** Aprovada  
**Data:** 2026-12-16

### Contexto

O SAR deverá administrar múltiplas marcas, produtos, clientes, pedidos, campanhas, conteúdos e integrações.

É necessário estabelecer um padrão de identificação que garanta unicidade, estabilidade, rastreabilidade e independência em relação aos nomes das entidades e aos provedores externos.

### Decisão

Adotar UUIDv7 como padrão para todos os identificadores internos do SAR, acompanhado de um prefixo que identifica o tipo da entidade.

Formato:

`<prefixo><uuidv7>`

Exemplos:

- `brd_019b8a2c-7f31-7a21-9d40-123456789abc`
- `prd_019b8a2c-8a42-7b31-8e50-123456789abc`
- `ord_019b8a2c-9b53-7c41-8f60-123456789abc`

### Registro inicial de prefixos

| Entidade | Prefixo |
|---|---|
| Marca | `brd_` |
| Produto | `prd_` |
| Conteúdo | `cnt_` |
| Campanha | `cmp_` |
| Cliente | `cus_` |
| Pedido | `ord_` |
| Evento | `evt_` |
| Integração | `int_` |
| Fonte | `src_` |

Novos tipos de entidades poderão receber prefixos próprios, respeitando a convenção estabelecida.

### Regras gerais

1. Todos os identificadores internos serão gerados pelo SAR.
2. Os identificadores serão permanentes e não poderão ser reutilizados.
3. Cada tipo de entidade terá um prefixo exclusivo.
4. Os UUIDs deverão seguir o formato canônico, em letras minúsculas.
5. Os identificadores não poderão depender de nomes, títulos, datas, slugs ou dados pessoais.
6. Alterações de nome ou slug não poderão modificar o identificador original.
7. Slugs serão utilizados apenas como identificadores auxiliares legíveis.
8. Slugs deverão respeitar o contexto de unicidade definido para cada entidade.

### Identificadores externos

IDs fornecidos por plataformas externas deverão ser armazenados separadamente dos identificadores internos.

Cada referência externa deverá permitir identificar, no mínimo, o provedor e o identificador fornecido por ele.

Os identificadores externos nunca substituirão as chaves primárias internas do SAR.

### Eventos e idempotência

Eventos terão identificadores internos próprios.

Notificações recebidas de provedores externos deverão possuir mecanismo de deduplicação, utilizando a identificação do provedor e o identificador externo do evento.

O processamento repetido de uma mesma notificação não poderá gerar duplicação de operações comerciais.

### Isolamento entre marcas

Registros comerciais e operacionais deverão manter associação explícita com a marca correspondente, quando aplicável.

Clientes serão isolados por marca por padrão. Não haverá compartilhamento automático de registros ou dados pessoais entre marcas.

A unicidade global dos identificadores não substitui os mecanismos de autorização e isolamento de dados.

### Implementação técnica

A geração de UUIDv7 deverá ficar encapsulada em um componente central do SAR.

Os módulos não deverão implementar seus próprios geradores independentes.

A implementação deverá utilizar a biblioteca padrão do Python quando compatível ou uma biblioteca externa apropriada, sem expor essa dependência aos demais módulos.

### Consequências

**Benefícios esperados:**

- Identificadores estáveis e únicos.
- Melhor rastreabilidade dos registros.
- Independência em relação a plataformas externas.
- Ordenação temporal aproximada dos registros.
- Facilidade de integração entre módulos.
- Maior segurança contra enumeração simples de registros.

**Custos e limitações:**

- Necessidade de implementar um gerador central.
- Necessidade de manter um registro dos prefixos.
- Os prefixos acrescentam uma pequena camada de tratamento aos identificadores.
- UUIDv7 não substitui controles de acesso nem mecanismos de segurança.

### Escopo

Esta decisão estabelece a convenção oficial de identificação do SAR. Não representa a implementação do gerador, dos esquemas ou das entidades.

A implementação ocorrerá em etapa posterior, conforme os contratos técnicos do projeto.

## ADR-018 — Convenções de Nomenclatura e Representação de Dados

**Status:** Aprovada  
**Data:** 2026-12-16

### Contexto

O SAR será composto por módulos independentes que precisarão compartilhar, armazenar e processar informações de maneira consistente.

É necessário estabelecer convenções comuns para nomenclatura, representação, validação, armazenamento e versionamento de dados.

### 1. Convenções de nomenclatura

Adotar os seguintes padrões:

| Elemento | Convenção | Exemplo |
|---|---|---|
| Arquivos e diretórios | `snake_case` | `order_manager.py` |
| Variáveis | `snake_case` | `customer_id` |
| Funções | `snake_case` | `create_order()` |
| Classes Python | `PascalCase` | `OrderManager` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_RETRIES` |
| Chaves JSON | `snake_case` | `created_at` |
| Identificadores | Prefixo + UUIDv7 | `ord_019...` |
| Slugs | `kebab-case` | `guia-economia-brasil` |

### 2. Representação e intercâmbio de dados

- JSON será o formato principal de intercâmbio entre módulos.
- Arquivos de dados deverão utilizar codificação UTF-8.
- Datas e horários deverão seguir ISO 8601.
- Horários deverão ser armazenados em UTC, com informação explícita de fuso quando necessária.
- Valores monetários deverão ser representados por números inteiros em unidades mínimas da moeda, como centavos.
- Valores monetários deverão identificar sua moeda, utilizando códigos ISO 4217, como `BRL`.
- Valores booleanos deverão utilizar `true` e `false`.
- Valores ausentes poderão utilizar `null`, desde que o contrato do campo permita.

Exemplo:

```json
{
  "amount_cents": 29790,
  "currency": "BRL"
}
```

### 3. Contratos de dados

Todo contrato deverá definir, conforme aplicável:

- Nome e finalidade dos campos.
- Tipos de dados.
- Campos obrigatórios e opcionais.
- Regras de validação.
- Valores permitidos e restrições.
- Versão do esquema.

Os contratos deverão ser documentados e centralizados em `schemas/`.

### 4. Versionamento e compatibilidade

- Todo esquema de dados deverá possuir versão explícita.
- Alterações incompatíveis exigirão uma nova versão do esquema.
- Alterações compatíveis poderão permanecer na versão existente.
- Os módulos não poderão modificar silenciosamente dados cuja responsabilidade pertença a outros módulos.
- Alterações incompatíveis deverão possuir estratégia documentada de migração.
- A compatibilidade entre versões deverá ser considerada nas integrações e nos dados persistidos.

### 5. Validação e tratamento de erros

- Dados recebidos deverão ser validados conforme seus contratos.
- Dados inválidos deverão ser rejeitados, sem correções silenciosas ou interpretações arbitrárias.
- Erros deverão ser registrados de maneira estruturada.
- Registros de erro não deverão expor credenciais, segredos ou dados pessoais desnecessários.
- A validação deverá ocorrer nas fronteiras entre módulos e nas entradas externas.

### 6. Formatos complementares

JSON será o padrão principal de intercâmbio, mas não será o único formato permitido.

Outros formatos poderão ser utilizados quando houver justificativa técnica, incluindo:

- SQLite para persistência estruturada.
- CSV para exportação e intercâmbio tabular.
- Outros formatos específicos quando necessários para integrações.

A utilização de formatos complementares não deverá comprometer a consistência dos contratos de dados.

### Consequências

**Benefícios esperados:**

- Consistência entre módulos.
- Maior facilidade de integração.
- Redução de erros de interpretação.
- Melhor rastreabilidade e manutenção.
- Compatibilidade controlada ao longo da evolução do sistema.
- Maior facilidade para exportar e migrar dados.

**Custos e limitações:**

- Necessidade de manter esquemas atualizados.
- Maior rigor na validação das entradas.
- Necessidade de documentar migrações e compatibilidade.
- Trabalho adicional para manter contratos consistentes entre módulos.

### Escopo

Esta decisão estabelece as convenções oficiais de nomenclatura e representação de dados do SAR. Não representa a implementação dos esquemas, validadores, mecanismos de migração ou persistência.

## ADR-019 — Inventário de Entidades Fundamentais

**Status:** Aprovada  
**Data:** 2026-12-16

### Contexto

O SAR deverá administrar múltiplas marcas e seus respectivos produtos, conteúdos, clientes, pedidos, campanhas e integrações.

É necessário estabelecer um inventário inicial de entidades para orientar a criação dos contratos técnicos e preservar a separação de responsabilidades entre os módulos.

### Decisão

Adotar as seguintes 11 entidades fundamentais:

#### 1. Entidades de negócio

| Entidade | Responsabilidade |
|---|---|
| `brand` | Representar cada marca administrada pelo SAR. |
| `product` | Representar produtos comercializados por uma marca. |
| `product_version` | Identificar versões específicas de produtos e suas entregas. |
| `customer` | Representar clientes associados a uma marca. |
| `order` | Registrar pedidos e seu estado comercial. |
| `campaign` | Organizar campanhas de aquisição e divulgação. |

#### 2. Entidades editoriais

| Entidade | Responsabilidade |
|---|---|
| `content` | Armazenar conteúdos editoriais, como artigos, roteiros e carrosséis. |
| `publication` | Registrar publicações agendadas ou realizadas em plataformas externas. |
| `asset` | Representar arquivos associados aos conteúdos, como imagens, vídeos e documentos. |

#### 3. Entidades operacionais

| Entidade | Responsabilidade |
|---|---|
| `event` | Registrar acontecimentos internos e notificações externas. |
| `integration` | Representar conexões com plataformas e serviços externos. |

### Princípios de relacionamento

1. Uma marca poderá administrar vários produtos, conteúdos, clientes e campanhas.
2. Um produto poderá possuir várias versões.
3. Um conteúdo poderá utilizar vários arquivos.
4. Um conteúdo poderá originar várias publicações.
5. Um pedido poderá conter vários produtos.
6. Eventos poderão estar associados a diferentes entidades.
7. Integrações externas não serão proprietárias dos dados internos do SAR.
8. Dados de clientes permanecerão isolados por marca, sem compartilhamento automático.

### Regras arquiteturais

- Produto e versão de produto serão entidades distintas.
- Conteúdo e publicação serão entidades distintas.
- Pedidos serão registros internos do SAR, independentes dos identificadores dos provedores de pagamento.
- Eventos terão identidade e rastreabilidade próprias.
- As relações e cardinalidades definitivas serão especificadas nos contratos técnicos.
- Novas entidades poderão ser adicionadas mediante justificativa arquitetural.

### Consequências

**Benefícios esperados:**

- Organização consistente dos dados.
- Separação clara de responsabilidades.
- Facilidade de expansão para novas marcas.
- Maior rastreabilidade comercial e operacional.
- Redução do acoplamento entre módulos e plataformas externas.

**Custos e limitações:**

- Necessidade de definir contratos específicos para cada entidade.
- Necessidade de estabelecer relacionamentos e regras de integridade.
- Maior rigor na manutenção dos dados multi-marca.

### Escopo

Esta decisão aprova o inventário conceitual inicial das entidades fundamentais do SAR. Não representa a implementação das entidades, dos esquemas ou dos relacionamentos.

A definição dos contratos técnicos ocorrerá progressivamente, começando pela entidade `brand`.
