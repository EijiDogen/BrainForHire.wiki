# Caso de uso: Realiza avaliação

Identificador: UC03

### Atores
Principal: Professor

Secundário: Gerente

### Sumário
Processo onde o professor realiza avaliações digitais que são determinadas durante o processo UC02 pelo gerente. O professor precisa ser aprovado nestes testes para ser aceito no sistema.

## 
Complexidade: Média 

Pós-Condições:	A prova realizada pelo professor é cadastrada no sistema.

Pontos de Inclusão: Não há

Pontos de Extensão: Não há 
  
## Pré-Condições
1. Deve haver ao menos um pedido de cadastro ou atualização no sistema.
2. Gerente precisa ter aprovado o pedido de cadastro e dar inicio a um processo de avaliação


## Fluxo Principal 

1. Professor inicia o processo de avaliação
2. Sistema retorna as avaliações que o professor deve realizar
3. Professor seleciona uma avaliação, e um questionário múltipla escolhas é iniciado.
4. Sistema retorna uma lista de questões que o professor deve responder.
5. Professor responde questão a questão.
6. Professor finaliza a prova.
7. Sistema registra no sistema a prova realizada.
8. Professor não possui mais avaliações para realizar, então finaliza o processo de avaliação, encerrando o caso de uso, e retornando para UC01.

## Fluxo alternativo 
**8a. Professor ainda possui avaliações para responder.<br>**
8a1. Retorna ao passo 3 do fluxo principal<br>