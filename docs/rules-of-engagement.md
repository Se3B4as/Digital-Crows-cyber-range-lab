# Regras do laboratório

Somente ativos explicitamente autorizados, dados fictícios e ambiente isolado. Não testar sistemas externos. Interromper atividades diante de falhas de isolamento. Acesso de colaboradores depende de validação prévia.

## Escopo autorizado

| Ativo ou superfície | Ambiente | Endereço / Rota | Atividades permitidas |
|---|---|---|---|
| Aplicação OWASP Juice Shop (frontend) | Infraestrutura compartilhada (via NetBird e Traefik) | a definir | Testes web em simulação realista (OWASP WSTG) |
| API REST da aplicação | Infraestrutura compartilhada (via NetBird e Traefik) | a definir | Testes de API, autenticação, sessão e autorização |
| Rota do alvo no laboratório | Acesso privado autorizado (NetBird) | a definir | Reconhecimento e enumeração controlada após liberação formal |

## Fora de escopo

- Infraestrutura de administração (Portainer), SIEM (Wazuh 5.0.0), proxy reverso (Traefik), serviço de identidade (Keycloak) e conectividade VPN (NetBird), salvo autorização específica em planejamento separado.
- Host físico/VPS, contêineres de outros serviços e logs de segurança durante os exercícios do Red Team.
- Banco de dados direto fora das interfaces autorizadas da aplicação e ambiente futuro de homologação.
- Estações pessoais de colaboradores, contas particulares, serviços de terceiros (GitHub, mensageiros, infraestrutura externa) e dados de outros usuários ou serviços.
- Engenharia social contra integrantes fora de exercícios formalmente combinados.

## Regras de execução

- Não realizar testes ofensivos até confirmar isolamento, rota autorizada, observabilidade no SOC e critérios de interrupção.
- Executar testes apenas em janelas combinadas, utilizando exclusivamente dados fictícios e contas criadas para o exercício.
- Manter validação não destrutiva: evitar testes volumétricos de negação de serviço (DoS/DDoS), remoção ou corrupção de dados e alterações permanentes.
- Operar em modo de simulação realista, sem recorrer ao painel Score Board nativo do Juice Shop nem a atalhos de CTF.
- Registrar qualquer conta de teste ou artefato criado durante o exercício para remoção ou limpeza ao término do ciclo.

## Comunicação e registro

- Registrar todas as atividades de teste com horário em UTC, origem na rede privada do laboratório e alvo para correlação posterior com o SOC no Wazuh.
- Documentar falhas confirmadas em relatório sanitizado para apoiar correções por AppSec e Desenvolvimento.
- Comunicar imediatamente os responsáveis de infraestrutura e AppSec ao identificar qualquer risco à disponibilidade da aplicação ou suspeita de quebra de isolamento.
- Não coletar nem publicar dados de outros usuários ou serviços, IPs reais, tokens, credenciais, logs brutos ou segredos no repositório.

## Critérios de interrupção

Interromper os testes imediatamente diante de:

- Falha de isolamento de rede ou acessibilidade indevida fora da rede privada do laboratório.
- Indisponibilidade ou degradação inesperada da aplicação ou da infraestrutura compartilhada.
- Solicitação direta da equipe de infraestrutura ou do SOC.
