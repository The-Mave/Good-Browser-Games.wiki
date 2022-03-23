# 8. Casos de uso

A figura a seguir apresenta o diagrama de casos de uso:

![](https://cdn.discordapp.com/attachments/943302835418824736/955975990838972468/Casos_de_Uso.jpg)

# Descrição do Cliente

## 8.1. Afiliação do cliente

**Nome do caso de uso:** Afiliar-se

**Resumo:** Usuário faz cadastro na página.

**Pré-condições:**
* Dados do usuário

**Pós-condições:**
* O usuário pode obter informações e realizar funções disponíveis para o seu nível de acesso.

**Fluxo principal:** 

1.	Usuário acessa o sistema;
2.	Sistema mostra as opções da tela inicial;
3.	Usuário seleciona a opção de cadastro;
4.	Sistema mostra formulário a ser preenchido;
5.	Usuário preenche formulário com os dados requeridos e envia;
6.	Sistema faz verificação dos campos, notifica confirmação;
7.	Usuário clica para continuar;
8.	Sistema redireciona para a tela da plataforma;


**Fluxos alternativos:**

#### (Preenchimento de dado(s) incompleto(s))
a)	Sistema exibe os dados que faltam preencher no formulário;
b)	Volta ao passo 4.

#### (Preenchimento de dado(s) inválidos(s))
a)	Sistema exibe os dados inválidos no formulário;
b)	Volta ao passo 4.



## 8.2. Usuário avalia jogos

**Nome do caso de uso:** Avaliar jogos

**Resumo:** Usuário faz avaliação de um jogo com um estrelas e/ou comentário.

**Pré-condições:**
* Usuário deve já deve ser cadastrado no sistema.

**Pós-condições:**
* A avaliação do usuário poderá ser visualizada por outros usuários.

**Fluxo principal:** 

1.	Usuário busca/acessa um jogo;
2.	Sistema exibe informações do jogo e algumas opções;
3.	Usuário seleciona opção de fazer avaliação do jogo;
4.	Sistema exibe uma tela onde o usuário pode fazer um comentário e avaliar com estrelas;
5.	Usuário faz preenchimento da avaliação com comentário e estrelas e seleciona para confirmar;
6.	Sistema verifica se as estrelas foram preenchidas e manda mensagem de confirmação;
7.	Sistema exibe a tela do jogo novamente;


**Fluxos alternativos:**

#### (Preenchimento de dado(s) incompleto(s))
a)	Sistema exibe que as estrelas devem ser preenchidas;
b)	Volta ao passo 4.


## 8.3. Usuário classifica avaliações

**Nome do caso de uso:** Classificar avaliações 

**Resumo:** Usuário classifica avaliações de outros usuários como úteis ou não.

**Pré-condições:**
* Usuário deve já deve ser cadastrado no sistema.

**Pós-condições:**
* A classificação do usuário poderá ser visualizada por outros usuários.

**Fluxo principal:** 

1.	Usuário busca/acessa um jogo;
2.	Sistema exibe informações do jogo e algumas opções;
3.	Usuário seleciona como útil ou não um comentário na página;
4.	Sistema manda mensagem de confirmação;


-----------------------------------------------------------------------

# Descrição do Administrador

## 8.1. Afiliação do administrador

**Nome do caso de uso:** Afiliar-se

**Resumo:** Administrador faz cadastro na página.

**Pré-condições:**
* Dados do administrador

**Pós-condições:**
* O administrador pode obter informações e realizar funções disponíveis para o seu nível de acesso.

**Fluxo principal:** 

1.	Administrador acessa o sistema;
2.	Sistema mostra as opções da tela inicial;
3.	Administrador seleciona a opção de cadastro;
4.	Sistema mostra formulário a ser preenchido;
5.	Administrador preenche formulário com os dados requeridos e envia;
6.	Sistema faz verificação dos campos, notifica confirmação;
7.	Administrador clica para continuar;
8.	Sistema redireciona para a tela da plataforma;


**Fluxos alternativos:**

#### (Preenchimento de dado(s) incompleto(s))
a)	Sistema exibe os dados que faltam preencher no formulário;
b)	Volta ao passo 4.

#### (Preenchimento de dado(s) inválidos(s))
a)	Sistema exibe os dados inválidos no formulário;
b)	Volta ao passo 4.

## 8.2. Administrador gera relatórios

**Nome do caso de uso:** Gerar relatórios

**Resumo:** Administrador gera relatórios com os dados dos jogos.

**Pré-condições:**
* Administrador deve estar cadastrado.

**Pós-condições:**
* O administrador terá um relatório com as informações solicitadas.

**Fluxo principal:** 

1.	Administrador realiza login no sistema;
2.	Sistema mostra as opções da tela inicial;
3.	Administrador seleciona opções de Gerar Relatório;
4.	Sistema solicita categorias e datas para filtrar no relatório;
5.	Administrador preenche as informações e envia;
6.	Sistema faz verificação dos campos, notifica confirmação;
7.	Administrador clica para continuar;
8.	Sistema gera relatório e exibe na tela;


**Fluxos alternativos:**

#### (Preenchimento de dado(s) incompleto(s))
a)	Sistema exibe que é necessário selecionar categoria e data para o relatório;
b)	Volta ao passo 4.

#### (Preenchimento de dado(s) inválidos(s))
a)	Sistema exibe os dados inválidos;
b)	Volta ao passo 4.



## 8.3. Administrador cadastra jogos

**Nome do caso de uso:** Cadastrar jogos

**Resumo:** Administrador cadastra novos jogos.

**Pré-condições:**
* Administrador deve estar cadastrado e deve existir pelo menos uma categoria.

**Pós-condições:**
* O administrador terá cadastrado um jogo.

**Fluxo principal:** 

1.	Administrador realiza login no sistema;
2.	Sistema mostra as opções da tela inicial;
3.	Administrador seleciona opções de Cadastrar Jogo;
4.	Sistema solicita preenchimento das informações do jogo e sua categoria em um formulário;
5.	Administrador preenche as informações do formulário e envia;
6.	Sistema faz verificação dos campos, notifica confirmação;
7.	Administrador clica para continuar;
8.	Sistema cadastra o jogo;


**Fluxos alternativos:**

#### (Preenchimento de dado(s) incompleto(s))
a)	Sistema exibe os dados que faltam preencher no formulário;
b)	Volta ao passo 4.

#### (Preenchimento de dado(s) inválidos(s))
a)	Sistema exibe os dados inválidos no formulário;
b)	Volta ao passo 4.


## 8.4. Administrador cadastra categoria

**Nome do caso de uso:** Cadastrar categoria

**Resumo:** Administrador cadastra nova categoria.

**Pré-condições:**
* Administrador deve estar cadastrado.

**Pós-condições:**
* O administrador terá cadastrado uma categoria.

**Fluxo principal:** 

1.	Administrador realiza login no sistema;
2.	Sistema mostra as opções da tela inicial;
3.	Administrador seleciona opções de Cadastrar Categoria;
4.	Sistema solicita nome da categoria;
5.	Administrador preenche o nome e envia;
6.	Sistema faz verificação do campo, notifica confirmação;
7.	Administrador clica para continuar;
8.	Sistema cadastra a categoria;


**Fluxos alternativos:**

#### (Preenchimento de dado(s) inválidos(s))
a)	Sistema exibe os dados inválidos no formulário;
b)	Volta ao passo 4.