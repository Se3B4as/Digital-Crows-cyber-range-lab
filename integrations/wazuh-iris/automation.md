# Automatização da Integração

## Visão geral

A automatização foi projetada para reduzir o processamento manual de alertas, preservando os limites de autorização e isolamento do ambiente.

## Componentes

| Componente | Responsabilidade |
|---|---|
| Python | Processamento e comunicação com a API |
| systemd | Gerenciamento do serviço |
| LoadCredential | Entrega protegida de credenciais |
| Lista de agentes | Autorização de alertas |
| Diretório de estado | Persistência do processamento |
| Túnel SSH | Comunicação segura |
| TLS | Validação da identidade do servidor |

## Conta de serviço

Foi criada uma conta Linux exclusiva e não interativa para os processos de integração Python.

O processo de integração não deverá depender de privilégios administrativos.

## Organização dos arquivos

```text
/opt/digital-crows/
    iris-integration.py
    root-ca.pem
    test-alert.json

/etc/digital-crows/
    iris-api.key
    allowed-agents.json

/var/lib/dc-iris-integration/
    Estado da integração
```

## Requisitos operacionais

- Autorização baseada em Fail-Closed.
- Permissões restritas.
- Limites de tempo para requisições.
- Tratamento de falhas.
- Prevenção de duplicidades.
- Registros operacionais sem informações sensíveis.
- Recuperação após interrupções.
- Persistência do estado de processamento.

## Estado da implementação

A autenticação automatizada utilizando Python foi confirmada pelo responsável pela infraestrutura.

A automatização definitiva também foi informada como concluída.

Entretanto, o código final e a configuração definitiva do serviço ainda não foram submetidos à revisão técnica.

A aceitação operacional depende dos testes de filtragem, isolamento, recuperação e prevenção de duplicidades.
