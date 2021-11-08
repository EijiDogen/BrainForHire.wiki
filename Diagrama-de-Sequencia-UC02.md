Responsável: Eiji Dogen
RA: 22.219.027-4

## Caso de uso: Avalia professor
Identificador: UC02

## Passo a Passo

1. **Gerente escolhe avaliar o cadastro de professores.** <br>_paginaCadastrosPendentes()_
2. Sistema retorna uma lista de professores que enviaram pedido de cadastro.
3. **Gerente seleciona um professor da lista.** <br>_acessarCadastro(id_cadastro)_
4. Sistema mostra as informações do professor e os arquivos referentes a sua documentação e certificados.
5. Gerente analisa as informações e os arquivos e determina se são válidos ou não.
6. **Gerente aceita o cadastro.** <br>_aceitarCadastro(id_cadastro)_
7. Sistema mostra uma lista de provas que podem ser enviadas e aplicadas ao professor para testar seu conhecimento.
8. **Gerente seleciona as provas que condizem com a área que o professor escolheu lecionar e confirma.** <br>_enviarProvas(id_provas)_
9. Sistema notifica o professor e disponibiliza as provas a ele.
10. Gerente encerra o processo de avaliação, encerrando o caso de uso.

## Diagrama de sequência

![diagrama_sequencial_UC02](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/sequeciadiagramaEIJI.drawio.png)

## Imagens do protótipo

### paginaCadastrosPendentes()
![img1](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/eiji1.png)

### acessarCadastro(id_cadastro)
![img2](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/eiji22.png)

### aceitarCadastro(id_cadastro)
![img3](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/eiji3.png)

### enviarProvas(id_provas)
![img4](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/diagramaSequencial/eiji4.png)