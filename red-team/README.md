# Red Team

Documentação de avaliações autorizadas, sujeitas às regras do laboratório ([rules-of-engagement.md](../docs/rules-of-engagement.md)).

## Estrutura da pasta

- [methodology.md](methodology.md): metodologia de avaliação e etapas de ciclo em simulação realista.
- [purple-team-sync.md](purple-team-sync.md): protocolo de correlação entre exercícios do Red Team e detecção no Wazuh (SOC).
- [templates/finding-report.md](templates/finding-report.md): modelo padrão para documentação sanitizada de achados.
- [templates/exercise-log.md](templates/exercise-log.md): registro cronológico em UTC para debriefing com o SOC.
- [reports/](reports/README.md): diretório de relatórios consolidados por ciclo de avaliação.

## Fluxo de trabalho

1. Confirmar escopo, janela e liberação do ambiente com Infraestrutura e AppSec conforme as regras do laboratório.
2. Executar a avaliação no laboratório isolado sem recorrer a atalhos de CTF ou painel Score Board.
3. Registrar cada atividade em UTC no log de exercício para posterior correlação com o SOC.
4. Documentar achados confirmados utilizando o template padrão, com recomendação de correção para AppSec/Dev e indicação de telemetria para o SOC.
5. Revisar e sanitizar todas as evidências antes de abrir Pull Request, seguindo [SECURITY.md](../SECURITY.md) e [CONTRIBUTING.md](../CONTRIBUTING.md).
6. Acompanhar o reteste após a aplicação das correções.
