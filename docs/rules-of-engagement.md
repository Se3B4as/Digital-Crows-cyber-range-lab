# Regras do laboratório

Somente ativos explicitamente autorizados, dados fictícios e ambiente isolado. Não testar sistemas externos. Interromper atividades diante de falhas de isolamento. Acesso de colaboradores depende de validação prévia.

## Escopo autorizado

| Ativo ou superfície | Ambiente | Endereço / Porta | Atividades permitidas |
|---|---|---|---|
| Aplicação OWASP Juice Shop (frontend) | VM de e-commerce | a definir | Testes web em simulação realista (OWASP WSTG) |
| API REST da aplicação | VM de e-commerce | a definir | Testes de API, autenticação, sessão e autorização |
| Superfície da aplicação no laboratório | VM de e-commerce via rede privada | a definir | Reconhecimento e enumeração controlada após liberação formal |

## Fora de escopo

- Servidor do SIEM (Wazuh) e logs de segurança durante os exercícios do Red Team.
- Administração da VM, painel do hipervisor, sistema do host físico e rede doméstica.
- Banco de dados direto fora das interfaces autorizadas da aplicação e ambiente futuro de homologação.
- Estações pessoais de colaboradores, contas particulares e serviços de terceiros (GitHub, mensageiros, infraestrutura externa).
- Engenharia social contra integrantes fora de exercícios formalmente combinados.

## Regras de execução

- Executar testes apenas em janelas combinadas e depois que o isolamento de rede e os acessos forem validados pela equipe de infraestrutura.
- Utilizar exclusivamente dados fictícios e contas criadas para o exercício.
- Manter validação não destrutiva: evitar testes volumétricos de negação de serviço (DoS/DDoS), remoção ou corrupção de dados e alterações permanentes.
- Operar em modo de simulação realista, sem recorrer ao painel Score Board nativo do Juice Shop nem a atalhos de CTF.
- Registrar qualquer conta de teste ou artefato criado durante o exercício para remoção ou limpeza ao término do ciclo.

## Comunicação e registro

- Registrar todas as atividades de teste com horário em UTC, origem na rede do laboratório e alvo para correlação posterior com o SOC no Wazuh.
- Documentar falhas confirmadas em relatório sanitizado para apoiar correções por AppSec e Desenvolvimento.
- Comunicar imediatamente os responsáveis de infraestrutura e AppSec ao identificar qualquer risco à disponibilidade da VM ou suspeita de quebra de isolamento.
- Nunca publicar IPs pessoais, tokens, credenciais, logs brutos ou dados sensíveis no repositório.

## Critérios de interrupção

Interromper os testes imediatamente diante de:

- Falha de isolamento de rede ou acessibilidade indevida fora da rede privada do laboratório.
- Indisponibilidade ou degradação inesperada da VM ou do computador hospedeiro.
- Solicitação direta da equipe de infraestrutura ou do SOC.
