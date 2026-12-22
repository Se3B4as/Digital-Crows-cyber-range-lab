# Decoder de access logs — trecho público

O trecho abaixo preserva a lógica de normalização efetivamente testada em 21/12/2026. Não é um export completo ou um arquivo de importação direto; IDs e metadados específicos da implantação foram omitidos. Ajustar ao editor e ao esquema da versão em uso.

```yaml
name: decoder/traefik-access/0
enabled: true
check:
  - event.original: contains("ClientHost")
  - event.original: contains("RequestMethod")
  - event.original: contains("DownstreamStatus")
  - event.original: contains("RouterName")
normalize:
  - map:
      - _docker: parse_json($event.original)
  - map:
      - _raw_traefik: $_docker.log
  - map:
      - _raw_traefik: trim_end()
  - map:
      - _traefik: parse_json($_raw_traefik)
  - map:
      - event.kind: event
      - event.category: web
      - event.dataset: traefik
      - source.ip: $_traefik.ClientHost
      - source.port: to_int($_traefik.ClientPort)
      - http.request.method: $_traefik.RequestMethod
      - http.response.status_code: $_traefik.DownstreamStatus
      - url.original: $_traefik.RequestPath
      - url.domain: $_traefik.RequestHost
      - url.scheme: $_traefik.RequestScheme
      - service.name: $_traefik.ServiceName
      - network.protocol: http
```

O primeiro parse interpreta o objeto externo do Docker. O segundo interpreta o conteúdo interno do campo log, depois da remoção do caractere final de quebra de linha.
