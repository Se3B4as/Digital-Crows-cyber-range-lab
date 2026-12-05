# DFIR-IRIS — Troubleshooting

## 1. Objetivo

Registrar os problemas encontrados durante a implantação do DFIR-IRIS, seus sintomas, diagnósticos, soluções e resultados.

## 2. Incidente técnico 001 — Configuração do Docker

### Sintoma

Falha na inicialização do Docker após alterações na configuração do daemon.

### Causa

Parâmetros inválidos no arquivo de configuração.

### Resolução

- Revisão da sintaxe JSON.
- Remoção dos parâmetros incompatíveis.
- Correção da configuração de rotação de logs.
- Validação da inicialização do Docker.

### Status

Resolvido.

## 3. Incidente técnico 002 — Falha na conexão SSH

### Sintoma

Connection refused durante a tentativa de conexão pela estação administrativa.

### Diagnóstico

Foram verificadas:

- Disponibilidade do OpenSSH.
- Escuta da porta SSH.
- Ativação por socket.
- Regras do firewall.
- Redirecionamento NAT do VirtualBox.

### Resolução

Revisão da configuração de conectividade e estabelecimento da sessão SSH autenticada.

### Status

Resolvido.

A causa exata da falha inicial não foi registrada de forma conclusiva.

## 4. Incidente técnico 003 — Certificados de desenvolvimento

### Sintoma

Certificados originais inadequados para estabelecer confiança exclusiva no laboratório.

### Causa

Certificados e chaves privadas de desenvolvimento presentes no repositório da aplicação.

### Resolução

- Criação de uma Root CA própria.
- Emissão de certificado exclusivo para o servidor.
- Validação da cadeia de confiança.
- Substituição dos certificados utilizados pelo Nginx.

### Status

Resolvido.

## 5. Incidente técnico 004 — Nginx em ciclo de reinicialização

### Sintoma

O container Nginx apresentava reinicializações consecutivas.

Mensagem registrada:

```text
cannot load certificate key
Permission denied
```

### Causa

A chave privada pertencia ao root e possuía permissão 600.

O Nginx era executado pelo usuário www-data, com UID e GID 33.

### Diagnóstico

- Inspeção do usuário configurado no container.
- Identificação do UID e GID.
- Verificação das permissões da chave privada.

### Resolução

- Alteração do grupo da cópia da chave TLS para GID 33.
- Aplicação da permissão 640.
- Reinicialização exclusiva do Nginx.
- Validação da configuração interna.

### Resultado

Container Nginx healthy e configuração validada.

### Status

Resolvido.

## 6. Incidente técnico 005 — Interface web inacessível

### Sintoma

```text
This site can't be reached
```

### Diagnóstico

O teste de conectividade TCP da estação administrativa retornou:

```text
TcpTestSucceeded: False
```

### Resolução

Restabelecimento do túnel SSH e validação da conectividade local.

### Status

Resolvido.

## 7. Incidente técnico 006 — Falha de autenticação

### Sintoma

```text
Wrong credentials. Please try again.
```

### Diagnóstico

- Consulta aos logs da aplicação.
- Confirmação da autenticação local.
- Verificação da existência da conta administrativa.
- Verificação do formato e comprimento do hash armazenado.

### Resolução inicial

Foi realizada uma recuperação controlada da senha administrativa.

Entretanto, a primeira tentativa não resolveu o problema.

### Status

Resolvido posteriormente no incidente técnico 007.

## 8. Incidente técnico 007 — HTTP 500

### Sintoma

```text
Internal Server Error
```

### Evidência

Os logs da aplicação apresentaram:

```text
ValueError: Invalid salt
```

### Causa identificada

O mecanismo Flask-Bcrypt rejeitava o hash armazenado no banco de dados.

A transferência manual do hash foi considerada uma possível origem do problema, embora a causa exata da corrupção não tenha sido comprovada.

### Resolução definitiva

- Utilização da biblioteca Flask-Bcrypt da própria aplicação.
- Geração de uma nova credencial.
- Validação da correspondência entre senha e hash.
- Conexão controlada com o PostgreSQL.
- Utilização de consulta parametrizada.
- Validação do hash diretamente no banco.
- Confirmação da transação.
- Teste de autenticação pela interface web.

### Resultado

Autenticação administrativa bem-sucedida e carregamento do dashboard.

Nenhum volume persistente precisou ser removido.

### Status

Resolvido.

## 9. Lições aprendidas

- Validar configurações antes de reiniciar serviços.
- Consultar logs antes de aplicar correções.
- Identificar o usuário efetivo dos containers.
- Evitar permissões excessivas.
- Não confiar em certificados de desenvolvimento.
- Evitar transferências manuais de dados sensíveis.
- Utilizar consultas parametrizadas.
- Validar alterações antes de confirmar transações.
- Preservar volumes persistentes.
- Criar pontos de recuperação antes de alterações críticas.

## 10. Resultado geral

Os bloqueios que impediam o acesso administrativo ao DFIR-IRIS foram solucionados sem reinstalação da aplicação.

Data de encerramento: 04/12/2026.
