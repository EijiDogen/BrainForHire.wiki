# Caso de uso: Cadastra no sistema

Identificador: UC01

### Atores
Principal: Usuário (Professores e Alunos)
Secundário: Funcionário

### Sumário
Processo de cadastro de um usuário no sistema que exige que o usuário informe seus dados e forneça fotos de perfil e de seu documento de identidade. As fotos devem ser validadas por um funcionário.

## 
Complexidade: Simples;

Pós-Condições:	Usuário é cadastrado no sistema;
 
## Pré-Condições
Usuário deve estar na página de cadastro.

## Fluxo Principal 

1. Usuário inicia o processo de cadastro.
2. Sistema requisita informações do usuário.
3. Usuário preenche os campos para sua identificação e específica se é aluno ou professor.
4. Sistema verifica que esse usuário já não está registrado no sistema.
5. Sistema requisita fotos de perfil e documentação.
6. Usuário fornece as fotos.
7. Sistema realiza upload de fotos para um servidor da BrainForHire e pede por aprovação de um funcionário para prosseguir o cadastro.
8. Funcionário valida e aprova as fotos.
9. Sistema confirma o registro do usuário e informa ao usuário que o cadastro foi bem sucedido.
10. O usuário finaliza o processo de cadastro, encerrando o caso de uso.

## Fluxo de exceção
4a. Sistema verifica que esse usuário já está registrado e não pode prosseguir com o cadastro.<br>
4a2. Sistema mostra uma mensagem de erro, e o usuário deve retornar ao passo 3 se deseja continuar.

8a. Funcionário não aprova as fotos pois há alguma discrepância entre a foto do usuário e documento ou as fotos não estão legíveis.<br>
8a2. Sistema informa ao usuário que o cadastro foi recusado.<br>
8a3. O usuário deve retornar ao passo 6 se deseja continuar.