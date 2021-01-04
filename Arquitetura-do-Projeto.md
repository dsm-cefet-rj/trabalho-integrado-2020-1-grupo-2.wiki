# Arquitetura
### Este documento tem por objetivo documentar a arquitetura atual do projeto, a fim de identificar erros de design e de projeto, melhorar a manutenibilidade do projeto e reduzir custos. Com base na análise da estrutura atual, iremos sugerir uma arquitetura adequada, com as representações das diversas visões acerca do projeto.


## Arquitetura "as-is" (Atual)
O projeto apresenta uma estrutura geral seguindo o padrão arquitetural de camadas, onde cada uma dessas camadas possui um papel diferente no funcionamento do sistema. Essas camadas são:
* Front-end - Responsável pela interface com o usuário
* Back-end - Responsável pelas operações do sistema
* Banco de Dados - Responsável pelo armazenamento de informações dentro do sistema

Além disso, podemos observar também uma sub-arquitetura no padrão MVC estruturando a camada de back-end. Nesse modelo arquitetural há uma divisão entre 3 camadas - modelo, visão e controle.<br>

O projeto também faz de uso de APIs, então a comunicação entre o sistema e estas é feito usando o padrão adapter.


![Diagrama To Be and As Is](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/blob/main/docs/DiagramaGeral2.png)
<br>    

A descrição das responsabilidades dos módulos está descrita na tabela abaixo.

|Elemento| Responsabilidade|
|----|----|
|front-end/cypress       | Testes do sistema                                              |
|front-end/src           | Interface com o usuário                                        |
|front-end/src/pages     | Renderizar as telas da aplicação   |
||Testes unitários e de integração dos elementos na pasta                            |
|front-end/src/services  | API que relata a previsão do tempo para as cidades selecionadas|
|front-end/src/components| Criação dos elementos do sistema|
||Testes unitários dos elementos na pasta          |
|back-end/src/controllers| Mediação entre o input do usuário e as regras do sistema       |
|back-end/src/models     | Modelagem dos dados                                            |
|back-end/src/views      | Estrutura de renderização das classes                          |
|back-end/src/middlewares| Proxy para erros                                               |





**Análise de caso de uso - Adicionar cidade ao Dashboard**

No diagrama de sequência abaixo, descrevemos o caso de uso no qual o usuário adiciona uma nova cidade ao dashboard. Esse diagrama visa mostrar as interações entre os componentes ao realizar uma das funcionalidades do programa.

![Diagrama de Sequencia](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/blob/main/docs/DiagramaSequencia2.png)



## Arquitetura "to-be"

Acreditamos que a arquitetura usada no projeto está adequada, e não sugerimos alterações nessa parte.

### Críticas / Adequações Feitas

- Na parte de Components, cada componente possuia um arquivo nomeado "index.js". Isso foi corrigido, mas os testes unitários continuam todos nomeados index.unit.test.js

- Os arquivos que forem serviços, no caminho /front-end/src/services,devem ser renomeados como "nome_do_arquivo_service", para maior legibilidade do código e maior clareza para manutenções futuras

- No front-end não está claro as responsabilidades dos módulos. Sugerimos alterar os nomes para "draw_pages" e "create_component"