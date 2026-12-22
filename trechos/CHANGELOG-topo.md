## 2026-12-21 — Infraestrutura compartilhada e integração Traefik-Wazuh

### Alterado

- O SIEM de referência do projeto passou a ser o Wazuh da infraestrutura compartilhada.
- Docker/Portainer, Traefik, NetBird e Keycloak passaram a compor a documentação da arquitetura atual.
- A implantação pessoal Wazuh–DFIR-IRIS permanece documentada como prova de conceito histórica.

### Adicionado e corrigido

- Coleta centralizada dos access logs JSON do Traefik pelo agente Wazuh do host.
- Integração e decoder personalizados para eventos de atividade de rede.
- Tratamento do JSON encapsulado pelo Docker e da quebra de linha final.
- Detector e regra experimental de falha de autenticação no Juice Shop.

### Validado

- Normalização com dados sintéticos.
- Indexação de eventos reais de outros serviços do proxy com campos HTTP normalizados.

### Pendente

- Integrar e validar os eventos reais do Juice Shop.
- Confirmar findings, ajustar filtros, validar isolamento e reavaliar a integração com DFIR-IRIS.

