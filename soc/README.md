## Infraestrutura SOC e Integração de Resposta a Incidentes

O projeto Digital Crows — E-Commerce Cyber Range incorpora uma infraestrutura dedicada de Security Operations Center (SOC), desenvolvida para monitoramento de segurança, gerenciamento de alertas, investigação e resposta a incidentes.

### Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Wazuh | Monitoramento de segurança e detecção de ameaças |
| DFIR-IRIS | Investigação e gerenciamento de incidentes |
| Docker Compose | Implantação de aplicações em contêineres |
| Ubuntu Server | Sistema operacional da infraestrutura |
| VirtualBox | Virtualização e segmentação de rede |
| OpenSSH | Comunicação segura entre servidores |
| OpenSSL | Gerenciamento de certificados digitais |
| Python | Integração e automação |
| systemd | Gerenciamento de serviços e credenciais |
| UFW | Firewall dos servidores |

### Integração de segurança

A comunicação entre Wazuh e DFIR-IRIS utiliza uma rede interna dedicada, um túnel SSH automatizado e conexões HTTPS com validação de certificados digitais.

A arquitetura utiliza contas de serviço exclusivas, permissões restritas, armazenamento protegido de credenciais e uma política de filtragem de alertas baseada no princípio Fail-Closed.

### Estado da implementação

- [x] Infraestrutura Wazuh
- [x] Implantação do DFIR-IRIS
- [x] Segmentação da rede interna
- [x] Infraestrutura privada de certificados digitais
- [x] Automatização do túnel SSH
- [x] Autenticação da API
- [x] Criação de alerta sintético
- [x] Visualização do alerta no DFIR-IRIS
- [ ] Auditoria da filtragem automatizada
- [ ] Validação definitiva do isolamento
- [ ] Cadastro dos agentes do E-Commerce

