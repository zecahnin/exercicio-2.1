# Mapa de Atores — Gestão de Dados (Data Lake e Pipeline) · CNJ

> **Versão final consolidada.** Corpo reconciliado com os Anexos 1–3: tribunais como
> controladores autônomos, titular e ANPD como atores, eixo de sigilo transversal,
> regimes de acesso separados, governança de IA e GPJ/RPJ incluídos, base legal corrigida.

## Contexto do Serviço

- **Serviço:** Gestão de Dados (Data Lake e Pipeline de Dados)
- **Órgão:** Conselho Nacional de Justiça (CNJ) / Programa Justiça 4.0
- **Plataformas centrais:** DataJud (Res. 331/2020), Codex (Res. 446/2022), PDPJ-Br (Res. 335/2020)
- **Natureza dos canais:** mista — self-service digital (portais, BI, API pública) **e** integração máquina-a-máquina / backoffice (ingestão, pipelines). Nem todo contato é "Site".

### Eixo transversal — classificação de sigilo

A base contém processos públicos **e** sigilosos. A classificação condiciona o comportamento de todos os atores.

| Nível | Descrição | Regime de acesso |
|---|---|---|
| **Público** | Dado/metadado sem restrição legal | API pública DataJud |
| **Restrito** | Dado pessoal não sensível, acesso por finalidade | Solicitação + base legal LGPD |
| **Sigiloso** | Segredo de justiça, dado sensível | Acesso controlado, mascaramento, trilha reforçada |

---

## Lista de Atores

### 1. Titular dos Dados (Jurisdicionado / Parte)
- **Papel:** Sujeito cujos dados pessoais transitam no ecossistema.
- **Interesse:** Privacidade, direitos do Art. 18 da LGPD, garantia de segredo de justiça.
- **Contato:** Canal do Encarregado; petição nos autos.

### 2. ANPD (Autoridade Nacional de Proteção de Dados)
- **Papel:** Regulador externo da LGPD; recebe notificação de incidente e fiscaliza.
- **Interesse:** Conformidade do tratamento, resposta a incidentes, direitos dos titulares.
- **Contato:** Canais oficiais / notificação de incidente.

### 3. Encarregado pelo Tratamento (DPO)
- **Papel:** Garantir conformidade LGPD; canal entre titulares, CNJ e ANPD.
- **Interesse:** Privacidade, segurança jurídica, prevenção e resposta a incidentes.
- **Contato:** Canal do Encarregado / instâncias de governança.

### 4. Tribunais (Controladores Autônomos da fonte)
- **Papel:** **Controladores** dos próprios dados processuais, com autonomia constitucional. Fornecem dados ao DataJud/Codex e gerenciam permissões locais (PJe, SAJ, eproc).
- **Interesse:** Extração sem degradar os sistemas de origem; integridade no envio; preservação da sua responsabilidade legal.
- **Contato:** Integração M2M (Codex/MTD), APIs de ingestão.

### 5. Gestor de Dados (Data Owner — Núcleo de Governança do CNJ)
- **Papel:** Autoridade administrativa sobre conjuntos de dados; define políticas de acesso, classificação de sigilo e retenção.
- **Interesse:** Qualidade, classificação correta, resolução de conflitos.
- **Contato:** Portais de administração / instâncias de governança.

### 6. Arquiteto de Dados
- **Papel:** Define modelagem, padrões, *data lineage* e arquitetura lógica.
- **Interesse:** Consistência arquitetural, rastreabilidade, escalabilidade.
- **Contato:** Backoffice / ferramentas de modelagem e catálogo.

### 7. Engenheiro de Dados
- **Papel:** Implementa e opera o pipeline — infraestrutura, orquestração ETL/ELT, integração com o Codex.
- **Interesse:** Disponibilidade, desempenho na ingestão, observabilidade.
- **Contato:** Backoffice / monitoramento.

### 8. Data Steward (Zelador de Dados)
- **Papel:** Curadoria operacional de qualidade; dono dos defeitos reportados.
- **Interesse:** Completude, conformidade dos campos, correção na origem.
- **Contato:** Backoffice / catálogo / fluxo de qualidade.

### 9. Magistrado (Usuário Estratégico)
- **Papel:** Consumidor final de dados tratados para decisão jurisdicional e gestão.
- **Interesse:** Métricas processuais confiáveis (produtividade, acervo), jurisprudência.
- **Contato:** Painéis Justiça 4.0 / BI.

### 10. Pesquisador / Analista (Advogado, MP, Defensoria, Academia, Imprensa)
- **Papel:** Usuário externo que consome o lake para análises e inteligência processual.
- **Interesse:** Dados históricos estruturados, metadados claros, acesso conforme regime.
- **Contato:** Dois regimes distintos (ver Anexo 2).

### 11. Desenvolvedor de Aplicações (Parceiro Tecnológico / Justiça 4.0)
- **Papel:** Cria serviços (bots, assistentes, peticionamento) que consomem dados via API.
- **Interesse:** SLAs claros, versionamento backward-compatible, documentação estável.
- **Contato:** Portal do Desenvolvedor / API Gateway.

### 12. Auditor de Dados (Controle Interno, Corregedorias) + Controle Externo (TCU)
- **Papel:** Verificar integridade e veracidade; cruzar informações; detectar irregularidades.
- **Interesse:** Confiabilidade estatística, correspondência dashboard↔fonte, **independência**.
- **Contato:** Trilhas de auditoria **imutáveis** (ver Anexo 3.2).

### 13. Governança de IA (responsável por Res. 332/2020)
- **Papel:** Ética, transparência e governança no uso de IA sobre os dados (Codex alimenta modelos).
- **Interesse:** Mitigação de viés, explicabilidade, accountability dos modelos.
- **Contato:** Comitê/estrutura de governança de IA.

### 14. GPJ / RPJ (Grupos e Rede de Pesquisas Judiciárias — Res. 462/2022)
- **Papel:** Estrutura formal de gestão, validação de bases, produção de estatísticas e diagnósticos.
- **Interesse:** Qualidade institucional do dado, validação metodológica.
- **Contato:** Instâncias permanentes nos tribunais + rede nacional.

---

## Relações entre os Atores

### Tribunal (Controlador) ↔ Engenheiro de Dados (CNJ)
- **Fornecimento:** Tribunal envia dados via Codex/MTD (M2M).
- **Retorno:** Engenheiro/Steward reportam defeitos de qualidade para correção **na origem** (a responsabilidade do dado permanece com o controlador).

### Tribunal (Controlador) ↔ Encarregado (DPO) — incidente na origem
- **Contenção:** Incidente na fonte aciona notificação DPO → ANPD e titulares afetados.

### Gestor de Dados (Owner) ↔ Encarregado (DPO)
- **Decisão:** Owner autoriza compartilhamento de dado restrito; DPO aplica restrições LGPD.
- **Classificação:** Owner e DPO definem o nível de sigilo do conjunto.

### Titular ↔ Encarregado (DPO)
- **Direitos:** Titular exerce direitos do Art. 18; DPO responde e aciona Owner/Engenheiro quando cabível.

### Pipeline ↔ Magistrado / Analista
- **Fluxo normal:** Pipeline entrega dado tratado → consumo via BI/API conforme regime.
- **Falha:** Auditor detecta divergência → aciona Steward, Engenheiro e Controlador.

### Auditor ↔ Pipeline — independência
- **Garantia:** Trilhas imutáveis (WORM) segregadas de quem opera o pipeline (ver Anexo 3.2).

### Desenvolvedor ↔ DPO + Governança de IA
- **Acesso:** Tokens, rate limiting, logs de consulta.
- **IA:** Uso de dados para modelos sujeito à Res. 332/2020.

---

## Pontos de Contato (Touchpoints)

| Tipo | Canal | Atores |
|---|---|---|
| **Self-service digital** | Painéis BI, dados abertos, API pública, Portal do Desenvolvedor | Magistrado, Pesquisador, Desenvolvedor, Imprensa |
| **Integração M2M / backoffice** | Codex/MTD, workers de ingestão, orquestração, catálogo | Tribunal, Engenheiro, Arquiteto, Steward |
| **Governança (colegiado)** | Instâncias de governança, GPJ/RPJ, comitê de IA, canal do Encarregado | Owner, DPO, Governança de IA, GPJ, ANPD, Titular |
| **Fiscalização** | Trilhas imutáveis, relatórios de controle | Auditor interno, TCU, ANPD |

---

# Anexo 1 — Posição CNJ: Controlador vs. Operador (ROPA por Finalidade)

A qualificação do CNJ **depende da operação de tratamento**, não da entidade. Classificação por finalidade, conforme o ROPA (Registro de Operações de Tratamento):

| Finalidade / Operação | Classificação | Justificativa | Base Legal |
|---|---|---|---|
| Estatística nacional (SIESPJ, DataJud, Res. 331) | **Controlador próprio** | CNJ determina finalidade, meios e formato da estatística nacional. | **Art. 23** + **Art. 7º, III** (execução de políticas públicas) |
| Estudos/pesquisa sobre a base | **Controlador próprio** | Tratamento para pesquisa, com anonimização sempre que possível. | **Art. 7º, IV** (estudos por órgão de pesquisa) |
| Guarda/espelhamento de dados processuais brutos (réplica via Codex) | **Operador** | Dado pertence ao tribunal (controlador); CNJ trata como infraestrutura. | Contrato / norma de extração |
| Disponibilização via API pública / painel conjunto | **Controlador conjunto** (CNJ + tribunal) | Decisão compartilhada sobre finalidade e meios. | **Art. 5º, IX** — responsabilidade solidária |

> **Correção de base legal:** a versão anterior citava "Art. 7º, VIII" para a estatística nacional. O inciso VIII trata de **tutela da saúde** — não se aplica. O correto é Art. 23 + Art. 7º, III (políticas públicas) e Art. 7º, IV (pesquisa), alinhado ao Anexo 2.

**Recomendação prática:** formalizar este ROPA segmentado por finalidade, assinado pelo DPO e pelo Controlador interno. É o primeiro artefato que a ANPD cobra e resolve a ambiguidade previamente.

---

# Anexo 2 — Regime de Acesso: Régua Decisória

O acesso não é decidido caso a caso. A régua unifica classificação + solicitante + base legal:

| Classificação | Finalidade do Solicitante | Base Legal | Regime | Fluxo de Aprovação |
|---|---|---|---|---|
| Público | Qualquer | Dispensada | **Aberto** | Só controle técnico: token + rate limit + log. Sem aprovação Owner/DPO. |
| Restrito | Pesquisa / estatística institucional | Art. 7º, IV ou Art. 23 + convênio | **Restrito** | Solicitação formal + finalidade declarada + dado minimizado. Aprovação Owner + DPO. |
| Restrito | Comercial / não institucional | — | **Negado** | Bloqueado na API Gateway. |
| Sigiloso (segredo de justiça, dado sensível) | Qualquer | Ordem judicial ou previsão legal específica | **Controlado** | Decisão judicial + mascaramento/anonimização obrigatórios. |

> **Regra que resolve a ambiguidade:** Owner + DPO só aprovam no regime **Restrito/Sigiloso**. No **Aberto** não há aprovação — há monitoramento técnico. Os dois fluxos nunca convivem.

---

# Anexo 3 — Recomendações Técnicas para Implementação

Prioridade para **(1) e (2)** — sem elas, o risco é incidente real, não apenas não conformidade documental.

### 3.1 — Propagar a flag de sigilo, nunca reclassificar no lake
- O segredo de justiça nasce na origem (flag no PJe/eproc).
- A flag viaja como coluna de primeira classe desde a ingestão (raw) até o ClickHouse.
- No CDC com `ReplacingMergeTree`: flag de sigilo na chave de ordenação ou como coluna obrigatória de *row-level security*.
- **Nunca reclassificar dentro do lake** — isso é vazamento.

### 3.2 — Trilha WORM de verdade, não "logs"
- Log que o engenheiro pode truncar **não é trilha de auditoria**.
- **Object lock no MinIO** (modo compliance/retention) para logs de auditoria, em conta separada do pipeline.
- Auditor com leitura direta do lock, sem poder de alteração.

### 3.3 — RIPD (Relatório de Impacto à Proteção de Dados)
- Dado o volume e a presença de dado sensível/sigiloso, não é opcional.
- Conecta o mapa de atores às medidas concretas de mitigação.
- Sem RIPD, o DPO não tem ferramenta para atuar num incidente.

### 3.4 — Matriz RACI por operação de tratamento
- Para cada operação (ingestão, transformação, disponibilização, exclusão): **R**esponsible, **A**ccountable, **C**onsulted, **I**nformed.
- Diferencia "tem ator no diagrama" de "tem dono quando dá ruim".

### 3.5 — Lineage técnico sustentando o auditor
- Auditor precisa cruzar dashboard ↔ fonte.
- **Catálogo + lineage capturado na orquestração** (não documentação manual).
- É o que entrega a "correspondência dashboard↔fonte" que o mapa promete.

### 3.6 — Versionamento e SLA contratualizados para o Desenvolvedor
- "Backward-compatible" só vale como **contrato**, não intenção.
- Política de versionamento de API (semver, janela de depreciação de 6 meses) e SLA publicado.
- Sem isso, o parceiro quebra a cada deploy e a culpa volta para o pipeline.

---

**Prioridade final:** (1) Flag de sigilo → (2) WORM → (3) RIPD → (4) RACI → (5) Lineage → (6) SLA de API.
Os três primeiros impedem incidentes. Os três seguintes constroem governança madura.