# Relatórios do Red Team

Diretório destinado aos relatórios consolidados de cada ciclo de avaliação autorizada no laboratório.

## Convenção de nomes

- Relatório de ciclo: `AAAA-MM-DD-ciclo-XX-escopo.md` (exemplo: `2026-12-05-ciclo-01-ecommerce-lab.md`).
- Log de exercício associado: `AAAA-MM-DD-ciclo-XX-log.md`.
- Evidências complementares (somente sanitizadas): salvar em `../../evidence/sanitized/` usando o mesmo prefixo de data e ciclo.

## Checklist antes de abrir Pull Request

- Endereços IP reais, hosts pessoais e portas internas mascarados ou substituídos por placeholders (`[IP do lab]`, `[alvo-do-lab]`).
- Credenciais, cookies, tokens JWT, chaves e segredos substituídos por `[REDACTED]`.
- Ausência de dados pessoais reais ou logs brutos sem sanitização (conforme [SECURITY.md](../../SECURITY.md)).
- Achados relevantes também abertos ou vinculados no modelo de issue do repositório quando aplicável.
