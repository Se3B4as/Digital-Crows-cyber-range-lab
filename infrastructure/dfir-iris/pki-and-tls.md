# Infraestrutura de Chaves Públicas e TLS

## Objetivo

A infraestrutura privada de chaves públicas (PKI) fornece autenticação HTTPS baseada em certificados digitais para o DFIR-IRIS.

## Arquitetura dos certificados

A implantação utiliza uma autoridade certificadora raiz exclusiva do Digital Crows e um certificado de servidor emitido separadamente.

| Componente | Configuração |
|---|---|
| Chave da autoridade certificadora | RSA 4096 bits |
| Chave do servidor | RSA 3072 bits |
| Algoritmo de assinatura | SHA-256 |
| Validade da CA | 3650 dias |
| Validade do certificado do servidor | 365 dias |
| Subject Alternative Name | 127.0.0.1 e localhost |

## Controles implementados

- Chave privada da CA protegida por criptografia.
- Permissões restritivas para chaves privadas.
- Diretório exclusivo para certificados da aplicação.
- Montagem dos certificados em modo somente leitura.
- Validação explícita dos certificados HTTPS.
- Distribuição exclusiva do certificado público da CA.

## Ciclo de vida dos certificados

- Monitorar datas de expiração.
- Renovar certificados antes do vencimento.
- Proteger a chave privada da autoridade certificadora.
- Revisar periodicamente as relações de confiança.
- Substituir certificados comprometidos.
- Remover certificados obsoletos durante a desativação do ambiente.

A validação TLS não deverá ser desabilitada para solucionar problemas de conectividade.

Chaves privadas nunca deverão ser publicadas no GitHub.

A política formal de renovação e recuperação permanece pendente.

Data: 04/12/2026.
