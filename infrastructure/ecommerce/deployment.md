# Implantação

O Juice Shop foi implantado em Docker na VPS. A entrada HTTP na porta 80 pela VPN NetBird encaminha o tráfego pelo Traefik para o contêiner na rede Docker interna. O teste pela VPN retornou HTTP 200. O mesmo caminho pelo IPv4 público retornou HTTP 404.

A implantação e os testes de acesso estão registrados em [Arquitetura e validação](architecture-and-validation.md). A avaliação completa do isolamento e a integração com o SOC seguem em acompanhamento.
