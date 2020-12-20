# Arquitetura
### Este documento tem por objetivo documentar a arquitetura atual do projeto, a fim de identificar erros de design e de projeto, melhorar a manutenibilidade do projeto e reduzir custos. Com base na análise da estrutura atual, iremos sugerir uma arquitetura adequada, com as representações das diversas visões acerca do projeto.
## Diagramas
## Arquitetura "as-is" (Atual)
Identificamos a seguinte estrutura, e concluímos que ela está adequada para ser arquitetura "to-be": <br>
![Diagrama_ToBe_And_Asis](https://drive.google.com/drive/folders/1KGG8tVagovQETpwxDLFeRG9RXCZKztZs)
<br>
*Restrições do Sistema* : <br>
*Atributos de qualidade do software*: <br>
*Objetivos do negócio* : <br>
## Padrões de Projeto a serem sugeridos : <br>
*Adapter* - Muito utilizado quando há necessidade de uso de APIs <br>
*DAO* - Serve para implementar uma estrutura adequada para operações no banco de dados <br>
Serão recomendadas as videoaulas para a equipe de PSW compreender melhor. <br>

### Críticas e recomendações
- Cada componente tá sendo nomeado como "index.js". Isso é estranho. Pode nomear o Js com o nome devido "nome_do_arquivo_Componente"
- Os arquivos que forem serviços, nomear como "nome_do_arquivo_Service"
