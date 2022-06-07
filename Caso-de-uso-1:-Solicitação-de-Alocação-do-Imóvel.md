**(Victor Prado Chaves TIA: 32070772)**

# Esquematização do Caso de Uso

![image](https://user-images.githubusercontent.com/67125524/160290801-9f431d56-152b-4800-8bbd-fe81291b70e7.png)

# Fluxo Principal

1. Ciente realiza o  login no site da Vista Imóveis
2. Cliente identifica o imóvel que deseja alugar através do site
3. Cliente escolhe o período que deseja se estabelecer no imóvel
4. Cliente envia a solicitação de reserva
5. Vista Imóveis recebe a solicitação
6. Vista Imóveis comunica o Proprietário
7. Proprietário aprova a solicitação
8. Proprietário comunica a Vista Imóveis
9. Vista Imóveis comunica o Cliente sobre o status da solicitação

# Fluxos Alternativos

**Fluxo 1: Dados do Usuário Inválidos** Os dados cadastrados do usuário Cliente ou do usuário Proprietário foram considerados inválidos ou inexistentes após analise.  

**Ações do Sistema:** Comunicar o usuário de tal acontecimento e solicitar atualização dos dados na área de cadastro.

**Fluxo 2: Imóvel indisponível no período selecionado** O período de alocação selecionado pelo cliente não está disponível para aquele imóvel.  

**Ações do Sistema:** Comunicar o Cliente e solicitar a mudança do período de alocação ou escolher outro imóvel.

**Fluxo 3: O proprietário não aprovou a solicitação do Cliente** Após a analise da solicitação e verificação do paradeiro do Cliente pelo Proprietário, a mesma foi rejeitada.

**Ações do Sistema:** Comunicar o Cliente que a solicitação dele não foi aprovada e indicar outros imóveis na região escolhida

# Pré-Condição

O sistema deve receber a aprovação da solicitação de alocação do Cliente para com o imóvel escolhido e comunicar a todos os atores sobre.

# Pós-Condição

Após a finalização do caso de uso, o sistema deve estar a espera da elaboração do contrato e assinatura do Cliente e do Proprietário para consolidação do negócio.




