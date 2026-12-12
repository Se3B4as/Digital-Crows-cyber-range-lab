# Integração Wazuh e DFIR-IRIS

## Visão geral

Esta integração conecta a infraestrutura de monitoramento de segurança Wazuh à plataforma de investigação e resposta a incidentes DFIR-IRIS no ambiente Digital Crows Cyber Range.

## Objetivos

- Centralizar alertas de segurança autorizados.
- Facilitar a investigação de incidentes.
- Reduzir atividades manuais dos analistas.
- Preservar a separação entre o homelab pessoal e o Cyber Range.
- Proteger credenciais de integração.
- Estabelecer comunicação confiável entre serviços.

## Tecnologias utilizadas

- Wazuh.
- DFIR-IRIS.
- Python 3.
- OpenSSH.
- systemd.
- OpenSSL.
- UFW.
- Docker Compose.

## Documentação

- [Arquitetura da integração](architecture.md)
- [Túnel SSH automatizado](ssh-tunnel.md)
- [Integração da API](api-integration.md)
- [Gerenciamento de credenciais](credential-management.md)
- [Filtragem de alertas](alert-filtering.md)
- [Automatização](automation.md)
- [Relatório de validação](validation.md)
- [Solução de problemas](troubleshooting.md)

## Estado atual

A comunicação segura, a autenticação da API e a criação de alertas sintéticos foram validadas.

A automatização definitiva foi informada como concluída pelo responsável pela infraestrutura.

O código final, os controles de filtragem e os resultados dos testes operacionais permanecem sujeitos à revisão.
