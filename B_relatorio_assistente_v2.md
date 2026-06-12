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
- **Acesso externo:** Qualquer solicitação de pesquisador depende da dupla aprovação, **apenas no regime restrito/sigiloso** (ver Anexo 2).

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

---

# Anexo 1 – Posição CNJ: Controlador vs. Operador (ROPA por Finalidade)

A qualificação do CNJ no Data Lake **depende da operação de tratamento**, não da entidade como um todo. A seguir, a classificação por finalidade, conforme o ROPA (Registro de Operações de Tratamento) recomendado pela ANPD:

| Finalidade / Operação | Classificação | Justificativa | Base Legal |
|----------------------|---------------|----------------|--------------|
| Estatística nacional (SIESPJ, DataJud, Res. 331) | **Controlador próprio** | CNJ determina finalidade, meios e formato da estatística nacional. Tribunais não decidem como produzir. | Art. 23 + Art. 7º, VIII (LGPD) |
| Guarda e espelhamento de dados processuais brutos (réplica dos autos via Codex) | **Operador** | Dado pertence ao tribunal (controlador); CNJ trata em nome dele como infraestrutura. | Contrato / norma de extração |
| Disponibilização via API pública / painel conjunto com tribunal | **Controlador conjunto** (CNJ + tribunal) | Decisão compartilhada sobre finalidade e meios de disponibilização. | Art. 5º, IX – responsabilidade solidária |

**Recomendação prática:** formalizar este ROPA segmentado por finalidade, assinado pelo DPO e pelo Controlador Interno. É o artefato que a ANPD cobra primeiro e resolve ambiguidade prévia.

---

# Anexo 2 – Regime de Acesso: Régua Decisória

O acesso não é decidido caso a caso. A seguinte régua unifica classificação + solicitante + base legal:

| Classificação do Dado | Finalidade do Solicitante | Base Legal | Regime de Acesso | Fluxo de Aprovação |
|-----------------------|----------------------------|--------------|------------------|---------------------|
| Público | Qualquer | Dispensada (dado já público) | **Aberto** | Apenas controle técnico: token + rate limit + log. Sem aprovação Owner/DPO. |
| Restrito | Pesquisa / estatística institucional | Art. 7º, IV ou Art. 23 + convênio | **Restrito** | Solicitação formal + finalidade declarada + dado minimizado. Aprovação Owner + DPO. |
| Restrito | Comercial / não institucional | — | **Negado** | Bloqueado na API Gateway. |
| Sigiloso (segredo de justiça, dado sensível) | Qualquer, exceto ordem judicial | Ordem judicial ou previsão legal específica | **Controlado** | Apenas com decisão judicial + mascaramento/anonimização obrigatórios. |

**Regra que resolve ambiguidade:** Owner + DPO só aprovam no regime **Restrito/Sigiloso**. No regime **Aberto**, não há aprovação – há monitoramento técnico. Os dois fluxos nunca convivem.

---

# Anexo 3 – Recomendações Técnicas para Implementação (6 pontos)

As seis sugestões a seguir operacionalizam o mapa de atores, com prioridade para **(1) e (2)** – sem elas, o risco é incidente real, não apenas não conformidade documental.

### 3.1 – Propagar a flag de sigilo, nunca reclassificar no lake
- O segredo de justiça nasce na origem (flag no PJe/eproc).
- O pipeline carrega essa flag como coluna de primeira classe desde a ingestão (raw) até o ClickHouse.
- No CDC com ReplacingMergeTree: a flag de sigilo entra como parte da chave de ordenação ou como coluna obrigatória de row-level security.
- **Nunca reclassificar dentro do lake** – isso é vazamento.

### 3.2 – Trilha WORM de verdade, não "logs"
- Logs que o engenheiro pode truncar **não são trilha de auditoria**.
- Implementar **object lock no MinIO** (modo compliance/retention) para logs de auditoria, em conta separada do pipeline.
- Auditor deve ter acesso direto de leitura ao lock, sem poder de alteração.

### 3.3 – RIPD (Relatório de Impacto à Proteção de Dados)
- Dado o volume e a presença de dado sensível/sigiloso, o RIPD não é opcional.
- Conecta o mapa de atores às medidas concretas de mitigação.
- Sem RIPD, o DPO não tem ferramenta para atuar num incidente.

### 3.4 – Matriz RACI por operação de tratamento
- Para cada operação (ingestão, transformação, disponibilização, exclusão), definir:
  - **R**esponsible (quem executa)
  - **A**ccountable (quem responde se quebrar)
  - **C**onsulted (quem precisa ser ouvido)
  - **I**nformed (quem precisa saber)
- Diferencia "tem ator no diagrama" de "tem dono quando dá ruim".

### 3.5 – Lineage técnico sustentando o auditor
- Auditor precisa cruzar dashboard ↔ fonte.
- Exigir **catálogo + lineage capturado na orquestração** (não documentação manual, que envelhece).
- Lineage é o que dá ao auditor a "correspondência entre dashboards e dados fonte" que o mapa promete.

### 3.6 – Versionamento e SLA contratualizados para o Desenvolvedor
- "Versionamento backward-compatible" só vale se for **contrato**, não intenção.
- Definir política de versionamento de API (semver, janela de depreciação de 6 meses) e SLA publicado.
- Sem isso, o parceiro tecnológico quebra a cada deploy e a culpa volta para o pipeline.

---

**Prioridade final:**  
(1) Flag de sigilo no pipeline → (2) WORM para logs → (3) RIPD → (4) RACI → (5) Lineage → (6) SLA de API.

Os três primeiros impedem incidentes. Os três seguintes constroem governança madura.