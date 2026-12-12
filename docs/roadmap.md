## Roadmap de Desenvolvimento do SOC

### Fase 1 — Infraestrutura

- [x] Implantação do Wazuh
- [x] Implantação do DFIR-IRIS
- [x] Configuração do Docker
- [x] Configuração dos firewalls
- [x] Segmentação da rede interna

### Fase 2 — Hardening

- [x] Autenticação SSH por chaves
- [x] Restrição de encaminhamento SSH
- [x] Autoridade certificadora privada
- [x] Implantação de certificados TLS
- [x] Contas de serviço dedicadas
- [x] Configuração inicial do RBAC

### Fase 3 — Integração

- [x] Automatização do túnel SSH
- [x] Autenticação da API
- [x] Armazenamento protegido de credenciais
- [x] Teste de autenticação utilizando Python
- [x] Criação de alerta sintético
- [x] Validação visual no DFIR-IRIS

### Fase 4 — Validação operacional

- [ ] Revisar a implementação definitiva da automação
- [ ] Validar a política Fail-Closed
- [ ] Validar o isolamento entre clientes
- [ ] Testar a prevenção de duplicidades
- [ ] Cadastrar os agentes do E-Commerce
- [ ] Realizar testes completos de encaminhamento
- [ ] Investigar a instabilidade das máquinas virtuais

### Fase 5 — Expansão

- [ ] Implantar Zabbix
- [ ] Implantar Grafana
- [ ] Implementar monitoramento de rede
- [ ] Implantar IDS
- [ ] Implantar WAF
- [ ] Desenvolver playbooks de resposta
- [ ] Desenvolver regras de detecção
- [ ] Implementar métricas operacionais do SOC
