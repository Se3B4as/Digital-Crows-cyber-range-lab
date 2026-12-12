# Gerenciamento de Credenciais

## Objetivo

Proteger as credenciais utilizadas na integração durante todo o seu ciclo de vida.

## Armazenamento

As credenciais são mantidas fora do diretório de código-fonte.

| Parâmetro | Configuração |
|---|---|
| Diretório | /etc/digital-crows |
| Permissão do diretório | 700 |
| Permissão do arquivo | 600 |
| Proprietário | root |
| Entrega em tempo de execução | systemd LoadCredential |

## Segurança em tempo de execução

A conta dedicada à integração Python recebe a credencial através do mecanismo LoadCredential do systemd.

Essa abordagem evita incorporar a chave diretamente ao código-fonte ou aos argumentos de execução do processo.

## Ciclo de vida

1. Gerar a credencial através da interface autorizada.
2. Transferir utilizando um método seguro.
3. Armazenar com permissões restritivas.
4. Validar a autenticação.
5. Substituir a credencial quando houver suspeita de exposição.
6. Revogar credenciais obsoletas.

## Práticas proibidas

- Publicar credenciais no GitHub.
- Exibir API keys em capturas de tela.
- Registrar cabeçalhos de autenticação em logs.
- Incorporar segredos ao código-fonte.
- Compartilhar cookies de sessão.
- Desabilitar a validação TLS.

## Riscos residuais

O arquivo de origem da credencial é armazenado em texto simples e protegido pelas permissões do sistema operacional.

Backups, snapshots e acessos administrativos deverão ser tratados como recursos sensíveis.

A substituição de credenciais anteriormente expostas deverá ser confirmada antes da ativação operacional.
