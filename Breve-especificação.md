## Tema proposto pelo aluno

O sistema é um serviço online para administrar um escritório odontológico. Ele deve permitir a um usuário (Escritório), devidamente logado, cadastrar procedimentos, clientes e consultas. Deve manter um histórico de consultas de cada cliente, discriminando os procedimentos de cada consulta entre procedimentos gerais e procedimentos associados a um dente específico do paciente. Deve também possibilitar a impressão de uma fatura relacionada a consulta. Por último, deve existir uma área no sistema que exibe o faturamento do consultório, dado uma data inicial e final. Também é desejável que o sistema exiba o faturamento do consultório por tipo de procedimento.

* É desejável a possibilidade de confirmar ou cancelar uma consulta por e-mail;
* É desejável que o cliente seja avisado por notificação horas antes da consulta marcada, para evitar atrasos.

## Resumo dos requisitos

**RF1**: O sistema deve ser acessado através de um navegador web;

**RF2**: O sistema deve permitir a criação de dois usuários por escritório, um usuário Escritório e um usuário Dentista;

**RF3**: Os usuários Escritório e Dentista devem ser cadastrado pela empresa que administra o sistema. O login é feito usando um nome de usuário e uma senha;

**RF4**: O Sistema deve permitir ao usuário Escritório alterar os seus próprios dados;

**RF5**: O Sistema deve permitir ao usuário Escritório cadastrar e editar um usuário do tipo Dentista;

**RF6**: O Sistema deve permitir ao usuário Escritório cadastrar e editar Clientes;

**RF7**: O Sistema deve permitir ao usuário Escritório cadastrar, editar e cancelar Consultas;

**RF8**: A duração das Consultas deve ser de 30 minutos;

**RF9**: O Sistema não deve permitir o agendamento de duas Consultas no mesmo horário;

**RF10**: O usuário Escritório pode imprimir uma Fatura relacionada a uma Consulta anteriormente cadastrada;

**RF11**: O Sistema deve permitir ao usuário Dentista alterar os seus próprios dados;

**RF12**: O Sistema deve permitir relacionar uma determinada Consulta a um Procedimento Geral ou a um dente específico do Cliente;

**RF13**: O Sistema deve permitir ao usuário Dentista, editar uma consulta, associando a ela um comentário sobre o que foi realizado e o preço da Consulta;

**RF14**: Cada Consulta do Cliente devem estar associadas a Procedimentos Gerais ou a Procedimentos por Dente;

**RF15**: O Sistema deve permitir ao usuário Dentista ter acesso ao histórico de procedimentos gerais de um Cliente e também do histórico de procedimentos por dente;

**RF16**: O Sistema deve permitir o envio de um e-mail, de maneira automática, aos Clientes no dia da Consulta marcada;

**RF17**: O Sistema deve permitir ao Cliente confirmar ou Cancelar uma Consulta por e-mail;

**RF18**: O Sistema deve ter algum mecanismo que alerte o Cliente, até duas horas antes da consulta marcada;

**RF19**: O Sistema deve permitir aos usuários, Auxiliar e Dentistas, terem acesso ao faturamento total do Escritório, para um determinado período de tempo;

**RF20**: O Sistema deve permitir aos usuários, Escritório e Dentistas, terem acesso ao faturamento total do Escritório, para um determinado período de tempo e para um determinado Cliente;