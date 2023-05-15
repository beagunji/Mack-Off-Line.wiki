# Uso do diagrama de componentes para representar módulos/componentes do sistema.

## • Elabore uma visão de alto nível do sistema do projeto, utilizando o diagrama de componentes. Descreva o motivo de um componente estar conectado a outro.

![ComponentDiagram1](https://github.com/beagunji/Mack-Off-Line/assets/110856820/effdee8f-6c05-476b-996f-1c2a1337809c)



### SGBD (provedora)

* GerenciadorLogins: armazena dados de todos os usuários cadastrados.

* GeradorRelatorios: armazena todos os dados referentes às entradas e saídas dentro de um período programado.

* GerenciadorEstoque: armazena todos os dados dos produtos.

* Autenticador: armazena todos os dados confidenciais do sistema.


### GerenciadorEstoque (provedora)

* GerenciamentoVenda: acesso aos dados dos produtos disponíveis.


### GerenciadorLogins (provedora)

* ConsoleCliente: armazena todos os dados dos cadastros dos clientes.

* ConsoleEstabelecimento: armazena todos os dados cadastrais dos estabelecimentos.

* GerenciamentoVenda (provedora)

* Token: organização e notifica o usuário sobre o status do pedido.


### ValidadorPagamento (provedora)

* GerenciamentoVenda: Acesso aos dados do pagamento, é necessário saber a descrição do pedido e o total a ser quitado.

* Firewall: proteger todo o processo de pagamento.


### Firewall (provedora)

* Pagamento: recebe proteção do Firewall durante todo o processo de pagamento.


### ConsoleCliente (provedora)

* ClienteMobile: ter acesso a interface própria do cliente.


### ConsoleEstabelecimento (provedora)

* EstabelecimentoDesktop: ter acesso a interface própria do estabelecimento.

