# DFIR-IRIS — Operational Validation

## 1. Objetivo

Registrar os resultados dos testes operacionais e de segurança realizados durante a implantação do DFIR-IRIS no ambiente Digital Crows.

## 2. Identificação

| Campo | Informação |
|---|---|
| Projeto | E-Commerce Cyber Range |
| Equipe | Digital Crows |
| Área | Blue Team / SOC |
| Servidor | DC-SOC-TOOLS01 |
| Aplicação | DFIR-IRIS |
| Versão | 2.4.29 |
| Data | 04/12/2026 |

## 3. Critérios de validação

Legenda:

- PASS: resultado esperado atingido.
- CONFIRMED: conclusão informada pelo operador.
- PENDING: teste ainda não realizado ou sem evidência suficiente.

## 4. Infraestrutura

| ID | Teste | Resultado |
|---|---|---|
| INF-001 | Inicialização da VM | PASS |
| INF-002 | Funcionamento do Docker | PASS |
| INF-003 | Inicialização dos cinco containers | PASS |
| INF-004 | Estado healthy do Nginx | PASS |
| INF-005 | Sintaxe da configuração Nginx | PASS |
| INF-006 | Persistência dos dados durante troubleshooting | PASS |
| INF-007 | Teste formal de recuperação de backup | PENDING |

## 5. Rede e acesso

| ID | Teste | Resultado |
|---|---|---|
| NET-001 | Conectividade SSH | PASS |
| NET-002 | Autenticação Ed25519 | CONFIRMED |
| NET-003 | Hardening do OpenSSH | CONFIRMED |
| NET-004 | Restrição HTTPS ao localhost | PASS |
| NET-005 | Funcionamento do túnel SSH | PASS |
| NET-006 | Acesso à interface web | PASS |
| NET-007 | Auditoria completa de exposição de rede | PENDING |

## 6. PKI e TLS

| ID | Teste | Resultado |
|---|---|---|
| TLS-001 | Criação da Root CA | PASS |
| TLS-002 | Validação de Basic Constraints | PASS |
| TLS-003 | Validação de Key Usage | PASS |
| TLS-004 | Geração da CSR | CONFIRMED |
| TLS-005 | Emissão do certificado HTTPS | CONFIRMED |
| TLS-006 | Validação da assinatura | CONFIRMED |
| TLS-007 | Validação do endereço IP | CONFIRMED |
| TLS-008 | Carregamento do certificado pelo Nginx | PASS |
| TLS-009 | Validação da cadeia HTTPS | CONFIRMED |
| TLS-010 | Integridade do certificado transferido | CONFIRMED |
| TLS-011 | Instalação da Root CA no Windows | PASS |
| TLS-012 | Revisão final do certificado no navegador | PENDING |

## 7. Autenticação

| ID | Teste | Resultado |
|---|---|---|
| AUTH-001 | Existência da conta administrativa | PASS |
| AUTH-002 | Validação do Flask-Bcrypt | PASS |
| AUTH-003 | Recuperação da credencial | PASS |
| AUTH-004 | Login administrativo | PASS |
| AUTH-005 | Carregamento do dashboard | PASS |
| AUTH-006 | Contas individuais do Blue Team | PENDING |
| AUTH-007 | Validação de RBAC | PENDING |

## 8. Evidência operacional

A interface administrativa apresentou:

- Usuário administrator autenticado.
- Dashboard operacional.
- Um caso inicial de demonstração.
- Nenhuma tarefa atribuída.
- Nenhum alerta atribuído.
- Versão IRIS v2.4.29.

A captura sanitizada deverá ser armazenada em:

evidence/sanitized/dfir-iris/dashboard-operational.webp

## 9. Integrações

| ID | Teste | Resultado |
|---|---|---|
| INT-001 | Integração com Wazuh | PENDING |
| INT-002 | Recebimento de alertas do Cyber Range | PENDING |
| INT-003 | Isolamento dos dados pessoais | PENDING |
| INT-004 | Criação de casos de investigação | PENDING |
| INT-005 | Execução de playbooks | PENDING |
| INT-006 | Teste completo de resposta a incidentes | PENDING |

## 10. Critério de aceitação inicial

A infraestrutura é considerada operacional para acesso administrativo quando:

- Os containers estão em execução.
- O Nginx apresenta estado healthy.
- A interface web está acessível pelo túnel SSH.
- A autenticação administrativa é bem-sucedida.
- O dashboard é carregado corretamente.

Esses critérios foram atingidos em 04/12/2026.

## 11. Resultado final

Status: OPERATIONAL — ADMINISTRATIVE ACCESS VALIDATED.

A implantação inicial foi concluída.

A liberação operacional para toda a equipe depende da revisão final de segurança, implementação de RBAC e validação das integrações.

## 12. Aprovação

Equipe responsável: Digital Crows — Blue Team.

Data: 04/12/2026.
