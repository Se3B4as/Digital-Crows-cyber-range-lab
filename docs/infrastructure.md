# Infraestrutura do Cyber Range

Atualização: 21/12/2026.

## Ambiente de referência

| Componente | Responsabilidade | Estado |
| --- | --- | --- |
| Host Linux / Docker | Execução dos serviços | Em uso |
| Portainer | Administração de contêineres | Em uso |
| Traefik | Proxy reverso e access logs | Coleta validada |
| NetBird | Acesso remoto autorizado | Em uso |
| Keycloak | Identidade e autenticação onde configurado | Em uso na infraestrutura |
| Wazuh 5 (Manager, Indexer, Dashboard) | SIEM compartilhado | Em uso |
| Agente Wazuh do host | Eventos do sistema e logs coletados | Coleta validada |
| OWASP Juice Shop | Aplicação-alvo | Integração de logs pendente |
| DFIR-IRIS | Gestão de incidentes | Prova de conceito anterior; nova integração pendente |

Não são publicados detalhes de hospedagem, inventário de rede, recursos computacionais, IPs, URLs de administração, rotas privadas, credenciais ou parâmetros operacionais.

## Coleta e persistência

A coleta atual utiliza a configuração centralizada do agente. O caminho do arquivo JSON de um contêiner é específico da implantação e pode mudar quando o contêiner é recriado; deve ser controlado na documentação privada.

A alternativa a avaliar é um destino de logs persistente e dedicado ao Traefik, com rotação, retenção, permissões de leitura restritas e validação após alterações. Mudanças na stack compartilhada dependem de autorização da equipe de infraestrutura.

## Limites

A coleta do proxy inclui serviços que não fazem parte do alvo dos exercícios. A equipe deve restringir visualizações, alertas e encaminhamento ao escopo autorizado, preservar a disponibilidade dos serviços e verificar o isolamento antes dos testes.

## Histórico

A implantação anterior do SOC em máquinas virtuais pessoais utilizou Wazuh, DFIR-IRIS, Docker Compose, rede interna do VirtualBox, OpenSSH, systemd, TLS e PKI privada. É uma prova de conceito independente da configuração atual.

- [Wazuh — documentação da fase inicial](../infrastructure/wazuh/README.md)
- [DFIR-IRIS — documentação da fase inicial](../infrastructure/dfir-iris/README.md)
- [Integração atual do Traefik](../integrations/traefik-wazuh/README.md)
