# Mapa de Atores: Gestão de Dados (Data Lake e Pipeline) - CNJ

## Contexto do Serviço
- **Serviço:** Gestão de Dados (Data Lake e Pipeline de Dados)
- **Órgão:** Conselho Nacional de Justiça (CNJ) / Programa Justiça 4.0
- **Canal:** Site (Portais de Transparência, Painéis de BI, APIs)

## Lista de Atores

### 1. Magistrado (Usuário Estratégico)
- **Papel:** Consumidor final dos dados tratados para tomada de decisão jurisdicional e gestão de unidades.
- **Interesse:** Acesso rápido e confiável a métricas processuais consolidadas (produtividade, acervo) e jurisprudência histórica.
- **Contato:** Site (Painéis do Justiça 4.0) / Aplicações de BI.

### 2. Encarregado pelo Tratamento de Dados (DPO)
- **Papel:** Garantir conformidade com a LGPD no ecossistema do Data Lake.
- **Interesse:** Privacidade, segurança jurídica, prevenção de vazamentos e acessos não autorizados.
- **Contato:** Site (Canais do Encarregado) / Reuniões de Governança (Carta de Brasília).

### 3. Administrador de Dados (Engenheiro de Dados do CNJ)
- **Papel:** Implementação técnica do pipeline – infraestrutura, orquestração ETL/ELT, integração com a plataforma Codex.
- **Interesse:** Alta disponibilidade, escalabilidade, rastreabilidade (data lineage) e desempenho na ingestão.
- **Contato:** Site (APIs e endpoints) / Ferramentas de monitoramento em nuvem.

### 4. Custodiante de Dados (TI dos Tribunais de Justiça)
- **Papel:** Fornecer dados brutos (raw data) dos tribunais para o pipeline do CNJ; gerenciar permissões locais.
- **Interesse:** Extração sem comprometer o desempenho dos sistemas internos (PJe, SAJ); integridade e segurança no envio.
- **Contato:** Site (Workers de ingestão / APIs).

### 5. Gestor de Dados (Data Owner – Núcleo de Governança do CNJ)
- **Papel:** Autoridade administrativa sobre conjuntos específicos de dados; define políticas de acesso e retenção.
- **Interesse:** Qualidade, classificação correta e resolução de conflitos de acesso.
- **Contato:** Site (Portais de Administração) / Ferramentas de governança (ex: Collibra).

### 6. Pesquisador ou Analista de Dados (Advogado/MP/Defensoria)
- **Papel:** Usuário externo que utiliza o Data Lake para análises preditivas, estatísticas oficiais ou inteligência processual.
- **Interesse:** Dados históricos estruturados, metadados claros, rapidez no acesso via APIs abertas (DataJud).
- **Contato:** Site (Portais de Dados Abertos, BI ou API Gateway).

### 7. Auditor de Dados (Controle Interno e Corregedorias)
- **Papel:** Verificar integridade e veracidade dos dados armazenados; cruzar informações e detectar irregularidades.
- **Interesse:** Confiabilidade das estatísticas judiciais, correspondência entre dashboards e dados fonte.
- **Contato:** Site (Ferramentas de consulta e trilhas de auditoria – logs).

### 8. Desenvolvedor de Aplicações (Parceiro Tecnológico / Justiça 4.0)
- **Papel:** Criar serviços (bots, assistentes, peticionamento) que consomem dados do Data Lake via APIs.
- **Interesse:** SLAs claros, versionamento backward compatible, documentação técnica estável.
- **Contato:** Site (Portal do Desenvolvedor) / API.

## Relações entre os Atores

### Custodiante (Tribunal) ↔ Engenheiro de Dados (CNJ)
- **Fornecimento:** Custodiante envia dados brutos via workers/API.
- **Retorno:** Engenheiro reporta problemas de qualidade (ex: campo vazio) para correção na fonte.

### Gestor de Dados (Owner) ↔ Encarregado (DPO)
- **Decisão:** Gestor autoriza compartilhamento; DPO aplica restrições da LGPD (ex: mascaramento).
- **Acesso externo:** Qualquer solicitação de pesquisador depende da dupla aprovação.

### Pipeline ↔ Magistrado / Analista
- **Fluxo normal:** Pipeline (operado pelo Engenheiro) entrega dados tratados → Magistrado consome via BI.
- **Falha:** Auditor detecta divergência → aciona Custodiante e Engenheiro para corrigir o pipeline.

### Desenvolvedor ↔ Encarregado (DPO)
- **Conflito:** Desenvolvedor quer acesso irrestrito às APIs.
- **Controle:** DPO exige tokens, rate limiting e logs de consulta para rastreabilidade.

## Pontos de Contato (Touchpoints)
- **Site (autoatendimento):** Magistrados, pesquisadores, desenvolvedores (dashboards, documentação, APIs).
- **Backoffice (administração):** Engenheiros e custodiantes (manutenção de pipelines).
- **Comitês de governança (offline/físico):** Gestores e DPOs definem regras (ex: Carta de Brasília).
