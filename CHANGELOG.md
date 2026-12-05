## [2026-12-04] — DFIR-IRIS Deployment

### Added
- Infraestrutura dedicada DC-SOC-TOOLS01.
- DFIR-IRIS v2.4.29 para gestão de incidentes.
- PKI exclusiva Digital Crows.
- Certificados HTTPS próprios.
- Acesso administrativo por túnel SSH.

### Security
- Hardening do OpenSSH.
- Restrição da interface HTTPS ao localhost.
- Proteção das chaves privadas.
- Substituição dos certificados de desenvolvimento.
- Validação da cadeia de confiança TLS.

### Fixed
- Falha de permissão da chave privada no Nginx.
- Falha de conectividade do túnel SSH.
- Erros de autenticação administrativa.
- Erro HTTP 500 relacionado ao hash BCrypt.

### Validated
- Containers operacionais.
- Nginx healthy.
- Acesso administrativo ao dashboard.

### Pending
- Revisão final de segurança.
- RBAC do Blue Team.
- Integração Wazuh e DFIR-IRIS.
- Testes de resposta a incidentes.
