# Juice Shop — falha de autenticação

Estado: experimental, sem finding confirmado.  
Severidade inicial: baixa.

A primeira regra foi configurada para identificar respostas HTTP 401 associadas a requisições POST no endpoint de autenticação do Juice Shop, a partir dos eventos normalizados do Traefik.

## Critérios de seleção

```yaml
detection:
  selection:
    event.dataset: traefik
    service.name: 'juice-shop@docker'
    url.original: /rest/user/login
    http.request.method: POST
    http.response.status_code: 401
  condition: selection
```

Trecho didático da lógica experimental, não um export importável. O valor de `service.name` é o identificador utilizado nos testes sintéticos e deverá ser substituído pelo valor real observado no ambiente.

## Interpretação e limitações

Uma senha digitada incorretamente por um usuário legítimo pode gerar o mesmo evento. Não classificar um HTTP 401 isolado como brute force, credential stuffing ou conta comprometida.

## Critérios de aceite

- Encontrar um registro real do Juice Shop com campos normalizados.
- Ajustar os critérios ao serviço e caminho efetivamente observados.
- Confirmar um finding positivo com teste controlado.
- Verificar que tráfego benigno de outros serviços não gera findings.
- Avaliar repetição por janela de tempo somente após a validação inicial.
