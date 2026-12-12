## Arquitetura SOC e Resposta a Incidentes

A arquitetura do SOC separa as atividades de monitoramento de segurança das atividades de investigação e resposta a incidentes por meio de máquinas virtuais dedicadas.

### Componentes da infraestrutura

| Componente | Responsabilidade |
|---|---|
| SOC-SERVER10 | Monitoramento e geração de alertas pelo Wazuh |
| DC-SOC-TOOLS01 | Plataforma de investigação DFIR-IRIS |
| DC-SOC-INTERNAL | Rede interna dedicada |
| Túnel SSH | Comunicação segura entre servidores |
| PKI privada | Autenticação HTTPS por certificados |
| Python | Integração e processamento automatizado |

### Arquitetura de integração

```mermaid
flowchart TD
    A[Agentes do Cyber Range] --> B[Wazuh Manager]
    C[Agentes do Homelab Pessoal] --> B
    B --> D[Filtro de Agentes Autorizados]
    D --> E{Agente autorizado?}
    E -->|Não| F[Bloquear encaminhamento]
    E -->|Sim| G[Integração Python]
    G --> H[Autenticação da API]
    H --> I[Túnel SSH e HTTPS]
    I --> J[DFIR-IRIS]
    J --> K[Analistas SOC]
```

A comunicação SSH, a validação HTTPS e a criação de alertas através da API foram comprovadas.

O fluxo automatizado completo apresentado no diagrama representa a arquitetura pretendida e permanece sujeito à auditoria operacional.

### Princípios arquiteturais

- Defesa em profundidade.
- Segmentação de rede.
- Menor privilégio.
- Política Fail-Closed.
- Separação de responsabilidades.
- Proteção de credenciais.
- Rastreabilidade das operações.
