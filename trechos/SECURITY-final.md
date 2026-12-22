
## Infraestrutura compartilhada e publicação de evidências

O Wazuh compartilhado é o SIEM de referência a partir de 21/12/2026. Os mecanismos de túnel SSH e LoadCredential descritos anteriormente pertencem à prova de conceito do Home Lab; não se presume sua utilização na nova implantação.

- Manter endereços, domínios de administração, hostnames, inventário de redes, IDs de contêineres e caminhos específicos em documentação privada.
- Nunca publicar acesso VPN, arquivos de configuração contendo segredos, cabeçalhos de autenticação, cookies, chaves ou tokens.
- Utilizar dados fictícios nos exemplos e limitar as imagens aos elementos necessários à evidência.
- Não publicar logs brutos de serviços fora do escopo.
- Validar autorização e isolamento antes de atividades de Red Team e mudanças na infraestrutura compartilhada.
- Revogar/rotacionar credenciais eventualmente expostas e avaliar o histórico Git; excluir o arquivo de um commit recente não remove versões anteriores.

