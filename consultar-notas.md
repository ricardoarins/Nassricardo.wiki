### DESCRIÇÃO 
Consultar a notas das avaliações/trabalhos

### ATORES
1. Secretaria
2. Professor
3. Coordenador
4. Aluno
5. Responsável

### PRÉ - CONDIÇÕES 
1. Ter Executado [Cadastrar Aluno] (Cadastrar-Aluno)
2. Ter Executado [Cadastrar Turma] (Cadastrar Turma)
3. Ter Executado [Cadastrar Notas das Avaliações] (Cadastrar Notas das Avaliações)
5. Ter Executado [Cadastrar Notas dos Trabalhos (Cadastrar Notas dos Trabalhos)

### FLUXO-PRINCIPAL
1. Acessar o Link "Consultar Notas"
2. Usuário Seleciona turma e Disciplina
3.  Sistema Mostra a Listagem de trabalhos e avaliações para turma selecionada (Conforme protótipo anexo)
4. Usuário Seleciona Trabalho ou Avaliação 
5. Sistema mostra a nota para o usuário
6. Usuário seleciona a opção finalizar

### FLUXOS ALTERNATIVOS
Alternativa ao passo 12.
1. Usuário não preencheu os campos obrigatórios
2. Valida RN1
3. Mensagem "Deve preencher os campos obrigatórios"

### ESTRUTURA DE DADOS
**(Consultar Notas de Avaliações ou Trabalhos)**
1. Aluno
2. Turma
3. Disciplina
4. Trabalho ou Avaliação

### REGRAS-DE-NEGOCIO
1. RN1 - Validar Trabalho ou Avaliação já com a nota 
