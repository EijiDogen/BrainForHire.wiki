# Caso de uso: Altera agendamento

Identificador: UC06

### Atores
Principal: Usuário (Professor e aluno)

### Sumário
Processo realizado pelo professor ou pelo aluno para alterar a data ou horário de uma aula caso algo inesperado ocorra.

## 
Complexidade: Simples

Pós-Condições: Agendamento da aula é alterado; Professor ou aluno são notificados.

## Pré-Condições
1. Usuário deve estar autenticado no sistema.
2. Usuário deve haver uma proposta ativa.
3. A proposta deve haver ao menos um agendamento de aula pendente.
4. Usuário deve estar com a página da proposta aberta.

## Fluxo Principal 

1. Usuário escolhe alterar os dados de um agendamento.
2. Sistema retorna uma lista de aulas agendadas.
3. Aluno escolhe qual aula deseja alterar.
4. Sistema mostra os detalhes da aula:
- Data
- Duração

5. Usuário altera os campos que deseja e confirma a alteração.
6. Sistema registra a alteração realizada e notifica o outro usuário (Aluno ou professor dependendo de quem está alterando) sobre a alteração.
7. Usuário finaliza o processo de alteração dos agendamentos, encerra o caso de uso.

## Fluxo alternativo 
10a. Aluno decide alterar outro agendamento.<br>
10a1. Sistema retorna o aluno à lista de agendamentos.<br>
10a2. Retorna ao passo 3 do fluxo principal.<br>