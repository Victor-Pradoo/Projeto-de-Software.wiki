**Amanda Laís TIA: 31949436**  
**Victor Prado Chaves TIA: 32070772**

# Diagrama de Classe de Domínio:

![image](https://user-images.githubusercontent.com/67125524/169724919-80566f8f-a67c-4620-932b-f8fb2570baf9.png)

# Dicionário

## Classe Pessoa  
Trata-se de uma classe-mãe abstrata das classes Cliente e Proprietário.  
![image](https://user-images.githubusercontent.com/67125524/169725700-67fec7f6-76ee-4183-b9e9-339acd44cb03.png)

## Classe Proprietário  
Classe-filha da Classe Pessoa, portanto herda seus atributos.  
![image](https://user-images.githubusercontent.com/67125524/169726012-23a1e351-5a31-4740-8671-9fc1ae58d9de.png)

## Classe Cliente  
Classe-filha da Classe Pessoa, portanto herda seus atributos.  
![image](https://user-images.githubusercontent.com/67125524/169726119-c6a259b0-0b67-400a-a2e6-a9289aa43526.png)

## Classe Reserva  
Esta classe possui todos os atributos relevantes para que o cliente possa definir a sua reserva de um imóvel.  
![image](https://user-images.githubusercontent.com/67125524/169726522-e894f46d-d565-4ecb-8d15-bbd7eef38c6e.png)

## Classe Chave  
Esta classe possui um atributo que nos informa o paradeiro da chave do imóvel. Se ela está com o proprietário ou com o cliente e se ela deve ser entregue a algum dos envolvidos.  
![image](https://user-images.githubusercontent.com/67125524/169726748-28e74d08-8b1e-4ed2-8cf3-4548ffdd8f1c.png)

## Classe Imóvel
Esta classe com seus atributos, nos mostra todas as informações pertinentes do imóvel que devem ser levadas em conta.  
![image](https://user-images.githubusercontent.com/67125524/169727136-f4dbccb1-6fd9-408e-b0a6-5555ae2066bf.png)

## Classe Contrato
Esta classe é vital para a aprovação da reserva. Ela nos diz qual o status do contrato, sendo "Faltando assinatura de Cliente/Proprietário", "Não aprovado" caso haja alguma inconsistência como rasura, e "Aprovado".  
![image](https://user-images.githubusercontent.com/67125524/169727398-c7d6f6a8-c995-4773-a0d4-545d0bce14a5.png)

## Classe Pagamento
Esta classe também é fundamental para a aprovação da reserva e nos informa através de seus atributos, o método de pagamento utilizado para a reserva do imóvel, o status do pagamento(Em análise, revogado ou aprovado), a taxa de serviço cobrada pela Vista Imóveis e Taxa de Eventualidade referente ao possível descumprimento de uma regra do imóvel.  
![image](https://user-images.githubusercontent.com/67125524/169728486-f555516c-3ed0-4812-8ee5-accacf2ff25c.png)

## Classe Ocupação
Esta classe nos informa o status de ocupado ou desocupado do imóvel para o intervalo de tempo escolhido pelo cliente.  
![image](https://user-images.githubusercontent.com/67125524/169728785-7bf2fec1-4702-4818-b04b-0880e3cd129d.png)


