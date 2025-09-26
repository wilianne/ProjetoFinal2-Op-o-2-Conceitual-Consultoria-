# PROPOSTA – Opção 2 (Consultoria)
> Cliente: LojaZeta · Data: 2025-09-26

## 1. Sumário Executivo (1 página)
A LojaZeta, e-commerce em crescimento, enfrenta riscos críticos relacionados a ataques comuns em aplicações web (SQL Injection, XSS e brute-force). O ambiente atual carece de monitoramento centralizado e políticas estruturadas de resposta a incidentes. A proposta é implementar uma **arquitetura de defesa em camadas**, um **plano mínimo viável de monitoramento/SIEM** e **runbooks de resposta a incidentes**, com foco em ganhos rápidos (plano 80/20) para aumentar significativamente a resiliência de segurança em até 30 dias.

**Ganhos esperados:**
- Redução do risco imediato de incidentes críticos.
- Maior visibilidade com logs centralizados e alertas acionáveis.
- Padronização de resposta a incidentes, reduzindo tempo de reação (MTTR).
- Estrutura escalável de segurança, aderente a crescimento futuro.

---

## 2. Escopo e Metodologia
**Escopo:**
- Revisão e fortalecimento das camadas de defesa (perímetro, rede, aplicação, dados e identidade).
- Definição e implementação de monitoramento centralizado (mínimo viável).
- Criação de runbooks de resposta a incidentes (SQLi, XSS, brute-force, indisponibilidade).
- Roadmap com quick wins em 30 dias e plano 80/20 até 180 dias.

**Metodologia:**
- Análise de riscos com base em OWASP Top 10.
- Referência no framework NIST CSF e NIST IR para resposta a incidentes.
- Princípio da simplicidade (time pequeno, orçamento limitado).

---

## 3. Arquitetura de Defesa (Camadas)
```mermaid
flowchart LR
  Internet --> WAF[WAF/CRS]
  WAF --> LB[Load Balancer]
  LB --> APP[App Node.js]
  APP --> DB[(PostgreSQL)]
  SIEM[Coleta/Correlação] -->|Logs| APP & DB
  IAM[Identidade/2FA] --> APP
```
**Camadas propostas:**
- **Perímetro:** WAF (ex.: ModSecurity/CRS no Nginx ou serviço gerenciado) para mitigar SQLi/XSS.
- **Rede:** Segmentação mínima (app vs. DB em sub-redes separadas).
- **Aplicação:** Hardening Node.js, bibliotecas atualizadas, autenticação reforçada (rate limiting no /login).
- **Banco de Dados:** Uso de parâmetros preparados; hardening PostgreSQL.
- **Identidade:** Adoção de MFA/2FA para acessos administrativos.
- **Backups:** Testes regulares de restauração.

---

## 4. Monitoramento & SIEM
**Fontes de log:**
- Nginx (acesso/erros).
- Aplicação Node.js (auth, falhas).
- PostgreSQL (queries suspeitas).
- Sistema Operacional (SSH, sudo).

**Correlação e Alertas:**
- Mais de X falhas de login em 5 minutos → alerta brute-force.
- Query com "union select" → alerta SQLi.
- Script injetado em input → alerta XSS.

**KPIs/Métricas:**
- **MTTD (Mean Time to Detect)**.
- **MTTR (Mean Time to Respond)**.
- % de logs cobertos no SIEM.
- Tentativas de ataque bloqueadas pelo WAF.

Ferramenta sugerida: ELK stack (Elasticsearch, Logstash, Kibana) ou solução SaaS low-cost (ex.: Wazuh, Graylog).

---

## 5. Resposta a Incidentes (NIST IR)
**Fluxo NIST:** Detecção → Contenção → Erradicação → Recuperação → Lições Aprendidas.

**Runbooks (mínimos):**
- **SQLi:** bloquear IP no WAF → revisar logs e código → aplicar patch → restaurar backup se necessário.
- **XSS:** identificar payload → aplicar sanitização → revisar logs e alertar clientes afetados.
- **Brute-force:** bloquear origem → aplicar rate limiting → forçar reset de senhas expostas.
- **Indisponibilidade:** acionar failover/backup → restaurar serviços → analisar causa raiz.

---

## 6. Recomendações (80/20) e Roadmap (30/90/180 dias)
**Quick Wins (até 30 dias):**
- Ativar WAF com regras CRS.
- Configurar rate limiting no /login.
- Centralizar logs básicos em ELK ou Wazuh.
- Criar runbooks simples (SQLi, XSS, brute-force).
- Testar restauração de backup.

**Médio Prazo (90 dias):**
- Implementar MFA para administradores.
- Revisar código contra OWASP Top 10.
- Criar dashboards de segurança (KPIs).
- Treinar equipe em resposta a incidentes.

**Longo Prazo (180 dias):**
- Formalizar política de segurança.
- Implantar IDS/IPS (opcional, conforme orçamento).
- Ampliar cobertura do SIEM (SO, rede).
- Simulações de tabletop exercise (IR).

---

## 7. Riscos, Custos e Assunções
**Riscos:**
- Ataques sofisticados além da capacidade do time.
- Dependência de ferramentas open-source pode demandar mais suporte.

**Custos estimados:**
- Ferramentas open-source (Wazuh, ELK, ModSecurity) → custo baixo, apenas infra.
- MFA (Google Authenticator, Authy) → custo zero/baixo.

**Assunções:**
- Time técnico executará configurações.
- Orçamento restrito a soluções open-source/low-cost.
- Adoção gradual sem interrupção dos serviços.

---

## 8. Conclusão
Com a implementação desta proposta, a LojaZeta terá uma **camada mínima viável de defesa cibernética**, visibilidade centralizada dos eventos e procedimentos claros para responder a incidentes. O foco 80/20 garante proteção rápida contra os ataques mais prováveis, ao mesmo tempo em que cria base para evolução futura.

**Próximos passos:**
- Aprovação da proposta.
- Kickoff do projeto (WAF + centralização de logs + testes de backup).
- Treinamento rápido da equipe em runbooks de IR.

Critério de sucesso: redução do tempo de detecção e resposta a incidentes em pelo menos **50% nos próximos 90 dias**.