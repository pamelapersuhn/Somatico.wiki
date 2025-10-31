# Casos de Teste - API SOMATICO

| ID do Caso de Teste | Modelo de Request (endpoint/método/body/header) | Resultado Esperado |
|---------------------|-------------------------------------------------|-------------------|
| 1 | `GET /api/aulas`<br>Header: Authorization: Bearer [token válido] | Lista de aulas do aluno |
| 2 | `GET /api/aulas`<br>Header: Authorization: Bearer [token inválido/ausente] | Erro 401/403 (não autorizado) |
| 3 | `POST /api/professor/register`<br>Body: `{ "nome": "Prof", "email": "prof@ex.com", "senha": "123" }` | Professor cadastrado com sucesso |
| 4 | `POST /api/professor/register`<br>Body: `{ "nome": "Prof", "email": "prof@ex.com", "senha": "123" }` (email já cadastrado) | Erro 400 (email já cadastrado) |
| 5 | `POST /api/aluno/register`<br>Body: `{ "nome": "Aluno", "email": "aluno@ex.com", "senha": "123" }` | Aluno cadastrado com sucesso |
| 6 | `POST /api/aluno/register`<br>Body: `{ "nome": "Aluno", "email": "aluno@ex.com", "senha": "123" }` (email já cadastrado) | Erro 400 (email já cadastrado) |
| 7 | `POST /api/login`<br>Body: `{ "email": "prof@ex.com", "senha": "123", "role": "professor" }` | Token JWT retornado |
| 8 | `POST /api/login`<br>Body: `{ "email": "aluno@ex.com", "senha": "123", "role": "aluno" }` | Token JWT retornado |
| 9 | `POST /api/login`<br>Body: `{ "email": "prof@ex.com", "senha": "errada", "role": "professor" }` | Erro 401 (credenciais inválidas) |
| 10 | `POST /api/login`<br>Body: `{ "email": "prof@ex.com", "senha": "123", "role": "invalido" }` | Erro 400 (role inválido) |
| 11 | `POST /api/aulas`<br>Header: Authorization: Bearer [token professor]<br>Body: `{ "titulo": "Aula 1", "descricao": "Conteúdo", "alunoId": 1 }` | Aula criada com sucesso |
| 12 | `POST /api/aulas`<br>Header: Authorization: Bearer [token aluno]<br>Body: `{ "titulo": "Aula 1", "descricao": "Conteúdo", "alunoId": 1 }` | Erro 403 (acesso negado) |
| 13 | `POST /api/aulas/:aulaId/atividades`<br>Header: Authorization: Bearer [token professor]<br>Body: `{ "descricao": "Praticar escala" }` | Atividade criada com sucesso |
| 14 | `POST /api/aulas/:aulaId/atividades`<br>Header: Authorization: Bearer [token aluno]<br>Body: `{ "descricao": "Praticar escala" }` | Erro 403 (acesso negado) |
| 15 | `POST /api/mensagens`<br>Header: Authorization: Bearer [token válido]<br>Body: `{ "destinatarioId": 2, "texto": "Olá" }` | Mensagem enviada com sucesso |
| 16 | `POST /api/mensagens`<br>Header: Authorization: Bearer [token inválido/ausente]<br>Body: `{ "destinatarioId": 2, "texto": "Olá" }` | Erro 401/403 (não autorizado) |
| 17 | `GET /api/mensagens/:outroId`<br>Header: Authorization: Bearer [token válido] | Lista de mensagens entre usuários |
| 18 | `GET /api/mensagens/:outroId`<br>Header: Authorization: Bearer [token inválido/ausente] | Erro 401/403 (não autorizado) |
