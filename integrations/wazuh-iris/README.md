# Integração Wazuh e DFIR-IRIS — histórico

Esta documentação descreve a prova de conceito realizada no Home Lab pessoal até 11/12/2026. A partir de 21/12/2026, o SIEM de referência do Cyber Range é o Wazuh da infraestrutura compartilhada.

A comunicação segura através de túnel SSH, a validação TLS, a autenticação da API e a criação de um alerta sintético foram comprovadas na configuração anterior. A automatização definitiva foi informada como concluída pelo operador, mas o código final e a filtragem de eventos reais permanecem sujeitos à auditoria.

Não se presume que o DFIR-IRIS pessoal esteja conectado ao Wazuh compartilhado. Uma nova integração dependerá de decisão da equipe, credenciais dedicadas, escopo de agentes e serviços autorizados, testes de isolamento, deduplicação e validação operacional.

## Documentação histórica

- [Arquitetura](architecture.md)
- [Túnel SSH](ssh-tunnel.md)
- [Integração da API](api-integration.md)
- [Gerenciamento de credenciais](credential-management.md)
- [Filtragem de alertas](alert-filtering.md)
- [Automatização](automation.md)
- [Validação](validation.md)
- [Troubleshooting](troubleshooting.md)

## Ambiente atual

Consulte [Traefik-Wazuh](../traefik-wazuh/README.md). O envio de eventos da infraestrutura compartilhada ao IRIS não está validado.
