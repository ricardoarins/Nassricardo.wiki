 ### DESCRIÇÃO 
Efetuar cadastro do Aluno sistema

### ATORES
1. Secretária 


### PRÉ-CONDIÇÕES
1. [Cadastrar Turma](Cadastrar-Turma)

### FLUXO-PRINCIPAL
1. Acessar o Link "Cadastro do Aluno"
2. Usuário clica na tecla "Cadastrar"
3. Usuário Abre a tela de cadastro (Conforme protótipo anexo)
4. Usuário Preenche as informações
5. Usuário Clica no botão "Salvar"
6. Sistema valida as regras de negocio
7. Sistema exibe mensagem "Salva com sucesso"

### FLUXOS ALTERNATIVOS
Alternativa ao passo 5.
1. Usuário não preencheu os campos obrigatórios
2. Valida RN1
3. Mensagem "Deve preencher os campos obrigatórios"

### ESTRUTURA DE DADOS
**(Aluno)**
1. Nome
3. Sexo
4. CPF
5. RG
6. Aluno pelo qual é responsável
7. Endereço
8. Telefone

### REGRAS-DE-NEGOCIO
1. R1 - Valida Nome do Aluno (Tamanho, Não duplicado)
2. Valida Campos Obrigatórios