# Especificação dos Testes de Aceitação

#### Integrantes do time de teste: 
* Gabriel Lima de Souza 
* Pedro Alpis Fernandes 
* Ricardo Buçard de Castro

> #### Situação:
> A documentação foi atualizada conforme pedido pelo professor Diogo, incluindo as melhorias e especificações modificadas no projeto e editadas pelos outros times do projeto. Todos os casos estão organizados em arquivos .feature no projeto. Alguns detalhes ainda não foram resolvidos e portanto tiveram o nível de detalhamento da descrição dos testes muito limitada.

***

## Funcionalidade: Home

> ### Contexto:
> * Dado que o usuário está na tela Home

### Cenário: Entrar como convidado
* Quando clica no botão Entrar como convidado
* Então a tela Dashboard é carregada

### Cenário: Acessar página de criação de nova conta
* Quando clica no botão Nova Conta
* Então a tela CriarNovaConta é carregada
    
### Cenário: Acessar página de login
* Quando clica no botão Entrar
* Então a tela Entrar é carregada



## Funcionalidade: Criar Nova Conta

Visitante acessa a tela Home e clica em Nova Conta para prosseguir e criar conta

> ### Contexto:
> * Dado que o usuario está na Tela Home

### Cenário: Usuário tenta criar conta com Nome,   * E -mail, Senha e Confirmar Senha válidos e   * E -mail não cadastrado no sistema
* Dado que o usuário inseriu todos os dados corretamente
* Quando ele clica no botão Criar Conta
* Então sua conta é criada e cadsatrada no sistema
  * E  a tela CriarNovaContaSucesso é exibida

### Cenário: Usuário tenta criar conta com Nome ou   * E -mail ou Senha ou Confirmar Senha inválidos
* Dado que o usuário inseriu um ou mais dados inválidos
* Quando ele clica em Criar Conta
* Então recebe uma mensagem informando que a conta não foi criada com sucesso

### Cenário: Usuário tenta criar conta com   * E -mail já cadastrado
* Dado que o usuário inseriu   * E -mail pertencentes a um usuário já cadastrado no sistema
* Quando ele clica em Entrar
* Então recebe mensagem de Usuário já cadastrado






## Funcionalidade: Confirmar se a conta foi criada com sucesso
Um usuário acabou de cadastrar uma nova conta válida com sucesso e o sistema está dando feedback para ele

### Cenário: Tela de conta criada com sucesso é exibida
* Dado que o usuário encerrou a criação de uma conta válida com sucesso
* Quando a tela CriarNovaContaSucesso é exibida
* Então o usuário é informado na interface que a conta foi criada com sucesso

### Cenário: Abrir Dashboard
* Dado a tela CriarNovaContaSucesso é exibida
* Quando o usuário clica no botão Ir para o Dashboard
* Então a tela Dashboard é exibida





## Funcionalidade: Login

> ### Contexto:
> * Dado que o usuário está na tela Entrar


### Cenário: O usuário insere login e senha válidos, corretos e correspondentes
* Dado que o usuário inseriu nome e sua senha cadastrados e correspondentes de uma mesma conta
* Quando ele aperta o botão Entrar
* Então a tela Dashboard será carregada

> Não há nenhuma descrição ou especificação minimamente detalhada em qualquer documentação que descreva como esse sistema de notificação funciona.
### Cenário: O usuário tenta logar com um nome não cadastrado
* Dado o usuário inseriu um nome não cadastrado
* Quando ele aperta o botão Entrar
* Então será notificado que o usuário não foi encontrado

> Não há nenhuma descrição ou especificação minimamente detalhada em qualquer documentação que descreva como esse sistema de notificação funciona.
### Cenário: O usuário tenta logar com uma senha incorreta
* Dado que o usuário inseriu um nome cadastrado
  * E  o usuário inseriu uma senha que não corresponde a conta do nome inserido
* Quando ele aperta o botão Entrar
* Então será notificado que a senha está incorreta

### Cenário: Cadastrar nova conta
* Quando o usuário clica no botão Cadastrar
* Então a tela CriarNovaConta será carregada












## Funcionalidade: Conta

### Cenário: Usuário insere com Nome válido
* Dado que o usuário está na tela de Conta
  * E  entra com Nome válido,
* Quando ele clica no botão Salvar Mudanças
* Então a conta é atualizada com o Novo nome

### Cenário: Usuário insere Nome inválido
* Dado que o usuário está na tela de Conta e entra com Nome inválido
* Quando ele clica no botão Salvar Mudanças
* Então a conta não é atualizada com o Novo nome

### Cenário: Usuário insere Email válido
* Dado que o usuário está na tela de Conta 
  * E  entra com Email válido
* Quando ele clica no botão Salvar Mudanças
* Então a conta é atualizada com o Novo nome

### Cenário: Usuário insere Email inválido
* Dado que o usuário está na tela de Conta 
  * E  entra com Email inválido
* Quando ele clica no botão Salvar Mudanças
* Então a conta não é atualizada com o Novo nome

### Cenário: Usuário insere Senha e Confirmar senha iguais e válidos e Senha antiga correta
* Dado que o usuário está na tela de Conta
  * E  entra com os valor de Senha
  * E  Confirmar Senha iguais
  * E  Senha antiga correta
* Quando ele clica no botão Salvar Mudanças
* Então a conta é atualizada com a Nova senha

### Cenário: Usuário insere Senha e Confirmar senha diferentes
* Dado que o usuário está na tela de Conta 
  * E  entra com valores de nova Senha
  * E  Confirmar Senha diferentes
* Quando ele clica no botão Salvar Mudanças
* Então a conta não é atualizada com a Nova senha

### Cenário: Usuário insere Senha e Confirmar senha inválidos
* Dado que o usuário está na tela de Conta 
  * E  entra com valores de nova Senha
  * E  Confirmar Senha inválidos
* Quando ele clica no botão Salvar Mudanças
* Então a conta não é atualizada com a Nova senha

### Cenário: Usuário insere Senha antiga incorreta
* Dado que o usuário está na tela de Conta
  * E  entra com valor de Senha antiga incorreta
* Quando ele clica no botão Salvar Mudanças
* Então a conta não é atualizada com a Nova senha

### Cenário: Usuário cadastrado que quer deletar conta e confirma a deleção
* Dado que o usuário está na tela de Conta
* Quando ele clica no botão Deletar Conta
  * E  recebe o alerta
  * E  confirma
* Então conta será deletada

### Cenário: Usuário cadastrado que quer deletar conta e não confirma a deleção
* Dado que o usuário está na tela de Conta
* Quando ele clica no botão Deletar Conta
  * E  recebe o alerta
  * E  cancela
* Então a operação de Deletar Conta será cancelada












## Funcionalidade: Dashboard

Apresenta uma lista de cidades selecionadas e/ou salvas pelo usuário, permitindoq ue ele edite seus detalhes.

### Cenário: Exibir listagem de cidades
* Dado que o usuário está logado
* Quando a tela de Dashboard é acessada
* Então as cidades salvas pelo usuário são exibidas na listagem do Dashboard
  * E  um resumo climático de cada cidade é exibido

> Não há nenhuma descrição ou especificação minimamente detalhada em qualquer documentação que descreva como esse sistema de alerta meterológico funciona.
### Cenário: Receber alerta meterológico de uma cidade
* Dado que é exibida a tela de Dashboard
  * E  há pelo menos uma cidade exibida na tela de Dashboard
* Quando uma das cidades listada no Dashboard recebe um alerta meterológico
* Então o usuário recebe um alerta com as informações recebidas

### Cenário: Selecionar uma cidade listada no Dashboard
* Dado que é exibida a tela de Dashboard
  * E  há pelo menos uma cidade exibida na tela de Dashboard
* Quando o usuário clica numa das cidades listadas no Dashboard
* Então a tela ClimaCidade é exibida
  * E  as informações correspondentes da cidade selecionada são exibidas na tela ClimaCidade

### Cenário: Deletar uma cidade do Dashboard
* Dado que é exibida a tela de Dashboard
  * E  há pelo menos uma cidade exibida na tela de Dashboard
* Quando o usuário clica no ícone de deletar cidade
* Então a cidade removida não é mais exibida na tela de Dashboard

### Cenário: Abrir busca de cidades
* Dado que é exibida a tela Dashboard
* Quando o usuário clica no botão "Adicionar cidade"
* Então a tela AdicionarCidade é exibida

> Ainda não recebemos uma documentação detalhando como tratar a confirmação da exclusão, então não podemos especificar o teste adequadamente.
### Cenário: Tentar deletar todas as cidades confirmando a exclusão
* Dado que é exibida a tela de Dashboard
  * E  há pelo menos uma cidade exibida na tela de Dashboard
* Quando o usuário clica no botão "Deletar todas as cidades"
  * E  confirmar a exclusão
* Então nenhuma cidade é exibida na tela de Dashboard

### Cenário: Tentar deletar todas as cidades cancelando a exclusão
* Dado que é exibida a tela de Dashboard
  * E  há pelo menos uma cidade exibida na tela de Dashboard
* Quando o usuário clica no botão "Deletar todas as cidades"
  * E  cancelo a exclusão
* Então todas as cidades exibidas antes das ações de exclusão devem permanecer exibidas na tela de Dashboard

### Cenário: Salvar cidades numa conta logada
* Dado que o usuário está logado
  * E  que é exibida a tela de Dashboard
  * E  há pelo menos uma cidade salva em sua conta e exibida na tela de Dashboard
* Quando o usuário clica no botão "Salvar cidades"
* Então todas as cidades exibidas devem permanecer na tela de Dashboard do usuário
  * E  todas as cidades exibidas devem permanecer salvas em sua conta logada

### Cenário: Salvar cidades numa conta convidada
* Dado que o usuário está usando uma conta convidada, ou seja, não está logado
  * E  que é exibida a tela de Dashboard
  * E  há pelo menos uma cidade sexibida na tela de Dashboard
* Quando o usuário clica no botão "Salvar cidades"
* Então um alerta de que ele precisa estar de uma conta será exibido

### Cenário: Botão de gerenciamento de conta
* Dado que é exibida a tela de Dashboard
* Quando o usuário clica no botão "Conta"
* Então a tela Conta é exibida











## Funcionalidade: Adicionar cidade

### Cenário: Buscar uma cidade válida e existente no sistema
* Dado que o usuário está na tela AdicionarCidade
  * E  inseriu o nome de uma cidade válido
* Quando ele clica no ícone de buscar
* Então resultados correspondentes serão exibidos

### Cenário: Buscar uma cidade válida e não existente no sistema
* Dado que o usuário está na tela AdicionarCidade
  * E  inseriu o nome de uma cidade válido
  * E  nenhuma cidade correspondente consta no sistema
* Quando ele clica no ícone de buscar
* Então nenhuma cidade será exibida no resultado da busca

> A única indicação de limitação do texto de busca da cidade é a quantidade de caracteres porém a documentação não indica se o usuário será capaz de ultrapassaar esse limite por isso consideramos que essa ação é possível e deve ser tratada.
### Cenário: Buscar uma cidade inválida
* Dado que o usuário está na tela AdicionarCidade
  * E  inseriu o nome de uma cidade inválido
* Quando ele clica no ícone de buscar
* Então usuário será notificado que inseriu uma busca inválida

### Cenário: Usuário adiciona um resultado de busca ao Dashboard
* Dado que o usuário está na tela AdicionarCidade
  * E  realizou uma busca que retornou um ou mais resultados válidos,
* Quando o usuário clica em um dos resultados,
* Então a cidade daquele resultado é adicionada ao dashboard
  * E  a tela Dashboard é exibida





## Funcionalidade: Detalhes de uma Cidade

### Cenário: Exibir Detalhes de uma cidade
* Dado que o usuário selecionou uma cidade na tela Dashboard
* Quando carrega a tela ClimaCidade
* Então é exibido nome e informações detalhadas da cidade selecionada

### Cenário: Editar notas da cidade
* Dado que a tela ClimaCidade é exibida
* Quando o usuário clica no botão de Notas da cidade
* Então a tela NotasCidade é exibida









## Funcionalidade: Gerenciar Notas
Um usuário é capaz de criar, editar e excluir notas sobre uma cidade salva 

> ### Contexto: 
> * Dado que o usuário está logado 
> Eque temos notas cadastradas

### Cenário: Editar nota existente
* Dado que a tela NotasCidade é exibida
  * E  há pelo menos uma nota cadastrada exibida na listagem de notas
* Quando o usuário seleciona uma nota
* Então carrega a tela NotaCidade
  * E  os dados da nota selecionada são exibidos na tela NotaCidade

### Cenário: Usuário logado tenta criar nova nota
* Dado que o usuário está na tela NotasCidade
* Quando clica no botão Criar Nova Nota
* Então carrega a tela NotaCidade 
  * E  uma nota é criada

> Visto que convidados não podem criar notas, não faz sentido um usuário desse tipo ter acesso a essa tela e esse tratamento existir porém foi pedido na documentação do protótipo
### Cenário: Usuário convidado acessa página de Notas
* Dado que o usuário está usando uma conta convidada, ou seja, não está logado
* Quando clica a tela NotasCidade é exibida
* Então o botão Criar nova nota não é exibido
















## Funcionalidade: Editar Notas
Um usuário é capaz de criar, editar e excluir notas sobre uma cidade salva 

> ### Contexto:
> * Dado que o usuário selecionou criar ou editar uma nota na tela NotasCidade
> Ea tela NotaCidade é exibida

### Cenário: Entrar no modo de edição de texto de notas
* Quando o usuário clica no botão Editar
* Então o campo do texto da nota exibida se torna editável
  * E  o campo de visitas da nota exibida se torna editável

### Cenário: Editar visitas de cidade
* Quando o usuário seleciona o campo visitas
* Então abre o teclado
  * E  o usuário pode editar o número de visitas que fez à cidade

### Cenário: Salvar uma nova nota
* Dado que o usuário editou uma nota ainda não cadastrada e salva
* Quando clica no botão Salvar
* Então as informações inseridas na nota são salvas
  * E  a nota é cadastrada no sistema
  * E  a nota estará visível na listagem de Notas na tela NotasCidade

### Cenário: Salvar edição de uma nota já cadastrada e salva
* Dado que o usuário fez edições em uma nota
* Quando clica no botão Salvar
* Então as edições são salvas
  * E  o modo de edição de nota é encerrado

### Cenário: Erro ao salvar uma nota sobre uma cidade
* Dado que o usuário insriu um dado inválido em um dos campos de edição da nota
* Quando ele clica no botão Salvar
* Então a nota não é salva 
  * E  o sistema notifica que a ação não foi concluída com sucesso.

### Cenário: Deletar Nota
* Quando o usuário clica no botão Deletar nota
  * E  confirma a exclusão
* Então a nota é removida do sistema
  * E  é exibida a tela NotasCidade
  * E  é exibida a mensagem de exclusão com sucesso
  * E  a nota excluída não é exibida na lista de notas












## Funcionalidade: Retorna a tela anterior

> ### Contexto:
> * Dado que o usuário está visualizando uma tela com o botão de retorno


### Cenário: usuário quer retornar a pagina anterior
* Quando o usuário clica no ícone de voltar
* Então retorna a tela que estava visualizando anteriormente






## Funcionalidade: Logout

> ### Contexto:
> * Dado que o usuário logado visualizando uma tela com o botão de logout


### Cenário: Usuário quer encerrar a sessão de sua conta
* Quando o usuário clica no ícone de logout
* Então ele é desconectado da conta