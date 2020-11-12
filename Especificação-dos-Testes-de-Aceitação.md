# Especificação dos Testes de Aceitação

#### Integrantes do time de teste: 
* Gabriel Lima de Souza 
* Pedro Alpis Fernandes 
* Ricardo Buçard de Castro

#### Situação:
> Os testes descritos nesse documento foram roteirizados em cima das telas do protótipo v2, visto que todos os documentos foram apontados pelo time como desatualizados. Também não há histórias de usuário descritas e fornecidas pelo time até o momento de entrega desse documento.


## [Tela Inicial](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/wiki/Prot%C3%B3tipo#tela-01---home)

#### Cenário: Usuário sem cadastro acessa o app 
* Dado que usuário tenta acessar o app,
* Quando entra na aplicação,
* Então a tela exibe além da apresentação 3 botões: “Entrar como convidado”, “Nova Conta” e “Entrar”.

#### Cenário: Usuário está na Tela Inicial e tenta entrar como convidado 
* Dado que o usuário não possui cadastro 
* E iniciou o app,
* Quando clica no “Entrar como convidado”,
* Então é direcionado para o aplicativo com funcionalidades restritas.

#### Cenário: Usuário entrou como convidado e tenta acessar funcionalidade que necessita login 
* Dado que o usuário iniciou o app como convidado 
* Quando usuário clica em uma funcionalidade que necessita login 
* Então é alertado que precisa entrar em sua conta.

#### Cenário: Usuário tenta acessar página de criar conta 
* Dado que o usuário iniciou o app,
* Quando usuário clica em "Nova Conta", 
* Então é redirecionado para página de Criação de Conta. 

#### Cenário: Usuário acessa página de login,
* Dado que o usuário iniciou o app,
* Quando o usuário clica em "Entrar",
* Então é redirecionado para a página de login.
 

## [Tela de Cadastro](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/wiki/Prot%C3%B3tipo#tela-02---criarnovaconta) 

#### Cenário: Usuário na tela de Cadastro tenta retornar a tela Inicial 
* Dado que o usuário está na tela de Cadastro,
* Quando clica no ícone de voltar “🔙”, 
* Então é redirecionado a tela Inicial. 

 

#### Cenário: Usuário sem cadastro tenta criar conta entra com Nome, E-mail, Senha e Confirmar Senha corretos e tenta entrar 
* Dado que o usuário inseriu todos os * Dados corretamente, 
* Quando clica em “Criar Conta”, 
* Então sua conta é criada e é redirecionado para página de Cadastro com Sucesso. 

 

#### Cenário: Usuário com ou sem cadastro tenta criar conta com Nome ou E-mail ou Senha ou Confirmar Senha incorretos  
* Dado que o usuário inseriu um ou mais * Dados inválidos, 
* Quando clica em “Criar Conta”, 
* Então recebe uma mensagem de Erro. 

 

#### Cenário: Usuário com cadastro tenta criar conta com Nome, E-mail, Senha e Confirmar Senha corretos e tenta entrar 
* Dado que o usuário inseriu * Dados pertencentes a outro usuário, 
* Quando clica em “Entrar”, 
* Então recebe mensagem de Usuário já cadastrado. 

 

## [Tela de Cadastro com sucesso](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/wiki/Prot%C3%B3tipo#tela-03---criarnovacontasucesso) 

#### Cenário: Usuário na tela de Cadastro com sucesso tenta retornar a Tela Inicial 
* Dado que o usuário está na tela de login com sucesso, 
* Quando clica no ícone de voltar “🔙”, 
* Então é redirecionado a tela Inicial. 

 

#### Cenário: Usuário tenta acessar o dashboard 
* Dado que o usuário teve sucesso no cadastro, 
* Quando clica em “Ir para o Dashboard”, 
* Então é redirecionado para a tela de Dashboard. 

 


 

## [Tela de Login](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/wiki/Prot%C3%B3tipo#tela-04---entrar)

#### Cenário: Usuário tenta entrar na conta inserindo Nome e Senha corretos 
* Dado que o usuário inseriu todos os * Dados corretamente e eles estão cadastrados, 
* Quando clica em “entrar”, 
* Então é redirecionado para a página de Dashboard. 

 

#### Cenário: Usuário tenta entrar na conta inserindo Nome e/ou Senha incorretos 
* Dado que o usuário inseriu um ou mais * Dados inválidos, 
* Quando clica em “entrar”, 
* Então recebe aviso que sua conta não foi encontrada. 

 

## [Tela Dashboard](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/wiki/Prot%C3%B3tipo#tela-06---dashboard)

#### Cenário: Usuário convidado na tela Dashboard retorna a tela Inicial 
* Dado que o usuário está logadoe na tela de Dashboard, 
* Quando ele aperta clica no ícone de voltar “🔙”, 
* Então ele retorna a tela Inicial. 

 

#### Cenário: Usuário logado na tela Dashboard retorna a tela Inicial 
* Dado que o usuário está logado e na tela de Dashboard, 
* Quando ele aperta clica no ícone de voltar “🔙” 
* Então sua conta é desconectada, e ele retorna a tela Inicial .

 

> OBS.: NÃO FICOU CLARO ATÉ O MOMENTO DA ENTREGA DESTE DOCUMENTO QUAIS DIFERENÇAS EXATAS OCORREM NA TELA DE DASHBOARD QUANDO O USUÁRIO ENTRA COMO CONVIDADO.
> O TIME DE TESTES PRECISARÁ DE MAIS DETALHES QUANDO O PROTÓTIPO DA 2ª VERSÃO ESTIVER CORRETAMENTE DEFINIDO E DOCUMENTADO. 

 

#### Cenário: Usuário remove uma cidade cadastrada 
* Dado que uma cidade está cadastrada na Dashboard, 
* Quando o usuário aperta o ícone de lixeira no container dessa cidade, 
* Então um aviso de que o container dessa cidade será removido é exibido
  * Se o usuário confirmar, a cidade é removida. 
  * Se o usuário cancelar, ele retorna ao Dashboard sem alterações.

 

#### Cenário: Usuário remove todas as cidades cadastradas 
* Dado que há uma ou mais cidades cadastradas na Dashboard ,
* Quando o usuário aperta o botão “Deletar todas as cidades”, 
* Então um aviso de que todas as cidades serão removidas é exibido 
  * Se o usuário confirmar, todas as cidades são removidas. 
  * Se o usuário cancelar, ele retorna ao Dashboard sem alterações. 

 

#### Cenário:  Botão de Adicionar cidade no Dashboard 
* Dado que o usuário está na tela de Dashboard, 
* Quando ele aperta o botão de Adicionar cidade, 
* Então ele é direcionado para a tela de Busca de cidade. 

 

#### Cenário: Usuário com cadastrado visualiza informações detalhadas de uma cidade 
* Dado que o usuário está na tela de Dashboard, 
* Quando ele seleciona uma cidade adicionada, 
* Então ele é direcionado para tela de Detalhes da cidade. 

 

> **OBS.: HÁ UM BOTÃO DE SALVAR CIDADES, PORÉM ELE É REDUNDANTE, VISTO QUE AO ADICIONAR UMA CIDADE, O USUÁRIO ESPERA QUE ELA FIQUE SALVA, JÁ QUE ELA ENTRARÁ NA LISTA DO DASHBOARD. ESSE FLUXO INDICADO NA DOCUMENTAÇÃO QUE RECEBEMOS FOI REPROVADO COM BASE NA USABILIDADE.** 
> **ESPERA-SE UMA OUTRA SOLUÇÃO MAIS INTUITIVA E CLARA PARA QUE O USUÁRIO POSSA VISUALIZAR DETALHES DE UMA CIDADE SEM SALVÁ-LA.**

#### Cenário: Usuário logado recebe alerta meteorológico 
* Dado que o usuário está na tela de Dashboard, 
* Quando alguma cidade recebe um alerta meteorologico, 
* Então ele recebe um alerta na tela. 

#### Cenário: Usuário logado acessa sua página de gerenciamento de Conta 
* Dado que o usuário está na tela de Dashboard, 
* Quando clica em Conta, 
* Então é redirecionado para página de gerenciamento de Conta. 

#### Cenário: Usuário logado acessa sua Dashboard e visualiza resumo climático de cada cidade
* Dado que o usuário está na tela de Dashboard, 
* Quando observa a tela, 
* Então vê o resumo climático
  *Se tiver alguma cidade, verá o resumo dela
  *Se não tiver nenhuma cidade, verá mensagem indicando que não há cidades adicionadas

#### Cenário: Usuário logado acessa com detalhes de cidade 
* Dado que o usuário está na tela de Dashboard, 
* Quando clica em container de cidade, 
* Então é redirecionado para página de ClimaCidade com informações detalhadas. 

## [Tela de Busca de Cidades](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/wiki/Prot%C3%B3tipo#tela-07---adicionarcidade)

#### Cenário: Retornar ao Dashboard 
* Dado que o usuário está na tela de Busca de Cidade, 
* Quando ele aperta clica no ícone de voltar “🔙”, 
* Então ele retorna ao Dashboard. 

> OBS.: HÁ UM BOTÃO IDÊNTICO AO BOTÃO DE RETORNO NESSA TELA, QUE É UTILIZADO PARA LOGOUT/RETORNO A TELA INICIAL. ALÉM DE REDUNDANTE, ESSE BOTÃO NÃO É NECESSÁRIO NESSE CONTEXTO E PODE SER REMOVIDO. 
> ESSE FLUXO INDICADO NA DOCUMENTAÇÃO QUE RECEBEMOS FOI REPROVADO COM BASE NA USABILIDADE. 

 

#### Cenário: Buscar uma cidade 
* Dado que o usuário inseriu o nome da cidade que deseja, 
* Quando apertar no ícone de buscar, 
* Então resultados correspondentes serão exibidos. 

> OBS.: A DOCUMENTAÇÃO NÃO INFORMA CRITÉRIOS DE REJEIÇÃO DA CAIXA DE ENTRADA DE TEXTO OU OS CRITÉRIOS DE EXIBIÇÃO DO RESULTADO DE BUSCA. É IMPOSSÍVEL DESCREVER TESTES CONSIDERANDO ESSES DETALHES NO MOMENTO.  
> O TIME DE TESTES PRECISARÁ DE MAIS DETALHES * Quando O PROTÓTIPO DA 2ª VERSÃO ESTIVER CORRETAMENTE DEFINIDO E DOCUMENTADO. 

 

#### Cenário: Usuário adiciona um resultado de busca ao Dashboard 
* Dado que a busca do usuário retornou um ou mais resultados válidos, 
* Quando o usuário clica em um dos resultados, 
* Então a cidade daquele resultado é adicionada ao dashboard. 

 
#### Cenário: Retornar ao Dashboard 
* Dado que o usuário está na tela de Busca de Cidade, 
* Quando ele aperta clica no ícone de voltar “🔙”, 
* Então ele retorna ao Dashboard. 

> OBS.: HÁ UM BOTÃO IDÊNTICO AO BOTÃO DE RETORNO NESSA TELA, QUE É UTILIZADO PARA LOGOUT/RETORNO A TELA INICIAL. ALÉM DE REDUNDANTE, ESSE BOTÃO NÃO É NECESSÁRIO NESSE CONTEXTO E PODE SER REMOVIDO. 
> ESSE FLUXO INDICADO NA DOCUMENTAÇÃO QUE RECEBEMOS FOI REPROVADO COM BASE NA USABILIDADE. 

 
## [Tela de Detalhes da cidade](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/wiki/Prot%C3%B3tipo#tela-08---climacidade)
#### Cenário: Usuário com cadastro clica no botão de notas sobre uma cidade 
* Dado que o usuário está acessando informações detalhadas de uma cidade da minha lista, 
* Quando ele clica no botão de notas, 
* Então carrega a página de notas. 

## [Tela de Notas da cidade](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/wiki/Prot%C3%B3tipo#tela-09---notascidade)


## [Tela de Editar Nota da cidade](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/wiki/Prot%C3%B3tipo#tela-10---notacidade)
#### Cenário: Editar nota sobre uma cidade 
* Dado que o usuário está na tela de notas sobre uma cidade, 
* Quando ele clica no botão “Editar”, 
* Então carrega um input para edição da nota .

 

#### Cenário: Salvar nota sobre uma cidade 

* Dado que o usuário está na tela de notas sobre uma cidade e fez uma edição da nota, 
* Quando ele clica no botão "Salvar", 
* Então a nota é salva e o sistema me notifica que a ação foi concluída com sucesso. 

 

#### Cenário: Erro ao salvar uma nota sobre uma cidade 
* Dado que o usuário está na tela de notas sobre uma cidade e fez uma edição da nota, 
* Quando ele clica no botão "Salvar", 
* Então a nota não é salva e o sistema me notifica que a ação não foi concluída com sucesso.


## [Tela de gerenciamento de Conta](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/wiki/Prot%C3%B3tipo#tela-05---conta)

#### Cenário: Usuário logado que entra com Nome válido
* Dado que o usuário está na tela de Conta e entra com Nome válido, 
* Quando ele clica no botão "Salvar Mudanças", 
* Então a conta é atualizada com o Novo nome.

#### Cenário: Usuário logado que entra com Nome inválido
* Dado que o usuário está na tela de Conta e entra com Nome inválido, 
* Quando ele clica no botão "Salvar Mudanças", 
* Então a conta não é atualizada com o Novo nome.

#### Cenário: Usuário logado que entra com Email válido
* Dado que o usuário está na tela de Conta e entra com Email válido, 
* Quando ele clica no botão "Salvar Mudanças", 
* Então a conta é atualizada com o Novo nome.

#### Cenário: Usuário logado que entra com Email inválido
* Dado que o usuário está na tela de Conta e entra com Email inválido, 
* Quando ele clica no botão "Salvar Mudanças", 
* Então a conta não é atualizada com o Novo nome.

#### Cenário: Usuário logado que entra com Senha e Confirmar senha iguais e válidos e Senha antiga correta
* Dado que o usuário está na tela de Conta e entra com os valores válidos, 
* Quando ele clica no botão "Salvar Mudanças", 
* Então a conta é atualizada com a Nova senha.

#### Cenário: Usuário logado que entra com Senha e Confirmar senha diferentes ou inválidos
* Dado que o usuário está na tela de Conta e entra com valores de nova senha inválidos, 
* Quando ele clica no botão "Salvar Mudanças", 
* Então a conta não é atualizada com a Nova senha.

#### Cenário: Usuário logado que entra com Senha antiga incorreta
* Dado que o usuário está na tela de Conta e entra com valor de senha antiga incorreta, 
* Quando ele clica no botão "Salvar Mudanças", 
* Então a conta não é atualizada com a Nova senha.

#### Cenário: Usuário logado que quer deletar conta
* Dado que o usuário está na tela de Conta e quer deletar sua conta, 
* Quando ele clica no botão "Deletar Conta", 
* Então recebe alerta
  * Se o usuário confirmar, a conta será deletada
  * Se cancelar, a operação de deletar a conta será cancelada