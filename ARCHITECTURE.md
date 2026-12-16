# SAR — System Architecture
**Versão:** 1.0.0  
**Estado:** Proposta para aprovação

## 1. Visão geral

O SAR será uma arquitetura modular de automação comercial.

Cada subsistema terá uma responsabilidade definida e deverá comunicar-se por interfaces documentadas.

O sistema não deverá depender de um único produto ou marca.

## 2. Componentes

### 2.1. Product Management
Responsável por:
- Cadastro de produtos.
- Versões.
- Arquivos digitais.
- Preços.
- Descrições.
- Histórico de alterações.

Identificadores internos (ver ADR-017): prefixo da entidade + UUIDv7, por exemplo `prd_<uuidv7>` e `ast_<uuidv7>`. O `slug` é um atributo legível e não substitui o identificador interno.

Contratos de dados: documentação em `docs/contracts/` e schemas JSON em `schemas/`.

### 2.2. Content Management
Responsável por:
- Banco de pautas.
- Calendário editorial.
- Produção de rascunhos.
- Revisão de fontes.
- Aprovação editorial.
- Histórico de publicações.

### 2.3. Acquisition
Responsável por:
- Páginas de apresentação.
- Links de campanhas.
- Origem dos visitantes.
- Métricas de aquisição.
- Conversão de visitantes em compradores.

Canal inicial: Instagram.

### 2.4. Commerce
Responsável por:
- Checkout externo.
- Confirmação de pagamentos.
- Identificação de pedidos.
- Registro de eventos comerciais.
- Tratamento de reembolsos e cancelamentos.

O processamento financeiro será delegado inicialmente a uma plataforma especializada.

### 2.5. Delivery
Responsável por:
- Disponibilização do produto.
- Controle de versões entregues.
- Registro de eventos de entrega.
- Tratamento de falhas.

A plataforma de pagamento e entrega deverá ser selecionada por critérios de confiabilidade, taxas, suporte a produtos digitais e automação.

### 2.6. Analytics
Responsável por:
- Receita bruta.
- Receita líquida estimada.
- Taxas.
- Pedidos aprovados.
- Reembolsos.
- Conversões.
- Desempenho por produto e canal.
- Custos operacionais.

### 2.7. Automation Engine
Responsável por:
- Agendamento de tarefas.
- Execução de scripts.
- Integração de APIs.
- Processamento de eventos.
- Recuperação de falhas.
- Geração de relatórios.

## 3. Tecnologias propostas

| Camada | Tecnologia |
|---|---|
| Linguagem | Python |
| Interface web | HTML, CSS e JavaScript |
| Controle de versão | Git e GitHub |
| Automação agendada | GitHub Actions |
| Banco inicial | SQLite |
| Dados portáveis | JSON e CSV |
| Hospedagem estática | GitHub Pages |
| Checkout e entrega | Plataforma externa selecionada |
| IA | ChatGPT inicialmente; API posteriormente |

## 4. Arquitetura de execução

O sistema será dividido em três ambientes lógicos:

### Desenvolvimento
Computador local com Zorin OS, VS Code e Python.

### Operação
Serviços hospedados, checkout externo e tarefas programadas.

### Monitoramento
Registros, indicadores, relatórios e notificações.

O funcionamento comercial não deverá depender do computador local estar ligado.

## 5. Fluxo comercial

1. Visitante encontra conteúdo.
2. Visitante acessa a página de vendas.
3. Visitante inicia o checkout.
4. Plataforma processa pagamento.
5. Plataforma confirma a transação.
6. Produto é disponibilizado.
7. Evento comercial é recebido pelo SAR.
8. Evento é validado e registrado.
9. Indicadores são atualizados.
10. Relatório é disponibilizado.

## 6. Tratamento de eventos

Cada evento comercial deverá possuir:
- Identificador do evento externo.
- Identificador do pedido.
- Identificador do produto.
- Tipo de evento.
- Data e hora.
- Estado de processamento.

Eventos repetidos não poderão produzir registros financeiros duplicados.

O processamento deverá ser idempotente.

Eventos inválidos ou incompletos deverão ser registrados sem provocar alteração indevida nos indicadores.

## 7. Inteligência artificial

A IA será utilizada como componente substituível.

Responsabilidades previstas:
- Pesquisa assistida.
- Síntese de fontes.
- Produção editorial.
- Geração de materiais.
- Classificação de dados.
- Análise comercial.
- Sugestão de novos produtos.

A IA não será responsável pela confirmação financeira, autenticação de pagamentos ou concessão de acesso por conta própria.

Essas operações dependerão de dados verificáveis das plataformas responsáveis.

## 8. Estratégia de custos

A primeira versão utilizará exclusivamente serviços gratuitos ou recursos já disponíveis.

Não será permitida a criação de dependências obrigatórias de APIs pagas na primeira versão.

A integração de IA paga dependerá de:
- Receita comprovada.
- Justificativa operacional.
- Limite de despesas.
- Monitoramento de consumo.

## 9. Segurança

- Segredos armazenados em variáveis protegidas.
- Nenhuma credencial em repositórios públicos.
- Validação de webhooks.
- Controle de acesso.
- Registro de operações.
- Proteção contra processamento duplicado.
- Backups periódicos.
- Minimização de dados pessoais.

## 10. Evolução

A arquitetura deverá permitir adicionar novas marcas, produtos, plataformas de checkout e fornecedores de IA sem reconstruir os componentes centrais.

A primeira implementação deverá privilegiar um único empreendimento e um único produto.

## 11. Restrições

GitHub Pages será utilizado apenas para conteúdo estático. Não será tratado como servidor de aplicações, banco de dados ou ambiente para receber webhooks.

GitHub Actions será utilizado para tarefas programadas e processamento auxiliar, não como garantia de execução em tempo real.

Operações críticas deverão permanecer sob responsabilidade de serviços apropriados.

## 12. Critério de conclusão arquitetural

A arquitetura será considerada documentada quando:
- Os componentes tiverem responsabilidades definidas.
- Os fluxos comerciais estiverem especificados.
- Os limites de autonomia estiverem estabelecidos.
- As decisões tecnológicas estiverem registradas.
- Os critérios de teste estiverem definidos.
