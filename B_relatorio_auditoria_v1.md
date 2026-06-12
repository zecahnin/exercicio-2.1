# Mapa de Atores — Gestão de Dados (Data Lake e Pipeline) · CNJ

> **Versão auditada.** Reescrita do mapa original com correção dos achados estruturais:
> inclusão do titular dos dados, reclassificação dos tribunais como controladores
> autônomos, introdução do eixo de sigilo/segredo de justiça, separação dos regimes
> de acesso (dado aberto × dado restrito), ancoragem normativa e taxonomia DAMA corrigida.

## Contexto do Serviço

- **Serviço:** Gestão de Dados (Data Lake e Pipeline de Dados)
- **Órgão:** Conselho Nacional de Justiça (CNJ) / Programa Justiça 4.0
- **Plataformas centrais:** DataJud (Base Nacional de Dados do Poder Judiciário), Codex (extração estruturada/não estruturada), PDPJ-Br
- **Natureza dos canais:** mista — *self-service* digital (portais, BI, API pública) **e** integração máquina-a-máquina / backoffice (ingestão, pipelines). Nem todo contato é "Site".

### Ancoragem normativa

| Norma | Objeto |
|---|---|
| Resolução CNJ 331/2020 | Institui o **DataJud** como fonte primária do SIESPJ |
| Resolução CNJ 335/2020 | Institui a **PDPJ-Br**; mantém o PJe como sistema prioritário |
| Resolução CNJ 446/2022 | Institui a plataforma **Codex**; Art. 9º aplica a LGPD aos dados extraídos |
| Resolução CNJ 332/2020 | Ética, transparência e **governança de IA** no Judiciário |
| Resolução CNJ 462/2022 | Institui os **GPJ** (Grupos de Pesquisas Judiciárias) e a RPJ |
| Lei 13.709/2018 (LGPD) | Regime de proteção de dados pessoais aplicável |

### Eixo transversal: classificação de sigilo

Todo ativo de dado neste ecossistema carrega uma **classificação de confidencialidade**, porque a base contém processos públicos *e* sigilosos. Esta classificação condiciona o comportamento de **todos** os atores abaixo.

| Nível | Descrição | Regime de acesso |
|---|---|---|
| **Público** | Dado/metadado processual sem restrição legal | API pública DataJud, dados abertos |
| **Restrito** | Dado pessoal não sensível, acesso por finalidade | Solicitação + base legal LGPD |
| **Sigiloso** | Segredo de justiça, dado pessoal sensível | Acesso controlado, mascaramento/anonimização, trilha reforçada |

---

## Lista de Atores

### Grupo A — Titulares e regulação

#### 1. Titular dos Dados (Jurisdicionado / Parte)
- **Papel:** Sujeito cujos dados pessoais transitam no ecossistema (parte, testemunha, advogado enquanto pessoa física).
- **Interesse:** Privacidade, exercício dos direitos do Art. 18 da LGPD, garantia de segredo de justiça quando aplicável.
- **Contato:** Canal do Encarregado (exercício de direitos), petição nos autos.
- *Achado corrigido: ator ausente no mapa original — é dele que emanam os direitos que o DPO protege.*

#### 2. ANPD (Autoridade Nacional de Proteção de Dados)
- **Papel:** Regulador externo da LGPD; recebe notificação de incidente e fiscaliza.
- **Interesse:** Conformidade do tratamento, resposta a incidentes, direitos dos titulares.
- **Contato:** Canais oficiais de comunicação institucional / notificação de incidente.

#### 3. Encarregado pelo Tratamento (DPO)
- **Papel:** Garantir conformidade LGPD; canal entre titulares, CNJ e ANPD.
- **Interesse:** Privacidade, segurança jurídica, prevenção e resposta a incidentes, atendimento de direitos do titular.
- **Contato:** Canal do Encarregado / instâncias formais de governança de dados.

### Grupo B — Controle e responsabilização sobre o dado

#### 4. Tribunais (Controladores Autônomos da fonte)
- **Papel:** **Controladores** dos próprios dados processuais, com autonomia constitucional. Fornecem dados ao DataJud/Codex e gerenciam permissões locais nos sistemas de origem (PJe, SAJ, eproc).
- **Interesse:** Extração sem degradar os sistemas de origem; integridade e segurança no envio; preservação de sua responsabilidade legal sobre o dado.
- **Contato:** Integração M2M (Codex/MTD), APIs de ingestão.
- *Achado corrigido: o mapa original os rebaixava a "custodiantes/fornecedores de raw data", apagando a responsabilidade jurídica de controlador.*

#### 5. CNJ — posição na cadeia (Controlador / Co-controlador / Operador)
- **Papel:** Centraliza, trata e disponibiliza os dados via DataJud/Codex. **A posição jurídica na cadeia varia conforme a operação de tratamento** e não está plenamente definida em norma (Res. 446/2022, Art. 9º, apenas remete à LGPD). Deve ser explicitada por finalidade.
- **Interesse:** Cumprimento da política nacional de estatística, governança consolidada, segurança jurídica da operação centralizada.
- **Contato:** Plataformas DataJud/Codex; instâncias de governança nacional.
- *Achado corrigido: ambiguidade controlador/operador tornada explícita em vez de ocultada.*

#### 6. Gestor de Dados (Data Owner — Núcleo de Governança do CNJ)
- **Papel:** Autoridade administrativa sobre conjuntos de dados; define políticas de acesso, classificação de sigilo e retenção.
- **Interesse:** Qualidade, classificação correta, resolução de conflitos de acesso.
- **Contato:** Portais de administração / instâncias de governança.

### Grupo C — Execução técnica (papéis distintos, não fundir)

#### 7. Arquiteto de Dados
- **Papel:** Define modelagem, padrões, *data lineage* e arquitetura lógica do lake/pipeline.
- **Interesse:** Consistência arquitetural, rastreabilidade, escalabilidade do desenho.
- **Contato:** Backoffice / ferramentas de modelagem e catálogo.

#### 8. Engenheiro de Dados
- **Papel:** Implementa e opera o pipeline — infraestrutura, orquestração ETL/ELT, integração com o Codex.
- **Interesse:** Alta disponibilidade, desempenho na ingestão, observabilidade.
- **Contato:** Backoffice / ferramentas de monitoramento.

#### 9. Data Steward (Zelador de Dados)
- **Papel:** Curadoria operacional de qualidade no dia a dia; dono dos defeitos de qualidade reportados.
- **Interesse:** Completude, conformidade dos campos, correção na origem.
- **Contato:** Backoffice / catálogo de dados / fluxo de qualidade.
- *Achado corrigido: o "Owner" original cobria autoridade, não curadoria — sem steward, o reporte de qualidade não tinha dono.*

### Grupo D — Consumo e fiscalização

#### 10. Magistrado (Usuário Estratégico)
- **Papel:** Consumidor final de dados tratados para decisão jurisdicional e gestão de unidades.
- **Interesse:** Métricas processuais consolidadas confiáveis (produtividade, acervo), jurisprudência histórica.
- **Contato:** Painéis Justiça 4.0 / aplicações de BI.

#### 11. Pesquisador / Analista (Advogado, MP, Defensoria, Academia, Imprensa)
- **Papel:** Usuário externo que consome o lake para análises, estatísticas e inteligência processual.
- **Interesse:** Dados históricos estruturados, metadados claros, acesso conforme o regime aplicável.
- **Contato:** **Dois regimes distintos** — ver "Regimes de acesso" abaixo.

#### 12. Desenvolvedor de Aplicações (Parceiro Tecnológico / Justiça 4.0)
- **Papel:** Cria serviços (bots, assistentes, peticionamento) que consomem dados via API.
- **Interesse:** SLAs claros, versionamento backward-compatible, documentação estável.
- **Contato:** Portal do Desenvolvedor / API Gateway.

#### 13. Auditor de Dados (Controle Interno, Corregedorias) + Controle Externo (TCU)
- **Papel:** Verificar integridade e veracidade; cruzar informações; detectar irregularidades.
- **Interesse:** Confiabilidade estatística, correspondência dashboard↔fonte, **independência** em relação ao operado.
- **Contato:** Ferramentas de consulta e trilhas de auditoria **imutáveis** (ver nota de segregação).

#### 14. Governança de IA (responsável por Res. 332/2020)
- **Papel:** Garante ética, transparência e governança no uso de IA sobre os dados (Codex alimenta modelos).
- **Interesse:** Mitigação de viés, explicabilidade, accountability dos modelos.
- **Contato:** Comitê/estrutura de governança de IA.

#### 15. GPJ / RPJ (Grupos e Rede de Pesquisas Judiciárias — Res. 462/2022)
- **Papel:** Estrutura **formal** de gestão, organização e validação de bases, produção de estatísticas e diagnósticos.
- **Interesse:** Qualidade institucional do dado, validação metodológica.
- **Contato:** Instâncias permanentes em cada tribunal + rede nacional.
- *Achado corrigido: substitui o "comitê genérico (Carta de Brasília)" do original por estrutura normatizada.*

---

## Regimes de acesso (resolve a contradição aberto × aprovado)

O mapa original afirmava API aberta **e** dupla aprovação para toda solicitação — regimes incompatíveis. Separam-se:

### Regime 1 — Dado aberto (API pública DataJud)
- Aplica-se a dado **público**.
- Sem aprovação por requisição. Acesso self-service com *token*, *rate limiting* e log.
- Atores: Pesquisador, Desenvolvedor, Imprensa, Academia.

### Regime 2 — Dado restrito / sigiloso
- Aplica-se a dado **restrito** ou **sigiloso**.
- Requer base legal LGPD, finalidade declarada e, conforme o caso, aprovação do Owner + parecer do DPO, com mascaramento/anonimização.
- Atores: Pesquisador credenciado, órgãos com convênio.

---

## Relações entre os Atores

### Tribunal (Controlador) ↔ Engenheiro de Dados (CNJ)
- **Fornecimento:** Tribunal envia dados via Codex/MTD (M2M).
- **Retorno:** Engenheiro/Steward reportam defeitos de qualidade para correção **na origem** (a responsabilidade do dado permanece com o controlador).

### Tribunal (Controlador) ↔ Encarregado (DPO) — *incidente na origem*
- **Contenção:** Vazamento/incidente na fonte aciona o fluxo de notificação DPO → ANPD e titulares afetados.
- *Relação ausente no original — só existia DPO↔Owner para liberação, nunca para contenção.*

### Gestor de Dados (Owner) ↔ Encarregado (DPO)
- **Decisão:** Owner autoriza compartilhamento de dado restrito; DPO aplica restrições LGPD (mascaramento, minimização).
- **Classificação:** Owner e DPO definem o nível de sigilo do conjunto.

### Titular ↔ Encarregado (DPO)
- **Direitos:** Titular exerce direitos do Art. 18; DPO responde e, quando cabível, aciona Owner/Engenheiro.

### Pipeline ↔ Magistrado / Analista
- **Fluxo normal:** Pipeline entrega dado tratado → consumo via BI/API conforme regime.
- **Falha:** Auditor detecta divergência → aciona Steward, Engenheiro e Controlador para correção.

### Auditor ↔ Pipeline — *independência*
- **Garantia:** Trilhas de auditoria **imutáveis (WORM)** e segregadas de quem opera o pipeline. Quem opera não controla o próprio log.
- *Achado corrigido: no original o auditor dependia de logs sob controle do auditado.*

### Desenvolvedor ↔ Encarregado (DPO) + Governança de IA
- **Controle de acesso:** *Tokens*, *rate limiting*, logs de consulta.
- **Controle de IA:** Uso de dados para modelos sujeito à Res. 332/2020 (viés, explicabilidade).

---

## Pontos de Contato (Touchpoints)

Distinção explícita por natureza do canal — abandona o "tudo é Site" do original.

| Tipo | Canal | Atores |
|---|---|---|
| **Self-service digital** | Painéis BI, portais de dados abertos, API pública, Portal do Desenvolvedor, documentação | Magistrado, Pesquisador, Desenvolvedor, Imprensa |
| **Integração M2M / backoffice** | Codex/MTD, workers de ingestão, orquestração, catálogo, monitoramento | Tribunal (controlador), Engenheiro, Arquiteto, Steward |
| **Governança (formal/colegiado)** | Instâncias de governança de dados, GPJ/RPJ, comitê de IA, canal do Encarregado | Owner, DPO, Governança de IA, GPJ, ANPD, Titular |
| **Fiscalização** | Trilhas de auditoria imutáveis, relatórios de controle | Auditor interno, TCU, ANPD |

---

## Nota metodológica

Este documento é um **mapa de atores** (quem são, interesses, relações), não um *service blueprint* (linha do tempo de touchpoints com camadas de frontstage/backstage). Onde havia mistura no original — "fluxo normal / falha" com timing — o conteúdo foi reposicionado como **relações entre atores**. Se for necessário um blueprint operacional do pipeline, ele deve ser um artefato separado.
