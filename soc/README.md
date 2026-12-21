# Security Operations Center (SOC)

O SOC do Digital Crows — E-Commerce Cyber Range monitora e investiga atividades autorizadas no ambiente de treinamento.

## Infraestrutura atual

O SIEM de referência é o Wazuh 5 da infraestrutura compartilhada, com coleta de logs do host Linux e dos access logs do Traefik. A administração dos contêineres é realizada pelo Portainer e o acesso remoto autorizado utiliza NetBird.

## Engenharia de detecção

- Integração personalizada para o Traefik.
- Decoder para JSON externo do Docker e JSON interno dos access logs.
- Normalização de IP de origem, porta, método, status HTTP, URL e serviço.
- Pesquisa dos eventos usando o data stream de atividade de rede.
- Detector configurado com uma regra experimental para falha de autenticação no Juice Shop.

A coleta e normalização foram comprovadas com eventos reais de outros serviços. O Juice Shop ainda não foi integrado ao fluxo de monitoramento e nenhum finding correspondente foi confirmado. Uma resposta HTTP 401 isolada não caracteriza força bruta.

## Resposta a incidentes

A implantação pessoal anterior do DFIR-IRIS, o túnel SSH, a PKI privada e o teste sintético ficam documentados como histórico. A integração com o Wazuh compartilhado deve ser projetada e validada separadamente antes de receber eventos reais.

## Documentação operacional

- [Integração Traefik-Wazuh](../integrations/traefik-wazuh/README.md)
- [Regra experimental](detection-rules/juice-shop-failed-authentication.md)
- [Histórico Wazuh-IRIS](../integrations/wazuh-iris/README.md)
- [Roadmap](../docs/roadmap.md)
- [Regras de engajamento](../docs/rules-of-engagement.md)
