## Testes de Backend

A maioria dos requisitos propostos no trabalho foram cumpridos e estão funcionando. A parte que ficou faltando nesta primeira entrega foi a parte dos relatórios, que nada mais é que duas rotas (mais 1 hora de trabalho, ou menos).

Os testes devem ser feitos usando o Postman, prestando atenção no arquivo de rotas para saber para onde as requisições devem ser enviadas.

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
    "phone": "",`
    "cell": "(16) 99123-9505"
}`