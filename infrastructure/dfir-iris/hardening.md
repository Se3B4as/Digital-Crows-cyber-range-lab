# DFIR-IRIS — Security Hardening

## 1. Objetivo

Reduzir a superfície de exposição da infraestrutura DC-SOC-TOOLS01 e proteger os serviços utilizados para investigação e resposta a incidentes.

## 2. Sistema operacional

Medidas implementadas ou confirmadas durante a implantação:

- Utilização do Ubuntu Server LTS.
- Firewall UFW ativo.
- Política padrão de bloqueio de conexões de entrada.
- Permissão padrão para conexões de saída.
- Bloqueio padrão de tráfego roteado.
- Serviço de atualizações automáticas ativo.
- Separação da infraestrutura auxiliar do servidor Wazuh.

## 3. Hardening do Docker

O Docker foi configurado com:

| Parâmetro | Valor |
|---|---|
| Log driver | json-file |
| Tamanho máximo por arquivo de log | 10 MB |
| Quantidade máxima de arquivos | 3 |
| Live restore | Habilitado |

Essas configurações auxiliam no controle do consumo de armazenamento e na continuidade operacional dos containers.

## 4. Proteção das configurações

O arquivo de ambiente da aplicação recebeu permissões restritivas.

Foram substituídos os valores iniciais relacionados a:

- Credenciais do PostgreSQL.
- Chave secreta da aplicação.
- Salt de segurança da aplicação.

Os valores utilizados não fazem parte desta documentação.

## 5. Hardening do OpenSSH

| Controle | Configuração |
|---|---|
| Autenticação por chave pública | Habilitada |
| Autenticação por senha | Desabilitada |
| Login direto como root | Desabilitado |
| Autenticação interativa | Desabilitada |
| Encaminhamento X11 | Desabilitado |
| Agent forwarding | Desabilitado |
| TCP forwarding | Somente local |
| Tentativas de autenticação | Limitadas |
| GatewayPorts | Desabilitado |

O encaminhamento TCP foi limitado ao destino necessário para o acesso HTTPS do DFIR-IRIS.

A autenticação administrativa utiliza uma chave Ed25519 protegida por passphrase.

## 6. Segurança de rede

A infraestrutura utiliza:

- Rede NAT no VirtualBox.
- Redirecionamento SSH restrito ao localhost da estação administrativa.
- Regra específica de entrada no firewall.
- Interface HTTPS vinculada ao loopback da VM.
- Túnel SSH para acesso à aplicação.

Não existe redirecionamento público de portas no roteador previsto nesta implementação.

## 7. Proteção TLS

Os certificados de desenvolvimento foram substituídos por certificados exclusivos do laboratório.

As chaves privadas foram armazenadas fora do repositório Git.

O diretório de certificados do Nginx é montado em modo somente leitura.

A chave TLS utilizada pelo Nginx possui permissões específicas para permitir sua leitura pelo grupo do serviço.

## 8. Controle de acesso

A conta administrativa inicial passou por recuperação controlada de senha.

A autenticação foi validada utilizando o mecanismo Flask-Bcrypt da aplicação.

O acesso administrativo não deverá ser compartilhado entre os integrantes da equipe.

Contas individuais e permissões específicas serão implementadas na etapa de RBAC.

## 9. Princípios adotados

- Menor privilégio.
- Defesa em profundidade.
- Redução da superfície de exposição.
- Separação de responsabilidades.
- Proteção de credenciais.
- Rastreabilidade.
- Recuperação controlada.

## 10. Controles pendentes

- Revisão das permissões efetivas dos containers.
- Revisão de vulnerabilidades das imagens.
- Validação completa das regras do firewall.
- Implementação de RBAC.
- Política de backup e recuperação.
- Política de renovação de certificados.
- Revisão dos logs de autenticação.
- Validação do isolamento dos dados do projeto.

## 11. Status

Hardening inicial implementado.

A auditoria final de segurança permanece pendente.

Data: 04/12/2026.
