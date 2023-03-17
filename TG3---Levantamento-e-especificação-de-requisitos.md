# Levantamento de requisitos:

**1. Utilize os artefatos produzidos até agora para realizar o levantamento dos principais requisitos do sistema proposto;**

> Para realizar o levantamento dos principais requisitos do sistema proposto, analisamos os documentos de visão feitos, onde continham informações gerais, Diagramas de Casos de Uso, Diagramas de Sequência e os Protótipos de Interface de Usuário. Além de fazer reuniões com o grupo, como Brainstorms.


**2. Vocês podem realizar uma coleta colaborativa entre os componentes do grupo. Experimente fazer uma rodada sozinhos, levem seus requisitos para a reunião e definam os requisitos de forma colaborativa.**

2.1 REQUISITOS FUNCIONAIS

O sistema Mack Off-line trata do gerenciamento da seguinte forma:

Usuário:

O usuário (cliente) deve confirmar o pedido.

O usuário pode creditar periodicamente crédito na sua conta.

A Mack Off-Line deve gerar relatórios gerenciais mensais que mostram todos os pedidos feitos.
 
Sistema:

●  	O sistema deve permitir que o cliente tenha acesso apenas ao catálogo de produtos disponíveis.

●  	O sistema deve gerar a cada dia para o administrador e estabelecimento lista de pedidos.

●  	O sistema deve gerar a cada dia uma lista de erros para manutenção.

●  	O sistema deve possuir autenticação de 2 etapas, para segurança de identificação do usuário.

●  	O sistema deve permitir alocações com no mínimo de 30 minutos de antecedência.

●  	O sistema deve informar o tempo médio de preparação do pedido.

●  	O sistema deve limitar o tempo de 15 minutos de antecedência para o cancelamento do pedido.

●       Deverá estabelecer uma taxa de multa para usuários que não cancelam ou realizam pagamento.

●  	O sistema deve informar e registrar a multa a ser cobrada.
 
2.2 REQUISITOS NÃO FUNCIONAIS 

C1. Confiabilidade 
 
●      O sistema deve fazer backup dos arquivos/pedidos do sistema.

●      O usuário deve ser capaz de acessar o sistema por meio de login e senha.

●      O sistema deve ser capaz de recuperar os dados perdidos da última operação que realizou em caso de falha.

C2. Eficiência
 
● O sistema deve ser capaz de responder aos comandos on-line em menos de 5 segundos.

● O sistema deve realizar a impressão de relatórios solicitados dentro de no máximo 30 segundos após sua requisição.

● O sistema deve cancelar o pedido caso não haja confirmação até 2 dias úteis do pedido.

● O sistema deve gerar no último dia útil de cada mês um resumo das locações feitas.

● O Mack Off-line deve estar disponível diariamente para o usuário, 24h por dia (segunda-feira a segunda-feira).
 
C3. Portabilidade
 
●  O  sistema deve ser executado em computadores Intel Core i3 ou superior com  sistema operacional Windows 7 ou acima.

●  O sistema deve ser capaz de armazenar os dados em base de dados Oracle ou Sybase.



# Especificação de requisitos:

### 1. Os requisitos do sistema devem ser formalizados em uma especificação de requisitos; 

### 2. O template das especificações suplementares pode ser utilizado para construir a especificação;

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-bc2e0807-7fff-f8d1-abee-c025a4d3102f"><p dir="ltr" style="line-height:1.7999999999999998;text-align: center;background-color:#ffffff;margin-top:12pt;margin-bottom:0pt;padding:0pt 0pt 12pt 0pt;"><span style="font-size:18pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Especificação Suplementar</span></p><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:12pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#212529;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Histórico de Revisões</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

Versão | Data | Descrição | Autor(es)
-- | -- | -- | --
Minuta da concepção | 16/03/2023 | Primeira minuta. A ser refinada, principalmente durante a elaboração. | Beatriz, Emily, Giovana, Giulia, Sofia

</div><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><br /></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

**Introdução**

Este documento é o repositório de todos os requisitos do Mack Off-Line não documentados nos casos de uso.
 
**Segurança**

O usuário deve ser capaz de acessar o sistema por meio de login e senha e, por medidas de segurança, deve realizar novamente o login para acessar o app.

O sistema deve gerar a cada dia uma lista de erros para manutenção.

O sistema deve possuir autenticação de 2 etapas, para segurança de identificação do usuário e administrador.

O sistema deve corrigir erros e bugs.

O usuário e estabelecimento podem reportar erros e bugs do sistema.

O adm pode definir os termos de privacidade e uso.

O adm tem acesso a todo o sistema.

Toda utilização requer autenticação do usuário.

Mensalmente os usuários devem realizar a alteração da senha de acesso ao sistema.


**Usabilidade**

**Fatores Humanos**

O cliente será capaz de ver o que está escrito em destaque na tela do smartphone utilizado por ele. Dessa forma:

O texto deve ser facilmente visível a uma distância proporcional ao tamanho da tela que o usuário está utilizando.

Velocidade, facilidade e processamento isento de erros são de importância primordial no processamento de vendas dos pedidos, pois o usuário necessita de um sistema fluido, que não trave ou apresente bugs durante o uso, senão ele perceberá, de forma menos positiva, a má manutenção do sistema.

Os funcionários da lanchonete frequentemente estão trabalhando para confeccionar os pedidos e atender pessoas que estiverem de maneira presencial no local, e não para o monitor de vídeo do computador. Portanto, sinais e alertas devem ser informados por sons sobre novos pedidos e status, em vez de somente por meios visuais.


### Confiabilidade

**Facilidade de recuperação**

Ao ocorrer uma falha no uso de campos externos (autorização de pagamentos, sistema de contabilidade, etc.) o sistema deve sugerir outros tipos de métodos de pagamento disponíveis e prosseguir, assim continuando o processo de realização do pedido. 

**Desempenho**

Durante o processo de efetuação do pedido e a realização do pagamento, é essencial a rapidez no processo de autorização de cada etapa, principalmente no setor bancário em menos de um minuto, em 95% das vezes.


### 3. Crie uma seção para descrever os requisitos funcionais. Esses requisitos podem ser descritos utilizando casos de uso.
### 4. Crie seções para descrever os requisitos não funcionais;

[Requisitos Funcionais e Não Funcionais - MACK OFF-LINE - TG3.pdf](https://github.com/beagunji/Mack-Off-Line/files/10996816/Requisitos.Funcionais.e.Nao.Funcionais.-.MACK.OFF-LINE.-.TG3.pdf)


### 5. Crie uma seção para descrever regras de negócio.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-9267983c-7fff-ae27-28ee-57b966bb4272"><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"></p><div dir="ltr" style="margin-left:0pt;" align="left">

ID | Regra | Mutabilidade | Fonte
-- | -- | -- | --
1 | Todos os produtos vendidos devem ser fabricados em conformidade com as normas técnicas e de segurança sanitárias. | Alta. Esta regra pode ser alterada caso as normas técnicas e de segurança aplicáveis sejam atualizadas ou alteradas por órgãos competentes. | Anvisa
2 | Todos os clientes devem receber um atendimento cortês, eficiente e respeitoso. | Média. Esta regra pode ser alterada caso a empresa decida adotar outro modelo de atendimento ou caso haja alterações nas expectativas dos clientes. | Lei do Consumidor
3 | Todos os processos e procedimentos da empresa devem ser documentados e atualizados regularmente. | Alta. Esta regra pode ser alterada caso a empresa decida adotar outro método de documentação ou caso os processos e procedimentos sejam modificados. | Legislação Empresarial
4 | Regras de desconto para compradores:Funcionário - 20%Cliente Preferencial - 7%Professor - 10% | Alta. Cada varejista usa regrasdiferentes. | Políticade varejo.
5 | Todos os funcionários devem preencher corretamente o registro de ponto eletrônico no início e no final de cada turno de trabalho. | Alta. Esta regra pode ser alterada caso a empresa opte por utilizar outro método de controle de horas trabalhadas, desde que seja devidamente comunicado e treinado aos funcionários. | Leis trabalhistas brasileiras

</div><p dir="ltr" style="line-height:1.7999999999999998;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><br /></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>