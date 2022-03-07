# Caso de uso: Cadastra-se no sistema

Identificador: UC01

### Atores
Principal: Professor

### Sumário
Processo de cadastro de um professor no sistema que exige que o professor forneça os documentos e informe os seus conhecimentos que deseja oferecer lecionar no aplicativo.

## 
Complexidade: Média 

Pós-Condições:	Professor é cadastrado no sistema;

Pontos de Inclusão: UC03 Realiza avaliação

Pontos de Extensão: Não há 
  
## Pré-Condições
Nenhuma

## Fluxo Principal 

1. Professor inicia o processo de cadastro.
2. Sistema requisita documentação do professor.
3. Professor preenche os campos para sua identificação e faz upload de sua documentação.
4. Sistema requisita quais matérias o professor deseja lecionar e documentos para comprovar sua especialidade.
5. Professor preenche os campos informando quais matérias pretende lecionar e faz upload de certificados.
6. Sistema registra o envio do professor no sistema.
7. O professor aguarda o inicio do caso de uso UC03 (Realiza avaliação).
8. O sistema retorna o resultado da avaliação do professor, aprovando seu cadastro no sistema.
9. O professor finaliza o processo de cadastro, encerrando o caso de uso.

## Fluxo alternativo 
**8a. O sistema retorna o resultado da avaliação do professor, reprovando seu cadastro no sistema.<br>**
8a2. Professor finaliza o processo de cadastro, encerrando o caso de uso.<br>