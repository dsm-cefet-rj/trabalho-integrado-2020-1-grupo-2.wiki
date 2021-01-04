Ao analisar como está construído o sistema e suas dependências, chegamos a essas possíveis brechas de segurança analisando requisitos de vulnerabilidades de autenticação de usuário, exposição de dados sensíveis, vulnerabilidade de controle de acesso e componentes com vulnerabilidades conhecidas. Serão propostas soluções e determinaremos a viabilidade destas soluções na sprint atual.

![Vulnerabilidades de autenticação de usuário](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/blob/main/docs/testes/autentica%C3%A7%C3%A3o%20de%20usu%C3%A1rio.png)


![Exposição de dados sensíveis](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/blob/main/docs/testes/exposi%C3%A7%C3%A3o%20de%20dados%20sens%C3%ADveis.png)


![Vulnerabilidades de controle de acesso](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/blob/main/docs/testes/vulnerabilidades%20de%20controle%20de%20acesso.png)


![Componentes com vulnerabilidades conhecidas](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/blob/main/docs/testes/vulnerabilidades%20conhecidas.png)

Atualizações: As questões de segurança de senha foram resolvidas com a utilização do Google OAuth, então toda a parte de segurança em relação às senhas é feita pelo Google. Questões de autenticação do backend para evitar acessos de informações de outros usuários para um usuário logado resolvidas também. Já possíveis brechas de ID de sessão foram resolvidos com Passport.JS, que torna o ID de sessão seguro, sem aparecer na URL e invalidado após logout. O controle de acesso por meio de url foi adicionado, assim como foi feita a atualização das versões do CORS e do React. Como não ocorrerá deploy, problemas de refactor não serão desconsiderados. Questões de atualização de dependências serão resolvidas através do npm, que tem o script npm update, que atualiza todas as dependências do projeto.