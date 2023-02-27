# **Cenário de negócio / Concepção:**

### **1. O problema ou oportunidade percebida;**
> Os problemas que serão abordados são a demora no tempo de atendimento, tempo curto de intervalo (alguns professores ultrapassam o horário), aglomeração de pessoas nos centros de alimentação na qual pode propiciar fácil disseminação do covid.
As oportunidades que este sistema de informação proporcionará muitos benefícios tanto para os alunos que terão a chance de comprar e pagar antecipadamente o lanche e evitar filas durante o intervalo, quanto para a gestão e organização das lanchonetes. De acordo com alguns funcionários entrevistados, com o pagamento antecipado, previne os clientes a burlarem o sistema de compra da organização, a realizar golpes evitando prejuízos por parte das lanchonetes. Muitos alunos se aproveitam da grande rotatividade de pessoal nos centros de alimentação e enganam os funcionários com o intuito de não pagar pelos produtos. Em alguns restaurantes e cafés, já existe um programa de efetuar com antecedência o pedido e pagamento, e com o app, tornará possível a consolidação desta prática. 
Das lanchonetes/self services entrevistadas, Lanchonete Borges, Casa do Pão de Queijo e Grazie Restaurantes, todas viram o Mack off-line como uma possível oportunidade de efetivar o serviço ao cliente e também auxiliá-los. Porém, as duas não deram certeza a respeito do assunto, pois precisam fazer uma consulta ao patrão a respeito deste app.


### **2. A razão ou justificativa para esta demanda;**
> Intervalo curto? Filas longas para comprar o lanche? E sem tempo para aproveitar o intervalo junto com os amigos? Temos uma solução: Mack off-line. App desenvolvido para acabar com as filas e facilitar a retirada dos lanches nas lanchonetes e restaurantes.
A equipe observou que durante os intervalos do colégio e da Universidade Mackenzie, formam-se longas filas para a compra do lanche, e infelizmente, o tempo de intervalo é insuficiente para o consumo dos alimentos e bebidas. Logo, principalmente os alunos, ficam fora da aula e chegam atrasados ou comem em sala. Além disso, foi notado a demora no atendimento. 
Este sistema de informação tem como público-alvo principal os estudantes e, seguida pelas lanchonetes e restaurantes. Professores podem se beneficiar com este app.
Os objetivos do Mack off-line são evitar filas longas durante os intervalos, a perda de tempo e tornar mais dinâmico e eficiente o atendimento ao cliente. 

### **3. A descrição sucinta do produto de software que será produzido;**
> Será construído um aplicativo, com o objetivo de evitar filas nas lanchonetes durante os intervalos do colégio e da Universidade Mackenzie, por meio de pedidos feitos antecipadamente pelo sistema do Mack off-line.

### **4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto;**
> Este sistema de informação tem como público-alvo principal os estudantes e, seguida pelas lanchonetes e restaurantes. Professores podem se beneficiar com este app. 
Para evitar filas longas e ter uma forma mais eficiente de fazer seus pedidos,  Mack off-line terá suas funcionalidades como, a possibilidade de fazer-los sem sair do lugar e com a acessibilidade de agendá-lo para um certo dia e horário, além de possuir QR codes nas mesas das lanchonetes, sendo possível quando acessá-los, ter acesso ao cardápio completo de todas as lanchonetes presentes no campus Mackenzie, com isso você poderá fazer seu pedido de forma online, escolher a forma de pagamento e apenas esperar para o seu pedido ficar pronto. O  vendedor receberá pelo app seu código com todas as informações e alimentos escolhidos na qual o mesmo terá no app uma interface exclusiva tendo acesso a todos os pedidos de sua lanchonete, e ao ficar concluído você receberá uma notificação para pegá-lo, sendo assim, você terá apenas que ir ao balcão da lanchonete escolhida mostrando o código do seu pedido para retirá-lo. 
Caso você seja um professor, terá a possibilidade de ter seu pedido definido como prioridade, sendo assim, será realizado com mais rapidez e receberá seu pedido antes dos demais. Com isso, diminuindo as filas e uma maior organização dos pedidos.
O administrador do sistema será responsável em garantir a integridade do programa e, com isso, terá acesso a grande parte da estrutura.

### **5. Identifique os principais critérios de qualidade para o produto.**
> O projeto do software desenvolvido, é criado exclusivamente como aplicativo móvel, disponível para todos os celulares (Android e IOS), desenvolvido na internet, especificamente na Web conectado a um banco de dados de um servidor em nuvem. A linguagem empregada para a construção é Python. 
> O software conta com o recurso de login, de acordo com o TIA do Mackenzie, atendendo desde funcionários à alunos da faculdade e colégio, contará também com formas de pagamento variadas e a possibilidade de cadastro de um cartão de crédito ou débito. De acordo com a lanchonete ou restaurante, o usuário poderá reservar em um determinado horário, para a retirada do seu alimento, que será realizada por código ou token digital. O cardápio estará disponível para a escolha da comida no restaurante de preferência e poderá ser adicionado a um “carrinho” antes da finalização da compra e pagamento no app. Entretanto, o cadastro deverá conter dados como CPF, e-mail e telefone, a fim de validar a autenticidade do usuário. Por fim, todos que usarem o app poderão se organizar e economizar tempo em uma atividade cotidiana, com rapidez e segurança graças ao Mack OffLine.


# Modelo de caso de uso:
### **1. Identificar casos de uso de negócio por ator (cumprir metas do usuário);**
> * Cadastrar o usuário;
* > Realizar pagamentos via PIX ou cartão de crédito/débito;
> * Registrar a retirada do pedido;
> * Processar a escolha da lanchonete realizada pelo usuário;
> * Visualizar pedido;
> * Ler o token do pedido;
> * Consultar compras anteriores;
> * Realizar login;
> * Cadastrar lanchonete;

### **2. Descrever os casos de uso de forma resumida;**

> * Receber Pedido:
> A Lanchonete recebe os pedidos feitos pelos Usuários (professores e alunos), além das devidas informações de cada pedido.

> * Cadastrar o usuário: 
> Ao cadastrar o usuário é necessário que as pessoas (aluno, professores e funcionários) insiram dados pessoais, TIA ou DRT, para comprovar que são mackenzistas, após inserir os dados pessoais o usuário deve inserir um email e senha, para o acesso diário.

> * Realizar pagamentos via PIX ou cartão de crédito/débito:
> O usuário, para realizar o pagamento deve escolher o método desejado e de acordo com a sua escolha, poderá prosseguir com os próximos passos. Ex: o pagamento via PIX gerará um código, já pagamentos via cartão, poderão ser feitos no crédito ou débito.

> * Registrar a retirada do pedido:
> Após o cliente efetuar o pagamento e chegar na lanchonete para a retirada do pedido, o funcionário verifica o pedido confirmando a identidade do cliente, por meio do TIA ou DRT, sendo a pessoa autorizada, o funcionário então registra a  retirada do pedido no sistema, atualizando o status do pedido para "retirado". O sistema também gerará um recibo para o cliente, indicando que o pedido foi retirado e fornecendo informações relevantes, como o número do pedido e o valor total. Concluindo então o cliente recebe o pedido e o funcionário confirma a conclusão do processo de retirada no sistema.

> * Processar a escolha da lanchonete realizada pelo usuário:
> Após entrar na área do Usuário, o sistema deve oferecer as lanchonetes disponíveis para o cliente escolher qual irá fazer a compra. Depois de selecionar a lanchonete escolhida, o sistema oferece as opções do cardápio na tela.

> * Visualizar pedido:
> Assim que realizado o pagamento, o Usuário (professor e aluno) possui acesso ao seu pedido atual, assim como aos seus pedidos feitos anteriormente, em outras compras. As Lanchonetes também possuem esse acesso, visto que devem preparar os pedidos feitos.

> * Ler o token do pedido:
> O sistema deve gerar um número para cada pedido a fim de deixar registrado. Ao clicar na aba de ver os pedidos, o vendedor/ funcionário tem a possibilidade de visualizar, pelo token, o pedido de cada usuário e prepará-lo. Ao anunciar o pedido para entrega, o funcionário chamará o cliente através do token e confirmará a entrega. Todos os pedidos ficarão registrados no histórico e seu acesso será pelo número do token.

> * Consultar compras anteriores:
> Dentro do sistema, haverá uma aba onde o usuário poderá acessar as informações das compras passadas. Após clicar na compra anterior desejada, dados disponíveis como: lanchonete, lanche, valor gasto, horário e data estarão disponíveis para o usuário ter acesso à visualização. 

> * Realizar login:
> Na interface de login do usuário, o sistema irá requisitar TIA ou DRT para alunos e professores ou, identificador para restaurantes e lanchonetes; senha e o teste de comprovação do usuário (“Eu não sou um robô"). Caso o usuário tenha perdido ou esquecido a senha, logo abaixo estará presente o recurso “Esqueci minha senha”. 

> * Cadastrar lanchonete:
> Para realizar o cadastro de uma nova lanchonete no menu principal do sistema, terá um ícone na aba Cadastro, de Cadastrar Lanchonete, quando o funcionário selecionar está opção, o sistema exibirá um formulário para o usuário preencher as informações básicas da lanchonete, como nome, endereço, telefone e horário de funcionamento. O usuário preenche os campos do formulário e clica no botão "Enviar", o sistema verifica se todas as informações obrigatórias foram fornecidas corretamente, com isso armazena as informações da lanchonete no banco de dados e exibe uma mensagem de confirmação para o usuário, informando que a lanchonete foi registrada com sucesso. Sendo assim, a lanchonete é exibida na lista de lanchonetes registradas no sistema.

### 3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;

Receber pedido.
> [especificacao_caso_de_uso_aula - mack offline.pdf](https://github.com/beagunji/Mack-Off-Line/files/10844760/especificacao_caso_de_uso_aula.-.mack.offline.pdf)



### 4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.


![Caso de uso Mack off-line](https://user-images.githubusercontent.com/110856820/221697702-0f0a27f1-b5a3-4450-bb5f-e0f6f4eb8661.jpeg)

