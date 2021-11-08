Responsável: Renato Daros
RA: 22.219.018-3

## Caso de uso: Busca professores
Identificador: UC04

## Passo a Passo

1. **Aluno escolhe buscar um professor.** <br>_busca_professor()_
2. Sistema pede os dados do professor que o aluno está buscando.
3. **O aluno informa os requisitos que deseja de professor.** <br>_requisitar_professor(materia, valor, formacao, experiencia, data, horario)_
4. Sistema verifica se os dados da busca estão coerentes.
5. Sistema procura por um professor disponível de acordo com os critérios que o aluno estabeleceu.
6. Sistema retorna uma lista de professores com suas informações acadêmicas, valores mínimos, e horários disponíveis.
7. **Aluno seleciona um professor para olhar suas informações, e entra em contato com ele para estabelecer um acordo.**<br>_contatar_professor()_
8. Sistema intermedia a conversa entre aluno e professor através de uma ferramenta de chat integrado.
9. **Aluno decide contratar o serviço de um professor.** <br>_criar_proposta()_

## Diagrama de sequência

![diagrama_sequencial_UC04](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/Renato.drawio.png)

## Imagens do protótipo

### busca_professor()
![renato1](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/renato1.png)

### requisitar_professor(materia, valor, formacao, experiencia, data, horario)
![renato2](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/renato2.png)

### contatar_professor()
![renato3](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/renato3.png)

### criar_proposta()
![renato4](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/renato4.png)