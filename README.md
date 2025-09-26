# Pacote de Entrega – Consultoria de Segurança (LojaZeta)

## Conteúdo
- `PROPOSTA.md` – Documento final de consultoria com arquitetura de defesa, SIEM e IR (NIST).
- `diagrama.mmd` – Diagrama Mermaid da arquitetura de defesa.
- `roadmap.mmd` – Cronograma Mermaid (Gantt) com quick wins (30d), 90d, 180d.
- `runbooks/runbooks.md` – Runbooks de resposta a incidentes (SQLi, XSS, brute-force, indisponibilidade).
- `briefing.md` – Briefing original do cliente (base dos requisitos).

## Como visualizar os .mmd (Mermaid)
- Use o plugin do VS Code (Mermaid) ou o site Mermaid Live Editor para visualizar `diagrama.mmd` e `roadmap.mmd`.
- Alternativamente, converta para PNG/SVG com `mmdc` (Mermaid CLI).

## Próximos Passos (sugestão)
1. Validar `PROPOSTA.md` com o cliente.
2. Priorizar Quick Wins (WAF, rate limiting, SIEM básico, teste de restore).
3. Agendar treinamento rápido do time nos runbooks.