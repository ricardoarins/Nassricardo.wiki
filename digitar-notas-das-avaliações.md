 ### DESCRIÇÃO 
Efetuar Registro de Notas de Alunos

### ATORES
1. Professor

### PRÉ - CONDIÇÕES 
1. Ter Executado [Cadastrar Aluno] (Cadastrar-Aluno)
2. Ter Executado [Cadastrar Turma] (Cadastrar Turma)
3. Ter Executado [Cadastrar Disciplina] (Cadastrar Disciplina)

### FLUXO-PRINCIPAL
1. Acessar o Link "Cadastrar Nota"
2. Sistema Mostra a Listagem de Turmas do ano letivo atual (Conforme protótipo anexo)
3. Usuário Seleciona turma
4. Sistema exibe alunos já enturmados na turma selecionada
5. Usuário seleciona pesquisa de alunos
6. Sistema mostra alunos que podem ser colocados na turma
7. Usuário Seleciona aluno(s) a ser(em) para Digitar Nota
8. Usuário clica em "Escolher Disciplina para Cadastrar"
9. Usuário clica em "Digitar Nota Aluno"
10. Usuário Escolhe Data e Horário do Cadastro de Notas
11. Sistema atualiza listagem de alunos na turma
12. Usuário finaliza o Cadastro de Notas
13. Sistema atualiza listagem de turmas com contadores 

### FLUXOS ALTERNATIVOS
Alternativa ao passo 5.
1. Usuário não preencheu os campos obrigatórios
2. Valida RN1
3. Mensagem "Deve preencher os campos obrigatórios"

### ESTRUTURA DE DADOS
**(Aluno)**
1. Aluno
2. Turma
3. Disciplina
4. Data e Hora
5. Usuário

### REGRAS-DE-NEGOCIO
1. RN1 - Validar numero máximo de alunos por turma 