# Relatório de Achado (Red Team)

| Campo | Valor |
|---|---|
| ID do achado | DC-RT-AAAA-NNN |
| Título | [Descrição objetiva do problema] |
| Responsável | [usuário] |
| Data | AAAA-MM-DD |
| Severidade / CVSS v3.1 | [Ex.: Alta (7.5) - CVSS:3.1/...] |
| Classificação (OWASP / CWE) | [Ex.: OWASP API1:2023 / CWE-639] |
| MITRE ATT&CK | [Ex.: TA0009 / T1213] |
| Componente afetado | [Rota, endpoint ou módulo] |
| Status | Aberto |

## Resumo

Explicação direta do problema encontrado e do risco prático para a aplicação em ambiente de laboratório.

## Detalhes técnicos

Causa raiz observada no comportamento da aplicação ou da configuração avaliada.

## Passos de reprodução (sanitizados)

1. Descrever pré-condição utilizando apenas contas e dados fictícios do laboratório.
2. Registrar a sequência mínima de ações necessárias para validar o comportamento.
3. Anexar trecho de requisição e resposta com tokens, cookies e endereços reais mascarados:

```http
GET /api/exemplo/123 HTTP/1.1
Host: [alvo-do-lab]
Authorization: Bearer [REDACTED]
```

## Impacto

- Confidencialidade: [impacto observado]
- Integridade / Disponibilidade: [impacto observado]

## Recomendação de correção (AppSec / Dev)

1. Descrever a correção estrutural esperada no código ou configuração.
2. Indicar validação recomendada ou teste de regressão para o pipeline.

## Sugestão de detecção (SOC)

Indicar evento, campo de log ou condição de alerta útil para correlação no Wazuh.

## Histórico de reteste

| Data | Responsável | Resultado | Observação |
|---|---|---|---|
| AAAA-MM-DD | [usuário] | Pendente | Aguardando correção e liberação para reteste |
