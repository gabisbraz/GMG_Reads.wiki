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
 
---

## Documentação do MCU

Nessa aplicação, o analista identificou e documentou os seguintes atores: 

* **Usuário:** indivíduo que utilizará o sistema para compra de livros e controle de leituras.
* **Sistema de Cadastro:** este sistema legado é responsável por fornecer informações cadastrais sobre os usuários.  
* **Sistema de Faturamento:** este sistema legado tem interesse em obter informações referentes aos métodos de pagamento dos usuários para realizar o controle de pedidos.
* **Loja:** fornece dados sobre estoque e é responsável pelas etapas, desde a disponibilidade do livro até o transporte dele ao cliente. 
* **Autor:** além de leitor, é também responsável por cadastrar novos livros (de sua autoria).

--- 
 
### Descrição de Casos de Uso
 
#### Usuário
**1. Adicionar livro na prateleira (CSU00)**
   - **Sumário:** O usuário adiciona um livro na prateleira 
   - **Ator Primário:** Usuário
   - **Pré-condições:**
     - O usuário deve estar registrado no sistema (log in)
     - O livro deve existir no banco de dados
   - **Fluxo Principal:**
     1. O leitor seleciona o livro desejado
     2. Sistema apresenta as prateleiras existentes (lidos, lendo, aguardando leitura)
     3. leitor escolhe a prateleira que deseja “guardar” o livro e confirma
     4. O sistema confirma a “inserção” do livro na prateleira
   - **Fluxo Alternativo (2):** Caso o livro já esteja em alguma prateleira existente (conforme regra RN00)
     1. O sistema apresenta as prateleiras disponíveis e prossegue para o passo 3
   - **Pós-condições:** O livro foi inserido em uma prateleira ou mudado de prateleira
   - **Regras de Negócio:** Não pode colocar um livro em mais de uma prateleira (RN00)


 