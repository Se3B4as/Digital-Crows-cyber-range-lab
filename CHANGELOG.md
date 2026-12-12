## 2026-12-11 — Integração SOC e Automação de Segurança

### Adicionado

- Rede interna dedicada à comunicação entre Wazuh e DFIR-IRIS.
- Contas de serviço SSH com permissões restritas.
- Túnel SSH automatizado utilizando systemd.
- Autoridade certificadora privada.
- Comunicação HTTPS com validação de certificados.
- Conta exclusiva para integração com a API do DFIR-IRIS.
- Armazenamento protegido de credenciais.
- Script Python para autenticação automatizada.
- Conta de serviço Linux exclusiva para integração.
- Configuração inicial da lista de agentes autorizados.
- Envio de alerta sintético através da API.

### Corrigido

- Problemas de propriedade e permissões do arquivo authorized_keys.
- Falhas na verificação da identidade do servidor SSH.
- Erros de transcrição da chave da API.
- Falhas de autenticação HTTP 401.
- Falhas de autorização HTTP 403.
- Caminhos incorretos de arquivos JSON.
- Interrupções de conectividade com o painel DFIR-IRIS.

### Validado

- Comunicação através do túnel SSH.
- Recuperação automatizada do túnel, conforme confirmação do operador.
- Inicialização automática após reinicialização do servidor, conforme confirmação do operador.
- Validação do certificado TLS.
- Autenticação da API com resposta HTTP 200.
- Criação do alerta sintético DC-TEST-001.
- Associação do alerta ao cliente Digital Crows.
- Visualização do alerta no painel DFIR-IRIS.
