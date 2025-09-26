# Runbooks de Resposta a Incidentes – LojaZeta

## 1. SQL Injection (SQLi)
**Detecção:**
- Alertas de query suspeita ("union select", "--", etc.) no SIEM.
- Picos de erros 500 vindos do DB.

**Ações:**
1. Bloquear IP atacante no WAF.
2. Revisar logs da aplicação e DB.
3. Corrigir input não parametrizado.
4. Validar integridade dos dados.
5. Restaurar backup, se necessário.

**Recuperação:**
- Testar queries críticas.
- Notificar stakeholders.

---

## 2. Cross-Site Scripting (XSS)
**Detecção:**
- Entrada de scripts (<script>, onerror, etc.) nos logs.
- Relatos de usuários sobre comportamentos estranhos na UI.

**Ações:**
1. Bloquear payload no WAF.
2. Corrigir sanitização de inputs.
3. Revisar sessões ativas e tokens comprometidos.

**Recuperação:**
- Aplicar patch de sanitização.
- Notificar clientes se houver exposição.

---

## 3. Brute-force em /login
**Detecção:**
- Múltiplas falhas de login no SIEM (ex.: >5 em 5 minutos).

**Ações:**
1. Bloquear origem (IP) via firewall/WAF.
2. Habilitar rate limiting no /login.
3. Forçar reset de senhas comprometidas.

**Recuperação:**
- Revisar credenciais expostas.
- Ativar MFA obrigatória para admins.

---

## 4. Indisponibilidade de Serviço
**Detecção:**
- Alertas de uptime monitor (ping/HTTP check).
- Logs de falha no balanceador ou app.

**Ações:**
1. Identificar origem (DoS, falha infra, bug app).
2. Acionar failover/backup.
3. Escalar para provedor de nuvem, se necessário.

**Recuperação:**
- Restaurar serviço no ambiente principal.
- Rodar análise pós-incidente (root cause).

---

## 5. Pós-Incidente (para todos os casos)
1. Documentar incidente (linha do tempo, ações tomadas).
2. Avaliar eficácia das medidas.
3. Atualizar runbooks conforme lições aprendidas.
4. Treinar equipe, se houver gaps identificados.