(Amanda Laís | TIA: 31949436)

# Esquematização do Caso de Uso

![copy Especificação caso de uso ingresso no imóvel](https://user-images.githubusercontent.com/100282290/160295282-d65106fc-e4df-45ff-848f-98a3e870d66c.png)

# Fluxo Principal
O cliente recebe a chave do proprietário e confirma ao Vista Imóveis que foi entregue adequadamente. Após a confirmação, o cliente ingressa no imóvel. Quando for a data para o pagamento do aluguel, o cliente paga o proprietário através do Vista Imóveis. Ao se encerrar o tempo estabelecido de permanência no imóvel, o cliente sai de lá e devolve as chaves para o proprietário. Após isso, o proprietário confirma ao Vista Imóveis que a chave foi devidamente retornada.

|Ações do Ator|Ações do Sistema|
|----|----|
|1. Cliente confirma recebimento da chave | 3. Intermedia a transação|
|2. Cliente efetua o pagamento do aluguel| |
|4. Proprietário confirma devolução da chave| |

# Fluxos Alternativos

**Fluxo alternativo - Passo 2: Não é confirmado o recebimento da chave**
|Ações do Ator|Ações do Sistema|
|----|----|
| |1. Contata o cliente |
|2. Cliente confirma a recebimento da chave |3. Contata o proprietário |

**Fluxo alternativo - Passo 3: Eventualidades durante a permanência no imóvel**
|Ações do Ator|Ações do Sistema|
|----|----|
|1. Cliente notifica o Vista Imóveis |2. Notifica o proprietário|
| |3. Calcula as devidas taxas adicionais |
| |4. Informa o cliente do valor adicional a ser pago |

**Fluxo alternativo - Passo 4: Eventualidade durante a permanência no imóvel**
|Ações do Ator|Ações do Sistema|
|----|----|
|2. Cliente efetua o pagamento total |1. Sistema adiciona taxas adicionais ao valor |
| | |

**Fluxo alternativo - Passo 6: Cliente não sai na data estabelecida**
|Ações do Ator|Ações do Sistema|
|----|----|
|3. Proprietário confirma devolução da chave |1. Notifica o proprietário |
|4. Cliente efetua o pagamento |2. Notifica o cliente do valor da multa que pagará por dia adicional no imóvel|

# Pré-Condição

* O contrato deve estar assinado;
* Meio e data de pagamento estabelecidos;
* Data para início e fim do período aluguel definidas.

# Pós-Condição

* Chave devolvida ao proprietário;
* Pagamentos devidamente efetuados.