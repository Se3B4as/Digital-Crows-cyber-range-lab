# Implantação e validação do Juice Shop

**Referência** · 17/12/2026

**Escopo** · Hospedagem do e-commerce do cyber range, segmentação e validação de acesso.

## Arquitetura

O OWASP Juice Shop roda em Docker na VPS do projeto. O Traefik encaminha o tráfego HTTP da entrada dedicada do NetBird para a aplicação pela rede Docker interna. O DNS privado anuncia o nome do laboratório ao grupo `laboratorio-clientes`. A política do NetBird controla quais peers podem alcançar essa entrada.

```mermaid
flowchart LR
    C["Peer de laboratorio-clientes"] -->|"HTTP 80 pela VPN"| V["Entrada NetBird da VPS"]
    V -->|"Encaminhamento local"| T["Traefik · entrada dedicada"]
    T -->|"HTTP 3000 na rede Docker"| J["OWASP Juice Shop"]
```

## Administração do laboratório

O Portainer tem um ambiente separado, `laboratory-agent`, ligado a um Docker rootless na mesma VPS. A equipe `laboratory` tem acesso à stack do laboratório com papel padrão. O Docker principal mantém a instância original. A cópia administrada pelo laboratório usa publicação em loopback e deve ser identificada separadamente ao comparar resultados de implantação com o acesso HTTP pela VPN.

A proteção `no-new-privileges` foi aplicada como padrão no daemon rootless. A verificação após Stop e Start da stack registrou `NoNewPrivs: 1` no processo principal. O redeploy pelo perfil padrão segue pendente.

## Evidências de validação

| Cenário | Resultado |
|---|---|
| Juice Shop via HTTP 80 pela VPN com peer autorizado | HTTP 200 |
| Juice Shop no IPv4 público via HTTP | HTTP 404 |
| Nome do laboratório com a VPN desligada | DNS privado indisponível na estação testada |
| Tentativa na porta 80 privada com conta de teste | Timeout. O registro do teste não contém evidência simultânea da associação do peer ao grupo |
| Perfil do laboratório tentando alcançar a porta 443 administrativa via VPN | Timeout. Os painéis também retornaram HTTP 404 no IPv4 público |
| Stop e Start da stack no Portainer com perfil padrão | Validados na stack do ambiente rootless. A aplicação respondeu HTTP 200 após o início |

## Pendências

- Repetir o teste de bloqueio da porta 80 registrando no mesmo momento a conexão à VPN e a associação do peer ao grupo.
- Validar o redeploy da stack no Portainer com perfil padrão e revisar a manutenção da porta 3000 legada.
- Validar e documentar o fluxo de integração do Juice Shop com o SOC conforme o plano do cyber range.
