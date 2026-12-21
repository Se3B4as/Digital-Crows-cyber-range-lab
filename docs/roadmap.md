# Roadmap do SOC

## Fase histórica — Home Lab (até 11/12/2026)

- [x] Implantar Wazuh e DFIR-IRIS em laboratório pessoal.
- [x] Configurar rede dedicada, controles de acesso, TLS e túnel SSH.
- [x] Validar conectividade e autenticação da API.
- [x] Criar e visualizar alerta sintético.
- [ ] Auditar o fluxo automatizado, filtragem e deduplicação.

Essa fase permanece como registro de aprendizado, não como comprovação da integração atual.

## Fase atual — Infraestrutura compartilhada (21/12/2026)

- [x] Acessar os serviços autorizados.
- [x] Confirmar coleta dos eventos do host.
- [x] Coletar access logs do Traefik.
- [x] Criar decoder compatível com JSON encapsulado pelo Docker.
- [x] Validar normalização em teste e em eventos reais.
- [x] Configurar detector e regra experimental de falha de autenticação.

## Próxima fase — Juice Shop

- [ ] Confirmar rota autorizada, nome real do serviço e disponibilidade do alvo.
- [ ] Gerar requisições benignas e encontrar seus eventos normalizados.
- [ ] Realizar teste controlado de autenticação inválida com conta de laboratório.
- [ ] Confirmar finding associado à regra.
- [ ] Testar casos negativos, falsos positivos e latência.
- [ ] Definir correlação temporal para tentativas repetidas de autenticação.
- [ ] Validar isolamento e acesso por função antes de exercícios ofensivos.

## Fase seguinte — Resposta e expansão

- [ ] Definir estratégia de integração do SIEM compartilhado com DFIR-IRIS.
- [ ] Testar encaminhamento autorizado, fail-closed, deduplicação e trilha de auditoria.
- [ ] Desenvolver playbooks de triagem, contenção e recuperação.
- [ ] Avaliar IDS/Suricata, WAF, Zabbix e Grafana com a infraestrutura.
- [ ] Implementar métricas de cobertura, qualidade da detecção e tempo de resposta.
