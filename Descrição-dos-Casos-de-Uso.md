## UC-01 - Realizar cadastro de usuário
| **Identificação**       | UC-01 - Realizar cadastro de usuário                              |
|-------------------------|-------------------------------------------------------------------|
| **Função**              | Cadastrar usuário no sistema da corretora                        |
| **Atores**              | Usuário, Funcionário                                             |
| **Pré-condição**        | Não possuir cadastro e ser maior de idade                        |
| **Pós-condição**        | Enviar a solicitação de cadastro para um funcionário interno da corretora |
| **Fluxo Principal**     | 1. Usuário seleciona a opção de cadastro. <br> 2. Usuário preenche o formulário de cadastro com os dados de nome completo, data de nascimento, CPF, e-mail, telefone, RG, nacionalidade, sexo, PPE, ocupação profissional, endereço, patrimônio e renda mensal. [FS001] <br> 3. O sistema processa os dados e envia para análise de um funcionário interno da corretora. <br> 4. Redireciona para o UC-02. <br> 5. O sistema envia um e-mail informando a aprovação de cadastro e com uma senha de primeiro acesso. [FS002] <br> 6. Usuário é redirecionado para a tela de nova senha, para cadastrar uma senha definitiva. <br> 7. O sistema confirma a nova senha cadastrada e redireciona o usuário para a página inicial da plataforma |
| **Fluxo Secundário [FS001]** | O sistema notifica o usuário caso algum campo esteja em branco ou inválido. |
| **Fluxo Secundário [FS002]** | O sistema envia um e-mail informando a reprovação do cadastro e o motivo, após análise dos dados enviados. |

## UC-02 - Aprovar solicitação de cadastro
| **Identificação** | UC-02 - Aprovar solicitação de cadastro |
|-------------------|-----------------------------------------|
| **Função**        | Aprovar a solicitação de cadastro vinda de um novo usuário |
| **Atores**        | Funcionário |
| **Pré-condição**  | Usuário ter preenchido o formulário de cadastro da corretora |
| **Pós-condição**  | Usuário receber sua senha de primeiro acesso para acessar a plataforma |
| **Fluxo Principal** | 1. O sistema envia um e-mail para o funcionário da corretora informando o novo cadastro <br> 2. Funcionário revisa os dados e documentos enviados pelo novo usuário <br> 3. Funcionário verifica a situação legal do usuário, através de órgãos oficiais do governo <br> 4. Funcionário aprova o cadastro do usuário [FS001] <br> 5. O sistema gera uma senha temporária para o primeiro acesso do usuário |
| **Fluxo Secundário [FS001]** | 1. Funcionário reprova o cadastro do usuário, informando o motivo da reprovação <br> 2. O sistema notifica o usuário via e-mail da reprovação do seu cadastro |

## UC-03 - Logar na plataforma
| **Identificação**       | UC-03 - Logar na plataforma                              |
|-------------------------|-----------------------------------------------------------|
| **Função**              | Permitir que um usuário faça login na plataforma         |
| **Atores**              | Usuário                                                    |
| **Pré-condição**        | Usuário ter um cadastro ativo na plataforma               |
| **Pós-condição**        | Usuário é autenticado e tem acesso à plataforma           |
| **Fluxo Principal**     | 1. Usuário acessa a página de login. <br> 2. Usuário insere o e-mail e a senha. <br> 3. O sistema valida as credenciais. [FS001] <br> 4. O sistema autentica o usuário e redireciona para a página inicial da plataforma. |
| **Fluxo Secundário [FS001]**    | 1. Se as credenciais estiverem incorretas, o sistema exibe uma mensagem de erro. <br> 2. O usuário tem a opção de tentar novamente. <br> 3. Após 5 tentativas de login inválidas, o sistema bloqueia o acesso do usuário. <br> 4. O sistema envia um e-mail ao usuário informando sobre o bloqueio de sua conta e instruções para desbloqueio. |

## UC-04 - Recuperar senha por e-mail
| **Identificação**       | UC-04 - Recuperar senha por e-mail                        |
|-------------------------|------------------------------------------------------------|
| **Função**              | Permitir que o usuário recupere a senha por e-mail         |
| **Atores**              | Usuário                                                    |
| **Pré-condição**        | Usuário ter um e-mail cadastrado na plataforma             |
| **Pós-condição**        | Usuário recebe um e-mail com instruções para redefinir a senha |
| **Fluxo Principal**     | 1. Usuário acessa a página de recuperação de senha. <br> 2. Usuário insere o e-mail cadastrado. <br> 3. O sistema valida o e-mail. <br> 4. O sistema envia um e-mail ao usuário com um link para redefinir a senha. <br> 5. Usuário clica no link e é redirecionado para a página de redefinição de senha. [FS001] <br> 6. Usuário define uma nova senha e confirma a alteração. <br> 7. O sistema atualiza a senha e confirma a alteração para o usuário. |
| **Fluxo Secundário [FS001]**    | 1. Usuário clica no link de solicitação de redefinição de senha pela área de suporte. <br> 2. O sistema gera uma nova senha temporária para o usuário e envia pelo e-mail. <br> 3. Usuário acessa o sistema com a senha temporária e é redirecionado para a tela de nova senha. <br> 4. Usuário define uma nova senha e confirma a alteração. <br> 5. O sistema atualiza a senha e confirma a alteração para o usuário. |

## UC-05 - Alterar senha
| **Identificação**     | UC-05 Alterar senha                                                             |
|-------------------|---------------------------------------------------------------------------------|
| **Função**        | Permite usuário alterar sua senha pela plataforma ou na área de suporte         |
| **Atores**        | Usuário                                                                         |
| **Pré-condição**  | Usuário estar cadastrado e logado na plataforma                                 |
| **Pós-condição**  | Usuário poderá usar nova senha desejada                                         |
| **Fluxo Principal** | 1. Usuário acessa a área de alterar senha da conta, em seu perfil.<br> 2. Usuário clica na opção de alteração de senha, e é redirecionado para outra página.<br> 3. Usuário escolhe a opção para alterar senha por conta própria ou pelo suporte. [FS001]<br> 4. Usuário insere sua senha antiga, e a senha nova duas vezes (ambas devem ser iguais). <br> 5. Usuário confirma a troca de senha.<br> 6. Sistema processa a alteração e desloga o usuário da plataforma para logar de novo.|
| **Fluxo Secundário [FS001]** | 1. Usuário seleciona troca de senha pela área de suporte. <br> 2. Sistema redireciona ele para área de suporte, mostrando passo a passo como alterar a senha e seus requisitos. <br> 3. Usuário segue as instruções, e altera sua senha. <br> 4. Sistema retorna usuário para o aplicativo, podendo logar já com sua nova senha.|

## UC-06 - Alterar dados cadastrais

| **Identificação**     | UC-06 Alterar dados cadastrais                                                             |
|-----------------------|-------------------------------------------------------------------------------------------|
| **Função**            | Permite usuário alterar seus dados cadastrais na plataforma                                |
| **Atores**            | Usuário                                                                                    |
| **Pré-condição**      | Usuário estar cadastrado e logado na plataforma                                            |
| **Pós-condição**      | Usuário alterará seu perfil de acordo com o dado cadastral modificado                      |
| **Fluxo Principal**   | 1. Usuário acessa área de dados cadastrais em seu perfil.<br> 2. Usuário seleciona para editar os dados.<br> 3. Sistema abre o formulário de cadastro com as opções que podem ser alteradas.<br> 4. Usuário faz a alteração dos dados desejados. [FS001]<br> 5. Usuário insere sua senha e confirma. [F002]<br> 6. Sistema faz a modificação dos dados selecionados e manda um email confirmando a alteração.|
| **Fluxo Secundário [FS001]** | 1. Usuário insere um dado cadastral inválido ou deixa campo em branco.<br> 2. Sistema sinaliza que o campo está preenchido incorretamente ou foi deixado em branco.<br> 3. Usuário preenche novamente os dados e retorna para o passo 4 no fluxo principal. |
| **Fluxo Secundário [FS002]** | 1. Usuário insere a senha errada.<br> 2. Sistema notifica que a senha está incorreta, e pede para o usuário digitar novamente.<br> 3. Caso a senha esteja correta, usuário retorna para o passo 5 do fluxo principal. |

## UC-07 - Enviar ordem de compra (OC)
| **Identificação**     | UC-07 Enviar ordem de compra (OC)                                                            |
|-----------------------|-----------------------------------------------------------------------------------------|
| **Função**            | Permite usuário criar e enviar ordem de compras                                          |
| **Atores**            | Usuário                                                                                  |
| **Pré-condição**      | Usuário selecionar fundo imobiliário/ação para enviar OC                                 |
| **Pós-condição**      | Usuário tem uma OC de acordo com sua escolha                                             |
| **Fluxo Principal**   | 1. Usuário escolhe algum fundo/ação para criar e enviar uma ordem de compra.<br> 2. Sistema analisa a OC e registra ela na plataforma. [FS001]<br> 3. Usuário agora possui uma OC registrada, entrando na fila junto de outras OC's do ativo escolhido.<br> 4. Sistema emite sinal quando OC for executado de acordo com o valor e quantidade escolhida. |
| **Fluxo Secundário [FS001]** | 1. Sistema recusa ordem de compra (mercado fechado ou data incorreta).<br> 2. Sistema notifica usuário que OC foi recusada.<br> 3. Usuário pode alterar essa OC (vai para UC-09) ou cancelar (vai para UC-10). |

## UC-08 Enviar OC com Gatilho
Identificação | UC-08 Enviar OC com Gatilho
-- | --
Objetivo | Permitir que o usuário envie uma ordem de compra de ações que será executada automaticamente quando o preço de uma determinada ação atingir um valor específico previamente definido pelo usuário.
Ator(es) | - Usuário (Investidor) - Sistema de Cotações (API da B3)
Pré-condições | - O usuário deve estar autenticado no sistema. - O cadastro do usuário deve ter sido previamente liberado após a conferência da documentação. - O usuário deve ter saldo disponível para a compra. - A ação desejada deve estar disponível para negociação no sistema.
Pós-condições | - A ordem de compra com gatilho será registrada no sistema e ficará aguardando a condição definida pelo usuário. - O usuário poderá visualizar a ordem em sua carteira e no histórico de ordens. - O sistema deve monitorar continuamente a cotação da ação para verificar se a condição do gatilho foi atingida.
Fluxo Principal | 1. O caso de uso se inicia quando o usuário seleciona a opção de enviar uma ordem de compra com gatilho.<br> 2. O sistema apresenta ao usuário um formulário para a criação da ordem de compra, incluindo a seleção da ação, quantidade desejada, e o valor do gatilho. <br> 3. O usuário preenche as informações necessárias, como: - Ação que deseja comprar. - Quantidade de ações. - Preço-alvo para o gatilho. <br> 4. O sistema verifica se o usuário possui saldo suficiente para realizar a compra no preço-alvo definido. <br> 5. O usuário confirma os dados da ordem de compra.<br> 6. O sistema registra a ordem de compra com gatilho e envia uma confirmação ao usuário.<br> 7. A ordem de compra fica armazenada no sistema, aguardando a condição do gatilho ser atingida.<br> 8. O Sistema de Cotações monitora as cotações da ação em tempo real através da API da B3.<br> 9. Quando o preço da ação atinge o valor do gatilho, o sistema automaticamente envia a ordem de compra para o mercado.<br> 10. O usuário recebe uma notificação confirmando que a ordem foi executada, ou que o preço-alvo foi atingido, mas a ordem não foi executada devido a condições de mercado (como falta de liquidez).
Fluxo Secundario | FA1 - Condição do Gatilho não é Atingida:- Se o preço da ação não atingir o valor do gatilho até o fim do dia de negociação, o sistema mantém a ordem ativa ou cancela a ordem conforme configuração escolhida pelo usuário (ordem do dia ou ordem válida até cancelamento). <br> FA2 - Saldo Insuficiente:- Se o sistema verificar que o usuário não possui saldo suficiente, ele informa o usuário e o fluxo principal é interrompido.
Fluxo Secundario | - E1: Se houver uma falha na comunicação com a API da B3 durante o monitoramento da ação, o sistema deve tentar novamente e notificar o usuário em caso de persistência do erro. <br> - E2: Se a ação for suspensa pela B3 ou houver algum impedimento para negociação, o sistema deve cancelar a ordem de compra e notificar o usuário.

## Consultar Ordem de Compra
Identificação | Consultar Ordem de Compra
-- | --
Objetivo | Permitir que o usuário consulte o status e os detalhes de suas ordens de compra de ações no sistema.
Ator(es) | - Usuário (Investidor)
Pré-condições | - O usuário deve estar autenticado no sistema.
Pós-condições | - O usuário visualiza o status atualizado das ordens de compra, bem como os detalhes associados a cada ordem.
Fluxo Principal | 1. O caso de uso se inicia quando o usuário seleciona a opção de consultar ordens de compra no sistema.<br>2. O sistema exibe uma lista de todas as ordens de compra que o usuário enviou, incluindo informações básicas como ação, quantidade, preço e status da ordem. <br>3. O usuário pode clicar em uma ordem específica para visualizar mais detalhes. <br>4. O sistema apresenta os detalhes completos da ordem, como data de envio, tipo de ordem (a mercado, limitada, com gatilho), e o histórico de status da ordem.<br>5. O usuário verifica as informações e pode fechar a visualização ou retornar à lista de ordens.
Fluxos Alternativos | FA1 - Nenhuma Ordem de Compra Encontrada:- Se o usuário não tiver enviado nenhuma ordem de compra, o sistema informa que não há ordens disponíveis para consulta.
Exceções | E1 - Erro de Comunicação com a Base de Dados:- Se ocorrer um erro na comunicação com a base de dados durante a consulta, o sistema deve exibir uma mensagem de erro e permitir que o usuário tente novamente mais tarde.

## Modificar Ordem de Compra
Identificação | Modificar Ordem de Compra
-- | --
Objetivo | Permitir que o usuário modifique uma ordem de compra de ações que já foi enviada, mas ainda não foi executada.
Ator(es) | - Usuário (Investidor)
Pré-condições | - O usuário deve estar autenticado no sistema. - A ordem de compra deve estar no status que permita modificações (por exemplo, pendente ou em espera).
Pós-condições | - A ordem de compra é atualizada com os novos parâmetros definidos pelo usuário.
Fluxo Principal | 1. O caso de uso se inicia quando o usuário seleciona a opção de modificar uma ordem de compra no sistema.<br>2. O sistema exibe uma lista de todas as ordens de compra que podem ser modificadas.<br>3. O usuário seleciona a ordem de compra que deseja modificar.<br>4. O sistema exibe os detalhes da ordem selecionada, permitindo que o usuário altere parâmetros como quantidade, preço, ou tipo de ordem.<br>5. O usuário faz as alterações desejadas e confirma a modificação.<br>6. O sistema valida as novas informações e, se estiverem corretas, atualiza a ordem de compra com os novos dados.<br>7. O sistema informa ao usuário que a modificação foi realizada com sucesso.
Fluxos Alternativos | FA1 - Ordem Não Pode ser Modificada:- Se o usuário tentar modificar uma ordem que já foi executada ou que está em um status que não permite modificações, o sistema informa que a alteração não é permitida.<br>FA2 - Modificação Rejeitada:- Se as novas informações fornecidas pelo usuário não forem válidas (por exemplo, preço fora do limite permitido), o sistema exibe uma mensagem de erro e solicita que o usuário corrija as informações.
Exceções | E1 - Erro de Comunicação com a Base de Dados:<br>- Se ocorrer um erro na comunicação com a base de dados durante a tentativa de modificação, o sistema deve exibir uma mensagem de erro e permitir que o usuário tente novamente mais tarde.

## Cancelar Ordem de Compra
Identificação | Cancelar Ordem de Compra
-- | --
Objetivo | Permitir que o usuário cancele uma ordem de compra de ações que já foi enviada, mas ainda não foi executada.
Ator(es) | - Usuário (Investidor)
Pré-condições | - O usuário deve estar autenticado no sistema. - A ordem de compra deve estar em um status que permita cancelamento (por exemplo, pendente ou em espera).
Pós-condições | - A ordem de compra é cancelada e não será mais executada.<br> - O status da ordem é atualizado para "Cancelada" no sistema.
Fluxo Principal | 1. O caso de uso se inicia quando o usuário seleciona a opção de cancelar uma ordem de compra no sistema.<br>2. O sistema exibe uma lista de todas as ordens de compra que podem ser canceladas.<br>3. O usuário seleciona a ordem de compra que deseja cancelar.<br>4. O sistema exibe os detalhes da ordem selecionada e solicita a confirmação do cancelamento.<br>5. O usuário confirma o cancelamento da ordem.<br>6. O sistema valida a solicitação e, se estiver correta, cancela a ordem de compra.<br>7. O sistema atualiza o status da ordem para "Cancelada" e informa ao usuário que o cancelamento foi realizado com sucesso.
Fluxos Alternativos | FA1 - Ordem Não Pode ser Cancelada:- Se o usuário tentar cancelar uma ordem que já foi executada ou que está em um status que não permite cancelamento, o sistema informa que o cancelamento não é permitido.
Exceções | E1 - Erro de Comunicação com a Base de Dados:- Se ocorrer um erro na comunicação com a base de dados durante a tentativa de cancelamento, o sistema deve exibir uma mensagem de erro e permitir que o usuário tente novamente mais tarde.

## UC-11 - Enviar ordem de venda (OV)

| **Identificação**         | UC-11 Enviar ordem de venda (OV)                                                        |
|---------------------------|-----------------------------------------------------------------------------------------|
| **Função**                | Permite ao usuário criar e enviar uma ordem de venda de ativos (fundos imobiliários, ações) |
| **Atores**                | Usuário                                                                                  |
| **Pré-condição**          | Usuário deve estar autenticado e possuir ativos disponíveis para venda na lista.      |
| **Pós-condição**          | Uma ordem de venda (OV) é criada e enviada para o mercado, aguardando execução.          |
| **Fluxo Principal**       | 1. Usuário acessa sua lista e seleciona o ativo que deseja vender.<br>2. Usuário escolhe a quantidade de ativos e define o preço desejado para a venda.<br>3. Usuário revisa e confirma os detalhes da OV.<br>4. Sistema verifica a disponibilidade dos ativos e a validade da OV (mercado aberto, data correta, etc.).<br>5. Sistema registra a OV e a coloca na fila de execução do mercado. [FS001]<br>6. Sistema emite uma notificação ao usuário quando a OV for efetivada. |
| **Fluxo Alternativo [FS001]** | 1. Sistema identifica que o mercado está fechado ou que os dados fornecidos estão incorretos.<br>2. Sistema notifica o usuário sobre o problema e sugere correções.<br>3. Usuário pode alterar OV (vai para UC-14) ou cancelar (vai para UC-15). |

## UC-12 - Enviar ordem de venda com gatilho (OV com Gatilho)

| **Identificação**         | UC-12 Enviar ordem de venda com gatilho (OV com Gatilho)                                |
|---------------------------|-----------------------------------------------------------------------------------------|
| **Função**                | Permite ao usuário criar e enviar uma ordem de venda de ativos com gatilho. |
| **Atores**                | Usuário                                                                                  |
| **Pré-condição**          | Usuário deve estar autenticado, possuir ativos disponíveis para venda na lista e definir os parâmetros do gatilho. |
| **Pós-condição**          | Uma ordem de venda com gatilho é criada e monitorada pelo sistema até o disparo ou expiração do gatilho. |
| **Fluxo Principal**       | 1. Usuário acessa sua lista e seleciona o ativo que deseja vender.<br>2. Usuário define o tipo de gatilho (ex.: stop loss, stop gain) e estabelece os parâmetros (ex.: preço de disparo, preço de venda).<br>3. Usuário revisa e confirma os detalhes da OV com gatilho.<br>4. Sistema valida os parâmetros do gatilho e verifica a disponibilidade dos ativos.<br>5. Sistema registra a OV com gatilho e começa a monitorar as condições do mercado para disparo do gatilho. [FS001]<br>6. Sistema executa a OV automaticamente quando as condições do gatilho são atingidas, ou notifica o usuário se a OV expirar sem execução. |
| **Fluxo Alternativo [FS001]** | 1. Sistema identifica que os parâmetros do gatilho são inválidos (ex.: preço de disparo maior que o preço de venda, mercado fechado, etc.).<br>2. Sistema notifica o usuário sobre o problema e sugere correções.<br>3. Usuário pode alterar OV (vai para UC-14) ou cancelar (vai para UC-15). |

## UC-13 - Consultar Ordem de Venda (OV)

| **Identificação**         | UC-13 Consultar Ordem de Venda (OV)                                                    |
|---------------------------|-----------------------------------------------------------------------------------------|
| **Função**                | Permite ao usuário visualizar os detalhes de suas ordens de venda ativas, pendentes, executadas ou canceladas. |
| **Atores**                | Usuário                                                                                  |
| **Pré-condição**          | Usuário deve estar autenticado e possuir ordens de venda no histórico ou ativas.         |
| **Pós-condição**          | Detalhes das ordens de venda são exibidos para o usuário.                                |
| **Fluxo Principal**       | 1. Usuário acessa a seção de ordens no sistema.<br>2. Sistema exibe uma lista de todas as ordens de venda associadas ao usuário, categorizadas por status (ativas, pendentes, executadas, canceladas).<br>3. Usuário seleciona uma ordem de venda específica para ver os detalhes.<br>4. Sistema exibe as informações detalhadas da OV, incluindo ativo, quantidade, preço, status e data. |
| **Fluxo Alternativo [FS001]** | 1. Se o usuário não possui ordens de venda, o sistema exibe uma mensagem informando que não há ordens disponíveis para consulta. |

## UC-14 - Modificar Ordem de Venda (OV)

| **Identificação**         | UC-14 Modificar Ordem de Venda (OV)                                                     |
|---------------------------|-----------------------------------------------------------------------------------------|
| **Função**                | Permite ao usuário modificar os parâmetros de uma ordem de venda ativa ou pendente.     |
| **Atores**                | Usuário                                                                                  |
| **Pré-condição**          | Usuário deve estar autenticado e possuir uma ordem de venda ativa ou pendente que permita modificações. |
| **Pós-condição**          | A ordem de venda é modificada e atualizada no sistema.                                   |
| **Fluxo Principal**       | 1. Usuário acessa a lista de ordens de venda ativas ou pendentes.<br>2. Usuário seleciona a OV que deseja modificar.<br>3. Sistema exibe os detalhes atuais da OV e opções para modificação (ex.: preço, quantidade, data de validade).<br>4. Usuário faz as alterações desejadas e confirma a modificação.<br>5. Sistema valida as alterações e atualiza a OV no mercado, mantendo o usuário informado sobre o sucesso da operação. |
| **Fluxo Alternativo [FS001]** | 1. Sistema identifica que a OV não pode ser modificada (ex.: já foi parcialmente executada ou o mercado está fechado).<br>2. Sistema notifica o usuário sobre a impossibilidade de modificação, permitindo que ele cancele a OV (vai para UC-15) ou mantenha as configurações atuais. |

## UC-15 - Cancelar Ordem de Venda (OV)

| **Identificação**         | UC-15 Cancelar Ordem de Venda (OV)                                                      |
|---------------------------|-----------------------------------------------------------------------------------------|
| **Função**                | Permite ao usuário cancelar uma ordem de venda ativa ou pendente.                       |
| **Atores**                | Usuário                                                                                  |
| **Pré-condição**          | Usuário deve estar autenticado e possuir uma ordem de venda ativa ou pendente que permita cancelamento. |
| **Pós-condição**          | A ordem de venda é cancelada e removida da fila de execução no mercado.                  |
| **Fluxo Principal**       | 1. Usuário acessa a lista de ordens de venda ativas ou pendentes.<br>2. Usuário seleciona a OV que deseja cancelar.<br>3. Sistema exibe um aviso de confirmação, destacando as consequências do cancelamento.<br>4. Usuário confirma o cancelamento.<br>5. Sistema remove a OV da fila de execução e notifica o usuário sobre o sucesso da operação. |
| **Fluxo Alternativo [FS001]** | 1. Sistema identifica que a OV não pode ser cancelada (ex.: já foi totalmente executada).<br>2. Sistema notifica o usuário sobre a impossibilidade de cancelamento e exibe as opções disponíveis (ex.: visualizar detalhes ou histórico da OV). |





