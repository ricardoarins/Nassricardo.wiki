### DESCRIÇÃO 
Efetuar Cadastro de Professor

### ATORES
Secretaria

### PRÉ-CONDIÇÕES
1. Ter Executado [Cadastrar Turma]{Cadastrar-Turma}
2. Ter Executado [Cadastrar Disciplina]{Cadastrar-Disciplina}

### FLUXO-PRINCIPAL
1. Acessar o Link "Cadastro de Professor"
2. Sistema mostra consulta de Professores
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
1. Nome Professor
2. CPF
3. RG
4. Endereço
5. Telefone
6. Email
7. Disciplina
### REGRAS-DE-NEGOCIO
1. R1 - Valida Nome do Professor (Tamanho, Não duplicado)
2. R2 - Valida Campos Obrigatórios
