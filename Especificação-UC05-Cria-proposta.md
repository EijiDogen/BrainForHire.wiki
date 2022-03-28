# Caso de uso: Cria proposta

Identificador: UC05

### Atores
Principal: Professor

Secundário: Aluno, gateway de pagamento

### Sumário
Processo que ocorre quando o cliente encontra um professor adequado durante o UC03 e UC04. Serve para formalizar um acordo entre o aluno e o professor, onde o professor determina detalhes do serviço como dias que ocorrerão a aula e preço a ser pago. O processo é finalizado quando o aluno aceitar a proposta do professor e o pagamento é efetuado.

## 
Complexidade: Média 

Pós-Condições:	Proposta de serviço é confirmada e registrada no sistema. Pagamento é realizado para o professor.

## Pré-Condições
1. Professor deve estar autenticado no sistema.
2. Professor e aluno já devem ter entrado em contato.


## Fluxo Principal 

1. Professor inicia processo de criação de proposta
2. Sistema solicita os dados da proposta.<br>
- Matéria<br>
- Descrição<br>
3. Professor envia os dados da proposta.
4. Sistema solicita para o professor adicionar uma aula.
5. Professor envia os dados da aula.
6. Sistema pede para o professor preencher o valor do serviço.
- Valor<br>
7. Professor envia o valor.
8. Sistema mostra um resumo da proposta para o professor e pede para confirmar envio da proposta.
9. Professor confirma o envio.
10. Sistema envia a proposta para o aluno e o notifica.
11. Aluno aceita a proposta.
12. Sistema solicita a forma de pagamento.
13. Aluno informa a forma de pagamento e dados.
14. Sistema solicita autorização do pagamento através de um gateway de pagamento.
15. Gateway de pagamento confirma e autoriza o pagamento.
16. Sistema confirma a realização da proposta e notifica o professor.
17. O professor encerra o caso de uso.

## Fluxo de exceção
11a. Aluno recusa a proposta.<br>
11a2. Sistema cancela a proposta no sistema e notifica o professor.<br>

15a. Gateway de pagamento não autoriza o pagamento.<br>
15a2. O sistema cancela a proposta e notifica o professor e o aluno.<br>
