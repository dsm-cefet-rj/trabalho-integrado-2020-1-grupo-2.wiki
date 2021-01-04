### Requisitos de Qualidade Do Software A partir de Perspectivas Arquiteturais <br>
O presente documento tem como objetivo definir táticas de apoio a resolução de alguns problemas de qualidade identificados pela equipe de testes. São eles: <br>
### **Segurança** <br>

### **Authenticate the Principals:** <br> 

* Uso da tática para garantir que se tenha id’s únicos por sessão, não podendo haver a ocorrência de um mesmo id em mais de uma sessão. Essa é uma medida adotada para evitar ataques de força bruta.

### **Authorize Acess:** <br> 

* Uso da tática para garantir que o login do usuário seja autenticado em todas as rotas de acesso as quais aquele usuário possui permissão.

### **Use Third-Party Security Infrastructure:** <br> 

* Uso da tática para autenticar o login de usuário com conta a partir de ferramentas de terceiros, como: Facebook, Google, Microsoft, etc.

### **Ensure Information Secrecy:** <br> 

* Uso da tática para garantir que informações confidenciais do sistema sejam acessadas apenas pelas contas que possuem permissão necessária de acesso. 

### **Ensure Information Integrity:** <br> 

* Uso da tática para implementação de funções criptográficas de hash para controle da integridade de senhas e outras informações confidenciais do sistema.

###**Confiabilidade** <br>
###**Implementar um Modelo de Disponibilidade do Sistema** <br>
* Fazer uma análise de qual é o horário de menor uso do sistema, que servirá como guia para agendar backups e atualizações.

###**Implementar Backup no Banco de Dados** <br>
* Caso haja algum problema com o banco de dados, é importante haver um backup. Isso é importante principalmente em relação a funcionalidade do usuário escrever notas. Backups são lentos e custosos em termos de processamento, então sugerimos que sejam feitos semanalmente, no período sugerido pelo modelo de disponibilidade do sistema.

###**Manter logs de transações** <br>
* É importante manter um log com as transações feitas pelo usuário, para garantir que o backup do banco de dados seja confiável e esteja atualizado.

### **Performance** <br>
Esses itens constituem diferentes perspectivas de software que são fundamentais para torná-lo confiável, seguro, e viável de se utilizar. Tais perspectivas impactam nas diferentes visões do sistema: Funcional, Informação, concorrência, e Operacional.

A perspectiva de performance tem como objetivo definir táticas que apoiem a melhoria da performance da aplicação. Ela pode impactar em aspectos de concorrência. 

| Atributos  | Descrição dos Atributos |
| ------------- | ------------- |
| **Qualidade Desejada** | O sistema deve apresentar o melhor desempenho possível quando entrar em produção, e deve ser capaz de processar maiores volumes de dados, a medida que o sistema vá amadurecendo em seu ciclo de vida.|
| **Aplicabilidade**   | Se entrasse em produção, o sistema ClimaTempo seria frequentemente atualizado. Atualizações podem aumentar a complexidade do sistema, em termos de memória, processamento de informações, por exemplo. Então os desenvolvedores devem ficar atentos com a expansão do sistema, pois ela exige uma atenção especial ao desempenho do mesmo. |
| **Principais Preocupações** | Tempo de Resposta, taxa de transferência, escalabilidade, previsibilidade e recursos de hardware. |
|**Atividades Feitas**| Testes de Performance, documentação dos requisitos de Performance |
|**Atividades a serem feitas** |Identificar componentes, dependências ou trechos de código que processam alguma informação, ou até mesmo estruturas de dados que estejam afetando o melhor desempenho da aaplicação. É válido que haja um DBA(Database Administrator) para cuidar do desempenho do banco de dados, pois as consultas podem se tornar mais complexas a medida que o software avança. |
|Taticas Arquiteturais | O ponto central desta sprint para a arquitetura. Algumas dicas: Procure utilizar versões minificadas de arquivos de dependencias JavaScript, se possível; Eliminar arquivos/ módulos de dependências que não são utilizados; Manter as dependências atualizadas; Procurem empregar Técnicas de Código limpo a fim de melhorar o desempenho do processamento de informações.
|**Armadilhas**| Desconsiderar uso da rede na aplicação, Metas de desempenho e escalabilidades imprecisas, falta de cuidado com a manutenção do banco de dados, vide a recomendação de no futuro, com o aumento da complexidade da aplicação, haver um DBA.|
<br>
Tendo em vista estes atributos, podemos definir algumas táticas arquiteturais adequadas que irão apoiar a equipe de desenvolvimento a realizar as manutenções devidas para que o software possa atender ao requisito de Performance. <br>

### Otimizar processamento <br>
Segundo uma heurística de software antiga, descrita no livro de Roziansky e Woods, os sistemas costumam gastar 80% do tempo executando 20% de código. Então, existem um conjunto de operações importantes que o sistema passa a maior parte do tempo executando. <br>
Então uma recomendação é a equipe de desenvolvimento investir esforço na manutenção de 20% de código, que corresponda as funções mais essenciais do sistema. O livro mostra um cálculo: **custo total da operação = custo de invocação da operação × frequência de invocação da operação**. <br>
Por exemplo, a equipe de desenvolvimento juntamente com os arquitetos poderiam definir maneiras de se monitorar a aplicação a fim de medir a frequência de chamadas a certas operações como o custo de uma única invocação multiplicado pelo numero de vezes em que ela é chamada, em uma unidade de tempo, que pode ser dias, ou horas... <br>
Para isso, as equipes de PSW e Arquitetura poderiam ordenar as principais operações segundo uma prioridade e trabalhar em cima delas, levando em conta que, a melhoria em uma operação pode impactar negativamente em outra. Então, PSW deveria equilibrar isso. no geral, recomenda-se priorizar as operações que são chamadas com mais frequência. <br>

### Estabelecer prioridade de processamento
Este item está relacionado com a otimização de processamento. Basicamente consiste em definir uma prioridade maior de processamento para as operações mais importantes, sem as quais o sistema não funcionaria direito ou que fizesse os usuários desistirem de usar o ClimaTempo. E em seguida definir uma prioridade menor para tarefas mais corriqueiras.


### Redução de gargalos
Um sistema que possua diversas operações simultâneas é suscetível a gargalos. Gargalos nas operações causam problemas de desempenho, desperdício de recursos, e reduzem o desempenho do sistema, e pode afetar até sua disponibilidade. <br>
Então se atentem ao uso adequado da infraestrutura do sistema, tais como servidores, bancos de dados. Aplicações grandes geralmente utilizam mais de um servidor, para garantir alta disponibilidade por exemplo. Para isso, o livro recomenda que possam ser adotadas técnicas de duplicação de elementos do sistema, tais como softwares, dados e hardware. Atentem-se também para questões de concorrência. A aplicação em produção deverá ser acessada por muitos usuários, senão milhões. Então, é importante provisionar uma quantidade de servidores adequada que suporte as requisições e possam responder em menor tempo possível. <br>

### Redução de gargalos no banco de dados <br>
Como dito no item de atividades na tabela, é muito importante que, com o avanço do sistema, possa haver um DBA atuando no projeto, para cuidar do desempenho do banco de dados, pois este está muito suscetível a gargalos uma vez que possa haver necessidade de uso de transações e de consultas SQL mais complexas. Atentem-se a entidades de bancos de dados que recebem atualizações frequentes. A equipe de psw/futuro dba poderia usar ferramentas de indicativos de desempenho do banco de dados, para medir os gargalos e detectar pontos que necessitem de tratamento adequado.
















