# Relatório de Validação do DFIR-IRIS

## Data da validação

11 de dezembro de 2026.

## Resultados

| Teste | Resultado |
|---|---|
| Implantação dos contêineres | Aprovado |
| Verificação de saúde do Nginx | Aprovado |
| Acesso ao painel | Aprovado |
| Autenticação administrativa | Aprovado |
| Validação do certificado TLS | Aprovado |
| Comunicação pelo túnel SSH | Aprovado |
| Autenticação da API | Aprovado |
| Criação de alerta sintético | Aprovado |
| Associação ao cliente correto | Aprovado |
| Visualização do alerta | Aprovado |


## Evidência do alerta sintético

| Campo | Valor |
|---|---|
| ID | 1 |
| Título | Digital Crows - Integration Test |
| Origem | Wazuh |
| Referência | DC-TEST-001 |
| Severidade | Medium |
| Status | New |
| Cliente | Digital Crows - E-Commerce Cyber Range |

## Conclusão

O DFIR-IRIS recebeu e apresentou corretamente um alerta sintético encaminhado através da API.

O resultado comprova o funcionamento inicial da comunicação entre as plataformas.

A segurança e a confiabilidade do fluxo automatizado completo ainda dependem dos testes de aceitação operacional.
