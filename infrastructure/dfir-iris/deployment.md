# Implantação do DFIR-IRIS

## Ambiente

O DFIR-IRIS v2.4.29 foi implantado na máquina virtual DC-SOC-TOOLS01 utilizando Docker Compose.

Diretório de instalação:

```text
/opt/digital-crows/iris-web
```

## Arquitetura dos contêineres

| Serviço | Responsabilidade |
|---|---|
| App | Aplicação principal |
| Database | Armazenamento persistente PostgreSQL |
| Nginx | Proxy reverso HTTPS |
| RabbitMQ | Comunicação por mensagens |
| Worker | Processamento em segundo plano |

## Gerenciamento da implantação

Verificar os contêineres:

```bash
sudo docker compose ps -a
```

Verificar o consumo de recursos:

```bash
sudo docker stats --no-stream
```

Consultar os registros recentes da aplicação:

```bash
sudo docker compose logs --tail 50 app
```

Os comandos do Docker Compose deverão ser executados dentro do diretório de implantação.

## Exposição de rede

O serviço HTTPS do Nginx permanece publicado exclusivamente na interface loopback.

O acesso administrativo e a integração com o Wazuh utilizam túneis SSH separados.

## Requisitos operacionais

- Proteger os arquivos de configuração.
- Verificar regularmente a saúde dos contêineres.
- Manter backups protegidos.
- Acompanhar atualizações de segurança.
- Validar os serviços após alterações na infraestrutura.

A versão documentada corresponde à versão testada no laboratório, não necessariamente à versão mais recente disponível.

- https://github.com/dfir-iris/iris-web
- https://docs.dfir-iris.org/
- https://docs.docker.com/
- https://documentation.ubuntu.com/server/
