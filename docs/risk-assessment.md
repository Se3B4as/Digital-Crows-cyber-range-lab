## Avaliação de Riscos da Integração SOC

| Risco | Impacto | Mitigação | Estado |
|---|---|---|---|
| Exposição da API key | Acesso não autorizado | Rotação e armazenamento protegido | Revisão necessária |
| Encaminhamento de alertas pessoais | Violação de privacidade | Lista de agentes autorizados | Testes pendentes |
| Permissões excessivas | Operações não autorizadas | RBAC e menor privilégio | Auditoria pendente |
| Comprometimento de chave SSH | Acesso indevido ao túnel | Permissões restritas | Risco residual |
| Comprometimento da PKI | Falsificação de identidade | Proteção das chaves privadas | Revisão periódica |
| Instabilidade das VMs | Indisponibilidade | Monitoramento de recursos | Em investigação |
| Alertas duplicados | Sobrecarga operacional | Controle de duplicidades | Validação pendente |
| Exposição de snapshots | Vazamento de credenciais | Controle de acesso aos backups | Contínuo |
| Interrupção de rede | Falha de comunicação | Recuperação via systemd | Testes complementares |

### Tratamento dos riscos

O encaminhamento de alertas reais deverá permanecer bloqueado até a validação dos controles de isolamento e autorização.

A integração deverá negar operações quando as informações de autorização estiverem ausentes, inválidas ou indisponíveis.

Credenciais anteriormente expostas deverão ser substituídas.

Esta avaliação deverá ser revisada sempre que ocorrerem alterações relevantes na infraestrutura.
