# Caso de uso: Altera agendamento

Identificador: UC07

### Atores
Principal: Professor e aluno

### Sumário
Processo realizado pelo professor e pelo aluno para alterar a data ou horário de uma aula caso algo inesperado ocorra.

## 
Complexidade: Média 

Pós-Condições: Agendamento da aula é alterado; Professor ou aluno são notificados.

Pontos de Inclusão: Não há

Pontos de Extensão: Não há 
  
## Pré-Condições
1. Professor/Aluno deve estar autenticado no sistema.
2. Deve haver ao menos um agendamento de aula registrado.


## Fluxo Principal 

1. Aluno (Para esse fluxo, usarei o aluno, mas o professor também pode realizar o mesmo processo) escolhe alterar os dados de um agendamento.
2. Sistema retorna uma lista de aulas agendadas.
3. Aluno escolhe qual aula deseja alterar.
4. Sistema mostra os detalhes da aula:
- Data
- Duração

5. Aluno altera os campos que deseja e confirma a alteração.
6. Sistema registra a alteração realizada e notifica o professor sobre a alteração.
7. Aluno finaliza o processo de alteração dos agendamentos, encerra o caso de uso.

## Fluxo alternativo 
**10a. Aluno decide alterar outro agendamento.<br>**
10a1. Sistema retorna o aluno à lista de agendamentos.<br>
10a2. Retorna ao passo 3 do fluxo principal.<br>