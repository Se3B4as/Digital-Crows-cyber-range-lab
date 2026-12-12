# Arquitetura da Integração

## Topologia da infraestrutura

```mermaid
flowchart TD
    subgraph Monitoramento
        A[Wazuh Manager]
        B[Política de Autorização]
        C[Integração Python]
        A --> B
        B --> C
    end

    subgraph Transporte
        D[Túnel SSH gerenciado pelo systemd]
        E[Rede Interna Dedicada]
        C --> D
        D --> E
    end

    subgraph Resposta_a_Incidentes
        F[DFIR-IRIS HTTPS]
        G[Gerenciamento de Alertas]
        H[Analistas SOC]
        E --> F
        F --> G
        G --> H
    end
```

## Comunicação

O servidor Wazuh estabelece uma conexão SSH com o servidor DFIR-IRIS através de uma rede interna dedicada do VirtualBox.

O túnel encaminha um endpoint HTTPS local ao serviço disponível na interface loopback do servidor DFIR-IRIS.

A validação dos certificados HTTPS permanece habilitada dentro do transporte SSH.

## Fronteiras de confiança

1. Infraestrutura de monitoramento Wazuh.
2. Política de autorização dos agentes.
3. Conta de serviço da integração.
4. Transporte SSH.
5. Autorização da API.
6. Organização dos alertas por cliente.

## Segurança arquitetural

A arquitetura combina segmentação de rede, autenticação SSH, validação TLS, permissões do sistema operacional e controle de acesso baseado em funções.

O encaminhamento de alertas reais deverá permanecer condicionado à validação dos mecanismos de autorização e isolamento.
