# Integração da API do DFIR-IRIS

## Autenticação

A integração utiliza autenticação Bearer Token através de uma conta de serviço exclusiva do DFIR-IRIS.

A conta foi utilizada com sucesso para criar um alerta associado ao cliente Digital Crows.

Não deverão ser concedidos privilégios administrativos desnecessários.

## Endpoints validados

| Método | Endpoint | Finalidade |
|---|---|---|
| GET | /api/ping | Validar autenticação |
| POST | /alerts/add | Criar alertas |

## Resultado da autenticação

```json
{
  "status": "success",
  "message": "pong",
  "data": []
}
```

A requisição retornou HTTP 200, comprovando o funcionamento da autenticação.

## Alerta sintético utilizado

```json
{
  "alert_title": "Digital Crows - Integration Test",
  "alert_description": "Synthetic integration test",
  "alert_source": "Wazuh",
  "alert_source_ref": "DC-TEST-001",
  "alert_customer_id": 2,
  "alert_severity_id": 1,
  "alert_status_id": 2,
  "alert_tags": "synthetic,wazuh,test"
}
```

## Identificadores observados

- Cliente ID 2: Digital Crows.
- Severidade ID 1: Medium.
- Status ID 2: New.

Esses identificadores correspondem à instalação utilizada no laboratório e não deverão ser considerados universais.

## Requisitos de integração

- Validar certificados TLS.
- Proteger credenciais de autenticação.
- Definir limites de tempo para requisições.
- Tratar erros retornados pela API.
- Prevenir alertas duplicados.
- Encaminhar somente alertas autorizados.

A implementação definitiva do encaminhamento permanece sujeita à revisão operacional.
