# Filtragem de Alertas e Isolamento de Dados

## Objetivo

Impedir que informações do homelab pessoal sejam encaminhadas à plataforma de resposta a incidentes do Digital Crows.

## Política de autorização

A arquitetura utiliza uma lista explícita de agentes autorizados.

| Origem do alerta | Política |
|---|---|
| Agente autorizado do Cyber Range | Elegível após validação |
| Agente do homelab pessoal | Bloqueado |
| Agente de infraestrutura não autorizado | Bloqueado |
| Agente desconhecido | Bloqueado |
| Alerta sem identificação de agente | Bloqueado |

## Política Fail-Closed

A configuração inicial da lista de autorização é vazia:

```json
[]
```

Uma lista vazia deverá bloquear todos os alertas reais.

Uma configuração ausente, inválida ou inacessível também deverá impedir o encaminhamento.

## Fluxo de processamento

```mermaid
flowchart TD
    A[Alerta recebido] --> B[Validar configuração]
    B -->|Inválida| C[Bloquear encaminhamento]
    B -->|Válida| D[Verificar autorização do agente]
    D -->|Não autorizado| C
    D -->|Autorizado| E[Validar e minimizar os dados]
    E --> F[Verificar duplicidade]
    F --> G[Elegível para envio]
```

## Critérios de aceitação

- Alertas pessoais não são transmitidos.
- Agentes desconhecidos são bloqueados.
- Configurações inválidas impedem o envio.
- Listas vazias impedem o envio.
- Dados sintéticos autorizados seguem o fluxo esperado.
- A associação dos alertas permanece restrita ao cliente Digital Crows.

## Estado da validação

O arquivo inicial da lista de autorização foi criado.

Nenhum agente do E-Commerce estava cadastrado no grupo do projeto durante a inspeção.

A aplicação efetiva dessas regras pela automação definitiva deverá ser comprovada por testes.
