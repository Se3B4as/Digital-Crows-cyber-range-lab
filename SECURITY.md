## Política de Segurança da Integração SOC

### Gerenciamento de credenciais

Chaves de API, senhas, chaves privadas SSH, cookies de sessão e chaves privadas de autoridades certificadoras nunca devem ser publicados neste repositório.

As credenciais utilizadas pelas integrações devem permanecer fora dos diretórios de código-fonte, protegidas por permissões restritivas do sistema operacional.

O mecanismo LoadCredential do systemd é utilizado para disponibilizar credenciais aos processos autorizados sem incorporá-las diretamente ao código.

Qualquer credencial exposta deverá ser revogada ou substituída.

### Controle de acesso

- Utilizar contas exclusivas para serviços automatizados.
- Não conceder privilégios administrativos desnecessários.
- Aplicar o princípio do menor privilégio.
- Utilizar controle de acesso baseado em funções (RBAC).
- Validar as permissões efetivas dos usuários.

### Segurança de rede

- Não expor diretamente os serviços internos à internet.
- Restringir os destinos permitidos pelos túneis SSH.
- Verificar a identidade dos servidores SSH.
- Manter a validação dos certificados TLS habilitada.

### Isolamento dos alertas

Somente agentes explicitamente autorizados do Cyber Range poderão encaminhar alertas ao DFIR-IRIS.

Agentes pessoais, desconhecidos ou pertencentes a ambientes não autorizados deverão ser bloqueados.

Uma lista de autorização vazia, inválida ou indisponível deverá impedir o encaminhamento.

### Sanitização de evidências

Capturas de tela, registros, relatórios e demais evidências deverão ser revisados antes da publicação.

Informações pessoais, credenciais, cookies de sessão e dados pertencentes a outros ambientes deverão ser removidos.
