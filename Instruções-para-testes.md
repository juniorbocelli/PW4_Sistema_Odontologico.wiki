## Testes de Backend

A maioria dos requisitos propostos no trabalho foram cumpridos e estão funcionando. A parte que ficou faltando nesta primeira entrega foi a parte dos relatórios, que nada mais é que duas rotas (mais 1 hora de trabalho, ou menos).

Os testes devem ser feitos usando o **Postman**, prestando atenção no arquivo de rotas para saber para onde as requisições devem ser enviadas.

Existem duas tarefas agendadas no **cron** do sistema:

* Todos os dias, às 00:00, o sistema envia e-mails de confirmação de presença para todos os clientes com consultas agendadas naquele dia;
* De 5 em 5 minutos, o sistema procura consultas que ocorrerão nas próximas 2 horas e envia um lembrete para o e-mail do cliente.

Para testar o primeiro cron, não é necessário esperar até 00:00, basta alterar a configuração de horário (ver a documentação do pacote).

### Login e Dados de Sessão

Todos as rotas do sistema são protegidas, podendo ser acessadas somente através da criação de uma sessão que acontece ao inserir um login válido, com exceção das rotas de login.

Para poder efetuar os cadastros dos dados, será necessário comentar as linhas que incluem os middlewares que impedem o acesso sem autorização, aos middlewares que fazem alguma coisa.

Esses middleware estão no arquivo: https://github.com/juniorbocelli/PW4_Sistema_Odontologico/blob/main/src/app.js

### Inserção de dados para testes

**Usuários:**

Os usuários são as duas personagens que interagem com o sistema de fato (os clientes interagem confirmando e-mail e consultas).

De acordo com as especificações do sistema, quando o escritório odontológico contratasse o sistema, os dois principais usuários já viriam cadastrados, com instruções para que a empresa contratante mudasse os dados (principalmente a senha), como for conveniente, embora os nomes de usuários, que são únicos, não possam ser alterados.

`{
    "name": "Usuário Escritório",
    "username": "usuario.escritorio",
    "password": "teste123",
    "is_office": true
}`

`{
    "name": "Usuário Dentista",
    "username": "usuario.dentista",
    "password": "teste123",
    "is_office": false
}`

**Clientes:**

Lembrar de mudar o os dados (e-mail e nome) para que os recursos de confirmação por e-mail funcionem corretamente.

`{
    "cpf": "222.222.222-22",
    "name": "José Paulo Bocelli Júnior",
    "gender": "M",
    "birth_date": "1982-06-06",
    "mail": "junior.bocelli@aluno.ifsp.edu.br",
    "phone": "",
    "cell": "(16) 99123-9505"
}`

**Dentes:**

O cadastro dos dentes será feito pela empresa contratada, seguindo o padrão internacional:

* https://pt.wikipedia.org/wiki/Nota%C3%A7%C3%A3o_dent%C3%A1ria_FDI
* https://oodontoworld.wordpress.com/2019/01/14/nomenclatura-dos-dentes-denticao-permanente/

A ideia é criar um componente usando um canvas para cadastrar consultas e procedimentos dentários.

Vamos cadastrar somente um dos dentes para os testes:

`{
    "code": "11",
    "name": "Incisivo central superior"
}`

**Procedimentos:**

Existem dois tipos, os processos gerais e os relacionados a dentes (como está na especificação). Vamos cadastrar um de cada tipo:

`{
    "name": "Limpeza Bucal",
    "price": "30,00",
    "is_dental": false
}`

`{
    "name": "Obturação",
    "price": "100,00",
    "is_dental": true
}`

**Consultas**

A consulta vai unir todas as outras entidades do sistema (com exceção os usuários). Infelizmente duas coisas importantes não puderam ser feitas por falta de tempo: impedir criação de consultas num mesmo horário e a criação de consultas com datas e horários pregressos a data e horário atual. São coisas que serão consertadas até a segunda entrega.

O cadastro:

`{
    "time": "2020-12-18T08:00",
    "value": "0,00",
    "client_id": "1",
    "procedure_id": "1",
    "tooth_code": "11",
    "is_paid": false,
    "is_confirmed": false,
    "is_remember": false
}`

## Testando o login

Para testar o login e a proteção de acesso as rotas do sistema, será necessário habilitar os middlewares desabilitados na hora do cadastro. Como é possível ver no arquivo de rotas (https://github.com/juniorbocelli/PW4_Sistema_Odontologico/blob/main/src/routes.js), temos duas rotas '/login', uma **GET**, que seria a página que exibiria o formulário de login e uma **POST**, que receberia os dados do formulário.

Quando um login é feito com sucesso, o usuário é redirecionado para '/'. Caso tente acessar uma página protegida, será encaminhado para '/login'. Se inserir dados inválidos de login, o usuário permanece em '/login', mas uma mensagem de erro é exibida.