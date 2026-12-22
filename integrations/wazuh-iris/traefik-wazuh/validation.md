# Validação da coleta e normalização

Data: 21/12/2026.

| Verificação | Resultado |
| --- | --- |
| Eventos de sistema enviados pelo agente do host | Confirmado |
| Coleta de access logs do Traefik encapsulados pelo Docker | Confirmado |
| Normalização de campos usando log sintético | Confirmado |
| Normalização no espaço Custom e indexação de eventos reais | Confirmado (serviços existentes no proxy) |
| Configuração e ativação do detector | Confirmado |
| Regra de autenticação do Juice Shop implantada | Experimental |
| Evento real do Juice Shop | Pendente |
| Finding gerado pela regra | Pendente |
| Encaminhamento ao DFIR-IRIS do ambiente atual | Pendente |

## Exemplo sintético de normalização

Exemplo didático que não representa um evento real, com endereço reservado para documentação e domínio fictício.

```json
{
  "event": {"dataset": "traefik"},
  "source": {"ip": "192.0.2.100", "port": 54321},
  "http": {
    "request": {"method": "POST"},
    "response": {"status_code": 401}
  },
  "url": {"original": "/rest/user/login", "domain": "juice-shop.example.com", "scheme": "https"},
  "service": {"name": "juice-shop@docker"}
}
```

## Evidência observada em eventos reais

Após a correção do decoder, uma consulta retornou 29 documentos com campos HTTP normalizados no data stream `wazuh-events-v5-network-activity`. As amostras apresentaram método e status HTTP, origem, domínio, caminho, serviço e espaço Custom. Os registros eram de outros serviços do proxy, não do alvo. O número é um retrato da consulta naquele momento, não uma métrica de cobertura ou volume total.

Não são reproduzidos os documentos brutos para preservar endereços, identificadores e tráfego da infraestrutura compartilhada.

## Próxima validação

Realizar uma navegação autorizada no Juice Shop e localizar o evento correspondente. Confirmar o identificador real do serviço antes de testar uma falha de login de laboratório. Verificar separadamente o evento normalizado e o finding do detector; um evento por si só não comprova a detecção.
