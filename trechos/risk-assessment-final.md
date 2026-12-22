
## Revisão — infraestrutura compartilhada (21/12/2026)

Os riscos da fase inicial permanecem registrados como histórico. O ambiente atual acrescenta os seguintes pontos.

| Risco | Mitigação proposta | Estado |
| --- | --- | --- |
| Logs de serviços fora do escopo | Filtros por serviço, acesso restrito e autorização explícita antes de compartilhar ou encaminhar | Pendente |
| Perda de coleta após recriação do contêiner | Destino persistente, rotação e teste de saúde após mudanças | Pendente |
| Sobrecarga ou interrupção de serviços compartilhados | Gestão de mudanças, testes limitados e plano de reversão | Pendente |
| Falso positivo em HTTP 401 | Calibrar regra e correlacionar eventos após validar o alvo | Pendente |
| Exposição de URLs, IPs, tokens ou logs brutos | Sanitização irreversível e revisão antes de commits | Contínuo |
| Falha de isolamento entre alvo e serviços administrativos | Validar segmentação, rotas, permissões e escopo antes dos exercícios | Pendente |
| Encaminhamento indevido ao IRIS | Não ativar fluxo real sem autorização, filtragem fail-closed e testes de deduplicação | Pendente |

