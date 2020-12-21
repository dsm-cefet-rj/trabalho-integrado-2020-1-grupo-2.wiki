# Arquitetura
### Este documento tem por objetivo documentar a arquitetura atual do projeto, a fim de identificar erros de design e de projeto, melhorar a manutenibilidade do projeto e reduzir custos. Com base na análise da estrutura atual, iremos sugerir uma arquitetura adequada, com as representações das diversas visões acerca do projeto.
## Diagramas
## Arquitetura "as-is" (Atual)
Identificamos a seguinte estrutura, e concluímos que ela está adequada para ser arquitetura "to-be", pois pudemos identificar uma certa divisão entre o front e o back end, e pudemos ver, ainda, que o backend possui internamente , de certa forma,um MVC, podendo este sistema adotar um padrão MVC² <br>
![Diagrama To Be and As Is](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/blob/main/docs/Diagrama%20de%20Classes%20-%20Arq%20e%20Padr%C3%B5es.pdf)
<br>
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
