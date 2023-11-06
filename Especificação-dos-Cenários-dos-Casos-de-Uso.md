## Diagrama de Casos de Uso
![image](https://github.com/gabisbraz/GMG_Reads/assets/96640975/b8d9a33f-662a-4750-90ec-5b87f0259c9c)


## Descrição da situação
O estudo de caso constitui-se de uma loja de livros que precisa de uma aplicação web / mobile para servir como loja virtual. Após o levantamento de requisitos inicial desse sistema, os analistas chegaram à seguinte lista de requisitos funcionais: 

**R1.** O sistema deve permitir a compra de livros disponíveis em estoque pela loja.
 
**R2.** O sistema deve permitir que o cliente adicione livros no carrinho de compra.

**R3.** O sistema deve permitir que o cliente categorize livros como "desejado" (lista de desejo). 
  
**R4.** O sistema deve manter informações cadastrais sobre os livros.
 
**R5.** O sistema deve permitir que os clientes realizem avaliações e comentários sobre os livros.
  
**R6.** O sistema deve se comunicar com a Instituição financeira para informar transações realizadas pelos clientes. 
 
**R7.** O sistema deve se comunicar com a Logística para informar o status da compra. 

--- 
 
## Regras do Negócio
Algumas regras iniciais do negócio também foram identificadas para o sistema. Essas regras são descritas a seguir:

#### Indicações de livros (RN01)
* **Descrição:** Um cliente, apenas conseguirá ter acesso a indicações de livros individuais, quando tiver adicionado a partir de 1 livro em sua lista de desejo ou carrinho de compra.
  
#### Finalizar o carrinho de compras (RN02)
* **Descrição:** O(s) livro(s) deve(m) estar disponível(eis) no estoque da loja, caso contrário um aviso deve aparecer ao cliente indicando a impossibilidade de compra daquele artigo.
 
#### Criação de conta (RN03)
* **Descrição:** Um email não pode ser utilizado em mais de uma conta.
 
#### Registrar um livro (RN04)
* **Descrição:** O autor não pode registrar um livro que já existe no banco de dados.
 
#### Cancelamento do pedido (RN05)
* **Descrição:** O pedido não pode ser cancelado se o livro saiu para a entrega
 
---

## Documentação do MCU

Nessa aplicação, o analista identificou e documentou os seguintes atores: 

* **Cliente:** indivíduo que utilizará o sistema para compra de livros e controle de leituras.
* **Autor:** além de leitor, é também responsável por publicar novos livros (de sua autoria).
* **Instituição financeira:** é responsável pelo método de pagamento do cliente e o pagamento do autor.
* **Logística:** fornece dados sobre estoque e é responsável pelas etapas, desde a disponibilidade do livro até o transporte dele ao cliente. 

### Descrição de Casos de Uso

[Clique aqui para visualizar os Casos de Uso!](https://github.com/gabisbraz/GMG_Reads/files/13272665/Especificacao.Caso.de.Uso.docx.pdf)

[Clique aqui para visualizar os Casos de Uso!2](https://docs.google.com/document/d/1twbmwFbBl7YfKbvNJD0uxoH9e7MsGW7P/edit?usp=drive_link&ouid=109925733481011779278&rtpof=true&sd=true)