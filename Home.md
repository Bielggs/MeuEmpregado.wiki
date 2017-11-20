# Diagrama de casos de uso



### Descrição de casos de uso

###  CSU01 Anexar Imagem

 Ator: Usuário.

Descrição: Indica as etapas de como cadastrar um modelo no sistema.

Fluxo principal

* 1. 1. Usuário seleciona AnexarImagem
* 1. 1. Sistema apresenta os tipos de documentos.
* 1. 1. Usuário seleciona o tipo de documento desejado
* 1. 1. Usuário clica em Procurar.
* 1. 1. Sistema exibe a tela de escolher arquivo a carregar
* 1. 1. Usuário seleciona a imagem desejada
* 1. 1. Sistema executa o CSU04.
* 1. 1. Usuário clica em salvar.
* 1. 1. Sistema exibe a mensagem "Documento Salvo".
* 1. 1. Sistema exibe os documentos já cadastrados.
* 1. 1. Caso de uso se encerra;
* 1. 1. Fluxo Alternativo(6) Imagem não suportada.

* 1. 1. a)	O sistema exibe a mensagem "Imagem não suportada" b)	Retorna ao passo (5).

 

### CSU02 Pesquisar Documento

Ator: Usuário.

Descrição: Indica as etapas de como cadastrar um modelo no sistema.

Fluxo principal

Usuário seleciona Pesquisar documentos.
Sistema exibe a tela.
Sistema carrega os tipos de documentos.
Usuário seleciona o documento desejado.
Usuário clica em pesquisar.
Sistema executa o CS03.
Caso de uso se encerra.
Fluxo Alternativo(5) Documento não encontrado.

a)	O sistema exibe a mensagem “Documento não encontrado" b)	Retorna ao passo (4).

 

### CSU03 Listar Documento

Ator: Usuário.

Descrição: Indica as etapas de como cadastrar um modelo no sistema.

Fluxo principal

Sistema carrega os tipos de documentos.
Sistema lista os documentos pesquisados.
Caso de uso se encerra.
CSU04 Exibir Documento

Ator: Usuário.

Descrição: Indica as etapas de como cadastrar um modelo no sistema.

Fluxo principal

Sistema carrega os documento.
Sistema exibe documento.
Caso de uso se encerra.




### Descrição de casos de uso (Fase especificação)

### CSU01 Anexar Imagem

Usuário seleciona AnexarImagem
Sistema apresenta os tipos de documento. Acionando o método Tipodocumento.Listar();
Usuário seleciona o tipo de documento desejado
Usuário clica em Procurar. Acionando o método Servlet.doPost() & Facade.CarregarImagem();
Sistema exibe a tela de escolher arquivo a carregar
Usuário seleciona a imagem desejada
Sistema exibe a imagem. Acionando o método Servlet.doPost.carregarImagem();
Usuário clica em salvar. Acionando o método Servlet.SalvarImagem();
Sistema exibe a mensagem "Documento Salvo".
Sistema exibe os documentos já cadastrados. Acionando o método Servlet.DocCadastrados();
Caso de uso se encerra;
Diagrama de Classes
