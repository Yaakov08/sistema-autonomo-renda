# SAR — Autonomy Policy
**Versão:** 1.0.0  
**Estado:** Proposta para aprovação

## 1. Objetivo

Estabelecer os limites de autonomia do SAR.

O sistema deverá executar operações rotineiras sem aprovação individual, respeitando regras financeiras, editoriais, legais e de segurança.

## 2. Níveis de autonomia

### A0 — Consulta
O sistema pode consultar informações e gerar análises.

### A1 — Preparação
O sistema pode produzir rascunhos, relatórios e propostas.

### A2 — Execução controlada
O sistema pode executar operações previamente autorizadas, dentro de limites definidos.

### A3 — Decisão operacional
O sistema pode escolher entre alternativas autorizadas, desde que não ultrapasse os limites estabelecidos.

Nenhum componente receberá autonomia irrestrita.

## 3. Operações autorizadas

Podem ser automatizadas:
- Registro de vendas confirmadas.
- Atualização de indicadores.
- Entrega de produtos após confirmação válida.
- Geração de relatórios.
- Organização de arquivos.
- Produção de rascunhos.
- Publicação de conteúdos previamente aprovados.
- Agendamento de tarefas.
- Identificação de oportunidades.

## 4. Operações restritas

Exigem autorização prévia:
- Alteração de identidade editorial.
- Alteração de posicionamento.
- Criação de compromissos financeiros.
- Contratação de serviços.
- Gastos com publicidade.
- Mudanças nos limites de preços.
- Alteração de políticas comerciais.
- Exclusão definitiva de dados.
- Acesso a novas categorias de dados pessoais.

## 5. Regras financeiras

O sistema deverá:
- Nunca gastar além do orçamento autorizado.
- Não realizar transferências financeiras autônomas.
- Não contratar serviços sem autorização.
- Registrar taxas e despesas.
- Diferenciar faturamento bruto de receita líquida.
- Não considerar vendas pendentes como receita confirmada.

Investimento inicial autorizado: R$ 0.

## 6. Regras editoriais

Nenhum conteúdo poderá ser publicado automaticamente se:
- Não possuir fontes identificáveis quando apresentar alegações factuais.
- Contiver números sem origem verificável.
- Apresentar informações desatualizadas como atuais.
- Violar os princípios editoriais da marca.
- Contiver recomendações financeiras personalizadas.
- Apresentar material de terceiros sem autorização adequada.

A publicação automática dependerá de um fluxo editorial previamente aprovado.

## 7. Falhas

O sistema deverá:
- Registrar falhas.
- Evitar duplicação de operações.
- Tentar novamente operações recuperáveis.
- Interromper operações quando houver inconsistência.
- Notificar falhas que exijam intervenção.
- Preservar registros para auditoria.

## 8. Proteção de credenciais

- Segredos nunca serão armazenados em arquivos públicos.
- Tokens deverão possuir privilégios mínimos.
- Credenciais deverão ser revogáveis.
- Acesso a serviços deverá ser documentado.

## 9. Política de intervenção

O proprietário deverá ser acionado quando:
- Houver inconsistência financeira.
- Uma plataforma apresentar falha persistente.
- Uma operação sair dos limites autorizados.
- Houver suspeita de acesso indevido.
- Uma decisão exigir alteração de regras.

## 10. Auditoria

Toda operação automatizada relevante deverá registrar:
- Identificação da operação.
- Data e hora.
- Componente responsável.
- Resultado.
- Motivo da execução.
- Eventual erro.

## 11. Princípio final

Autonomia significa executar corretamente o que foi autorizado.

Não significa conceder liberdade ilimitada a modelos de IA, scripts ou serviços externos.
