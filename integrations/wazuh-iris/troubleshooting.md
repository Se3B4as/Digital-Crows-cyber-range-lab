# Solução de Problemas da Integração

## Registro de problemas

| Problema | Causa ou condição observada | Solução |
|---|---|---|
| Rejeição da chave SSH | Propriedade incorreta ou erro de transcrição | Correção das permissões e da chave |
| Falha de verificação SSH | Entrada incorreta no known_hosts | Verificação e correção da identidade |
| Conexão recusada | Túnel indisponível ou VM travada | Restabelecimento da comunicação |
| HTTP 401 | Erros de transcrição da credencial | Correção e validação da autenticação |
| HTTP 403 | Falha de autorização | Revisão do grupo e da conta |
| Erro de leitura JSON | Caminho incorreto ou acesso restrito | Correção da localização do arquivo |
| Timeout HTTPS | Suspeita de indisponibilidade | Revalidação dos serviços |
| CPU soft lockup | Causa desconhecida | Investigação pendente |

## Comandos de diagnóstico

Verificar o túnel:

```bash
systemctl is-active dc-iris-tunnel
```

Consultar registros:

```bash
sudo journalctl -u dc-iris-tunnel -n 30
```

Verificar memória:

```bash
free -h
```

Verificar armazenamento:

```bash
df -h
```

Verificar serviços em escuta:

```bash
sudo ss -lntp
```

## Requisitos de segurança

Os procedimentos de diagnóstico não deverão desabilitar a validação TLS, expor credenciais ou conceder privilégios administrativos desnecessários.

Registros e capturas de tela deverão ser sanitizados antes da publicação.

## Investigações pendentes

Os travamentos das máquinas virtuais e os eventos de CPU soft lockup necessitam de análise complementar.

A alteração específica responsável pela resolução do erro HTTP 403 não foi registrada conclusivamente.
