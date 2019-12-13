 # VGIT
 

### Versão 1.0
 
 
### Histórico da Revisão
Data | Versão | Descrição | Autor
-----|--------|-----------|-----
13 de dezembro de 2019 | 1.0 | Versão Inicial |Adriano Montezano Grams e Lucas Mulling

## Índice Analítico
* Introdução
* Representação de Arquitetura
* Objetivos de Arquitetura e Restrições
* Visualização de Casos de Uso
* Visualização do Processo
* Visualização da Implantação
* Visualização de Implementação
* Tamanho e Desempenho
* Qualidade

##  Introdução

### Finalidade
A finalidade do sistema vgit é prover uma interface de usuário amigável para quem for utilizar as funcionalidades do git, além de uma geração de um log para futuras consultas de ações feitas anteriormente pelo usuário.
### Escopo
O escopo do vgit vai da implementação de algumas funcionalidade do git(add, commit, init, clone, push) e um log do sistema com todas a ações feitas pelo usuário.

## Representação de Arquitetura
A arquitetura construída para o vgit é semelhante ao MVC convencional, com model, view e interface, porém com algumas alterações para se adequar melhor ao sistema em si.

![Diagrama](https://github.com/adrianograms/vgit/blob/master/enterprise_waste_of_time/waste_of_fucking_time.jpeg)

##  Objetivos de Arquitetura e Restrições
O objetivo da arquitetura usada/construída é suprir todas as funcionalidade inicialmente planejadas para o sistema, que inclui as funcionalidade implementadas do git. Devido a cada funcionalidade do sistema ser auto-contida, tirando o log, todas essas funcionalidade podem ser colocadas em uma mesma classe, sendo apenas funções dessa classe. A única exceção é o log e as exceções(que são universais para todas as funções), essas foram colocadas em classes separadas devido a essa maior relação com as funções da classe repository(a qual contém as funcionalidade implementadas).
## Visualização de Casos de Uso
Devido a grande similaridade entre cada processo de cada função do sistema, um caso de uso geral foi criado, o qual abrange todos os casos de uso, com algumas particularidade para cada um deles.
* Init
* Clone
* Add
* Commit
* Push
* Log
### Descrições Significativas de Caso de Uso/Caso de uso geral
1. O usuário seleciona a funcionalidade desejada

2. O usuário seleciona o diretório que deseja aplicar a funcionalidade

    1. Se for um init ou clone qualquer diretório é válido e o processo finaliza aqui.

    2. Se for outra funcionalidade deve selecionar um diretório válido, com o arquivo .git nele

          1. Se a função for add o processo finaliza por aqui

3. O usuário deve informar quem é o commiter e o autor (email e nome de usuário) e qual a branch a qual ele irá realizar a operação
    1. Se for um commit o usuário deve informar uma mensagem, e isso finaliza o processo aqui.
4. O usuário deve informar seu usuário e senha para realizar o push. 
5. Por fim se tudo ocorreu de forma correta se deve gerar o log da transação e armazenar no arquivo de log.


**Fluxo Alternativo**:

2.1.1 Se o clone for para um repositório inexistente uma exceção deve ser lançada.

2.5 Se o diretório onde se realizar as operações add, commit e push não for válido uma exceção deve ser lançada.

5.1 Se as informações de usuário e/ou senha estiverem incorretos uma exceção deve ser lançada.

## Visão Geral
* **Interface**

    Contém as classes que farão a parte de visualização para o usuário de forma que ele possa interagir com o sistema.
* **Control**

    Faz a integração das funcionalidade do repository com a geração do log e o tratamento de exceções, além de ser o meio termo entre essas integração com a parte de interface do sistema.
* **Error**

    Tem as funções para tratar os erros lançados pelas funcionalidade do repository.
* **Repository**

    Tem as funcionalidade do git implementadas para o uso do usuário
* **History**

    Contém as classes e funcionalidade referentes a geração e o mantimento dos logs gerados pelo uso do usuário, pode se dizer que é a parte de pertinência do sistema.

## Visualização do Processo 
Todas as funcionalidade do vgit são independentes entre si, exceto o log, o que torna cada processo autocontido e não interferindo nos outros, mesmo que alguns sejam sequências de outros, como o add, commit e push que são processos sequenciais, mas são executados individualmente. Mas mesmo com essa ligação entre essas funcionalidades elas ainda podem ser executadas sem erros sem a execução das anteriores, isso depende da intenção do usuário.

A única exceção é log que depende da funcionalidade executada. O log sempre será executado após uma das funcionalidades seja executado para manter o histórico. 

## Visualização da Implantação
O sistema vgit é desktop e necessita apenas do python 3 e da biblioteca pygit2 (para produção) e está disponível para Windows 10 e GNU/Linux.

## Visualização de Implementação
Todo o software do servidor reside em uma única camada.  O cliente navegador fornece uma camada de acesso secundária.
## Tamanho e Desempenho
O vgit é um software extremamente leve e rápido, devido a sua simples implementação. A maior demora nos processos se dá devido a velocidade de internet do usuário
## Qualidade
O vgit possui uma interface simples e autoexplicativa que torna fácil o uso, porém o usuário deve saber como funciona o git para poder utilizar o sistema da melhor forma



