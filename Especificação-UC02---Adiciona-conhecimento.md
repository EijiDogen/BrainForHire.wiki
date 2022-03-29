Responsável: Eiji Dogen<br>
RA: 22.219.027-4

# Caso de uso: Adiciona conhecimento

Identificador: UC02

### Atores
Principal: Professor

Secundário: Funcionário

### Sumário
Processo onde o professor adiciona um novo conhecimento em seu portfolio para alunos encontra-los quando buscarem por esse conhecimento específico. É necessário que o professor mostre uma foto de um certificado para um funcionário validar se é autêntico.

## 
Complexidade:  Simples

Pós-Condições:	Conhecimento do professor é adicionado ao seu portfolio.
  
## Pré-Condições
1. Professor deve estar autenticado no sistema.
2. Professor deve estar na página do seu portfolio.

## Fluxo Principal 

1. Professor escolhe adicionar um novo conhecimento
2. Sistema solicita as informações sobre o conhecimento que deseja adicionar e fotos do certificado.
3. Professor preenche os campos de informação e envia uma foto de seu certificado.
4. Sistema armazena os dados e envia um pedido de analise para um funcionário.
5. Funcionário valida as informações e o certificado.
6. Sistema confirma a adição do conhecimento ao portfolio e notifica o professor.
7. Professor encerra o caso de uso.

## Fluxo de exceção
5a. Funcionário rejeita o pedido devido a inconsistências.<br>
5a2. Sistema não confirma a adição do conhecimento ao portfolio e notifica o professor.<br>
5a3. Professor encerra o caso de uso. Deve reiniciar do início se deseja tentar adicionar o conhecimento novamente.<br>