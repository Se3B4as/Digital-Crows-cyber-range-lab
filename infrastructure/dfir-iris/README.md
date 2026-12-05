
# DFIR-IRIS — Digital Crows Cyber Range

## 1. Objetivo

Implementar uma plataforma centralizada de gestão, investigação e resposta a incidentes de segurança para o Blue Team do projeto E-Commerce Cyber Range.

O DFIR-IRIS será utilizado para gerenciamento de casos, organização de evidências, atribuição de tarefas, registro de atividades e acompanhamento de incidentes identificados pelo SOC.

## 2. Informações da infraestrutura

| Componente | Especificação |
|---|---|
| Hostname | DC-SOC-TOOLS01 |
| Sistema operacional | Ubuntu Server 24.04.5 LTS |
| Virtualização | Oracle VirtualBox |
| Plataforma | Docker e Docker Compose |
| Aplicação | DFIR-IRIS v2.4.29 |
| Banco de dados | PostgreSQL |
| Proxy reverso | Nginx |
| Mensageria | RabbitMQ |
| Rede | NAT |
| Acesso administrativo | Túnel SSH |
| Data da validação operacional | 04/12/2026 |

## 3. Arquitetura

O DFIR-IRIS foi implementado em uma máquina virtual dedicada às ferramentas auxiliares do SOC, mantendo a separação em relação ao servidor Wazuh.

A aplicação utiliza cinco containers:

- IRIS App
- PostgreSQL
- Nginx
- RabbitMQ
- IRIS Worker

O acesso HTTPS permanece restrito à interface loopback da máquina virtual, sendo disponibilizado à estação administrativa por meio de um túnel SSH autenticado.

## 4. Medidas de segurança implementadas

### Sistema operacional

- Utilização do Ubuntu Server LTS.
- Firewall UFW com política restritiva.
- Atualizações automáticas de segurança.
- Separação da infraestrutura auxiliar do SOC.

### Docker

- Limitação do tamanho dos arquivos de log.
- Rotação de logs.
- Configuração de live-restore.
- Restrição da publicação da porta HTTPS.
- Proteção das variáveis de ambiente.
- Montagem dos certificados em modo somente leitura.

### OpenSSH

- Autenticação por chave Ed25519.
- Desativação da autenticação por senha.
- Bloqueio do login direto como root.
- Restrição do encaminhamento TCP.
- Restrição do destino do túnel SSH.
- Redirecionamento NAT limitado à interface loopback do Windows.

### PKI e TLS

Foi implementada uma infraestrutura de certificados exclusiva para o Digital Crows, substituindo os certificados de desenvolvimento distribuídos com a aplicação.

- Root CA própria.
- Chave RSA de 4096 bits para a autoridade certificadora.
- Proteção da chave da CA por senha.
- Chave RSA de 3072 bits para o servidor HTTPS.
- Certificado HTTPS com validade de 365 dias.
- Assinatura SHA-256.
- SAN compatível com localhost e 127.0.0.1.
- Armazenamento das chaves privadas fora do repositório Git.
- Validação da integridade do certificado público.
- Configuração da confiança no Windows.

## 5. Troubleshooting

Durante a implementação, foram identificados e tratados os seguintes problemas:

| Problema | Solução |
|---|---|
| Falha inicial na conexão SSH | Revisão do redirecionamento NAT |
| Certificados de desenvolvimento versionados | Implementação de PKI exclusiva |
| Nginx em ciclo de reinicialização | Correção das permissões da chave TLS |
| Permission denied na chave privada | Atribuição do GID 33 e permissão 640 |
| Falha de acesso à porta local | Restabelecimento do túnel SSH |
| Rejeição da senha administrativa | Recuperação controlada da credencial |
| HTTP 500 — Invalid salt | Geração e validação do hash pelo Flask-Bcrypt |
| Erros na transferência manual do hash | Atualização parametrizada pelo Python e PostgreSQL |

A recuperação administrativa foi concluída sem reinstalação da aplicação ou exclusão dos volumes persistentes.

## 6. Validação operacional

Foram realizadas verificações de:

- Funcionamento dos cinco containers.
- Estado healthy do Nginx.
- Validade da configuração do Nginx.
- Cadeia de confiança TLS.
- Integridade do certificado público.
- Conectividade por túnel SSH.
- Autenticação administrativa.
- Carregamento do dashboard do DFIR-IRIS.

## 7. Estado atual

**DFIR-IRIS operacional e com acesso administrativo validado.**

A revisão final de segurança, a configuração dos usuários do Blue Team e a integração com o Wazuh permanecem pendentes.

## 8. Próximas etapas

- Revisão final de segurança.
- Snapshot da infraestrutura operacional.
- Configuração dos clientes e casos do Cyber Range.
- Implementação de RBAC.
- Integração controlada com o Wazuh.
- Desenvolvimento de playbooks.
- Testes de resposta a incidentes.
- Validação do isolamento dos dados do projeto.

## 9. Segurança da documentação

Nenhuma senha, chave privada, token, hash de autenticação ou arquivo de configuração contendo credenciais deve ser publicado neste repositório.

As evidências disponibilizadas devem ser previamente sanitizadas.

---

Digital Crows — E-Commerce Cyber Range

Blue Team | Security Operations | Incident Response
