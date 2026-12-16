# Changelog

Todas as alterações relevantes do Sistema Autônomo de Renda (SAR) serão documentadas neste arquivo.

O formato segue uma adaptação do padrão [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), utilizando versionamento semântico quando aplicável.

## [Não lançado]

### Alterado
- Etapa 1D: schemas JSON movidos para `schemas/`; documentação dos contratos mantida em `docs/contracts/`.
- `schema_version` padronizado como inteiro `1` em todos os contratos.
- Schema de `event`: `provider` é o campo canônico de origem externa (`source_name` removido); `provider` e `external_event_id` obrigatórios quando `source_type` for `external`.
- `$id` dos schemas padronizado como URN estável: `urn:sar:schema:<entidade>`.
- Estados das ADRs 001–015 (ratificadas) e 016–019 (aprovadas) atualizados.

## [0.1.0] - 2026-12-16

### Adicionado
- Fundação inicial do repositório `sistema-autonomo-renda`.
- Configuração do Git com branch principal `main`.
- Configuração de autenticação SSH com o GitHub.
- Arquivo `.gitignore` com regras iniciais de proteção.
- Documento `VISION.md`.
- Documento `ARCHITECTURE.md`.
- Documento `AUTONOMY_POLICY.md`.
- Documento `DECISIONS.md`.
- Documento `README.md`.
- Publicação do repositório remoto no GitHub.

### Definido
- Objetivo de construir uma infraestrutura modular para negócios digitais.
- Modelo inicial baseado em produtos digitais.
- Empreendimento inicial: O Custo do Estado.
- Princípio de autonomia controlada.
- Investimento inicial autorizado de R$ 0.
- Separação entre infraestrutura do SAR e marcas operadas por ele.

### Observações
- A arquitetura permanece em fase de documentação e revisão.
- As tecnologias e integrações propostas ainda dependem de validação e aprovação quando aplicável.
- Nenhum módulo operacional de comércio, automação ou inteligência artificial foi implementado nesta versão.
