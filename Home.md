# Regras de Negócio - API SOMATICO

| ID | Regra de Negócio | Entradas do Usuário | Saídas do Sistema |
|----|------------------|---------------------|-------------------|
| 1  | Para acessar funcionalidades, o usuário deve estar autenticado via JWT. | Token JWT no header Authorization | Permite acesso aos endpoints protegidos ou retorna erro 401/403 |
| 2  | Professores e alunos devem se registrar com nome, email e senha únicos. | nome, email, senha | Cadastro realizado ou erro de email já cadastrado |
| 3  | Login exige email, senha e role (professor/aluno). | email, senha, role | Retorna token JWT ou erro de credenciais inválidas |
| 4  | Professor pode criar aulas para alunos. | titulo, descricao, alunoId (com token de professor) | Aula criada ou erro de autenticação/autorização |
| 5  | Professor pode adicionar atividades em aulas que ele criou. | aulaId, descricao (com token de professor) | Atividade criada ou erro de autenticação/autorização |
| 6  | Aluno pode consultar apenas suas próprias aulas. | Token JWT de aluno | Lista de aulas do aluno |
| 7  | Professor e aluno podem trocar mensagens entre si. | destinatarioId, texto (com token JWT) | Mensagem enviada ou erro |
| 8  | Usuário pode consultar o histórico de mensagens com outro usuário. | outroId (com token JWT) | Lista de mensagens entre os dois usuários |

## Épicos
- Autenticação e autorização de usuários
- Gestão de professores e alunos
- Gestão de aulas e atividades
- Comunicação entre professor e aluno

## User Stories
- Como professor, quero me registrar para acessar o sistema.
- Como aluno, quero me registrar para acessar o sistema.
- Como usuário, quero fazer login para acessar funcionalidades protegidas.
- Como professor, quero criar aulas para meus alunos.
- Como professor, quero adicionar atividades nas aulas que criei.
- Como aluno, quero consultar minhas aulas.
- Como usuário, quero enviar mensagens para outro usuário.
- Como usuário, quero consultar o histórico de mensagens com outro usuário.

## Critérios de Aceite
- Usuário só acessa endpoints protegidos se estiver autenticado (JWT válido).
- Email deve ser único para cadastro de professor/aluno.
- Login só é permitido com credenciais válidas e role correta.
- Professor só pode criar aulas e atividades se estiver autenticado como professor.
- Aluno só pode consultar suas próprias aulas.
- Mensagens só podem ser enviadas/consultadas por usuários autenticados.
- Erros são retornados com status code e mensagem adequada.
