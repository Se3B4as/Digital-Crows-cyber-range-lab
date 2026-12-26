# Sincronização Purple Team (Red Team e SOC)

Como o Red Team não possui acesso ao Wazuh nem aos logs durante os exercícios, a integração com o SOC acontece por meio do registro cronológico das ações em UTC e do debriefing ao final de cada janela.

Na infraestrutura compartilhada atual, o Traefik registra access logs em JSON que são coletados pelo agente do host e normalizados no Wazuh 5.0.0 (`source.ip`, `http.request.method`, `http.response.status_code`, `url.original` e `service.name`). Como os logs do proxy não registram necessariamente o corpo da requisição ou a lógica interna da aplicação, o status HTTP e a URL isolados não comprovam exploração. A integração do Wazuh compartilhado com o DFIR-IRIS segue planejada em fase posterior.

## Formas de execução

- **Avaliação às cegas (Blind Alerting):** o Red Team executa as verificações dentro da janela aprovada sem informar previamente cada técnica. Ao encerrar, entrega o log em UTC para o SOC comparar o que gerou alerta, o que passou sem detecção e o tempo de resposta.
- **Sessão conjunta (Purple Team aberto):** Red Team e SOC acompanham um cenário específico em paralelo para confirmar a coleta do tráfego do Juice Shop e validar regras experimentais com conta de laboratório, como a detecção de falha de autenticação (`soc/detection-rules/juice-shop-failed-authentication.md`).

## Referência de correlação com telemetria

| Categoria do teste | Mapeamento | Fontes de log esperadas | Pontos de verificação no debriefing |
|---|---|---|---|
| Mapeamento e enumeração de rotas | T1595.003 | Traefik (JSON) no Wazuh | Volume de respostas 404/403 por `source.ip` e `url.original` em curto intervalo |
| Tentativas repetidas de autenticação | T1110 | Traefik (JSON) no Wazuh e aplicação | Sequência de `POST /rest/user/login` com status 401 e eventual sucesso posterior |
| Acesso cruzado a recursos (IDOR/BOLA) | OWASP API1 | Traefik (JSON) no Wazuh e aplicação | Divergência entre usuário autenticado e dono do recurso solicitado (403/404) |
| Abuso de fluxo e concorrência | OWASP API6 | Traefik (JSON) no Wazuh e aplicação | Rajadas concorrentes em rotas de carrinho, cupom ou checkout |
| Testes de entrada e upload | T1190 | Traefik (JSON) no Wazuh, aplicação e contêiner | Códigos 4xx/5xx anômalos em rotas afetadas e eventos do contêiner |

## Critérios de fechamento com o SOC

1. Cruzar cada entrada do `exercise-log` (horário UTC e rota) com os eventos normalizados no Wazuh e separar registros de outros serviços que compartilham o proxy.
2. Registrar quais testes geraram finding, quais ficaram sem visibilidade por limitação de coleta e quais exigem ajuste de decoder ou nova regra.
3. Encaminhar pendências de telemetria para Infraestrutura/SOC e correções de código para AppSec/Dev.
4. Registrar o ID do finding ou do caso correspondente quando a integração do Wazuh compartilhado com o DFIR-IRIS estiver ativa.
