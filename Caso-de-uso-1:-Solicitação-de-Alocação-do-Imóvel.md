**(Victor Prado Chaves TIA: 32070772)**

# Esquematização do Caso de Uso

![image](https://user-images.githubusercontent.com/67125524/160290801-9f431d56-152b-4800-8bbd-fe81291b70e7.png)

# Fluxo Principal

1. Ciente realiza o  login no site da Vista Imóveis
2. Cliente identifica o imóvel que deseja alugar através do site
3. 
O Cliente identifica na plataforma Vista Imóveis o imóvel que deseja alugar e define o período que deseja se hospedar. A Empresa(Vista Imóveis) analisa o perfil do Cliente solicitante para verificar se o usuário realmente existe e comunica o Proprietário do imóvel sobre a solicitação. O proprietário então pode também verificar o paradeiro do cliente, por exemplo a avaliação do cliente como inquilino na plataforma, analisar se o aluguel do imóvel para aquele período de tempo está disponível, e aprovar a solicitação. Assim sendo, a Empresa(Vista Imóveis) pode comunicar o cliente e o Proprietário que a solicitação de alocação daquele imóvel foi aprovada.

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




