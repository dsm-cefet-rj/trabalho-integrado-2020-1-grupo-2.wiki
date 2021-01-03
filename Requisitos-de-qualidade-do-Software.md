 ### Requisitos de Qualidade Do Software A partir de Perspectivas Arquiteturais <br>
O presente documento tem como objetivo definir táticas de apoio a resolução de alguns problemas de qualidade identificados pela equipe de testes. São eles: <br>
**Segurança** <br> 
**Confiabilidade** <br>
**Performance** <br>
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
Tendo em vista estes atributos, podemos definir táticas arquiteturais adequadas que irão apoiar a equipe de desenvolvimento a realizar as manutenções devidas para que o software possa atender ao requisito de Performance.



