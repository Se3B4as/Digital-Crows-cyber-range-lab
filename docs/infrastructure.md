## Infraestrutura do Security Operations Center

### Servidor Wazuh

| Parâmetro | Configuração |
|---|---|
| Hostname | SOC-SERVER10 |
| Sistema operacional | Ubuntu Server |
| Memória RAM | 8 GB |
| Processadores virtuais | 4 vCPUs |
| Função | Monitoramento de segurança |
| Endereço interno | 192.168.150.10 |

### Servidor de ferramentas SOC

| Parâmetro | Configuração |
|---|---|
| Hostname | DC-SOC-TOOLS01 |
| Sistema operacional | Ubuntu Server 24.04 LTS |
| Armazenamento | 60 GB |
| Implantação | Docker Compose |
| Aplicação principal | DFIR-IRIS v2.4.29 |
| Endereço interno | 192.168.150.20 |

### Rede interna

| Parâmetro | Configuração |
|---|---|
| Nome | DC-SOC-INTERNAL |
| Sub-rede | 192.168.150.0/24 |
| Virtualização | VirtualBox Internal Network |
| Gateway dedicado | Não configurado |
| Exposição pública | Não prevista |

### Serviços do DFIR-IRIS

- Aplicação principal.
- Banco de dados PostgreSQL.
- Proxy reverso Nginx.
- Serviço de mensagens RabbitMQ.
- Worker de processamento em segundo plano.

### Comunicação entre servidores

O servidor Wazuh utiliza um túnel SSH gerenciado pelo systemd para acessar o serviço HTTPS do DFIR-IRIS.

A aplicação permanece vinculada à interface loopback, evitando sua publicação direta na rede interna.

### Limitações identificadas

Foram observados travamentos de máquinas virtuais e eventos de CPU soft lockup.

A causa raiz permanece em investigação.

A implantação de ferramentas de monitoramento de infraestrutura está prevista para uma etapa futura.
