Responsável: Bruno da Silva Soffo<br>
RA: 22.219.001-9

# Caso de uso: Registra aula

Identificador: UC08 

## Atores 
Principais: Professor 

Secundário: Aluno 

### Sumário
Toda vez que um professor realizar uma aula, ele deve registrar seu serviço para que fique guardado no histórico de aulas. 

## 

Complexidade: Média 

Pós-Condições: Aula realizada é registrada no sistema; Professor recebe o pagamento pelo seu serviço; Aluno é notificado; 

Pontos de Inclusão:	Não há 

Pontos de Extensão	Não há 

## Pré-condições
1. Precisa estar autenticado no aplicativo; 
2. Uma proposta de aluno precisa estar em andamento; 


## Fluxo Principal: 

1. Professor acessa a página para registrar uma aula que ele lecionou; 

2. Sistema mostra a lista de aulas que ele deve lecionar. 

3. Professor escolhe a aula que ele lecionou. 

4. Sistema requisita detalhes sobre a aula lecionada. 

5. Professor insere detalhes e envia ao sistema.
- Assunto
- Observação

6. Sistema registra os detalhes da aula e confirma que a aula foi realizada. 

7. Sistema envia notificação para aluno que uma aula da proposta foi realizada. 

8. Sistema envia ao professor o valor da aula com as taxas já abatidas. 

9. Professor recebe o valor combinado pela proposta com as taxas já abatidas.

10. Professor avalia o comportamento do aluno.
- Nota
- Observação

11. O professor encerra o processo, e fecha a página de registrar aula. 

 

## Fluxos alternativos
**11a. Professor decide registrar outra aula.**<br>
11a1. Professor clica em “Novo registro”.<br>
11a2. Retorna ao passo 2 do fluxo principal.<br>