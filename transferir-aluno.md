### DESCRIÇÃO 
Efetuar enturmação de Alunos em turmas disponíveis 

### ATORES
1. Secretária

### PRÉ - CONDIÇÕES 
1. Ter Executado [Cadastrar Aluno] (Cadastrar-Aluno)
2. Ter Executado [Cadastrar Turma] (Cadastrar Turma)
3. Ter Executado [Cadastrar Responsável] (Cadastrar Responsável)

### FLUXO-PRINCIPAL
1. Acessar o Link "Transferir Aluno"
2. Sistema Mostra a Listagem de Turmas do ano letivo atual (Conforme protótipo anexo)
3. Usuário Seleciona Aluno
4. Usuário seleciona Transferir Aluno 
5. Sistema exibe alunos já enturmados na turma selecionada
6. Sistema mostra alunos que podem ser colocados na turma
7. Usuário Seleciona aluno(s) a ser(em) Transferidos
8. Usuário clica em "Transferir Aluno"
9. Usuário clica em "Escolher Turma para transferência"
10. Usuário Escolhe Dia e Horário da Transferência 
11. Sistema atualiza listagem de alunos na turma
12. Usuário finaliza a Transferência 
13. Sistema atualiza listagem de turmas com contadores 

### FLUXOS ALTERNATIVOS
Alternativa ao passo 12.
1. Usuário não preencheu os campos obrigatórios
2. Valida RN1
3. Mensagem "Deve preencher os campos obrigatórios"
4. Sistema exibe mensagem "Horário já preenchido"

### ESTRUTURA DE DADOS
**(Aluno)**
1. Aluno
2. Turma
3. Data e Hora
4. Usuário

### REGRAS-DE-NEGOCIO
1. RN1 - Validar numero máximo de alunos por turma
2. RN2 - Não permitir a transferência de aluno com pendencia na biblioteca 
3. RN3 - Não permitir Transferência de aluno com pendencia financeira 