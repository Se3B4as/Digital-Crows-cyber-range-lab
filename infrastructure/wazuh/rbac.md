# RBAC

Policy `ecommerce-agents-read`: ação `agent:read`, recurso `agent:group`, identificador `ecommerce-cyber-range`, efeito allow. Role `soc-analyst-ecommerce` criada com essa policy. Nenhuma conta mapeada.

Indexer: padrão `wazuh-alerts-4.x-*`; campos `agent.id` e `agent.name` observados. DLS por ID real é candidato, sujeito a validação de mapeamento e permissões efetivas. Tenant e testes positivos/negativos pendentes.
