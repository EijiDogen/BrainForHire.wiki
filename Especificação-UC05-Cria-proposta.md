# Caso de uso: Cria proposta

Identificador: UC05

### Atores
Principal: Aluno

Secundário: Professor

### Sumário
Processo que ocorre quando o cliente encontra um professor adequado durante o UC04. Serve para formalizar um acordo entre o aluno e o professor, onde o aluno determina detalhes do serviço como dias que ocorrerão a aula e preço a ser pago.

## 
Complexidade: Média 

Pós-Condições:	Proposta de serviço é enviada para o professor. Professor é notificado.

Pontos de Inclusão: Não há

Pontos de Extensão: Não há 
  
## Pré-Condições
1. Aluno deve estar autenticado no sistema
2. Aluno deve ter o perfil de um professor para iniciar uma proposta.


## Fluxo Principal 

1. Aluno inicia processo de criação de proposta
2. Sistema retorna uma página com campos para o aluno preencher.
-Valor por aula<br>
-Forma de pagamento<br>
-Quantidade de aulas<br>
-Endereço da aula<br>
-Mensagem<br>

3. Cliente preenche os campos e envie o pedido.
4. Sistema registra o pedido no sistema.
5. Sistema notifica o professor.
6. O aluno finaliza o processo, encerro o caso de uso.