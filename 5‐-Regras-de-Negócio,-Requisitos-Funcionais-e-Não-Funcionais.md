## 5.1 - Convenções, termos e abreviações 
A correta interpretação deste documento exige o conhecimento de algumas convenções e termos específicos, que são descritos a seguir. 

.1 Identificação dos Requisitos  

Por convenção, os requisitos funcionais são identificados de acordo com o esquema abaixo: [RF<<número do requisito>>] 

E os requisitos não funcionais: [RNF<<número do requisito>>]

## 5.2 - Requisitos funcionais (casos de uso) 

[RF01] O sistema deve permitir o cadastro de usuários, solicitando nome, e-mail e senha.

[RF02] O sistema deve permitir que o usuário realize login utilizando e-mail e senha cadastrados.

[RF03] O sistema deve permitir que o usuário autenticado realize logout.

[RF04] O sistema deve permitir que o usuário edite suas informações pessoais, como nome.

[RF05] O sistema deve permitir que o usuário visualize suas tarefas cadastradas.

[RF06] O sistema deve permitir que o usuário realize a manutenção de tarefas, incluindo criar, editar e excluir tarefas.

[RF07] O sistema deve definir automaticamente o status das tarefas como pendente, concluída ou atrasada, com base na data prevista para conclusão (prazo), na data atual e na existência de data de conclusão.

[RF08] O sistema deve exibir as tarefas do usuário priorizando aquelas com maior urgência, com base na proximidade da data prevista.

[RF09] O sistema deve disponibilizar um temporizador baseado no método Pomodoro, permitindo ao usuário iniciar e parar o tempo de foco.

[RF10] O sistema deve exibir um relatório semanal contendo a quantidade de tarefas concluídas e não concluídas no período, além de um gráfico com o cumprimento das tarefas dentro do prazo.

## 5.2 - Requisitos não funcionais

Segurança

[RNF01] O sistema deve armazenar as senhas dos usuários utilizando função de hash, impedindo a recuperação da senha original.

[RNF02] O sistema deve utilizar autenticação baseada em token para controlar o acesso às funcionalidades protegidas.

[RNF03] O sistema deve validar os dados inseridos pelos usuários, garantindo que campos obrigatórios sejam preenchidos e que o e-mail esteja em formato válido.

Usabilidade

[RNF04] O sistema deve permitir que o usuário execute as principais funcionalidades (cadastro, login e gerenciamento de tarefas) sem necessidade de instruções externas.

[RNF05] O sistema deve permitir que o usuário navegue por suas páginas a partir de um menu e rodapé.