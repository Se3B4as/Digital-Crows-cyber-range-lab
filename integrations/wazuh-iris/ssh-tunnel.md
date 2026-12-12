# Túnel SSH Automatizado

## Objetivo

Fornecer comunicação persistente e restrita entre Wazuh e DFIR-IRIS sem publicar diretamente a aplicação de resposta a incidentes.

## Configuração

| Parâmetro | Valor |
|---|---|
| Servidor de origem | SOC-SERVER10 |
| Servidor de destino | DC-SOC-TOOLS01 |
| Endpoint local | 127.0.0.1:9443 |
| Endpoint remoto | 127.0.0.1:443 |
| Autenticação | ED25519 |
| Gerenciador | systemd |
| Serviço | dc-iris-tunnel.service |

## Controles de segurança

- Contas Linux exclusivas para serviços.
- Encaminhamento SSH restrito.
- Verificação da identidade do servidor.
- Permissões restritivas da chave privada.
- Bloqueio de sessões interativas.
- Encaminhamento vinculado à interface loopback.
- Rede interna dedicada.

## Gerenciamento do serviço

Verificar o estado:

```bash
systemctl status dc-iris-tunnel --no-pager
```

Verificar a inicialização automática:

```bash
systemctl is-enabled dc-iris-tunnel
```

Consultar os registros:

```bash
sudo journalctl -u dc-iris-tunnel -n 30
```

## Recuperação automática

O responsável pela infraestrutura confirmou a recuperação do túnel após uma falha controlada do processo.

Também foi confirmada a inicialização automática após a reinicialização do servidor Wazuh.

## Riscos residuais

A chave utilizada pela automatização não possui passphrase, permitindo a inicialização sem intervenção humana.

Sua proteção depende das permissões do sistema operacional, das restrições SSH e da segurança do servidor.

A recuperação após interrupções reais de rede e reinicializações simultâneas dos servidores deverá ser validada adicionalmente.
