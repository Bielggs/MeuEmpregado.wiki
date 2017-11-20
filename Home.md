# Diagrama de casos de uso
![](https://github.com/Bielggs/MeuEmpregado/blob/master/WebContent/Diagramas/Caso%20de%20uso%20projeto.png)



### Descrição de casos de uso

###  CSU01 Anexar Imagem

 Ator: Usuário.

Descrição: Indica as etapas de como cadastrar um modelo no sistema.

Fluxo principal

1.  Usuário seleciona AnexarImagem

1.  Sistema apresenta os tipos de documentos.

1.  Usuário seleciona o tipo de documento desejado

1.  Usuário clica em Procurar.

1.  Sistema exibe a tela de escolher arquivo a carregar.

1.  Usuário seleciona a imagem desejada.

1.  Sistema executa o CSU04.

1.  Usuário clica em salvar.

1.  Sistema exibe a mensagem "Documento Salvo".

1.  Sistema exibe os documentos já cadastrados.

1.  Caso de uso se encerra;

###  Fluxo Alternativo(6) Imagem não suportada.
 a)	O sistema exibe a mensagem "Imagem não suportada" b)	Retorna ao passo (5).

 

### CSU02 Pesquisar Documento

Ator: Usuário.

Descrição: Indica as etapas de como cadastrar um modelo no sistema.

### Fluxo principal

1. Usuário seleciona Pesquisar documentos.

1. Sistema exibe a tela.

1. Sistema carrega os tipos de documentos.

1. Usuário seleciona o documento desejado.

1. Usuário clica em pesquisar.

1. Sistema executa o CS03.

1. Caso de uso se encerra.

### Fluxo Alternativo(5) Documento não encontrado.

a)	O sistema exibe a mensagem “Documento não encontrado" b)	Retorna ao passo (4).

 

### CSU03 Listar Documento

Ator: Usuário.

Descrição: Indica as etapas de como cadastrar um modelo no sistema.

### Fluxo principal

1. Sistema carrega os tipos de documentos.

1. Sistema lista os documentos pesquisados.

1. Caso de uso se encerra.

1. CSU04 Exibir Documento.

Ator: Usuário.

Descrição: Indica as etapas de como cadastrar um modelo no sistema.

### Fluxo principal

Sistema carrega os documento.
Sistema exibe documento.
Caso de uso se encerra.




### Descrição de casos de uso (Fase especificação)

### CSU01 Anexar Imagem

1. Usuário seleciona AnexarImagem.

1. Sistema apresenta os tipos de documento. Acionando o método Tipodocumento.Listar();

1. Usuário seleciona o tipo de documento desejado.

1. Usuário clica em Procurar. Acionando o método Servlet.doPost() & Facade.CarregarImagem();

1. Sistema exibe a tela de escolher arquivo a carregar.

1. Usuário seleciona a imagem desejada.

1. Sistema exibe a imagem. Acionando o método Servlet.doPost.carregarImagem();

1. Usuário clica em salvar. Acionando o método Servlet.SalvarImagem();

1. Sistema exibe a mensagem "Documento Salvo".

1. Sistema exibe os documentos já cadastrados. Acionando o método Servlet.DocCadastrados();

1. Caso de uso se encerra;
