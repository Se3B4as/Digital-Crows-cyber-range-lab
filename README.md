# Digital Crows — E-Commerce Cyber Range

Projeto colaborativo de segurança cibernética voltado ao desenvolvimento de competências práticas em monitoramento, engenharia de detecção, segurança de aplicações, testes de segurança e resposta a incidentes.

## Arquitetura

A infraestrutura do projeto utiliza serviços em contêineres Docker, administrados pelo Portainer, substituindo a abordagem inicial baseada em máquinas virtuais dedicadas ao SOC.

O Traefik atua como proxy reverso, o NetBird fornece conectividade privada e o Keycloak auxilia no gerenciamento de identidades e autenticação.

O Wazuh 5.0.0 é utilizado como SIEM centralizado para coleta, normalização, armazenamento e análise de eventos de segurança.

O OWASP Juice Shop é a aplicação-alvo do laboratório, cuja integração com o monitoramento permanece em desenvolvimento.

## Stack

| Tecnologia | Finalidade |
|---|---|
| Ubuntu Server | Sistema operacional |
| Docker | Conteinerização |
| Portainer | Gerenciamento de contêineres |
| Traefik | Proxy reverso |
| NetBird | Conectividade privada |
| Keycloak | Gerenciamento de identidades |
| Wazuh 5.0.0 | SIEM |
| OWASP Juice Shop | Aplicação-alvo |
| DFIR-IRIS | Plataforma de resposta a incidentes — integração planejada |
| Git e GitHub | Versionamento e documentação |

## Status

### Concluído

- [x] Definição da infraestrutura compartilhada
- [x] Acesso remoto autorizado
- [x] Ambiente Docker e Portainer operacional
- [x] Proxy reverso Traefik operacional
- [x] Wazuh operacional
- [x] Coleta de eventos do host Linux
- [x] Coleta automática dos logs do Traefik
- [x] Criação do decoder personalizado Digital Crows
- [x] Normalização de eventos reais do proxy
- [x] Armazenamento dos eventos no Wazuh Indexer
- [x] Criação da regra experimental de falha de autenticação
- [x] Criação e ativação do detector personalizado

### Em desenvolvimento

- [ ] Integração do OWASP Juice Shop com o monitoramento
- [ ] Validação das regras de detecção e geração de findings
- [ ] Desenvolvimento de detecções para Brute Force, SQL Injection e XSS
- [ ] Validação do isolamento e das permissões de acesso
- [ ] Integração do Wazuh compartilhado com o DFIR-IRIS
- [ ] Desenvolvimento de playbooks de resposta a incidentes
- [ ] Implementação de dashboards operacionais
- [ ] Avaliação de IDS/IPS e WAF

## Equipes

- SOC / Blue Team
- Red Team
- AppSec
- Development
- Infrastructure

## Documentação

- [Arquitetura](docs/architecture.md)
- [Infraestrutura](docs/infrastructure.md)
- [Roadmap](docs/roadmap.md)
- [Papéis e responsabilidades](docs/team-roles.md)
- [Avaliação de riscos](docs/risk-assessment.md)
- [Regras de engajamento](docs/rules-of-engagement.md)
- [Operações do SOC](soc/README.md)
- [Integração Traefik e Wazuh](integrations/traefik-wazuh/README.md)
- [Histórico da integração Wazuh e DFIR-IRIS](integrations/wazuh-iris/README.md)
- [Histórico de alterações](CHANGELOG.md)
- [Política de segurança](SECURITY.md)

## Segurança e ética

Este projeto possui finalidade exclusivamente educacional.

Todas as atividades devem ser realizadas em ativos explicitamente
autorizados, respeitando os limites de escopo e isolamento do laboratório.

Não devem ser publicados dados pessoais, credenciais, informações
sensíveis ou detalhes privados da infraestrutura.
