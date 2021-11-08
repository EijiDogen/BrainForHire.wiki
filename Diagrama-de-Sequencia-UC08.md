Responsável: Bruno da Silva Soffo
RA: 22.219.001-9

## Caso de uso: Registra aula
Identificador: UC08

## Passo a Passo

1. **Professor acessa a página para registrar uma aula que ele lecionou.** <br> _lista_agenda()_
2. Sistema mostra a lista de aulas que ele deve lecionar.
3. **Professor escolhe a aula que ele lecionou.** <br>_acesso_aula(aula)_
4. Sistema requisita detalhes sobre a aula lecionada.
5. **Professor insere detalhes e envia ao sistema.** <br>_detalhes(assunto,obs)_
6. Sistema registra os detalhes da aula e confirma que a aula foi realizada.
7. Sistema envia notificação para aluno que uma aula da proposta foi realizada.
8. Sistema envia ao professor o valor da aula com as taxas já abatidas.
9. Professor recebe o valor combinado pela proposta com as taxas já abatidas.
10. **Professor avalia o comportamento do aluno.** <br>_avalia_aluno(nota, obs)_
11. O professor encerra o processo, e fecha a página de registrar aula.

## Diagrama de sequência

![diagrama_sequencial_UC08](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/bruno.png)

## Imagens do protótipo

### lista_agenda() 
![bruno1](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/bruno1.png)

### acesso_aula(aula)
![bruno2](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/bruno2.png)

### detalhes(assunto,obs)
![bruno3](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/bruno3.png)

### avalia_aluno(nota, obs)
![bruno4](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/bruno4.png)
