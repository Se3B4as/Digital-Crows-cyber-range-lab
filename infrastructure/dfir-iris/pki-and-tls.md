# DFIR-IRIS — PKI and TLS

## 1. Objetivo

Implementar uma infraestrutura de confiança própria para proteger as comunicações HTTPS do DFIR-IRIS no ambiente Digital Crows.

## 2. Problema identificado

Durante a revisão dos certificados originais, foi identificado que os certificados e as respectivas chaves privadas de desenvolvimento estavam versionados no repositório oficial da aplicação.

Esses materiais não são exclusivos do laboratório e, portanto, não foram considerados adequados para estabelecer uma relação de confiança com a estação administrativa.

Foi decidida a criação de uma PKI exclusiva.

## 3. Arquitetura de confiança

```text
Digital Crows Root CA
         |
         | Assinatura digital
         v
Certificado TLS do DFIR-IRIS
         |
         | HTTPS
         v
Estação administrativa
```

## 4. Autoridade certificadora

| Parâmetro | Configuração |
|---|---|
| Common Name | Digital Crows Root CA |
| Organização | Digital Crows |
| Unidade organizacional | SOC |
| Algoritmo | RSA |
| Tamanho da chave | 4096 bits |
| Proteção da chave | AES-256 |
| Algoritmo de assinatura | SHA-256 |
| Validade | 3650 dias |
| Basic Constraints | CA:TRUE |
| Path Length | 0 |
| Key Usage | Certificate Sign, CRL Sign |

A chave privada da autoridade certificadora é protegida por senha.

O certificado foi emitido em 04/12/2026, com expiração em 01/12/2036.

## 5. Certificado do servidor

| Parâmetro | Configuração |
|---|---|
| Algoritmo | RSA |
| Tamanho da chave | 3072 bits |
| Validade | 365 dias |
| Assinatura | SHA-256 |
| Extended Key Usage | Server Authentication |
| SAN IP | 127.0.0.1 |
| SAN DNS | localhost |
| Basic Constraints | CA:FALSE |

O certificado foi emitido pela Digital Crows Root CA após a geração e validação de uma CSR.

## 6. Armazenamento

Os materiais criptográficos foram separados do repositório Git.

A estrutura contém:

- Chave privada da Root CA.
- Certificado público da Root CA.
- Chave privada do servidor.
- CSR do servidor.
- Certificado público do servidor.
- Arquivo de extensões.
- Backup das configurações anteriores.

A chave privada da Root CA não é disponibilizada ao container Nginx.

## 7. Permissões

| Material | Permissão |
|---|---|
| Diretório protegido da PKI | 700 |
| Chave privada da Root CA | 600 |
| Chave original do servidor | 600 |
| Chave TLS utilizada pelo Nginx | 640 |
| Certificado público do servidor | 644 |

A cópia da chave utilizada pelo Nginx pertence ao root e possui o grupo correspondente ao GID 33.

Essa configuração permite a leitura pelo serviço sem conceder acesso aos demais usuários.

## 8. Integração com o Nginx

O Docker Compose foi modificado para utilizar um diretório externo contendo os novos certificados.

O volume permanece montado em modo somente leitura.

As variáveis responsáveis pelos nomes do certificado e da chave foram atualizadas.

Somente o container Nginx precisou ser recriado para aplicar as alterações.

## 9. Validação criptográfica

Foram realizadas verificações de:

- Identidade da autoridade certificadora.
- Período de validade.
- Basic Constraints.
- Key Usage.
- Assinatura da CSR.
- Cadeia de confiança.
- Compatibilidade do endereço IP.
- Funcionamento HTTPS sem desativar a verificação TLS.

## 10. Confiança na estação administrativa

O certificado público da Root CA foi transferido por uma conexão SSH autenticada.

A integridade do arquivo foi verificada utilizando SHA-256.

A autoridade certificadora foi instalada no repositório de certificados confiáveis do usuário atual do Windows.

Nenhuma chave privada da CA foi transferida para a estação administrativa.

## 11. Política de manutenção proposta

- Monitorar a expiração dos certificados.
- Renovar o certificado do servidor antes do vencimento.
- Manter backups protegidos dos materiais criptográficos.
- Revisar periodicamente as permissões.
- Substituir imediatamente chaves comprometidas.
- Remover a confiança da CA quando o laboratório for desativado.

## 12. Restrições

É proibido publicar:

- Chaves privadas.
- Passphrases.
- Credenciais.
- Backups contendo segredos.
- Arquivos de ambiente com valores reais.

## 13. Status

PKI implementada e certificado HTTPS operacional.

A política formal de renovação e recuperação permanece pendente.

Data: 04/12/2026.
