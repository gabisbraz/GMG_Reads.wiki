## Diagrama de Classes de Uso
![image](https://github.com/gabisbraz/GMG_Reads/assets/96640975/7ffa436a-d747-43b7-bcdf-91d3a71409f5)

## Descrição da situação
O estudo de caso constitui-se de uma loja de livros que precisa de uma aplicação web / mobile para servir como loja virtual. Após o levantamento de requisitos inicial desse sistema, os analistas chegaram à seguinte lista de requisitos funcionais: 

**R1.** O sistema deve permitir a compra de livros disponíveis em estoque pela loja.
 
**R2.** O sistema deve permitir que o cliente adicione livros no carrinho de compra.

**R3.** O sistema deve permitir que o cliente categorize livros como "desejado" (lista de desejo). 
  
**R4.** O sistema deve manter informações cadastrais sobre os livros.
 
**R5.** O sistema deve permitir que os clientes realizem avaliações e comentários sobre os livros.
 
**R6.** O sistema deve se comunicar com o Sistema de validação de cadastro para obter informações dos clientes para manter o histórico de compras.
 
**R7.** O sistema deve se comunicar com o Sistema financeira para informar transações realizadas pelos clientes. 
 
**R7.** O sistema deve se comunicar com a Logística para informar o status da compra. 

--- 
 
## Regras do Negócio
Algumas regras iniciais do negócio também foram identificadas para o sistema. Essas regras são descritas a seguir:

#### Indicações de livros (RN01)
* **Descrição:** Um cliente, apenas conseguirá ter acesso a indicações de livros individuais, quando tiver adicionado a partir de 1 livro em sua lista de desejo ou carrinho de compra.
  
#### Finalizar o carrinho de compras (RN02)
* **Descrição:** O(s) livro(s) deve(m) estar disponível(eis) no estoque da loja, caso contrário um aviso deve aparecer ao cliente indicando a impossibilidade de compra daquele artigo. Além disso, as informações de pagamento e cadastro de cliente devem estar preenchidas.

#### Aprovação da compra (RN03) 
* **Descrição:** A compra só deve ser aprovada quando o sistema financeiro verificar que os dados fornecidos do cliente e cartão são válidos.
 
#### Criação de conta (RN04)
* **Descrição:** Um email não pode ser utilizado em mais de uma conta.
 
#### Registrar um livro (RN05)
* **Descrição:** O autor não pode registrar um livro que já existe no banco de dados.
 
#### Cancelamento do pedido (RN06)
* **Descrição:** O pedido não pode ser cancelado se o livro saiu para a entrega

#### Preparo dos produtos pela logística (RN07)
* **Descrição:** Os produtos só são separados quando a Logística recebe a validação do pagamento pelo Sistema Financeiro.

  
---

## Documentação do MCU

Nessa aplicação, o analista identificou e documentou os seguintes atores: 

* **Cliente:** indivíduo que utilizará o sistema para compra de livros e controle de leituras.
* **Autor:** além de leitor, é também responsável por cadastrar novos livros (de sua autoria).
* **Sistema de Validação de Cadastro:** este sistema legado é responsável por fornecer informações cadastrais sobre os clientes.  
* **Sistema de Financeiro:** este sistema legado tem interesse em obter informações referentes aos métodos de pagamento dos clientes para realizar o controle de pedidos.
* **Logística:** fornece dados sobre estoque e é responsável pelas etapas, desde a disponibilidade do livro até o transporte dele ao cliente. 

### Descrição de Casos de Uso
 
#### Cliente
 
**1. Colocar o livro na lista de desejo (CSU00)**
   - **Sumário →** O cliente adiciona um livro na lista de desejo
   - **Ator Primário →** Cliente
   - **Pré-condições:**
     - O cliente deve estar registrado no sistema (log in)
     - O livro deve existir no banco de dados
   - **Fluxo Principal:**
     1. O leitor seleciona o livro desejado
     2. Leitor adiciona o livro a lista
   - **Pós-condições:** O livro foi inserido na lista de desejo

**2. Adicionar Avaliação (CSU01)**
   - **Sumário →** O cliente avalia o livro
   - **Ator primário →** Cliente
   - **Fluxo Principal:**
     1. O cliente seleciona o livro
     2. O cliente adiciona uma avaliação
     3. O sistema registra a avaliação
   - **Pós-condição:** O livro é avaliado

**3. Visualizar recomendações (CSU02)**
   - **Sumário →** O cliente visualiza suas recomendações
   - **Ator primário →** Cliente
   - **Fluxo Principal:**
     1. O sistema gera uma lista de recomendações com base nos livros da lista de desejo ou carrinho de compra
     2. O cliente escolhe um gênero o qual deseja visualizar recomendações
   - **Pós-condição:** É disponibilizado uma lista de livros recomendados
   - **Regras de Negócio:** Um cliente, apenas conseguirá ter acesso a indicações de livros individuais, quando tiver adicionado a partir de 1 livro em sua lista de desejo ou carrinho de compra (RN01)

**4. Adicionar Livro no Carrinho de Compras (CSU03)**
   - **Sumário →** O cliente adiciona o livro selecionado no carrinho de compras
   - **Ator primário →** Cliente
   - **Pré-condições:**
     - O cliente deve estar registrado no sistema (Sistema de validação de cadastro)
     - O livro deverá estar disponível na loja (Logística)
   - **Fluxo Principal:**
     1. O cliente seleciona o livro que deseja comprar
     2. Adiciona o livro ao carrinho
   - **Pós-condição:** O livro é adicionado no carrinho de compras
   - **Regras de Negócio:** O(s) livro(s) deve(m) estar disponível no estoque da loja, caso contrário um aviso deve aparecer ao cliente indicando a impossibilidade de compra daquele artigo. Além disso, as informações de pagamento e cadastro de cliente devem estar preenchidas (RN02)

**5. Realizar pedido (CSU04)**
   - **Sumário →** O cliente finaliza e paga sua compra
   - **Ator primário →** Cliente
   - **Ator secundário →** Logística
   - **Ator terciário →** Sistema Financeiro
   - **Pré-condições:**
     - O livro está disponível no estoque da loja
     - O livro foi adicionado no carrinho de compras
     - As informações de pagamento foram preenchidas
   - **Fluxo Principal:**
     1. O cliente seleciona “Finalizar a compra”
     2. O cliente adiciona as informações do pagamento
     3. O cliente confirma as informações
     4. O pedido é realizado e mandado para aprovação no Sistema Financeiro
   - **Pós-condição:** A compra é finalizada e o cliente é direcionado para acompanhar o status do pedido

**6. Cancelar o Pedido (CSU05)**
   - **Sumário →** O cliente cancela o pedido feito
   - **Ator primário →** Cliente
   - **Ator secundário →** Logística
   - **Ator terciário →** Sistema Financeiro
   - **Pré-condições:**
     - Um pedido foi feito e aprovado
     - O livro não saiu para a entrega
   - **Fluxo Principal:**
     1. É enviada uma solicitação de cancelamento do pedido
     2. O sistema Financeiro verifica o estado do pedido
     3. Realiza o cancelamento do pedido
     4. Reembolsa o valor do pedido ao cliente
   - **Fluxo Alternativo (2):** O pedido já saiu pra entrega e não pode ser cancelado
     - Logística avisa o cliente que o pedido não pode ser cancelado
   - **Pós-condição:** O pedido é cancelado
   - **Regras de Negócio:** O pedido não pode ser cancelado se o livro saiu para a entrega (RN06)

**7. Acompanhar pedido (CSU06)**
   - **Sumário →** Após aprovação da compra, o cliente recebe um protocolo para acompanhar o status de sua compra.
   - **Ator primário →** Cliente
   - **Ator secundário →** Logística
   - **Pré-condições:**
     - Um pedido foi feito e aprovado
     - Logística começa o processo de separação dos produtos
   - **Fluxo Principal:**
     1. O cliente faz o pedido
     2. A compra é aprovada pelo Sistema Financeiro
     3. Logística entra em processo de separação dos produtos
     4. Logística envia um protocolo para o cliente acompanhar o status de seu pedido
   - **Pós-condição:** Cliente monitora o status de sua compra

#### Autor

**1. Publica novo livro no sistema (CSU07)**
   - **Sumário →** O autor adiciona um novo livro no sistema
   - **Ator primário →** Autor
   - **Ator secundário →** Sistema de validação de cadastro
   - **Pré-condições:**
     - A conta utilizada deve ser do tipo autor
   - **Fluxo Principal:**
     1. O autor solicita o publicação de um livro
     2. O autor realiza o preenchimento das informações necessárias para cadastrar o livro
     3. O sistema verifica as informações 
     4. O sistema aprova a publicação do livro
     5. O sistema publica o livro na base de dados
   - **Fluxo alternativo (4):** O sistema não aprovou a publicação do livro
     1. O sistema retorna ao autor que o livro não foi aprovado
     2. O sistema identifica o problema no registro do livro e notifica o autor
     3. Voltar ao passo 2
   - **Pós-condição:** Um novo livro é publicado no sistema
   - **Regras de Negócio:** O autor não pode publicar um livro que já existe no banco de dados (RN05)

#### Logística

**1. Disponibiliza e Atualiza o Status do Pedido (CSU08)**
   - **Sumário →** Logística mostra o status do pedido
   - **Ator primário →** Logística
   - **Pré-condições:**
     - O pedido foi efetuado
   - **Fluxo Principal:**
     1. Logística entra em processo de separação do pedido
     2. Logística disponibiliza o status do pedido ao cliente
   - **Pós-condição:** O sistema mostra o status do pedido

**2. Despachar pedido (CSU09)**
   - **Sumário →** Logística faz o armazenamento e transporte do produto comprado.
   - **Ator primário →** Logística
   - **Ator secundário →** Sistema Financeiro
   - **Pré-condições:**
     - O cliente efetuou a compra
     - O pagamento foi aprovado
   - **Fluxo Principal:**
     1. O cliente realizou a compra.
     2. O pagamento foi aprovado.
     3. Logística recebe o pedido e separa os produtos.
     4. Logística envia protocolo para status do pedido ao cliente.
     5. Logística envia o produto para a transportadora.
     6. Pedido chega na casa do cliente.
   - **Regras de Negócio: Os produtos só são separados quando a Logística recebe a validação do pagamento pelo Sistema Financeiro (RN07)


#### Sistema Financeiro

**1. Validar Pagamento (CSU10)**
   - **Sumário →** O Sistema Financeiro verifica se o meio de pagamento é válido
   - **Ator primário →** Sistema financeiro
   - **Ator secundário →** Cliente
   - **Pré-condições:**
     - O cliente efetuou o pagamento do pedido
   - **Fluxo Principal:**
     1. O cliente insere na plataforma as informações necessárias para compra (número de cartão de crédito/débito)
     2. Sistema Financeiro identifica ou não, se as informações fornecidas são válidas
     3. Caso informações válidas, o cliente recebe um aviso alertando que a compra foi aprovada
   - **Fluxo Alternativo(2):** A compra não foi aprovada
     1. Um aviso é emitido ao cliente informando que algo deu errado em sua compra
     2. Volta a etapa 1
   - **Pós-condição: A compra é faturada e começa a ser preparada para ser despachada para o cliente
   - **Regras de Negócio: A compra só deve ser aprovada quando o sistema Financeiro verificar que os dados fornecidos pwlo cliente e cartão são válidos (RN03)


#### Sistema de Validação de Cadastro

**1. Afiliar um cliente (CSU11)**
   - **Sumário →** O cliente cria uma conta
   - **Ator primário →** cliente
   - **Ator secundário →** Sistema de validação de cadastro
   - **Pré-condições:**
     - Possuir um email válido
   - **Fluxo Principal:**
     1. Cliente seleciona o tipo de conta (Leitor ou Autor)
     2. Preenche as informações pedidas 
     3. Sistema envia um email de confirmação
     4. Cliente confirma o email
     5. Sistema finaliza a criação da conta
   - **Fluxo Alternativo (1):** Cliente seleciona o tipo de conta “Autor”
     1. O cliente precisa aplicar com antecedência em um “programa de autores” e enviar a documentação caso aprovado
     2. Retorna ao passo 2
   - **Pós-condição:** O sistema registrou a conta criada 
   - **Regras de Negócio:** Um email não pode ser utilizado em mais de uma conta (RN04)