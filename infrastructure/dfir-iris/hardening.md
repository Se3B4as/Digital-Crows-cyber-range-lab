# Hardening do DFIR-IRIS

## Segurança do sistema operacional

O servidor Ubuntu utiliza UFW com política padrão de bloqueio de conexões de entrada.

O acesso SSH é restrito aos caminhos de comunicação autorizados.

## Hardening SSH

- Autenticação por chaves públicas.
- Login direto como root desabilitado.
- Autenticação por senha desabilitada.
- Encaminhamento TCP restrito.
- Restrição dos destinos permitidos.
- Conta exclusiva para comunicação entre servidores.
- Sessões interativas desabilitadas para a conta de integração SSH.

## Segurança da aplicação

- Conta administrativa dedicada.
- Grupo exclusivo para analistas SOC.
- Grupo exclusivo para integração.
- Conta de serviço para autenticação da API.
- Organização dos alertas por cliente.
- Aplicação do princípio do menor privilégio.

## Segurança das credenciais

As credenciais de integração são mantidas fora do código-fonte.

Chaves privadas, senhas e tokens não deverão ser publicados no repositório.

## Segurança dos contêineres

- Publicação restrita das portas.
- Montagem dos certificados em modo somente leitura.
- Rotação dos registros do Docker.
- Proteção dos arquivos de ambiente.
- Separação dos serviços da aplicação e do banco de dados.

## Validação complementar

As permissões efetivas do RBAC e o isolamento entre clientes deverão ser submetidos a testes específicos.

A existência de configurações de segurança não constitui, isoladamente, comprovação de isolamento completo.
