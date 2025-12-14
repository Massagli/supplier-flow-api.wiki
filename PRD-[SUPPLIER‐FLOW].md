# Introdução

**processo:**
O processo de solicitação de fornecedor consiste no envio dos dados da empresa prestadora de serviços ao time de facilities para validação e análise da operação. Na solicitação, é necessário informar os dados da empresa, o serviço que será contratado, o valor, o motivo da contratação e a data do serviço.

**Ferramenta atual:**
Atualmente, o processo de solicitação pode ser realizado de forma mais bruta por meio de diversas ferramentas que não garantem a robustez, a padronização e a organização necessárias para um processo do dia a dia. É comum que empresas utilizem planilhas, trocas de e-mails, mensagens em aplicativos como WhatsApp ou até formulários genéricos, o que dificulta o controle, a rastreabilidade das informações, o acompanhamento de status e a centralização dos dados, além de aumentar a chance de erros e retrabalho.


# Descrição do produto

**Definição:**
A proposta do projeto é a criação de um sistema de solicitação de fornecedores no qual o usuário preenche todas as informações necessárias para a análise do pedido, enquanto o time de facilities possui uma interface dedicada para receber, avaliar e aprovar ou rejeitar as solicitações.

**Objetivo:**
O principal objetivo do projeto é garantir um histórico rastreável de todo o processo, desde a abertura da solicitação até sua decisão final, assegurando transparência, organização e controle das informações.
Esse tipo de produto é importante porque centraliza os dados das contratações e possibilita análises de negócio mais precisas, como o acompanhamento de gastos, identificação de padrões de contratação e apoio no planejamento de budget da empresa, gerando insights valiosos para a tomada de decisão.

**Benefício:**
* Centralização das solicitações de fornecedores em um único sistema, evitando o uso de múltiplas ferramentas e a dispersão de informações.
* Padronização do processo de solicitação, garantindo que todas as informações necessárias sejam preenchidas corretamente.
* Maior rastreabilidade e transparência, com histórico completo das solicitações, aprovações, rejeições e responsáveis em cada etapa.
* Redução de erros e retrabalho, ao eliminar processos manuais e comunicações informais.
* Agilidade na análise e tomada de decisão pelo time de facilities, com melhor visualização e organização das demandas.
* Base de dados estruturada para análises de negócio, possibilitando insights sobre custos, frequência de contratações e apoio no planejamento de budget da empresa.

**Público-alvo:**
* Colaboradores e áreas da empresa que necessitam solicitar a contratação de fornecedores ou serviços terceirizados.
* Time de facilities, responsável pela análise, validação e aprovação das solicitações.
* Gestores e lideranças que precisam acompanhar o histórico, os custos e os indicadores relacionados às contratações.
* Áreas administrativas e financeiras que utilizam os dados do processo para controle, auditoria e planejamento orçamentário.




# Necessidades

**Time de facilities:**
1. O time de facilities precisa de uma interface própria para visualizar todas as solicitações realizadas pelos usuários.
2. O time de facilities precisa filtrar as solicitações por usuário, time, status, data de solicitação, data do serviço e fornecedor.
3. O time de facilities precisa acessar cada solicitação individualmente para visualizar seus detalhes completos.
4. O time de facilities precisa aprovar ou recusar as solicitações.
5. O time de facilities deve poder deixar uma mensagem ou justificativa na solicitação quando ela for recusada.
6. O time de facilities precisa acompanhar o histórico e o status das solicitações ao longo do tempo.

**Usuários solicitantes:**
1. Os usuários precisam preencher um formulário com todas as informações da solicitação, como: nome do fornecedor, CNPJ do fornecedor, serviço a ser contratado, valor do serviço, data do serviço e motivo da contratação.
2. Os usuários precisam visualizar o valor restante do budget do seu time e a comparação com o valor da solicitação que está sendo criada.
3. Os usuários precisam visualizar um pré-status da solicitação antes do envio, de acordo com o budget da sua área, sem que isso os impeça de enviar a solicitação, já que haverá análise humana para possíveis exceções.
4. Caso o valor da solicitação ultrapasse o budget disponível, o usuário deve receber uma mensagem informativa antes de enviar a solicitação, por exemplo:
“Sua solicitação está previamente recusada, pois ultrapassou em X o valor restante do budget da área Y.”
5. Os usuários precisam enviar a solicitação para análise do time de facilities.
6. Os usuários precisam visualizar uma lista com todas as solicitações realizadas por eles, incluindo seus respectivos status.
7. Os usuários precisam acessar os detalhes de cada solicitação enviada.

# Requisitos

### Requisitos funcionais
**RF – Usuários Solicitantes**
* RF01 – O sistema deve permitir que usuários criem solicitações de fornecedores preenchendo todos os campos obrigatórios.
* RF02 – O sistema deve exibir ao usuário o valor total do budget disponível da sua área.
* RF03 – O sistema deve calcular e exibir a diferença entre o valor da solicitação e o budget restante da área.
* RF04 – O sistema deve apresentar um pré-status da solicitação antes do envio, com base no budget disponível.
* RF05 – Caso o valor da solicitação ultrapasse o budget, o sistema deve exibir uma mensagem informativa indicando o motivo da pré-reprovação.
* RF06 – O sistema deve permitir que o usuário envie a solicitação mesmo quando o pré-status indicar possível reprovação.
* RF07 – O sistema deve permitir que o usuário visualize todas as solicitações realizadas por ele.
* RF08 – O sistema deve permitir que o usuário visualize os detalhes de cada solicitação enviada.

**RF – Time de Facilities**
* RF09 – O sistema deve disponibilizar uma interface exclusiva para o time de facilities visualizar todas as solicitações.
* RF10 – O sistema deve permitir a filtragem das solicitações por usuário, time, status, fornecedor e datas.
* RF11 – O sistema deve permitir a visualização detalhada de uma solicitação individual.
* RF12 – O sistema deve permitir que o time de facilities aprove ou recuse solicitações.
* RF13 – O sistema deve permitir o registro de mensagens ou justificativas em caso de recusa.
* RF14 – O sistema deve manter o histórico completo de decisões e status das solicitações.

### Requisitos não funcionais:
* RNF01 – O sistema deve possuir uma interface intuitiva e de fácil uso, permitindo que usuários e o time de facilities realizem suas ações sem necessidade de treinamento extensivo.
* RNF02 – O sistema deve responder às principais ações do usuário (criação, envio, listagem e análise de solicitações) em até 2 segundos em condições normais de uso.
* RNF03 – O carregamento da lista de solicitações deve ser otimizado para suportar grande volume de registros.
* RNF04 – O sistema deve garantir autenticação e autorização dos usuários, controlando o acesso conforme o perfil (usuário solicitante ou facilities).
* RNF05 – O sistema deve proteger dados sensíveis, como informações de fornecedores e valores financeiros, por meio de boas práticas de segurança.
* RNF06 – O sistema deve estar disponível durante o horário comercial da empresa

# Métricas de sucesso
* **Tempo médio de análise das solicitações:**
Mede o tempo entre o envio da solicitação pelo usuário e a decisão final do time de facilities. A redução desse tempo indica maior eficiência do processo.

* **Percentual de solicitações aprovadas dentro do budget:**
Avalia quantas solicitações estão alinhadas ao budget disponível no momento do envio, indicando maturidade no planejamento financeiro das áreas.

* **Quantidade de solicitações por área:**
Permite identificar quais áreas geram maior volume de solicitações e apoiar análises de alocação de budget.

* **Valor total solicitado vs. valor total aprovado:**
Compara os valores pedidos com os efetivamente aprovados, ajudando no controle de gastos e na análise de exceções.

* **Número de solicitações com pré-status de possível recusa por budget:**
Indica a frequência de solicitações que ultrapassam o budget disponível, ajudando a identificar falhas de planejamento ou necessidade de ajuste orçamentário.

* **Taxa de retrabalho nas solicitações:**
Mede quantas solicitações precisam ser corrigidas ou reenviadas devido a informações incompletas ou incorretas.

* **Adoção do sistema:**
Percentual de solicitações realizadas pelo SupplierFlow em comparação com outros meios, indicando o nível de adesão da empresa à ferramenta.

* **Satisfação dos usuários:**
Pode ser medida por meio de feedbacks internos ou pesquisas rápidas após a conclusão das solicitações.

