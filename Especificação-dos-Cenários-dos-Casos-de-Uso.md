## Descrição da situação
O estudo de caso constitui-se de uma loja de livros que precisa de uma aplicação web / mobile para servir como loja virtual e rede social de controle de leitura para leitores. Após o levantamento de requisitos inicial desse sistema, os analistas chegaram à seguinte lista de requisitos funcionais: 

**R1.** O sistema deve permitir a compra de livros disponíveis em estoque pela loja.
 
**R2.** O sistema deve permitir que o usuário armazene livros em pastas (categorias): “lidos”, “quero ler”, e “lendo”.
  
**R3.** O sistema deve manter informações cadastrais sobre os livros.
 
**R4.** O sistema deve permitir que os usuários realizem avaliações e comentários sobre os livros.
 
**R5.** O sistema deve se comunicar com o Sistema de cadastro para obter dados cadastrais dos usuários para manter o histórico de compras e leitura.
 
**R6.** O sistema deve se comunicar com o Sistema de Faturamento para informar transações realizadas pelos usuários. 
 
**R7.** O sistema deve se comunicar com o Sistema de Faturamento para informar o status da compra. 

--- 
 
## Regras do Negócio
Algumas regras iniciais do negócio também foram identificadas para o sistema. Essas regras são descritas a seguir:]
 
#### Choque de livros em pastas (RN01)
* **Descrição:** Um livro não pode estar em mais de uma pasta (categoria)
 
#### Indicações de livros (RN02)
* **Descrição:** Um usuário, apenas conseguirá ter acesso a indicações de livros, quando tiver a partir de 10 livros em sua estante de “lidos" e que foram avaliados.
 
#### Adicionar avaliação (RN03)
* **Descrição:** Um usuário só poderá adicionar uma avaliação quando mover o livro para a estante “lidos”.
 
#### Finalizar o carrinho de compras (RN04)
* **Descrição:** O(s) livro(s) deve(m) estar disponível no estoque da loja, caso contrário um aviso deve aparecer ao usuário indicando a impossibilidade de compra daquele artigo. Além disso, as informações de pagamento e cadastro de usuário devem estar preenchidas.

#### Aprovação da compra (RN05) 
* **Descrição:** A compra só deve ser aprovada quando o sistema de faturamento verificar que os dados fornecidos do usuário e cartão são válidos.
 
#### Criação de conta (RN06)
* **Descrição:** Um email não pode ser utilizado em mais de uma conta.
 
#### Registrar um livro (RN07)
* **Descrição:** O autor não pode registrar um livro que já existe no banco de dados.
 
#### Cancelamento do pedido (RN08)
* **Descrição:** O pedido não pode ser cancelado se o livro saiu para a entrega
  
---

## Documentação do MCU

Nessa aplicação, o analista identificou e documentou os seguintes atores: 

* **Usuário:** indivíduo que utilizará o sistema para compra de livros e controle de leituras.
* **Sistema de Cadastro:** este sistema legado é responsável por fornecer informações cadastrais sobre os usuários.  
* **Sistema de Faturamento:** este sistema legado tem interesse em obter informações referentes aos métodos de pagamento dos usuários para realizar o controle de pedidos.
* **Loja:** fornece dados sobre estoque e é responsável pelas etapas, desde a disponibilidade do livro até o transporte dele ao cliente. 
* **Autor:** além de leitor, é também responsável por cadastrar novos livros (de sua autoria).

### Descrição de Casos de Uso
 
#### Usuário
**1. Adicionar livro na prateleira (CSU00)**
   - **Sumário →** O usuário adiciona um livro na prateleira 
   - **Ator Primário →** Usuário
   - **Pré-condições:**
     - O usuário deve estar registrado no sistema (log in)
     - O livro deve existir no banco de dados
   - **Fluxo Principal:**
     1. O leitor seleciona o livro desejado
     2. Sistema apresenta as prateleiras existentes (lidos, lendo, aguardando leitura)
     3. Leitor escolhe a prateleira que deseja “guardar” o livro e confirma
     4. O sistema confirma a “inserção” do livro na prateleira
   - **Fluxo Alternativo (2):** Caso o livro já esteja em alguma prateleira existente (conforme regra RN00)
     1. O sistema apresenta as prateleiras disponíveis e prossegue para o passo 3
   - **Pós-condições:** O livro foi inserido em uma prateleira ou mudado de prateleira
   - **Regras de Negócio:** Não pode colocar um livro em mais de uma prateleira (RN00)

**2. Retirar um livro da prateleira (CSU01)**
   - **Sumário →**  O usuário exclui o livro de uma prateleira
   - **Ator primário →** Usuário
   - **Pré-condições:**
     - O livro já deve estar inserido em uma prateleira
   - **Fluxo Principal:**
     1. O usuário escolhe o livro que deseja retirar
     2. O usuário decide se ele exclui totalmente da prateleira ou move para outra prateleira
     3. O usuário confirma a execução
     4. O sistema atualiza as prateleiras com a nova versão
   - **Fluxo Alternativo (2):** O usuário decide mudar de prateleira
     1. O sistema disponibiliza as possíveis prateleiras que podem ser adicionadas (conforme a regra RN01)
     2. O usuário escolhe a prateleira e confirma a execução
     3. O sistema remove o livro da prateleira anterior e adiciona na prateleira selecionada
   - **Pós-condição:** O livro foi excluído da prateleira e/ou adicionado em outra prateleira
   - **Regras de Negócio:** Não pode colocar um livro em mais de uma prateleira/categoria (RN01)

**3. Adicionar Avaliação (CSU02)**
   - **Sumário →** O usuário avalia (dá uma nota) o livro
   - **Ator primário →** Usuário
   - **Pré-condições:**
     - O usuário deve ter lido o livro, ou seja, o livro tem que estar na prateleira “lido”
   - **Fluxo Principal:**
     1. O usuário seleciona o livro
     2. O usuário adiciona o livro na prateleira “lido”
     3. O usuário adiciona uma avaliação
     4. O sistema registra a avaliação
   - **Pós-condição:** O livro é avaliado
   - **Regras de Negócio:** Um usuário só poderá adicionar uma avaliação quando mover o livro para a estante “lidos” (RN03)

**4. Adicionar comentário (CSU03)**
   - **Sumário →** O usuário adiciona um comentário
   - **Ator primário →** Usuário
   - **Pré-condições:**
     - O usuário deve estar registrado no sistema (log in)
   - **Fluxo Principal:**
     1. O usuário seleciona “adicionar comentário”
     2. O usuário escreve um comentário e publica
     3. O sistema adiciona o comentário na página do livro
   - **Fluxo Alternativo (2):** O usuário decide alterar o comentário
   - **Fluxo Alternativo (2):** O usuário decide excluir o comentário
   - **Pós-condição:** Será publicado ou excluído um comentário
   - **Regras de Negócio:** N/A

**5. Visualizar recomendações (CSU04)**
   - **Sumário →** O usuário visualiza suas recomendações
   - **Ator primário →** Usuário
   - **Pré-condições:**
     - O usuário deverá ter avaliado pelo menos 10 livros
   - **Fluxo Principal:**
     1. O sistema gera uma lista de recomendações com base nos livros avaliados
     2. O usuário escolhe um gênero o qual deseja visualizar recomendações
   - **Fluxo Alternativo (1):** O usuário não possui avaliações boas de livros
   - **Pós-condição:** É disponibilizado uma lista de livros recomendados
   - **Regras de Negócio:** Um usuário, apenas conseguirá ter acesso a indicações de livros, quando tiver a partir de 10 livros em sua estante de “lidos" e que foram avaliados (RN02)

**6. Adicionar Livro no Carrinho de Compras (CSU05)**
   - **Sumário →** O usuário adiciona o livro selecionado no carrinho de compras
   - **Ator primário →** Usuário
   - **Ator secundário →** Loja
   - **Pré-condições:**
     - O usuário deve estar registrado no sistema (log in)
     - O livro deverá estar disponível na loja (estoque)
   - **Fluxo Principal:**
     1. O usuário seleciona o livro que deseja comprar
     2. Adiciona o livro ao carrinho
   - **Pós-condição:** O livro é adicionado no carrinho de compras
   - **Regras de Negócio:** O(s) livro(s) deve(m) estar disponível no estoque da loja, caso contrário um aviso deve aparecer ao usuário indicando a impossibilidade de compra daquele artigo. Além disso, as informações de pagamento e cadastro de usuário devem estar preenchidas (RN04)

**7. Realizar pedido (CSU06)**
   - **Sumário →** O usuário finaliza e paga sua compra
   - **Ator primário →** Usuário
   - **Ator secundário →** Loja
   - **Ator terciário →** Sistema de faturamento
   - **Pré-condições:**
     - O livro está disponível no estoque da loja
     - O livro estava no carrinho de compras
     - As informações de pagamento foram preenchidas
   - **Fluxo Principal:**
     1. O usuário seleciona “Finalizar a compra”
     2. O usuário adiciona as informações do pagamento
     3. O usuário confirma as informações
     4. O pedido/compra é feito
   - **Pós-condição:** A compra é finalizada e o usuário foi direcionado para acompanhar o status do pedido
   - **Regras de Negócio:** N/A


**8. Cancelar o Pedido (CSU07)**
   - **Sumário →** O usuário cancela o pedido feito
   - **Ator primário →** Usuário
   - **Ator secundário →** Loja
   - **Ator terciário →** Sistema de faturamento
   - **Pré-condições:**
     - Um pedido foi feito e aprovado
     - O livro não saiu para a entrega
   - **Fluxo Principal:**
     1. É enviada uma solicitação de cancelamento do pedido
     2. O sistema de faturamento verifica o estado do pedido
     3. Realiza o cancelamento do pedido
     4. Reembolsa o valor do pedido ao usuário
   - **Fluxo Alternativo (2):** O pedido já saiu pra entrega e não pode ser cancelado
     - O sistema de faturamento avisa ao usuário que o pedido não pode ser cancelado
   - **Pós-condição:** O pedido é cancelado
   - **Regras de Negócio:** O pedido não pode ser cancelado se o livro saiu para a entrega (RN08)

#### Autor

**1. Registra um novo livro no sistema (CSU08)**
   - **Sumário →** O autor adiciona um novo livro no sistema
   - **Ator primário →** Autor
   - **Autor secundário →** Sistema de cadastro
   - **Pré-condições:**
     - A conta utilizada deve ser do tipo autor
   - **Fluxo Principal:**
     1. O autor solicita o registro de um livro
     2. O autor realiza o preenchimento das informações necessárias para cadastrar o livro
     3. O sistema verifica as informações 
     4. O sistema aprova o registro do livro
     5. O sistema publica o livro na base de dados
   - **Fluxo alternativo (4):** O sistema não aprovou o registro do livro
     1. O sistema retorna ao autor que o livro não foi aprovado
     2. O sistema identifica o problema no registro do livro e mostra ao autor
     3. Voltar ao passo 2
   - **Pós-condição:** Um novo livro é adicionado ao sistema
   - **Regras de Negócio:** O autor não pode registrar um livro que já existe no banco de dados (RN07)

#### Loja

**1. Aprovar a Compra(CSU09)**
   - **Sumário →** Verifica com o sistema de faturamento se o pagamento foi feito e aprova a compra
   - **Ator primário →** Loja
   - **Ator secundário →** Sistema de faturamento
   - **Pré-condições:**
     - Precisa ter sido feito um pedido
   - **Fluxo Principal:**
     1. O sistema recebe o pedido
     2. Verifica se a forma de pagamento é válido
     3. Recebe o pagamento
     4. Aprova a compra
   - **Fluxo alternativo (2):** A forma de pagamento não é válida
     1. O sistema mostra o problema ocorrido na forma de pagamento
     2. Retorna ao usuário que a conta não foi aprovada
     3. Cancela a compra
   - **Pós-condição: A compra foi aprovada ou foi cancelada
   - **Regras de Negócio: A compra só deve ser aprovada quando o sistema de faturamento verificar que os dados fornecidos do usuário e cartão são válidos (RN05)


**2. Disponibiliza e Atualiza o Status do Pedido (CSU10)**
   - **Sumário →** o sistema mostra o estado do pedido
   - **Ator primário →** Loja
   - **Pré-condições:**
     - O pedido foi feito
   - **Fluxo Principal:**
     1. O usuário solicita a verificação do status do pedido
     2. O sistema verifica o estado da compra
     3. Retorna ao usuário o estado da compra
   - **Pós-condição:** O sistema mostra o status do pedido
   - **Regras de Negócio:** N/A


#### Sistema de Faturamento

**1. Aprova a Compra (CSU11)**
   - **Sumário →** O sistema de faturamento verifica se o meio de pagamento é válido
   - **Ator primário →** Sistema de faturamento
   - **Ator secundário →** Usuário
   - **Pré-condições:**
     - O usuário pagou a compra
   - **Fluxo Principal:**
     1. O usuário insere na plataforma as informações necessárias para compra (número de cartão de crédito/débito)
     2. Sistema de faturamento identifica ou não se as informações fornecidas são válidas
     3. Caso informações válidas, o cliente recebe um aviso alertando que a compra foi aprovada
   - **Fluxo Alternativo ( ):** A compra não foi aprovada
     1. Um aviso é emitido ao usuário informando que algo deu errado em sua compra
   - **Pós-condição: A compra é faturada e começa a ser preparada para ser despachada para o cliente
   - **Regras de Negócio: A compra só deve ser aprovada quando o sistema de faturamento verificar que os dados fornecidos do usuário e cartão são válidos (RN05)

#### Sistema de Cadastro

**1. Cadastrar uma conta (CSU12)**
   - **Sumário →** O usuário cria uma conta
   - **Ator primário →** Usuário
   - **Ator secundário →** Sistema de cadastro
   - **Pré-condições:**
     - Possuir um email válido
   - **Fluxo Principal:**
     1. Usuário seleciona o tipo de conta
     2. Preenche as informações pedidas 
     3. Sistema envia um email de confirmação
     4. Usuário confirma o email
     5. Sistema finaliza a criação da conta
   - **Fluxo Alternativo (1):** Usuário seleciona o tipo de conta “Autor”
     1. O usuário precisa aplicar com antecedência em um “programa de autores” e enviar a documentação caso aprovado
     2. Retorna ao passo 2
   - **Pós-condição:** O sistema registrou a conta criada 
   - **Regras de Negócio:** Um email não pode ser utilizado em mais de uma conta (RN06)


