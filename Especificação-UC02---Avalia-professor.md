Responsável: Eiji Dogen<br>
RA: 22.219.027-4

# Caso de uso: Avalia professor 

Identificador: UC02

### Atores
Principal: Gerente

Secundário: Professor

### Sumário
Gerente recebe os pedidos de cadastro e atualização de conhecimento e deve avaliar a autenticidade dos documentos e aplicar as avaliações digitais para determinar se o professor poderá se cadastrar no sistema. 

## 
Complexidade: Média 

Pós-Condições:	Professor é cadastrado no sistema; Provas para avaliação são enviadas para o professor;  Professor é notificado. 

Pontos de Inclusão: Não há

Pontos de Extensão: Não há 
  
## Pré-Condições
1. Gerente deve estar autenticado no sistema.
2. Deve haver ao menos um pedido de cadastro ou atualização no sistema .


## Fluxo Principal 

1. Gerente escolhe avaliar o cadastro de professores.
2. Sistema retorna uma lista de professores que enviaram pedido de cadastro. 
3. Gerente seleciona um professor da lista.
4. Sistema mostra as informações do professor e os arquivos referentes a sua documentação e certificados.
5. Gerente analisa as informações e os arquivos e determina se são válidos ou não. 
6. Gerente aceita o cadastro.  
7. Sistema mostra uma lista de provas que podem ser enviadas e aplicadas ao professor para testar seu conhecimento. 
8. Gerente seleciona as provas que condizem com a área que o professor escolheu lecionar e confirma. 
9. Sistema notifica o professor e disponibiliza as provas a ele. 
10. Gerente encerra o processo de avaliação, encerrando o caso de uso. 

## Fluxo alternativo 
**6a. Gerente recusa o cadastro do professor.<br>**
6a1. Gerente recusa o cadastro devido a alguma inconsistência na documentação.<br>
6a2. Sistema notifica o professor sobre a rejeição.<br>
6a3. Sistema retorna o gerente à lista de professores<br>
6a4. Retorna ao passo 3 do fluxo principal<br>


**10a. Gerente decide avaliar outro professor.<br>**
10a1. Sistema retorna o gerente à lista de professores.<br>
10a2. Retorna ao passo 3 do fluxo principal.<br>