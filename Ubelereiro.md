# Cenário de negócio / Concepção

**O problema ou oportunidade percebida**

   Muitas pessoas têm dificuldades em encontrar tempo para ir a um salão de beleza e preferem ter seus cabelos cortados, tingidos ou estilizados no conforto de suas próprias casas. No entanto, nem sempre é fácil encontrar cabeleireiros que ofereçam esse tipo de serviço. O aplicativo tem como objetivo preencher essa lacuna, permitindo que os usuários agendem serviços de cabeleireiro em casa com facilidade.

**A razão ou justificativa para esta demanda**

   A demanda por serviços de beleza em casa tem aumentado nos últimos anos, especialmente devido à pandemia da COVID-19, que limitou o acesso às instalações de salão de beleza e muitas pessoas optam por não sair de casa. Além disso, as pessoas estão cada vez mais procurando serviços de conveniência para atender às suas necessidades diárias.

**A descrição sucinta do produto de software que será produzido**

   O aplicativo permitirá que os usuários pesquisem cabeleireiros disponíveis para atender em suas casas com base em sua localização. Eles poderão escolher o cabeleireiro de sua preferência, agendar o serviço, ver as avaliações dos usuários anteriores, definir um horário e fazer o pagamento diretamente pelo aplicativo.

**Identifique os clientes, usuários e demais envolvidos/impactados com o produto**

   Os clientes do aplicativo são aqueles que desejam agendar serviços de cabeleireiro em casa. Os usuários são os cabeleireiros que se cadastram no aplicativo para oferecer seus serviços. Outros envolvidos incluem os desenvolvedores do aplicativo, os processadores de pagamento e as empresas de publicidade que promovem o aplicativo.

**Identifique os principais critérios de qualidade para o produto**

   Os principais critérios de qualidade para o aplicativo incluem usabilidade, confiabilidade e segurança. Ele deve ser fácil de usar, confiável e seguro para os usuários e para os cabeleireiros que oferecem seus serviços. Além disso, a qualidade do serviço prestado pelos cabeleireiros deve ser alta para garantir a satisfação dos usuários e fidelização dos clientes.

# Diagrama de Casos De Usos
**O diagrama inclui seis casos de uso principais**

*  **Login do cliente :**
Se o cliente não estiver logado no aplicativo, ele precisará fazer login antes de agendar um serviço. 
*  **Visualizar informações do fornecedor de serviços:**
O usuário pode ver informações sobre um fornecedor de serviços, como avaliações e descrição de serviços oferecidos.
*  **Visualizar agendamentos futuros:**
O fornecedor de serviços pode ver todos os agendamentos futuros.
* **Disponibilizar horários disponíveis:**
O fornecedor de serviços define horários disponíveis para realizar cortes de cabelo em casa.
*  **Agendar corte de cabelo em casa:**
Este caso de uso permite ao cliente agendar um serviço de atendimento em domicílio com um cabeleireiro. Ele inclui etapas para selecionar o tipo de serviço desejado, escolher uma data e hora para o atendimento e confirmar o agendamento.
*  **Confirmar agendamentos de corte de cabelo em casa:**
Depois de agendar o serviço, data e hora, o cliente deve confirmar o agendamento. Este caso de uso inclui a exibição de um resumo do serviço agendado e a solicitação de confirmação do cliente.
*  **Cancelar agendamento de corte de cabelo em casa:**
Este caso de uso permite ao cliente cancelar um agendamento existente. Ele pode incluir etapas para confirmar a identidade do cliente e confirmar o cancelamento.
*  **Avaliar serviço:**
Depois que o serviço é concluído, o cliente pode avaliar o serviço. Este caso de uso inclui etapas para coletar a avaliação do cliente e exibi-la em uma lista de classificações para o cabeleireiro.

O caso de uso mais importante do sistema é o "Agendar corte de cabelo em casa", já que é o objetivo principal do Usuário ao utilizar o aplicativo. O caso de uso "Disponibilizar horários disponíveis" também é importante, pois permite que o Fornecedor de Serviços informe sua disponibilidade para o serviço. O caso de uso "Confirmar agendamentos de corte de cabelo em casa" é crítico, pois garante que o serviço será realizado conforme combinado, enquanto o caso de uso "Cancelar agendamento de corte de cabelo em casa" é importante para evitar prejuízos para ambas as partes em caso de imprevistos.

![](https://github.com/rafaeldocarmo/DesenvolvimentoII/blob/main/diagrama%20de%20casos%20de%20usoO.jpg?raw=true)

**Atores:**

* **Cliente -** 
usuários que desejam agendar serviços de cabeleireiro em casa.

* **Cabeleireiro -** 
usuários que se cadastram no aplicativo para oferecer seus serviços.

* **Desenvolvedores do aplicativo -** 
responsáveis pelo desenvolvimento e manutenção do aplicativo.

* **Processadores de pagamento -** 
responsáveis pelo processamento seguro dos pagamentos dos clientes.

* **Empresas de publicidade -** 
responsáveis pela promoção e divulgação do aplicativo.

**Responsabilidades:**

* **Cliente -** 
fazer login, visualizar informações do fornecedor de serviços, visualizar agendamentos futuros, agendar corte de cabelo em casa, confirmar/agendar/cancelar serviços, avaliar o serviço recebido.

* **Cabeleireiro -** 
fazer login, disponibilizar horários disponíveis, visualizar agendamentos futuros, confirmar serviços agendados, realizar o serviço, avaliar o cliente.

* **Desenvolvedores do aplicativo -** 
desenvolver e manter o aplicativo, garantir a usabilidade, confiabilidade e segurança do aplicativo.

* **Processadores de pagamento -** 
processar pagamentos de forma segura.

* **Empresas de publicidade -** 
promover e divulgar o aplicativo para aumentar o número de usuários e clientes.

# Especificação de Caso de Uso
![](https://github.com/rafaeldocarmo/DesenvolvimentoII/blob/main/especificao%20caso%20de%20uso.jpg?raw=true)
![](https://github.com/rafaeldocarmo/DesenvolvimentoII/blob/main/fluxo%20principal.jpg?raw=true)![](https://github.com/rafaeldocarmo/DesenvolvimentoII/blob/main/fluxoss.jpg?raw=true)


# Modelo de Domínio 
**Para este aplicativo, teremos as seguintes classes:**
* **Cliente:** 
representa o cliente que deseja agendar um serviço de cabeleireiro em casa. Tem os atributos nome, email, telefone e endereço.
* **Fornecedor:** 
representa o cabeleireiro que oferece serviços de beleza em casa. Tem os atributos nome, email, telefone, endereço, especialidade e avaliações.
* **Serviço:** 
representa o serviço de corte de cabelo, tingimento ou estilização que o cliente deseja agendar. Tem os atributos tipo de serviço, preço e duração.
* **Agendamento:** 
representa o agendamento do serviço por parte do cliente. Tem os atributos data, horário, status e avaliação.
* **Pagamento:** 
representa o pagamento feito pelo cliente ao fornecedor pelo serviço prestado. Tem os atributos valor, data, método de pagamento e status.
* **Além dessas classes, teremos as seguintes associações:**
O cliente faz um agendamento com um fornecedor.
O fornecedor oferece um serviço ao cliente.
O cliente faz um pagamento ao fornecedor pelo serviço prestado.
* **Também teremos a seguinte herança:**
O fornecedor é um tipo de usuário, que tem os atributos email e senha.

# Prototipação 
**Quanto à prototipação das telas, utilizaremos a ferramenta Figma para elaborar os wireframes das principais telas do aplicativo. As telas que serão desenvolvidas são:**
* **Tela de login:** 
onde o usuário deve inserir seu email e senha para acessar o aplicativo.
* **Tela de cadastro de cliente:** 
onde o cliente pode se cadastrar no aplicativo, inserindo seus dados pessoais.
* **Tela de pesquisa de fornecedor:** 
onde o cliente pode pesquisar fornecedores disponíveis para atender em sua região.
* **Tela de perfil do fornecedor:** 
onde o cliente pode ver informações detalhadas sobre o fornecedor selecionado, incluindo avaliações de outros usuários.
* **Tela de agendamento:** 
onde o cliente pode agendar um serviço com um fornecedor, escolhendo o tipo de serviço, data e horário desejados.
* **Tela de pagamento:** 
onde o cliente pode efetuar o pagamento pelo serviço agendado, escolhendo o método de pagamento e inserindo os dados necessários.
* **Tela de confirmação de agendamento:** 
onde o cliente pode confirmar o agendamento após inserir as informações de pagamento.
* **Tela de histórico de agendamentos:** 
onde o cliente pode visualizar seus agendamentos passados e suas avaliações.

# Wireframe

![](https://github.com/rafaeldocarmo/DesenvolvimentoII/blob/main/wireframe-%20figma.jpeg?raw=true)

# Diagrama de classes

![](https://github.com/rafaeldocarmo/DesenvolvimentoII/blob/main/diagrama%20de%20classesv1.jpg?raw=true)

# Especificação Suplementar

**Histórico de Revisões:**

![](https://github.com/rafaeldocarmo/DesenvolvimentoII/blob/main/Screenshot_1.jpg)

**Segurança:** 
* Toda utilização requer autenticação do usuário.
* Cadastrar um email para recuperação.
* Para usuários da gerência, a autenticação deve ser realizada utilizando duplo fator de verificação.

**Usabilidade:** 
Interface de usuário intuitiva e fácil de usar, com navegação clara e intuitiva para pesquisa, agendamento e pagamento e possibilidade de selecionar cabeleireiros disponíveis com base na localização atual do usuário.
Exibição clara de informações relevantes sobre cada cabeleireiro, como avaliações, preços e serviços oferecidos. Com notificações para lembretes de agendamento, confirmação do serviço e atualizações sobre o andamento do serviço.

**Confiabilidade:** 
Garantia da segurança dos dados pessoais dos usuários e dos cabeleireiros e disponibilidade de suporte técnico eficiente para solucionar problemas e garantir a satisfação dos usuários.

**Desempenho:** 
Capacidade de lidar com grande volume de usuários e transações simultâneas, velocidade e eficiência na pesquisa de cabeleireiros disponíveis, e tempo de resposta rápido para a confirmação de agendamento e atualizações de serviço. Com o funcionamento sem interrupções ou falhas que possam prejudicar a experiência do usuário.

# Requisitos Funcionais 

**Cadastro de cliente:**
o aplicativo deve permitir que os usuários se cadastrem como clientes, inserindo suas informações pessoais, como nome, endereço, número de telefone e endereço de e-mail.

**Cadastro de fornecedor:** 
o aplicativo deve permitir que cabeleireiros se cadastrem como fornecedores, fornecendo suas informações pessoais, como nome, endereço, número de telefone, endereço de e-mail, especialidade e avaliações.

**Pesquisar fornecedores de serviços:** 
o aplicativo deve permitir que os usuários pesquisem cabeleireiros disponíveis para atender em suas casas com base em sua localização.

**Selecionar fornecedor de serviço:** 
o aplicativo deve permitir que os usuários selecionem um fornecedor de serviço com base em suas preferências e informações sobre o cabeleireiro, como especialidade e avaliações.

**Selecionar tipo de serviço:** 
o aplicativo deve permitir que os usuários escolham o tipo de serviço que desejam agendar, como corte de cabelo, tingimento ou estilização.

**Escolher data e hora:** 
o aplicativo deve permitir que os usuários escolham a data e hora para o serviço.

**Visualizar agendamentos futuros:** 
o aplicativo deve permitir que os usuários visualizem seus agendamentos futuros.

**Confirmar agendamentos de corte de cabelo em casa:** 
o aplicativo deve permitir que os usuários confirmem seus agendamentos, incluindo uma revisão do serviço a ser prestado e a possibilidade de pagamento.

**Cancelar agendamento de corte de cabelo em casa:**
o aplicativo deve permitir que os usuários cancelem seus agendamentos existentes.

**Avaliar serviço:**
o aplicativo deve permitir que os usuários avaliem o serviço prestado pelos cabeleireiros, contribuindo para o processo de classificação de qualidade dos serviços.

**Processamento de pagamento:**
o aplicativo deve permitir que os usuários façam o pagamento pelos serviços prestados, de maneira segura e confiável.

**Comunicação com fornecedor:** 
o aplicativo deve permitir que os usuários comuniquem diretamente com os fornecedores de serviços, para esclarecer dúvidas ou fazer solicitações específicas.

**Gerenciamento de perfil de usuário:**
o aplicativo deve permitir que os usuários gerenciem seus perfis, atualizando informações pessoais ou alterando preferências.

**Gerenciamento de perfil de fornecedor:** 
o aplicativo deve permitir que os fornecedores gerenciem seus perfis, atualizando informações pessoais, especialidades e avaliações.

# Diagrama Sequêncial UML
![](https://github.com/rafaeldocarmo/DesenvolvimentoII/blob/main/diagramasequencia.jpg?raw=true)

O usuário acessa as informações do profissional na plataforma, seleciona uma data e hora disponível para agendamento, confirma o agendamento e pode cancelá-lo, se necessário. Após o serviço, ele pode avaliar a experiência. O profissional, por sua vez, acessa sua agenda na plataforma, verifica a disponibilidade para a data e hora solicitadas pelo usuário, confirma o agendamento e cancela-o, se necessário.


**Segue a descrição das responsabilidades de cada objeto de acordo com os padrões GRASP:**

**Especialista:**
A responsabilidade de acessar as informações do profissional é atribuída ao objeto Usuário, que é especialista em conhecer as informações dos profissionais.

**Controlador:**
O objeto AgendamentoController é responsável no agendando, cancelando e confirmando as informações do agendamento.

**Criador:**
O objeto Plataforma é responsável por criar e manter a lista de horários disponíveis para o profissional e os agendamentos futuros.

**Indireção:**
A interação entre Usuário e Profissional ocorre por meio da Plataforma, que atua como intermediário.

**Polimorfismo:**
A Plataforma é capaz de gerenciar a interação entre diferentes usuários e profissionais, utilizando a mesma lógica de agendamento e confirmação para todos.

# Diagrama de Componentes
![](https://github.com/rafaeldocarmo/DesenvolvimentoII/blob/main/diagramadecomponentes.jpeg?raw=true)

**Descrição de cada componente:** 

**InterfaceUbelereiro:** está conectado ao componente ControladorApp para permitir a interação da interface do usuário com as funcionalidades do aplicativo.

**GerenciadorAgendamento:** está conectado ao componente ControladorApp para gerenciar os agendamentos no aplicativo.

**GerenciadorAgendamento:** está conectado ao componente SGDB para armazenar e acessar os dados relacionados aos agendamentos.

**GerenciadorFornecedor:** está conectado ao componente SGDB para armazenar e acessar os dados relacionados aos fornecedores.

**GerenciadorClientes:** está conectado ao componente SGDB para armazenar e acessar os dados relacionados aos clientes.

**Autenticador:** está conectado ao componente SGDB para autenticar e verificar as credenciais dos usuários no sistema.

# Diagrama de Pacotes
![](https://github.com/rafaeldocarmo/DesenvolvimentoII/blob/main/diagramdepacotes.jpg?raw=true)