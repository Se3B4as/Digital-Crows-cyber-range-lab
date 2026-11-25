# Arquitetura

```mermaid
flowchart TD
 TEAM[Equipe] -. Acesso futuro .-> APP[Juice Shop em VM dedicada]
 AGENT[Wazuh Agent planejado] -. Integração pendente .-> M[Wazuh Manager]
 M --> I[Indexer]
 I --> D[Dashboard]
 TEAM -. Permissões pendentes .-> D
```

O e-commerce e o SIEM ficam em computadores distintos. Nenhuma integração remota foi validada.
