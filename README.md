# E-Commerce Cyber Range

Projeto colaborativo de segurança cibernética em ambiente educacional isolado.

## Arquitetura
O Wazuh permanece no Home Lab. O e-commerce roda em Docker na VPS do projeto e os peers autorizados o acessam pela VPN NetBird. A integração do Juice Shop com o SOC segue pendente de validação.

## Stack
Ubuntu Server, VirtualBox, Docker, OWASP Juice Shop, NetBird, Traefik, Portainer, Wazuh, Git e GitHub.

## Status
- [x] SIEM operacional e parcialmente configurado
- [x] Snapshot e firewall inicial
- [x] Grupos de agentes e RBAC inicial da API
- [x] Estratégia de hospedagem definida
- [ ] Validar VM e isolamento de rede
- [x] Implantar o Juice Shop e validar acesso pela VPN
- [ ] Integrar o agente ao SOC e validar o fluxo de eventos
- [ ] Configurar DLS, tenant e testar permissões
- [ ] Autorizar colaboradores

## Equipes
SOC / Blue Team, Red Team, AppSec, Development e Infrastructure.

## Documentação
- [Arquitetura](docs/architecture.md)
- [Infraestrutura](docs/infrastructure.md)
- [Implantação e validação do Juice Shop](infrastructure/ecommerce/architecture-and-validation.md)
- [Roadmap](docs/roadmap.md)
- [Papéis](docs/team-roles.md)
- [Riscos](docs/risk-assessment.md)
- [Regras](docs/rules-of-engagement.md)

Somente atividades autorizadas em ambiente isolado. Não armazenar dados pessoais ou segredos.
