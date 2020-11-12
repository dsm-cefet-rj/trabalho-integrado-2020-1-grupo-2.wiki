# Sumário
- [Sumário](#sumário)
- [Telas](#telas)
  - [Tela 01 - Home](#tela-01---home)
  - [Tela 02 - CriarNovaConta](#tela-02---criarnovaconta)
  - [Tela 03 - CriarNovaContaSucesso](#tela-03---criarnovacontasucesso)
  - [Tela 04 - Entrar](#tela-04---entrar)
  - [Tela 05 - Conta](#tela-05---conta)
  - [Tela 06 - Dashboard](#tela-06---dashboard)
  - [Tela 07 - AdicionarCidade](#tela-07---adicionarcidade)
  - [Tela 08 - ClimaCidade](#tela-08---climacidade)
  - [Tela 09 - NotasCidade](#tela-09---notascidade)
  - [Tela 10 - NotaCidade](#tela-10---notacidade)
- [Matriz CRUD](#matriz-crud)
- [Matriz Perfil](#matriz-perfil)
- [Funcionais](#funcionais)
- [Não Funcionais](#não-funcionais)
- [Casos de Uso](#casos-de-uso)

> Casos de Teste de Aceitação separados por Tela e Feature: https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-2/tree/main/frontend/cypress/integration


# Telas

## Tela 01 - Home

<p align="center"><img src="https://i.imgur.com/vUI0bq7.png" alt="tela"></p>

## Tela 02 - CriarNovaConta

<p align="center"><img src="https://i.imgur.com/pd8O344.png" alt="tela"></p>

Campos de preenchimento:

|  Nome do Campo  |      ID       |                                      Tipo                                      |
| :-------------: | :-----------: | :----------------------------------------------------------------------------: |
|      Nome       |   username    |                         String, menos de 63 caracteres                         |
|      Email      |     email     |                 String, menos de 63 caracteres. Email válido.                  |
|      Senha      |   password    |            String, mais de 10 caracteres. Conter letras e números.             |
| Confirmar senha | checkPassword | String, mais de 10 caracteres. Conter letras e números. Ser igual ao password. |

## Tela 03 - CriarNovaContaSucesso

<p align="center"><img src="https://i.imgur.com/0c2FBAi.png" alt="tela"></p>

## Tela 04 - Entrar

<p align="center"><img src="https://i.imgur.com/57T9j6Z.png" alt="tela"></p>

Campos de preenchimento:

| Nome do Campo |    ID    |                          Tipo                           |
| :-----------: | :------: | :-----------------------------------------------------: |
|     Nome      | username |             String, menos de 63 caracteres.             |
|     Senha     | password | String, mais de 10 caracteres. Conter letras e números. |

## Tela 05 - Conta

<p align="center"><img src="https://i.imgur.com/xHoxhzs.png" alt="tela"></p>

Campos de preenchimento:

|  Nome do Campo  |      ID       |                                          Tipo                                           |
| :-------------: | :-----------: | :-------------------------------------------------------------------------------------: |
|      Nome       |   username    |                             String, menos de 63 caracteres                              |
|      Email      |     email     |                      String, menos de 63 caracteres. Email válido.                      |
|      Senha      |   password    |                 String, mais de 10 caracteres. Conter letras e números.                 |
| Confirmar senha | checkPassword |     String, mais de 10 caracteres. Conter letras e números. Ser igual ao password.      |
|   Senha senha   | lastPassword  | String, mais de 10 caracteres. Conter letras e números. Ser igual ao password anterior. |

## Tela 06 - Dashboard

<p align="center"><img src="https://i.imgur.com/xmRy6Pq.png" alt="tela"></p>

## Tela 07 - AdicionarCidade

<p align="center"><img src="https://i.imgur.com/9wkzZJ7.png" alt="tela"></p>

Campos de preenchimento:

|    Nome do Campo    |       ID        |              Tipo               |
| :-----------------: | :-------------: | :-----------------------------: |
| Procurar uma cidade | citySearchInput | String, menos de 86 caracteres. |

## Tela 08 - ClimaCidade

<p align="center"><img src="https://i.imgur.com/6PpWFXq.png" alt="tela"></p>

## Tela 09 - NotasCidade

<p align="center"><img src="https://i.imgur.com/e2Qw5lA.png" alt="tela"></p>

## Tela 10 - NotaCidade

<p align="center"><img src="https://i.imgur.com/vzMKQj0.png" alt="tela"></p>

|            Nome do Campo             |     ID     |               Tipo                |
| :----------------------------------: | :--------: | :-------------------------------: |
| Nota (Retangulo grande com rabiscos) |  cityNote  | String, menos de 2047 caracteres. |
|               Visitas                | cityVisits |              Number               |

# Matriz CRUD

|       Funcionalidade \ Entidade        | Usuário | Cidade | Nota  |
| :------------------------------------: | :-----: | :----: | :---: |
|            Criar uma Conta             |    C    |        |       |
|          Entrar em uma Conta           |    R    |        |       |
|            Editar uma Conta            |    U    |        |       |
|           Deletar uma Conta            |    D    |        |       |
|             Sair da Conta              |         |        |       |
|            Pesquisar Cidade            |         |        |       |
|            Adicionar Cidade            |         |   C    |       |
|           Selecionar Cidade            |         |   R    |       |
|             Salvar Cidades             |         |   U    |       |
|             Excluir Cidade             |         |   D    |       |
|        Excluir todas as Cidades        |         |   D    |       |
|               Criar Nota               |         |        |   C   |
|              Acessar Nota              |         |        |   R   |
|              Salvar Nota               |         |        |   U   |
|              Deletar Nota              |         |        |   D   |
|          Alerta Meteorológico          |         |        |       |
|      Alerta de Exclusão de Conta       |         |        |       |
| Alerta de Exclusão de Todas as Cidades |         |        |       |

# Matriz Perfil

|        Funcionalidade \ Perfil         | Visitante | Usuário |
| :------------------------------------: | :-------: | :-----: |
|            Criar uma Conta             |     X     |         |
|          Entrar em uma Conta           |     X     |         |
|            Editar uma Conta            |           |    X    |
|           Deletar uma Conta            |           |    X    |
|             Sair da Conta              |           |    X    |
|            Pesquisar Cidade            |     X     |    X    |
|            Adicionar Cidade            |     X     |    X    |
|           Selecionar Cidade            |     X     |    X    |
|             Salvar Cidades             |           |    X    |
|             Excluir Cidade             |     X     |    X    |
|        Excluir todas as Cidades        |     X     |    X    |
|               Criar Nota               |           |    X    |
|              Acessar Nota              |           |    X    |
|              Salvar Nota               |           |    X    |
|              Deletar Nota              |           |    X    |
|          Alerta Meteorológico          |     X     |    X    |
|      Alerta de Exclusão de Conta       |           |    X    |
| Alerta de Exclusão de Todas as Cidades |     X     |    X    |

# Funcionais

| Identificação |                  Nome                  | Complexidade | Estabilidade |
| :-----------: | :------------------------------------: | :----------: | :----------: |
|     RF01      |            Criar uma Conta             |    Média     |    Média     |
|     RF02      |          Entrar em uma Conta           |    Média     |     Alta     |
|     RF03      |            Editar uma Conta            |    Média     |    Média     |
|     RF04      |           Deletar uma Conta            |    Média     |    Média     |
|     RF05      |             Sair da Conta              |    Média     |    Média     |
|     RF06      |            Pesquisar Cidade            |     Alta     |    Média     |
|     RF07      |            Adicionar Cidade            |     Alta     |    Média     |
|     RF08      |           Selecionar Cidade            |    Baixa     |     Alta     |
|     RF09      |             Salvar Cidades             |    Média     |    Média     |
|     RF10      |             Excluir Cidade             |    Média     |     Alta     |
|     RF11      |        Excluir todas as Cidades        |    Média     |     Alta     |
|     RF12      |               Criar Nota               |    Média     |     Alta     |
|     RF13      |              Acessar Nota              |    Média     |     Alta     |
|     RF14      |              Salvar Nota               |    Média     |     Alta     |
|     RF15      |              Deletar Nota              |    Média     |     Alta     |
|     RF16      |          Alerta Meteorológico          |     Alta     |    Média     |
|     RF17      |      Alerta de Exclusão de Conta       |    Baixa     |     Alta     |
|     RF18      | Alerta de Exclusão de Todas as Cidades |    Baixa     |     Alta     |

# Não Funcionais

| Identificação |                                               Descrição                                                | Complexidade | Estabilidade |
| :-----------: | :----------------------------------------------------------------------------------------------------: | :----------: | :----------: |
|     RNF01     |                                            Utilizar Nodejs                                             |    Média     |     Alta     |
|     RNF02     |                                             Utilizar React                                             |    Média     |     Alta     |
|     RNF03     |                                        O app deverá ser um PWA                                         |     Alta     |     Alta     |
|     RNF04     |                        Obter score maior que 90 no [Web Dev](https://web.dev/)                         |     Alta     |     Alta     |
|     RNF05     | Obter score maior que 90 no [Google Insights](https://developers.google.com/speed/pagespeed/insights/) |     Alta     |     Alta     |

# Casos de Uso

> Falta adicionar