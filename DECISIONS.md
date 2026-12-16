# SAR — Architecture Decision Records
**Versão:** 1.0.0  
**Estado:** Proposta para aprovação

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
| ADR-001 a ADR-015 | Propostas para aprovação |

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
