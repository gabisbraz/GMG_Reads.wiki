## Diagrama de Classes
 
![image](https://github.com/gabisbraz/GMG_Reads/assets/96640975/27633b35-e029-4e83-a497-5bc6bd2f48ef)

## Dicionário do modelo
1. Livro: Representa um livro disponível.
2. Cliente: Representa um cliente.
3. Pedido: Representa um pedido feito pelo cliente.
4. Autor: Representa um autor de livros.
5. Pagamento: Representa os dados do pagamento do pedido.
6. Editora: Representa a editora a qual um livro pertence.
7. Avaliação: Representa a nota e comentários feitos por clientes de um determinado livro.
8. Item Pedido: Os produtos (livros) que um pedido contém.

## Associações entre as classes
1. Associação entre Livro e Autor: um autor escreve um ou muitos livros.
2. Associação entre Livro e Editora: uma editora publica um ou muitos livros.
3. Associação entre Pedido e Cliente: um cliente realiza zero ou muitos pedidos.
4. Associação entre Pedido e Pagamemto: um pedido gera um pagamento.
5. Associação entre Pedido e ItemPedido: um pedido contém 1 ou muitos ItensPedido.
6. Associação entre ItemPedido e Livro: um ou muitos ItemPedido é um livro.
7. Associação entre Pedido e Cliente: um cliente faz zero ou muitos pedidos.
8. Associação entre Livro e Avaliação: um livro tem zero ou muitas avaliações.

## Atributos das classes
### Cliente
- ID
- Nome completo
- Email
- Tipo de conta
- Endereço
- Informações de pagamento
- CarrinhoDeCompras
- ID Pedidos
### Autor
- EditoraID
- Nome
- Livros publicados
### Pedido
- ID
- Data
- Itens
- ID Cliente
- StatusPedido
### Livro
- Título
- Preço
- Autor
- ISBN
- Estoque
### Pagamento
- TipoDePagamento
- Valor
- ID Pedido
### Avaliação
- Livro
- Avaliação
- Comentário
- ID Cliente
### Item Pedido
- Quantidade
- Livro
### Editora
- Editora ID
- Nome
- Livros Publicados

## Relacionamentos de agregação
1. Associação de agregação entre Cliente e Autor: O autor é um cliente do tipo "Autor", e tem permissão para publicar um ou mais livro.
2. Associação de composição entre Pedido e ItemPedido: O Pedido contém um ou mais itens que são livros.