# Arquitetura
### Este documento tem por objetivo documentar a arquitetura atual do projeto, a fim de identificar erros de design e de projeto, melhorar a manutenibilidade do projeto e reduzir custos. Com base na análise da estrutura atual, iremos sugerir uma arquitetura adequada, com as representações das diversas visões acerca do projeto.
## Diagramas
## Arquitetura "as-is" (Atual)
Identificamos a seguinte estrutura, e concluímos que ela está adequada para ser arquitetura "to-be": <br>
![Diagrama_ToBe_And_Asis](https://drive.google.com/drive/folders/1KGG8tVagovQETpwxDLFeRG9RXCZKztZs)
<br>
*Restrições do Sistema* :
*Atributos de qualidade do software*:
*Objetivos do negócio* : 
## Padrões de Projeto a serem sugeridos : 
*Adapter* - Muito utilizado quando há necessidade de uso de APIs
*DAO* - Serve para implementar uma estrutura adequada para operações no banco de dados
Serão recomendadas as videoaulas para a equipe de PSW compreender melhor. 

### Críticas e recomendações
- Cada componente tá sendo nomeado como "index.js". Isso é estranho. Pode nomear o Js com o nome devido "nome_do_arquivo_Componente"
- Os arquivos que forem serviços, nomear como "nome_do_arquivo_Service"
