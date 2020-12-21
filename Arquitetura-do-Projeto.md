# Arquitetura
### Este documento tem por objetivo documentar a arquitetura atual do projeto, a fim de identificar erros de design e de projeto, melhorar a manutenibilidade do projeto e reduzir custos. Com base na análise da estrutura atual, iremos sugerir uma arquitetura adequada, com as representações das diversas visões acerca do projeto.
## Diagramas
## Arquitetura "as-is" (Atual)
O projeto apresenta uma estrutura geral seguindo o padrão arquitetural de camadas, onde cada uma dessas camadas possui um papel diferente no funcionamento do sistema. Essas camadas são:
* Front-end - Responsável pela interface com o usuário
* Back-end - Responsável pelas operações do sistema
* Banco de Dados - Responsável pelo armazenamento de informações dentro do sistema

Além disso, podemos observar também uma sub-arquitetura no padrão MVC estruturando a camada de back-end. Nesse modelo arquitetural há uma divisão entre 3 camadas - modelo, visão e controle.<br>


![Diagrama To Be and As Is](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/blob/main/docs/DiagramaGeral.jpeg)
<br>    

A descrição das responsabilidades dos módulos está descrita na tabela abaixo.

|Elemento| Responsabilidade|
|----|----|
|front-end/cypress       | Testes do sistema                                              |
|front-end/src           | Interface com o usuário                                        |
|front-end/src/pages     | Renderizar as telas da aplicação                               |
|front-end/src/services  | API que relata a previsão do tempo para as cidades selecionadas|
|front-end/src/components| Testes unitários dos elementos na pasta front-end/src          |
|back-end/src/controllers| Mediação entre o input do usuário e as regras do sistema       |
|back-end/src/models     | Modelagem dos dados                                            |
|back-end/src/views      | Estrutura de renderização das classes                          |
|back-end/src/middlewares| Elementos intermediários do sistema                                                     |


**Análise de caso de uso - Adicionar cidade ao Dashboard**

No diagrama de sequência abaixo, descrevemos o caso de uso no qual o usuário adiciona uma nova cidade ao dashboard. Esse diagrama visa mostrar as interações entre os componentes ao realizar uma das funcionalidades do programa.

![Diagrama de Sequencia](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/blob/main/docs/DiagramaSequencia.jpg)

*Restrições do Sistema* : <br>
*Atributos de qualidade do software*: <br>
*Objetivos do negócio* : <br>
# Sugestões <br>
## Estilos arquiteturais: Estilo de Camadas <br>
## Padrões arquiteturais: MVC² <br>
## Padrões de Projeto a serem sugeridos : <br>
*Adapter* - Muito utilizado quando há necessidade de uso de APIs <br>
*DAO* - Serve para implementar uma estrutura adequada para operações no banco de dados <br>
Serão recomendadas as videoaulas para a equipe de PSW compreender melhor. <br>

### Críticas e recomendações
- Cada componente tá sendo nomeado como "index.js". Isso é estranho. Pode nomear o Js com o nome devido "nome_do_arquivo_Componente"
- Os arquivos que forem serviços, nomear como "nome_do_arquivo_Service"
