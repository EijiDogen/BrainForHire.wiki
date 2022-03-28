Responsável: Renato Daros<br>
RA: 22.219.018-3

# Caso de uso: Busca professores
Identificador: UC03

### Atores 
Principais: Aluno

### Sumário
Processo onde o aluno procura um professor que atende seus requisitos no sistema da BrainForHire. Se interessar por um professor, esse professor é adicionado à lista de contato do aluno.

## 

Complexidade: Média 

Pós-Condições: Aluno encontra o professor de sua preferência e têm ele adicionado a lista de contatos.

## Pré-condições
1. Aluno precisa estar autenticado no sistema 
2. É necessário haver professores cadastrados no sistema 
3. Aluno está na página de busca.

## Fluxo Principal 
1. Aluno inicia processo de busca de professor.
2. Sistema pede os dados do professor que o aluno está buscando.
3. Aluno preenche parâmetros de busca do professor que precisa.<br>
-Matéria<br>
-Valor máximo<br>
-Distância máxima<br>
-Formação do professor<br>
-Datas e horários preferidos<br>

4. Sistema verifica se os dados de busca estão coerentes.
5. Sistema procura por um professor disponível de acordo com os critérios que o aluno estabeleceu.
6. Sistema retorna uma lista de professores com suas informações acadêmicas.
7. Aluno escolhe um professor para olhar suas informações.
8. Aluno adiciona professor à sua lista de contato.
9. Sistema registra o professor na lista de contato do aluno.
10. Aluno encerra o processo de busca e agora pode conversar com o professor a partir de sua lista de contato.

## Fluxo alternativo
10a. Aluno decide adicionar outro professor.<br>
10a2. Aluno retorna ao passo 8 do fluxo principal.<br>

## Fluxo de exceção
6a. Sistema não encontra um professor que atenda aos requisitos do aluno.<br>
6a1. Sistema mostra a mensagem “Infelizmente não encontramos nenhum professor que atenda seus requisitos.”.<br>
6a2. Retorna ao passo 2 do fluxo principal.<br>
