# Evidências da Integração Wazuh e DFIR-IRIS

## Objetivo

Este diretório reúne evidências técnicas sanitizadas, coletadas durante a implantação e validação da integração entre Wazuh e DFIR-IRIS.

## Inventário de evidências

| Arquivo proposto | Descrição |
|---|---|
| ssh-tunnel-active.webp | Serviço do túnel SSH em execução |
| systemd-recovery.webp | Recuperação automatizada do serviço |
| api-authentication.webp | Autenticação bem-sucedida da API |
| python-validation.webp | Autenticação utilizando Python |
| first-synthetic-alert.webp | Primeiro alerta apresentado no DFIR-IRIS |

Somente evidências efetivamente coletadas e sanitizadas deverão ser adicionadas.

## Marco da implementação

Em 11 de dezembro de 2026, a integração do Digital Crows encaminhou com sucesso seu primeiro alerta sintético ao DFIR-IRIS.

O alerta foi associado ao cliente correto e apresentado na plataforma de resposta a incidentes.

## Requisitos de sanitização

Antes da publicação, deverão ser removidos:

- Chaves de API.
- Senhas.
- Chaves privadas SSH.
- Cookies de sessão.
- Identificadores pessoais desnecessários.
- Informações sensíveis dos servidores.
- Dados do homelab pessoal.
- Identificadores internos desnecessários.

As evidências deverão demonstrar os resultados técnicos sem expor segredos operacionais.
