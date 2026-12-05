# DFIR-IRIS — Deployment

## 1. Objetivo

Documentar a implantação do DFIR-IRIS como plataforma de gerenciamento de incidentes de segurança do Blue Team do Digital Crows.

## 2. Infraestrutura

| Componente | Especificação |
|---|---|
| Hostname | DC-SOC-TOOLS01 |
| Sistema operacional | Ubuntu Server 24.04.5 LTS |
| Hypervisor | Oracle VirtualBox |
| Armazenamento provisionado | 60 GB |
| Rede | NAT |
| Aplicação | DFIR-IRIS v2.4.29 |
| Plataforma | Docker Compose |

## 3. Arquitetura da aplicação

A aplicação foi implantada utilizando cinco containers:

| Serviço | Responsabilidade |
|---|---|
| App | Interface web e processamento da aplicação |
| DB | Persistência dos dados no PostgreSQL |
| Nginx | Proxy reverso e terminação TLS |
| RabbitMQ | Gerenciamento de filas |
| Worker | Processamento de tarefas assíncronas |

O DFIR-IRIS está hospedado em uma máquina virtual separada do servidor Wazuh, permitindo a divisão das responsabilidades entre monitoramento e resposta a incidentes.

## 4. Preparação do ambiente

Foram realizadas as seguintes atividades:

- Instalação do Ubuntu Server.
- Configuração inicial da rede.
- Configuração do firewall UFW.
- Instalação do Docker Engine.
- Instalação do Docker Compose.
- Configuração da rotação de logs.
- Habilitação do live-restore.
- Criação de snapshots intermediários.

## 5. Implantação

O código-fonte foi obtido do repositório oficial:

https://github.com/dfir-iris/iris-web

Foi selecionada a versão v2.4.29.

O arquivo de ambiente foi criado a partir do modelo disponibilizado pelo projeto.

As credenciais do banco de dados e os segredos internos da aplicação foram substituídos por valores exclusivos do laboratório.

Os serviços foram implantados utilizando Docker Compose.

## 6. Persistência

Os dados da aplicação são armazenados em volumes persistentes do Docker.

A remoção desses volumes não deve ser realizada durante procedimentos comuns de manutenção ou troubleshooting.

## 7. Acesso administrativo

O acesso administrativo foi implementado por meio de um túnel SSH autenticado por chave Ed25519.

A interface HTTPS permanece restrita à interface loopback da VM.

Não foi configurada exposição pública da aplicação.

## 8. Validação

Foram verificadas:

- Inicialização dos cinco containers.
- Disponibilidade do Nginx.
- Comunicação HTTPS.
- Autenticação administrativa.
- Carregamento do dashboard.

## 9. Resultado

Status: operacional.

Data da validação: 04/12/2026.

A configuração dos usuários do Blue Team e a integração com o Wazuh serão realizadas em etapas posteriores.

## 10. Referências

- https://github.com/dfir-iris/iris-web
- https://docs.dfir-iris.org/
- https://docs.docker.com/
- https://documentation.ubuntu.com/server/
