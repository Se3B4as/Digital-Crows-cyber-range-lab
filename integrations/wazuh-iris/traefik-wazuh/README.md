# Integração Traefik — Wazuh

Data: 21/12/2026  
Estado: coleta e normalização confirmadas; detecção do Juice Shop pendente.

## Objetivo

Transformar os access logs HTTP do proxy em eventos estruturados no Wazuh compartilhado para subsidiar a engenharia de detecção do Cyber Range.

## Implementação

1. Verificamos que o Traefik gerava access logs em JSON e que eram registrados pelo Docker.
2. Identificamos o caminho de log do contêiner e configuramos sua coleta no agente Wazuh do host por meio da configuração centralizada.
3. Criamos uma integração de atividade de rede e um decoder personalizado.
4. Testamos a transformação com registros sintéticos.
5. Identificamos que, nos registros reais, o JSON do Traefik estava encapsulado no campo `log` do JSON do Docker e terminava com uma quebra de linha.
6. Corrigimos o decoder com duas conversões JSON e remoção do caractere final de quebra de linha.
7. Validamos o decoder no espaço Custom e confirmamos a presença de eventos reais normalizados no Indexer.
8. Configuramos um detector e a primeira regra experimental para falha de autenticação do Juice Shop.

## Normalização

| Origem no log do Traefik | Campo normalizado |
| --- | --- |
| ClientHost | source.ip |
| ClientPort | source.port |
| RequestMethod | http.request.method |
| DownstreamStatus | http.response.status_code |
| RequestPath | url.original |
| RequestHost | url.domain |
| RequestScheme | url.scheme |
| ServiceName | service.name |

O decoder preserva a semântica de acesso HTTP. Os logs não contêm necessariamente o corpo da requisição ou detalhes da lógica da aplicação; o status HTTP e a URL, isoladamente, não provam uma exploração.

Veja [o trecho público do decoder](decoder-example.md) e [a validação](validation.md).

## Evidências

Capturas previamente recortadas, verificadas para publicação: a primeira mostra o decoder em Test durante seu desenvolvimento; a segunda representa a regra ainda experimental. Elas registram configuração, não detecção de ataques reais.

![Decoder cadastrado em Test](../../evidence/sanitized/traefik-wazuh/01-decoder-test.webp)

![Regra de autenticação experimental em YAML](../../evidence/sanitized/traefik-wazuh/02-experimental-rule.webp)

A figura abaixo é uma ilustração editada a partir da captura do detector ativo, com frequência e timestamps ocultos. Foi reconstruída visualmente, não é uma captura forense original e não comprova findings.

![Ilustração sanitizada da configuração do detector](../../evidence/sanitized/traefik-wazuh/03-detector-illustration.png)

## Limitações e próximos passos

- O caminho de log específico do contêiner é frágil após recriações; avaliar coleta persistente e dedicada.
- O proxy recebe tráfego de outros serviços. Limitar alertas, acesso dos analistas e quaisquer encaminhamentos ao alvo autorizado.
- Identificar o serviço real do Juice Shop e confirmar eventos do seu tráfego.
- Validar a regra com uma falha controlada de login e confirmar o finding.
- Definir uma correlação temporal para distinguir falhas isoladas de padrões repetidos.
- Revisar a integração com DFIR-IRIS antes de encaminhar alertas.
