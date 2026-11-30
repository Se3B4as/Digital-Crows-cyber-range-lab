# Metodologia de Avaliação

Os exercícios do Red Team seguem uma abordagem estruturada baseada em OWASP WSTG, OWASP API Security Top 10 e mapeamento MITRE ATT&CK, sempre dentro do escopo aprovado em [rules-of-engagement.md](../docs/rules-of-engagement.md).

O ambiente inicial (OWASP Juice Shop) é tratado como simulação de produção: os testes investigam fluxos e controles de forma metódica, sem consultar o painel Score Board ou atalhos de CTF.

## Etapas do ciclo de avaliação

### 1. Planejamento e escopo
Confirmar ativos liberados, credenciais de teste disponíveis, janela acordada e restrições operacionais antes de iniciar qualquer verificação.

### 2. Mapeamento da aplicação e superfície
Identificar endpoints REST/GraphQL consumidos pelo frontend, cabeçalhos HTTP, políticas de CORS, cookies de sessão e fluxos principais do e-commerce (cadastro, login, catálogo, carrinho, pedidos e perfil).

### 3. Autenticação e sessão
Avaliar controles de enumeração de contas, bloqueio/limitação de taxa em login e recuperação de senha, expiração de sessão, atributos de cookies e validação de tokens JWT.

### 4. Controle de acesso e autorização
Verificar isolamento entre usuários comuns (acesso indevido a pedidos, carrinhos ou perfis de terceiros), manipulação de propriedades em cadastros/atualizações e acesso a rotas administrativas sem privilégio correspondente.

### 5. Regras de negócio do e-commerce
Analisar integridade de preços, quantidades e fretes no servidor, uso repetido ou concorrente de cupons e validação das etapas do fluxo de compra/checkout.

### 6. Validação de entrada e uploads
Verificar tratamento de entradas em filtros de busca, avaliações, formulários e envio de arquivos, limitando qualquer prova de conceito ao mínimo necessário para confirmar o risco sem causar dano ou exposição desnecessária.

### 7. Documentação e reteste
Consolidar os achados confirmados com evidências sanitizadas, classificação de severidade (CVSS v3.1), orientação de correção para AppSec/Dev e registro de reteste após os ajustes.
