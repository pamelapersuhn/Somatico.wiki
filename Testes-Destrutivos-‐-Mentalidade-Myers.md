1. Tentar logar com email inexistente.
2. Tentar logar com senha incorreta.
3. Tentar logar com role inválida.
4. Registrar professor/aluno com email já cadastrado.
5. Registrar professor/aluno com campos obrigatórios faltando.
6. Acessar endpoint protegido sem token JWT.
7. Acessar endpoint protegido com token JWT inválido ou expirado.
8. Professor tentar criar aula para aluno inexistente.
9. Aluno tentar criar aula (ação não permitida).
10. Professor tentar adicionar atividade em aula que não criou.
11. Adicionar atividade em aula inexistente.
12. Aluno tentar adicionar atividade (ação não permitida).
13. Aluno consultar aulas de outro aluno.
14. Enviar mensagem para usuário inexistente.
15. Enviar mensagem sem texto.
16. Consultar mensagens sem autenticação.
17. Consultar mensagens com outroId inexistente.
18. Usar métodos HTTP errados nos endpoints (ex: GET em /api/professor/register).
19. Enviar payloads com tipos de dados errados (ex: string em vez de integer).
20. Tentar acessar endpoints com usuário de role diferente do esperado (ex: aluno em endpoint de professor).
