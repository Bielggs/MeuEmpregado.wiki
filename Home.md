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

a)	O sistema exibe a mensagem “Documento não encontrado" 
b)	Retorna ao passo (4).

 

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



### Diagrama de sequência

![](https://github.com/Bielggs/MeuEmpregado/blob/master/WebContent/Diagramas/diag%20seq.png)

### Descrição de casos de uso (Fase especificação)

### CSU01 Anexar Imagem

1. Usuário seleciona AnexarImagem.

2. Sistema apresenta os tipos de documento. Acionando o método Tipodocumento.Listar();

3. Usuário seleciona o tipo de documento desejado.

4. Usuário clica em Procurar. Acionando o método DocumentoMB.Carregar();

5. Sistema exibe a tela de escolher arquivo a carregar.

6. Usuário seleciona a imagem desejada.

7. Sistema exibe a imagem. Acionando o método DocumentoMB.carregarImagem();

8. Usuário clica em salvar. Acionando o método DocumentoMb.SalvarAction();

9. Sistema exibe a mensagem "Documento Salvo".

10. Sistema exibe os documentos já cadastrados. Acionando o método DocumentoMB.DocCadastrados();

11. Caso de uso se encerra;

### Diagrama de pacotes

![](https://github.com/Bielggs/MeuEmpregado/blob/master/WebContent/Diagramas/Diagrama%20de%20pacotes%20projeto.png)

### Diagrama de classes 

![](https://github.com/Bielggs/MeuEmpregado/blob/master/WebContent/Diagramas/doagrama%20de%20classes.png)

### Diagrama de Entidade Relacionamento (DER)

![](https://github.com/Bielggs/MeuEmpregado/blob/master/WebContent/Diagramas/Derrrrr.PNG)

