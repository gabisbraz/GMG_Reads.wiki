## Diagrama de Classes
 
![image](https://github.com/gabisbraz/GMG_Reads/assets/96640975/7daed8a4-2b52-473b-b897-bba1a05be257)

## Dicionário do modelo
1. Livro: Representa um livro disponível.
2. Cliente: Representa um cliente.
3. Pedido: Representa um pedido feito pelo cliente.
4. Autor: Representa um autor de livros.

## Associações entre as classes
 
1. Associação entre Livro e Autor: um ou muitos autores publicam zero ou muitos livros.
2. Associação entre Pedido e Livro: um pedido contém um ou muitos livros.
3. Associação entre Pedido e Cliente: um cliente faz zero ou muitos pedidos.

## Atributos das classes
### Cliente
- Nome completo
- Email
- Tipo de conta
- Endereço
- Informações de pagamento
### Autor
- Livros publicados
### Pedido
- Data do pedido
- Código do pedido
- Valor total
- Produtos
### Livro
- Título
- Ano de publicação
- Autor
- ISBN

## Relacionamentos de agregação
1. Associação de agregação entre Cliente e Autor: O autor é um cliente do tipo "Autor", e tem permissão (se concedida) para publicar o livro