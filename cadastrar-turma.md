 ### DESCRIÇÃO 
Efetuar Cadastro de Turma

### ATORES
Secretaria

### PRÉ-CONDIÇÕES
1. Ter Executado [Cadastrar Curso]{Cadastrar-Curso}
2. Ter Executado [Cadastrar Disciplina]{Cadastrar-Disciplina}

### FLUXO-PRINCIPAL
1. Acessar o Link "Cadastro da Turma"
2. Sistema mostra consulta de turmas
3. Usuário clica na tecla "Cadastrar"
4. Usuário Abre a tela de cadastro (Conforme protótipo anexo)
5. Usuário Preenche as informações
6. Usuário Clica no botão "Salvar"
7. Sistema valida as regras de negocio
8. Sistema exibe mensagem "Salva com sucesso"

### FLUXOS ALTERNATIVOS
Alternativo ao passo 1-{Passo 1}**
1. Usuário não preencheu campo obrigatório
2. Valida RN1
3. Mensagem "Preencher campos Obrigatórios"

### ESTRUTURA DE DADOS
**(Entidade 1)**
1. Ano da turma
2. Nome da turma

### REGRAS-DE-NEGOCIO
1. R1 - Valida Nome da turma (Tamanho, Não duplicado)
2. R2 - Valida Campos Obrigatórios
