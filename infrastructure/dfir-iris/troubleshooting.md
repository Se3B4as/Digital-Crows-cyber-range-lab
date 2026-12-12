# Solução de Problemas do DFIR-IRIS

## Falha de conexão com o painel

Possíveis causas:

- Túnel SSH indisponível.
- Máquina virtual desligada ou travada.
- Contêiner Nginx indisponível.

A disponibilidade dos serviços deverá ser verificada antes de qualquer alteração nas regras de firewall.

## Erro de permissão da chave privada TLS

Durante a implantação, o Nginx apresentou falha de acesso à chave privada do certificado.

O problema foi solucionado ajustando o grupo proprietário do arquivo e mantendo permissões restritivas.

## Falha de autenticação administrativa

O acesso administrativo foi recuperado através de um procedimento local controlado.

Senhas e hashes foram intencionalmente excluídos desta documentação.

## HTTP 401 — Falha de autenticação

Foram identificados erros de transcrição da chave da API.

Após a correção da credencial armazenada, a autenticação retornou HTTP 200.

## HTTP 403 — Falha de autorização

O erro ocorreu durante a tentativa de criação do primeiro alerta sintético.

As permissões do grupo e a associação da conta de integração foram revisadas.

Uma nova requisição foi executada com sucesso.

A alteração específica responsável pela resolução não foi registrada de forma conclusiva.

## Instabilidade das máquinas virtuais

Foram observados travamentos e eventos de CPU soft lockup.

A causa raiz ainda não foi estabelecida.

O consumo de recursos, os registros do kernel e as configurações de virtualização deverão ser investigados.

Os bloqueios que impediam o acesso administrativo ao DFIR-IRIS foram solucionados sem reinstalação da aplicação.

Data de encerramento: 04/12/2026.
