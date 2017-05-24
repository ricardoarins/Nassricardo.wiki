### DESCRIÇÃO 
Efetuar Cadastro de Disciplinas

### ATORES
1. Secretária

### FLUXO-PRINCIPAL
1. Acessar o Link "Cadastro da Disciplinas"
2. Sistema mostra consulta de Disciplinas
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
3. Exibir Mensagem "Preencher campos Obrigatórios"

### ESTRUTURA DE DADOS
**(Entidade 1)**
1. Nome da disciplina

### REGRAS-DE-NEGOCIO
1. R1 - Valida Nome da Disciplina (Tamanho, Não duplicado)
2. Valida Campos Obrigatórios
 