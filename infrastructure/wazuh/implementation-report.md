# SIEM Implementation Report

## 1. General Information

- **Project:** Digital Crows — Cyber Range Lab
- **Component:** Security Information and Event Management
- **Technology:** Wazuh
- **Date:** 2026-11-25
- **Responsible Team:** SOC / Blue Team
- **Status:** Partially implemented

## 2. Objective

Disponibilizar uma infraestrutura centralizada de monitoramento de segurança para o ambiente de e-commerce, permitindo a coleta, indexação, análise e investigação de eventos.

## 3. Infrastructure

| Resource | Specification |
|---|---|
| Operating System | Ubuntu Server |
| Virtualization | VirtualBox |
| CPU | 4 vCPUs |
| Memory | 8 GB |
| Deployment | All-in-one |
| Firewall | UFW |

## 4. Implemented Controls

- Validação operacional do Wazuh Manager, Indexer e Dashboard.
- Criação de snapshot anterior ao hardening.
- Ativação do firewall.
- Definição de política padrão de bloqueio de conexões de entrada.
- Criação de grupos dedicados de agentes.
- Implementação inicial de RBAC na API.
- Criação de política personalizada de leitura.
- Análise da estrutura dos documentos de alertas.

## 5. Validation Results

| Control | Result |
|---|---|
| SIEM availability | Validated |
| Dashboard availability | Validated locally |
| Firewall activation | Validated |
| Existing agent communication | Validated |
| API policy creation | Completed |
| Data isolation | Pending |
| E-commerce integration | Pending |
| External access | Not authorized |

## 6. Identified Risks

- Possível exposição de dados fora do escopo do projeto.
- Ausência de validação definitiva do isolamento dos documentos.
- Dependência da disponibilidade da infraestrutura local.
- Limitação de recursos computacionais.
- Necessidade de estabelecer comunicação privada entre os ambientes.

## 7. Architectural Decisions

A aplicação de e-commerce será hospedada em um computador independente do servidor SIEM.

Essa decisão foi tomada para reduzir a sobrecarga computacional e facilitar a separação entre os ambientes.

## 8. Next Steps

- Validar o isolamento da infraestrutura.
- Integrar o agente do e-commerce.
- Configurar a coleta de eventos.
- Implementar Document Level Security.
- Configurar tenant dedicado.
- Validar as permissões dos usuários.
- Autorizar o acesso dos colaboradores somente após os testes.

## 9. Conclusion

A infraestrutura SIEM encontra-se operacional e parcialmente configurada para o Cyber Range.

A liberação do ambiente para os colaboradores depende da conclusão dos controles de segurança e dos testes de isolamento.
