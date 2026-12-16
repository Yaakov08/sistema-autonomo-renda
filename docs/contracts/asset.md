# Asset — Contrato de Dados

**Versão do contrato:** 1  
**Entidade:** `asset`  
**Status:** Pré-aprovado para implementação

## 1. Objetivo

Representar arquivos e recursos digitais utilizados pelas marcas e módulos do Sistema Autônomo de Renda (SAR).

A entidade registra metadados, localização, características técnicas e informações básicas de licenciamento dos recursos.

Exemplos:
- Imagens.
- Vídeos.
- Áudios.
- Documentos PDF.
- Planilhas.
- Arquivos de design.
- Outros recursos digitais.

O registro do asset é independente do serviço utilizado para armazenar o arquivo físico.

## 2. Estrutura de dados

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `schema_version` | integer | Sim | Versão do contrato; valor atual `1`. |
| `asset_id` | string | Sim | Identificador `ast_` + UUIDv7 |
| `brand_id` | string | Sim | Marca responsável |
| `name` | string | Sim | Nome descritivo |
| `asset_type` | string | Sim | Tipo do recurso |
| `mime_type` | string | Sim | Tipo MIME |
| `storage_provider` | string | Sim | Serviço ou sistema de armazenamento |
| `storage_key` | string | Sim | Identificador ou caminho no armazenamento |
| `file_name` | string | Não | Nome original do arquivo |
| `file_size_bytes` | integer | Não | Tamanho em bytes |
| `checksum_sha256` | string | Não | Hash SHA-256 do arquivo |
| `status` | string | Sim | Situação do recurso |
| `license` | object | Não | Informações de licença e direitos |
| `created_at` | string | Sim | Data de criação |
| `updated_at` | string | Sim | Última atualização |

## 3. Identificação

- `asset_id` utiliza o prefixo `ast_` seguido de UUIDv7.
- `brand_id` utiliza o prefixo `brd_` seguido de UUIDv7.
- O identificador interno é permanente e não pode ser reutilizado.
- Cada asset pertence a uma única marca.
- O nome des
