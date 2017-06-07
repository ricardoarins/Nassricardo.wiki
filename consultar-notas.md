### DESCRIÇÃO 
Consultar a notas das avaliações/trabalhos

### ATORES
1.Secretaria
2.Professor
3.Coordenador
4.Aluno
5.Responsável

### PRÉ - CONDIÇÕES 
1. Ter Executado [Cadastrar Aluno] (Cadastrar-Aluno)
2. Ter Executado [Cadastrar Turma] (Cadastrar Turma)
3. Ter Executado [Cadastrar Responsável] (Cadastrar Responsável)
4. Ter Executado [Cadastrar Notas das Avaliações] (Cadastrar Notas das Avaliações)
5. Ter Executado [Cadastrar Notas dos Trabalhos (Cadastrar Notas dos Trabalhos)

### FLUXO-PRINCIPAL
1. Acessar o Link "Enturmar Aluno"
2. Sistema Mostra a Listagem de Turmas do ano letivo atual (Conforme protótipo anexo)
3. Usuário Seleciona turma
4. Sistema exibe alunos já enturmados na turma selecionada
5. Usuário seleciona pesquisa de alunos
6. Sistema mostra alunos que podem ser colocados na turma
7. Usuário Seleciona aluno(s) a serem enturmados
8. Usuário clica em "Enturmar Aluno"
9. Usuário clica em "Escolher Turma para Enturmar"
10. Usuário Escolhe Data e Horário da Enturmação
11. Sistema atualiza listagem de alunos na turma
12. Usuário finaliza a enturmação 
13. Sistema atualiza listagem de turmas com contadores 

### FLUXOS ALTERNATIVOS
Alternativa ao passo 12.
1. Usuário não preencheu os campos obrigatórios
2. Valida RN1
3. Mensagem "Deve preencher os campos obrigatórios"

### ESTRUTURA DE DADOS
**(Aluno)**
1. Aluno
2. Turma
3. Data e Hora
4. Usuário

### REGRAS-DE-NEGOCIO
1. RN1 - Validar Trabalho ou Avaliação já com a nota 
