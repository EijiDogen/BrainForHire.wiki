# Caso de uso: Aceita proposta

Identificador: UC06

### Atores
Principal: Professor

Secundário: Aluno

### Sumário
Processo do professor onde ele recebe uma proposta de um aluno. O professor deve analisar se a proposta do aluno está de acordo com o que foi combinado e ao professor aceitar a proposta, ele se compromete a realizar as aulas solicitadas pelo aluno.

## 
Complexidade: Média 

Pós-Condições:	Um serviço (aulas particulares) são confirmadas no sistema; Aluno é notificado.

Pontos de Inclusão: Não há

Pontos de Extensão: Não há 
  
## Pré-Condições
1. Gerente deve estar autenticado no sistema.
2. Deve haver ao menos uma proposta para o professor.


## Fluxo Principal 

1. Professor escolhe ver suas propostas pendentes.
2. Sistema retorna uma lista com todas as propostas de alunos pendentes.
3. O professor analisa a(s) proposta(s).
4. O professor seleciona as propostas que deseja e aceita suas condições.
5. O sistema confirma que a proposta foi aceita e notifica o aluno.
6. O sistema registra na agenda do professor as aulas que devem ser realizadas.
7. Professor finaliza o processo de aceitar propostas, encerrando o caso de uso. 

## Fluxo alternativo 
**2a. Sistema não encontra propostas pendentes.<br>**
2a1. Avança para o passo 7 do fluxo principal.<br>

**4a. Professor seleciona propostas que não aceita, e as recusa.<br>**
4a1. Sistema confirma que a proposta foi recusada e notifica o aluno.<br>
4a2. Retorna para o passo 3 do fluxo principal<br>