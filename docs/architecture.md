# Arquitetura do Cyber Range

Atualização: 21/12/2026.

## Arquitetura compartilhada

O projeto migrou sua referência de monitoramento do Home Lab pessoal para o Wazuh da infraestrutura compartilhada. Os serviços são administrados em contêineres por meio do Portainer.

```mermaid
flowchart LR
    A[Participante autorizado] --> N[NetBird]
    N --> T[Traefik]
    T -. rota alvo a validar .-> J[OWASP Juice Shop]
    K[Keycloak] -. identidade onde configurada .-> T
    T --> L[Access logs JSON]
    L --> G[Agente Wazuh do host]
    G --> W[Wazuh Manager]
    W --> I[Wazuh Indexer]
    I --> D[Wazuh Dashboard]
    I --> R[Detector experimental]
    R -. findings a validar .-> F[Investigação SOC]
    F -. integração futura .-> IR[DFIR-IRIS]
```

Diagrama lógico: não representa endereços, portas, redes físicas, regras de firewall ou garantia de isolamento. A localização física dos serviços e os controles de acesso detalhados são mantidos na documentação privada da equipe.

## Fluxo confirmado

1. Traefik registra requisições HTTP em JSON.
2. Docker encapsula o registro em outro objeto JSON.
3. O agente do host coleta o registro.
4. O decoder extrai o JSON interno, remove a quebra de linha final e normaliza campos.
5. Os eventos ficam pesquisáveis no data stream de atividade de rede do Wazuh.

O fluxo acima foi validado com serviços existentes no proxy, não com o Juice Shop. O cadastro de uma regra e a ativação de um detector não comprovam a geração de findings.

## Arquitetura anterior (histórico)

Na fase inicial, foram estudados Wazuh e DFIR-IRIS em máquinas virtuais dedicadas no Home Lab pessoal, com rede interna, túnel SSH, PKI privada e integração via API. Um alerta sintético foi criado e visualizado no DFIR-IRIS. O fluxo automatizado completo permaneceu sujeito à auditoria operacional.

Essa configuração não deve ser interpretada como parte ativa da nova infraestrutura. Consulte [o histórico da integração](../integrations/wazuh-iris/README.md) para conhecer a prova de conceito.

## Princípios

Separação de responsabilidades, menor privilégio, segmentação, rastreabilidade, proteção de credenciais e negação por padrão no encaminhamento de eventos. Antes de qualquer exercício, verificar o escopo real e a autorização de cada ativo.
