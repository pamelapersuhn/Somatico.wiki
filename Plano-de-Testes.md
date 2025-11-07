**Plano de Testes -**  Baseado na ISO-29119-3.

1. **Épico e Estimativa Geral de Esforço em Testes**

- Autenticação e autorização de usuários – 4h
- Gestão de professores e alunos – 4h
- Gestão de aulas e atividades – 4h
- Comunicação entre professor e aluno – 3h

1. **User Stories e Estimativa de Esforço em Testes**

| **Código** | **Descrição** | **Esforço** |
| --- | --- | --- |
| **US-01** | Como professor, quero me registrar para acessar o sistema. | 2h |
| **US-02** | Como aluno, quero me registrar para acessar o sistema. | 2h |
| **US-03** | Como usuário, quero fazer login para acessar funcionalidades protegidas. | 1h |
| **US-04** | Como professor, quero criar aulas para meus alunos. | 2h |
| **US-05** | Como professor, quero adicionar atividades nas aulas que criei. | 2h |
| **US-06** | Como aluno, quero consultar minhas aulas. | 1h |
| **US-07** | Como usuário, quero enviar mensagens para outro usuário. | 2h |
| **US-08** | Como usuário, quero consultar o histórico de mensagens com outro usuário. | 1h |

1. **Condições de Teste e Camadas**

**US-01: Como professor, quero me registrar para acessar o sistema.**

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| --- | --- | --- | --- |
| **CT-01** | Validar registro de professor com email e senha correto | Registro ok | API |
| **CT-02** | Validar registro de professor com email incorreto | Registro não ok | API |
| **CT-03** | Validar registro de professor com senha incorreta | Registro não ok | API |
| **CT-04** | Validar registro de professor com email já cadastrado | Registro não ok | API |
| **CT-05** | Validar registro de professor com campos obrigatórios vazio | Registro não ok | API |
| **CT-06** | Validar registro de professor com campos obrigatórios faltando | Registro não ok | API |

**US-02: Como aluno, quero me registrar para acessar o sistema.**

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| --- | --- | --- | --- |
| **CT-07** | Validar registro de aluno com email e senha correto | Registro ok | API |
| **CT-08** | Validar registro de aluno com email incorreto | Registro não ok | API |
| **CT-09** | Validar registro de aluno com senha incorreta | Registro não ok | API |
| **CT-10** | Validar registro de aluno com email já cadastrado | Registro não ok | API |
| **CT-11** | Validar registro de aluno com campos obrigatórios vazio | Registro não ok | API |
| **CT-12** | Validar registro de aluno com campos obrigatórios faltando | Registro não ok | API |

**US-03: Como usuário, quero fazer login para acessar funcionalidades protegidas.**

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| --- | --- | --- | --- |
| **CT-13** | Validar login com usuários que existe | Login ok | API |
| **CT-14** | Validar login com usuário que não existe | Login não ok | API |
| **CT-15** | Validar login na criação de aula com login com role ‘aluno’ | Acesso não permitido | API |
| **CT-16** | Validar login com uma role que não existe | Acesso não permitido | API |

**US-04: Como professor, quero criar aulas para meus alunos.**

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| --- | --- | --- | --- |
| **CT-17** | Validar criação de aula com login com role ‘professor’ | Criação ok | API |
| **CT-18** | Validar criação de aula para aluno que existe | Criação ok | API |
| **CT-19** | Validar criação de aula para aluno que não existe | Criação não ok | API |
| **CT-20** | Validar criação de aula pelo aluno | Ação não permitida | API |

**US-05: Como professor, quero adicionar atividades nas aulas que criei.**

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| --- | --- | --- | --- |
| **CT-21** | Validar adição de atividades na aula com login com role ‘aluno’ | Não permitido | API |
| **CT-22** | Validar adição de atividades na aula com login com role ‘professor’ | Adição ok | API |
| **CT-23** | Validar adição de atividades para aluno que não existe | Esse teste não é possível ser realizado | API |
| **CT-24** | Validar adição de atividade em aula que não existe | Adição não realizada | API |

**US-06: Como aluno, quero consultar minhas aulas.**

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| --- | --- | --- | --- |
| **CT-25** | Validar consulta de aulas vinculadas para aluno com o login do aluno | Consulta ok | API |
| **CT-26** | Validar consulta de aulas vinculadas para aluno com o login de professor | Consulta não ok | API |
| **CT-27** | Validar aluno consultar aula de outro aluno | Esse teste não é possível ser realizado | API |
| **CT-28** | Validar consulta de aulas para aluno que ainda nao possui aula vinculada | Não deve trazer nada | API |

**US-07: Como usuário, quero enviar mensagens para outro usuário.**

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| --- | --- | --- | --- |
| **CT-29** | Validar o envio de mensagem para o Aluno com login de professor | Mensagem enviada | API |
| **CT-30** | Validar o envio de mensagem para o Professor com login de aluno | Mensagem enviada | API |
| **CT-31** | Validar o envio de mensagem para usuário que não existe | Mensagem não enviada | API |
| **CT-32** | Validar o envio de mensagem sem texto | Mensagem enviada | API |

**US-08: Como usuário, quero consultar o histórico de mensagens com outro usuário.**

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| --- | --- | --- | --- |
| **CT-33** | Validar o histórico de mensagens entre aluno e professor | Consulta ok | API |
| **CT-34** | Validar a consulta de mensagens sem estar autenticado | Consulta não permitida | API |
| **CT-35** | Validar consulta de uma mensagem que não existe | Não retornar nada | API |

1. **Missões de Teste Exploratório**

2. Acessar endpoint protegido sem token JWT - OK
3. Acessar endpoint protegido com token JWT inválido ou expirado - OK
4. Usar métodos HTTP errados nos endpoints (ex: GET em /api/professor/register). - OK
5. Enviar payloads com tipos de dados errados (ex: string em vez de integer) - OK
6. Tentar acessar endpoints com usuário de role diferente do esperado (ex: aluno em endpoint de professor) - OK

7. **Testes Não-Funcionais**

| **Tipo** | **Teste** | **Resultado Esperado** |
| --- | --- | --- |
| Teste de limites | Enviar payloads muito grandes ou muitos registros para verificar tratamento de limites. | Essa validação não foi implementada pela IA |
| Teste de desempenho | Avaliar tempo de resposta dos endpoints sob carga (muitos usuários simultâneos). | API não deve apresentar lentidão |
| Teste de escalabilidade | Verificar comportamento da API com aumento progressivo de dados e requisições. | API deve suportar vários usuários logados ao mesmo tempo |

1. **Automação de Testes**

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| --- | --- | --- | --- |
| 1 | **Validar registro de professor com email e senha correto** | Deve retornar 201 Professor registrado com sucesso! | API |
| 2 | Validar registro de professor com email incorreto | Deve retornar 400 Email já cadastrado! | API |
| 3 | **Validar registro de aluno com email e senha correto** | Deve retornar 201 Aluno registrado com sucesso! | API |
| 4 | Validar registro de aluno com email incorreto | Deve retornar 400 Email já cadastrado! | API |
| 5 | **Validar login com usuários que existe** | Login de Aluno: Deve retornar 200 com token em string quando usar credenciais validas! | API |
| 6 | **Validar login com uma role que não existe** | Login de Aluno: Deve retornar 400 Role inválido! | API |
| 7 | **Validar login com usuários com uma senha errada** | Login de Aluno: Deve retornar 401 Credenciais inválidas! | API |
| 8 | **Validar login de professor** | Login de Professor: Deve retornar 200 com token em string quando usar credenciais validas! | API |
| 9 | Validar login de professor com role invalida | Login de Professor: Deve retornar 400 Role inválido! | API |
| 10 | Validar login de professor com senha errada | Login de Professor: Deve retornar 401 Credenciais invalidas! | API |
| 11 | Validar criação de aula pelo professor | Deve retornar sucesso com 201 Aula criada | API |
| 12 | Validar criação de aula pelo professor sem estar logado | Deve retornar 401 Não autenticado | API |
| 13 | Validar usuario aluno tentando criar aula | Deve retornar 403 Acesso negado | API |
| 14 | Validar professor adicionando atividade nas aulas | Deve retornar sucesso com 201 Atividade criada | API |
| 15 | Validar professor adicionando atividade em uma aula que não existe | Deve retornar 404 Aula não encontrada | API |
| 16 | Validar aluno tentando adicionar atividade nas aulas | Deve retornar 403 Acesso negado | API |
| 17 | Validar aluno consultando a aula | Deve retornar status 200 e listar as aulas dos alunos | API |
| 18 | Validar aluno consultando a aula sem estar autenticado | Deve retornar status 401 Não autenticado | API |
| 19 | Validar professor enviando mensagem para o aluno | Deve retornar sucesso com 201 Mensagem enviada | API |
| 20 | Validar aluno enviando mensagem para o professor | Deve retornar 201 Mensagem Enviada | API |
| 21 | Validar aluno consultando suas mensagens | Deve retornar status 200 e listar as mensagens do aluno | API |
| 22 | Validar professor consultando suas mensagens | Deve retornar status 200 e listar as mensagens do professor | API |
| 23 | Validar registro de Aluno | Validar que o status é 201 | Perfomance |
| 24 | Validar registro de professor | Validar que o status é 201 | Perfomance |

1. **Mapeamento dos Dados de Teste**

| **Dado** | **Tipo** | **Responsável** | **Status** |
| --- | --- | --- | --- |
|  |  |  |  |

1. **Defeitos Conhecidos**

| **ID** | **Defeito** | **Camada** |
| --- | --- | --- |
| 1 | **API não está validando registro de professor com email incorreto**  | API |
| 2 | **API não está validando registro de professor com campos obrigatórios vazio**  | API |
| 3 | Melhorar retorno do endpoint api/mensagens | API |
| 4 | **Validar campo texto da mensagem e não deixar enviar vazio**  | API |