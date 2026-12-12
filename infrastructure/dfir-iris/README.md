# DFIR-IRIS — Plataforma de Resposta a Incidentes

## Visão geral

O DFIR-IRIS fornece ao Digital Crows Cyber Range uma plataforma centralizada para gerenciamento de alertas, investigação de segurança e coordenação de resposta a incidentes.

## Implantação

- Versão: 2.4.29.
- Servidor: DC-SOC-TOOLS01.
- Sistema operacional: Ubuntu Server.
- Método de implantação: Docker Compose.
- Comunicação: HTTPS através de túneis SSH restritos.

## Funcionalidades

- Gerenciamento de alertas.
- Gerenciamento de casos.
- Investigação de incidentes.
- Organização de evidências.
- Construção de linhas do tempo.
- Colaboração entre analistas.
- Organização por clientes.
- Integração através de API.

## Estado da integração

A comunicação com o Wazuh foi estabelecida com sucesso.

A autenticação da API e a criação de alertas sintéticos foram validadas.

A automatização definitiva e os controles de isolamento permanecem sujeitos à auditoria operacional.

## Documentação complementar

- [Implantação](deployment.md)
- [Hardening](hardening.md)
- [PKI e TLS](pki-and-tls.md)
- [Solução de problemas](troubleshooting.md)
- [Validação](validation.md)
- [Integração com Wazuh](../integrations/wazuh-iris/README.md)
