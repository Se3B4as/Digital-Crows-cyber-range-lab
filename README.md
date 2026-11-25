# E-Commerce Cyber Range

Projeto colaborativo de segurança cibernética em ambiente educacional isolado.

## Arquitetura
O Wazuh permanece no Home Lab; o e-commerce será hospedado em uma VM de outro integrante. A integração e o acesso remoto permanecem pendentes.

## Stack
Ubuntu Server, VirtualBox, Docker, OWASP Juice Shop, Wazuh, Git e GitHub.

## Status
- [x] SIEM operacional e parcialmente configurado
- [x] Snapshot e firewall inicial
- [x] Grupos de agentes e RBAC inicial da API
- [x] Estratégia de hospedagem definida
- [ ] Validar VM e isolamento de rede
- [ ] Implantar aplicação e integrar agente
- [ ] Configurar DLS, tenant e testar permissões
- [ ] Autorizar colaboradores

## Equipes
SOC / Blue Team, Red Team, AppSec, Development e Infrastructure.

## Documentação
- [Arquitetura](docs/architecture.md)
- [Infraestrutura](docs/infrastructure.md)
- [Roadmap](docs/roadmap.md)
- [Papéis](docs/team-roles.md)
- [Riscos](docs/risk-assessment.md)
- [Regras](docs/rules-of-engagement.md)

Somente atividades autorizadas em ambiente isolado. Não armazenar dados pessoais ou segredos.
