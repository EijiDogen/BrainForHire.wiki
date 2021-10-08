Responsável: Renato Daros<br>
RA: 22.219.018-3

# Caso de uso: Busca professores
Identificador: UC04 

### Atores 
Principais: Aluno

Secundário: Professor 

### Sumário
O aluno procura o professor para ensinar a matéria que ele precisa, o sistema procura os professores disponíveis de acordo com as solicitações do aluno (como matéria, horários etc.) 

## 
Complexidade: Média 

Pós-Condições: Aluno encontra o professor de sua preferência e inicia o caso de uso UC05 “Cria proposta”. 

Pontos de Inclusão:	Não há 

Pontos de Extensão	UC05 


## Pré-condições
1. Aluno precisa estar autenticado no sistema 
2. É necessário haver professores cadastrados no sistema 

## Fluxo Principal 
1. Aluno escolhe buscar um professor.<br>
2. Sistema pede os dados do professor que o aluno está buscando.<br>
3. O aluno informa os requisitos que deseja de professor:<br>
-Matéria<br>
-Valor máximo<br>
-Formação do professor<br>
-Experiência do professor<br>
-Datas e horários preferidos<br>

4. Sistema verifica se os dados da busca estão coerentes.<br>
5. Sistema procura por um professor disponível de acordo com os critérios que o aluno estabeleceu.<br>
6. Sistema retorna uma lista de professores com suas informações acadêmicas, valores mínimos, e horários disponíveis.<br>
7. Aluno seleciona um professor para olhar suas informações, e entra em contato com ele para estabelecer um acordo.<br>
8. Sistema intermedia a conversa entre aluno e professor através de uma ferramenta de chat integrado.<br>
9. Aluno encerra o processo de busca e o caso de uso UC04 “Busca professor” encerra.<br>

 
## Fluxos Alternativos 
**9a. Aluno decide contratar o serviço de um professor.<br>**
	9a1. Aluno seleciona “Criar Proposta”.<br>
	9a2. Inicia UC05 – Criar Proposta.<br>

## Fluxo de exceção
**6a. Sistema não encontra um professor que atenda aos requisitos do aluno.<br>**
6a1. Sistema mostra a mensagem “Infelizmente não encontramos nenhum professor que atenda seus requisitos!”.<br>
6a2. Retorna ao passo 2 do fluxo principal.<br>