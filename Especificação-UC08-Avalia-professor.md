# Caso de uso: Avalia professor

Identificador: UC08

### Atores
Principal: Aluno

### Sumário
Processo realizado pelo aluno onde ele atribui uma nota e comentário para um professor com quem ele possui uma proposta ativa ou que já foi terminada.

## 
Complexidade: Simples

Pós-Condições:	Nota do professor é atualizada; Avaliação é adicionada ao perfil de um professor.

## Pré-Condições
1. Aluno deve estar autenticado.
2. Deve haver ao menos uma proposta ativa.
3. Aluno está com a página da proposta aberta.

## Fluxo Principal 

1. Aluno inicia processo de avaliar professor.
2. Sistema solicita dados da avaliação:
- Nota<br>
- Comentário<br>
3. Aluno envia sua nota e comentário.
4. Sistema registra a avaliação e adiciona ao perfil do professor.
5. Sistema atualiza a nota do professor.
6. Sistema notifica aluno que a avaliação dele foi registrada.
8. Aluno encerra o caso de uso.