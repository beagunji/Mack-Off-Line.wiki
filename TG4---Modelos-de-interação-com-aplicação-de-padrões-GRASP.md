### ESPECIFICAÇÃO DE CASO DE USO

[especificacao_caso_de_uso_aula - mack offline.pdf](https://github.com/beagunji/Mack-Off-Line/files/11357610/especificacao_caso_de_uso_aula.-.mack.offline.pdf)


# Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.



# Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.

![SequenceDiagram2 grasp](https://user-images.githubusercontent.com/110856820/236575037-929f9c43-fa6f-4d86-abc4-96272c6e05c9.jpg)


# Descreva como os padrões foram aplicados e o motivo de sua utilização.

### Criador:

* controlePedido cria Registradora

* controlePedido cria Token

* Venda cria Pagamento

> > Motivo: Criamos estas novas instâncias para implementar um método que satisfaça as responsabilidades de determinada classe. Também para gerar menor dependência para facilitar a manutenção, além de garantir acoplamento baixo.



### Especialista na Informação

* Registradora: Sabe quando pedido foi finalizado

* Pagamento: Sabe as formas de pagamento, subtotal, total, confirmação do pagamento

* Lanchonete: Sabe os pedidos prontos, os status dos pedidos e pedidos em espera. 

> > Motivo: baixo acoplamento e Coesão Alta permitem o encapsulamento das informações e a diminuição das requisições de serviços externos.



### Acoplamento Baixo

* finalizarPedido

* realizarPagamento

* efetuarPagamento

> > Motivo: elementos são independentes e com isso, não sofrem com alterações em outros componentes e podem ser reutilizados e de fácil compreensão. 



### Controlador

* controlePedido
		
> > Motivo: aumenta as possibilidades de reutilização e de interfaces plugáveis, assim, gerando melhor visualização das atividades e operações do sistema.



### Coesão Alta

* Registradora

* Venda

* Pagamento

> > Motivo: facilidade de compreensão, capacidade de ser reutilizar e fácil manutenção de forma simplificada.


