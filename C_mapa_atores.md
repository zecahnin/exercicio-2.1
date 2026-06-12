# Mapa de Atores - Gestão de Dados (Data Lake e Pipeline) · CNJ

## Atores Identificados (mínimo 7)

1. **Titular dos Dados (Jurisdicionado / Parte)**: Sujeito cujos dados pessoais transitam no ecossistema.
   - Interesse: Privacidade, exercício dos direitos do Art. 18 da LGPD, garantia de segredo de justiça.
   - Ponto de contato: Canal do Encarregado; petição nos autos.

2. **ANPD (Autoridade Nacional de Proteção de Dados)**: Regulador externo da LGPD.
   - Interesse: Conformidade do tratamento, resposta a incidentes, proteção dos titulares.
   - Ponto de contato: Canais oficiais / notificação de incidente.

3. **Encarregados (Rede de DPOs)**: Encarregado do CNJ + Encarregado de cada tribunal, operando como rede.
   - Interesse: Conformidade LGPD, resposta coordenada a incidentes, atendimento de direitos.
   - Ponto de contato: Canais do Encarregado / instâncias de governança.

4. **Tribunais (Controladores Autônomos da fonte)**: Controladores dos próprios dados processuais; enviam dados via Codex/MTD.
   - Interesse: Extração sem degradar a origem; integridade; preservação da responsabilidade legal.
   - Ponto de contato: Integração M2M (Codex/MTD).

5. **Gestor de Dados (Data Owner — Núcleo de Governança do CNJ)**: Autoridade administrativa sobre os conjuntos de dados.
   - Interesse: Qualidade, classificação correta de sigilo, resolução de conflitos de acesso.
   - Ponto de contato: Portais de administração / governança.

6. **Arquiteto de Dados**: Define modelagem, padrões, lineage e arquitetura lógica; co-dono da adequação da anonimização.
   - Interesse: Consistência arquitetural, rastreabilidade, escalabilidade.
   - Ponto de contato: Backoffice / catálogo.

7. **Engenheiro de Dados**: Implementa e opera o pipeline (infra, orquestração ETL/ELT, integração com o Codex).
   - Interesse: Disponibilidade, desempenho na ingestão, observabilidade.
   - Ponto de contato: Backoffice / monitoramento.

8. **Data Steward (Zelador de Dados)**: Curadoria operacional de qualidade; dono dos defeitos reportados.
   - Interesse: Completude, conformidade dos campos, correção na origem.
   - Ponto de contato: Backoffice / catálogo / fluxo de qualidade.

9. **Operador de Infraestrutura / Provedor de Nuvem**: Operador (ou suboperador) LGPD que hospeda o lake.
   - Interesse: Cumprir o contrato de operador; segurança e disponibilidade.
   - Ponto de contato: Contrato de operador (Art. 39) / console de infraestrutura.

10. **Magistrado (Usuário Estratégico)**: Consumidor de dados tratados para decisão jurisdicional e gestão.
    - Interesse: Métricas processuais confiáveis (produtividade, acervo), jurisprudência.
    - Ponto de contato: Painéis Justiça 4.0 / BI.

11. **Juízo / Autoridade Judicial Competente**: Árbitro das colisões que o DPO não resolve sozinho.
    - Interesse: Preservação do registro judicial e do devido processo.
    - Ponto de contato: Decisão nos autos.

12. **Pesquisador / Analista (Advogado, MP, Defensoria, Academia, Imprensa)**: Usuário externo que consome o lake.
    - Interesse: Dados históricos estruturados, metadados claros, acesso conforme o regime aplicável.
    - Ponto de contato: API pública (aberto) ou solicitação formal (restrito).

13. **Desenvolvedor de Aplicações (Parceiro Tecnológico / Justiça 4.0)**: Cria serviços (bots, assistentes) que consomem dados via API.
    - Interesse: SLAs claros, versionamento backward-compatible, documentação estável.
    - Ponto de contato: Portal do Desenvolvedor / API Gateway.

14. **Auditor de Dados (Controle Interno, Corregedorias) + Controle Externo (TCU)**: Verifica integridade, veracidade e correspondência dashboard↔fonte.
    - Interesse: Confiabilidade estatística e independência em relação ao operado.
    - Ponto de contato: Trilhas de auditoria imutáveis (WORM).

15. **Governança de IA (Res. 332/2020)**: Ética, transparência e governança no uso de IA sobre os dados.
    - Interesse: Mitigação de viés, explicabilidade, accountability dos modelos.
    - Ponto de contato: Comitê/estrutura de governança de IA.

16. **GPJ / RPJ (Grupos e Rede de Pesquisas Judiciárias — Res. 462/2022)**: Estrutura formal de validação metodológica e diagnósticos.
    - Interesse: Qualidade institucional do dado, validação metodológica.
    - Ponto de contato: Instâncias nos tribunais + rede nacional.

17. **CNJ (agente de tratamento, posição variável)**: Centraliza e disponibiliza os dados; é controlador, controlador conjunto ou operador conforme a operação.
    - Interesse: Cumprimento da política nacional de estatística; segurança jurídica da operação centralizada.
    - Ponto de contato: Plataformas DataJud/Codex; instâncias de governança nacional.

## Relações entre atores

- Tribunal (Controlador) → Engenheiro/Steward (CNJ): fornecimento de dados brutos via Codex/MTD.
- Engenheiro/Steward (CNJ) → Tribunal: retorno de defeitos de qualidade para correção na origem.

- Tribunal → Rede de Encarregados: notificação de incidente na fonte.
- Rede de Encarregados → Tribunal: coordenação da resposta e da notificação à ANPD.

- Gestor de Dados (Owner) → Encarregado (DPO): autoriza compartilhamento de dado restrito.
- Encarregado (DPO) → Gestor de Dados (Owner): aplica restrições LGPD e define o nível de sigilo.

- Titular → Encarregado (DPO): exerce direitos do Art. 18.
- Encarregado (DPO) → Juízo: encaminha colisão eliminação × retenção legal para arbitragem.
- Juízo → Titular: decide nos autos sobre eliminação/retenção.

- Pipeline (Engenheiro) → Magistrado/Analista: entrega de dados tratados via BI/API.
- Auditor → Pipeline (Engenheiro): detecta divergência e aciona correção.

- Controlador (CNJ/Tribunal) → Operador de Nuvem: instruções de tratamento (Art. 39).
- Operador de Nuvem → Controlador: hospedagem segura; entra na solidariedade se descumprir (Art. 42, §1º, I).

- Desenvolvedor → Encarregado (DPO): pedido de acesso às APIs.
- Encarregado (DPO) → Desenvolvedor: impõe tokens, rate limiting e logs.

- Desenvolvedor → Governança de IA: uso de dados em modelos.
- Governança de IA → Desenvolvedor: exige conformidade com a Res. 332/2020.

- ANPD → CNJ/Tribunais: fiscalização e cobrança de ROPA/RIPD.
- Auditor/TCU → CNJ: controle de integridade e veracidade das estatísticas.

## Insights da jornada

- **A posição jurídica do CNJ muda dentro do próprio pipeline.** Enquanto espelha o dado bruto, é operador; ao enriquecer, deduplicar ou indexar, vira controlador daquele tratamento (Art. 42, §1º, I). A jornada do dado atravessa uma fronteira de responsabilidade que precisa estar marcada no ROPA.

- **O ponto de maior risco é a exposição na API pública.** É onde a classificação de sigilo errada na origem se materializa em vazamento, e onde a disseminação (ato do CNJ) ativa a responsabilidade solidária do controlador conjunto. Exige gate de quarentena antes da publicação.

- **"Dado aberto" não é sinônimo de seguro.** Dado pseudonimizado continua sendo dado pessoal; só o efetivamente anonimizado é público. Sem avaliação de risco de reidentificação, o regime aberto pode estar tratando dado pessoal sem base legal.

- **Há colisões que o DPO não pode resolver sozinho.** Eliminação (Art. 18) versus retenção legal do registro judicial só se arbitra no Juízo. O mapa só funciona quando reconhece a autoridade judicial como ator.

- **Independência do auditor e sigilo estão em rota de colisão.** Auditar exige ler a fonte, inclusive sigilosa — e isso é tratamento, com base legal própria. A trilha WORM resolve a independência, não o direito de leitura.

- **Atores no singular escondem problemas de coordenação.** "O DPO" são muitos DPOs; "o consumidor" são perfis com bases legais distintas (órgão de pesquisa ≠ advogado ≠ empresa). A jornada só fecha quando cada perfil é verificado antes do acesso.