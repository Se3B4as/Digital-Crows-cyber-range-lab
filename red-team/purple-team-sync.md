# Sincronização Purple Team (Red Team e SOC)

Como o Red Team não possui acesso ao Wazuh nem aos logs durante os exercícios, a integração com o SOC acontece por meio do registro cronológico das ações em UTC e do debriefing ao final de cada janela.

## Formas de execução

- **Avaliação às cegas (Blind Alerting):** o Red Team executa as verificações dentro da janela aprovada sem informar previamente cada técnica. Ao encerrar, entrega o log em UTC para o SOC comparar o que gerou alerta, o que passou sem detecção e o tempo de resposta.
- **Sessão conjunta (Purple Team aberto):** Red Team e SOC acompanham um cenário específico em paralelo para validar se os logs estão chegando ao Wazuh e ajustar regras de detecção na prática.

## Referência de correlação com telemetria

| Categoria do teste | Mapeamento | Fontes de log esperadas | Pontos de verificação no debriefing |
|---|---|---|---|
| Mapeamento e enumeração de rotas | T1595.003 | Proxy reverso / HTTP access log | Volume de respostas 404/403 por origem e intervalo de tempo |
| Tentativas repetidas de autenticação | T1110 | Proxy reverso e aplicação | Sequência de erros 401 no login/recuperação e eventual sucesso posterior |
| Acesso cruzado a recursos (IDOR/BOLA) | OWASP API1 | Aplicação e API | Divergência entre usuário autenticado e dono do recurso solicitado (403/404) |
| Abuso de fluxo e concorrência | OWASP API6 | Aplicação e banco/transação | Rajadas concorrentes em rotas de carrinho, cupom ou checkout |
| Testes de entrada e upload | T1190 | Proxy reverso, aplicação e container | Parâmetros anômalos, códigos 500 de aplicação e comportamento de processo |

## Critérios de fechamento com o SOC

1. Cruzar cada entrada do `exercise-log` (horário UTC e endpoint) com os eventos indexados no Wazuh.
2. Registrar quais testes geraram alerta, quais ficaram sem visibilidade por falta de coleta de log e quais exigem nova regra de detecção.
3. Encaminhar pendências de telemetria para Infraestrutura/SOC e correções de código para AppSec/Dev.
