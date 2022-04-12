Responsável: Bruno da Silva Soffo<br>
RA: 22.219.001-9

# Caso de uso: Confirma aula realizada

Identificador: UC07

## Atores 
Principais: Professor

Secundário: Aluno

### Sumário
Processo realizado pelo professor para ele registrar as aulas que ele realiza e permitir que o sistema e o aluno acompanhe o progresso do serviço sendo realizado. Para registrar a aula, o professor precisa inserir o Token que é gerado pelo aplicativo do aluno. Dessa forma, é necessário que ambos os atores estejam de acordo com a conclusão da aula.

## 

Complexidade: Média 

Pós-Condições: Aula realizada é registrada no sistema; Aluno é notificado; 


## Pré-condições
1. Professor precisa estar autenticado no aplicativo; 
2. Uma aula precisa estar pendente; 


## Fluxo Principal: 

1. Professor inicia o processo de confirmar aula realizada; 
2. Sistema mostra a lista de aulas que ele deve lecionar. 
3. Professor escolhe a aula que ele lecionou. 
4. Sistema requisita dados da aula lecionada e o token do aluno:
- Tópicos
- Observação
- Token do aluno
5. Professor pede ao aluno o token.
6. Aluno acessa o aplicativo para gerar um token e informa o professor.
7. Professor informa o token ao sistema e os dados sobre a aula realizada.
8. Sistema registra os detalhes da aula e confirma que a aula foi realizada.
9. Sistema envia notificação para aluno que uma aula da proposta foi realizada. 
10. O professor encerra o processo, e fecha a página de registrar aula. 

## Fluxos alternativos
8a. Sistema registra os detalhes da aula e confirma que essa foi a ultima aula pendente da proposta.<br>
8a2. Sistema registra que a proposta foi concluida.<br>