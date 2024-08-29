# Descrição dos Casos de Uso

## UC-01 - Realizar cadastro de usuário
| Identificação       | UC-01 - Realizar cadastro de usuário                              |
|---------------------|-------------------------------------------------------------------|
| Função              | Cadastrar usuário no sistema da corretora                        |
| Atores              | Usuário, Funcionário                                             |
| Pré-condição        | Não possuir cadastro e ser maior de idade                        |
| Pós-condição        | Enviar a solicitação de cadastro para um funcionário interno da corretora |
| Fluxo principal     | > Usuário seleciona a opção de cadastro. <br> > Usuário preenche o formulário de cadastro com os dados de nome completo, data de nascimento, CPF, e-mail, telefone, RG, nacionalidade, sexo, PPE, ocupação profissional, endereço, patrimônio, renda mensal <span style="color:red">[FS001]</span> <br> > O sistema processa os dados, e envia para análise de um funcionário interno da corretora <br> > Redireciona para o UC-02 <br> > O sistema envia um e-mail informando a aprovação de cadastro, e com uma senha de primeiro acesso [FS002] |
| Fluxo secundário [FS001] | > O sistema notifica o usuário caso possua algum campo em branco ou inválido. |
| Fluxo secundário [FS002] | > O sistema envia um e-mail informando a reprovação do cadastro e o motivo, após análise dos dados enviados |
