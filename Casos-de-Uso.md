# Diagrama
![Casos de Uso](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/Caso_de_uso/diagramaCasoDeUsoR2.drawio.png)

# Descrição:

## Atores:
**Professor**: São os provedores de serviço. Eles recebem solicitações de alunos para leciona-los em aulas particulares.

**Alunos**: Solicitam aulas particulares de professores através do aplicativo.

**Gerente**: Gerenciam o funcionamento da empresa. São responsáveis por validar o conhecimento dos professores e gerenciam os dados no sistema para garantir o correto funcionamento do serviço.

## Casos de uso:
**UC01 Cadastra-se no sistema**: Processo de cadastro de um professor no sistema que exige que o professor forneça os documentos e informe os seus conhecimentos que deseja oferecer lecionar no aplicativo.

**UC02 Avalia professor**: Processo onde o gerente avalia o perfil de um professor que deseja se cadastrar e determina quais avaliações os professores devem realizar para serem aceitos no sistema.

**UC03 Realiza avaliação**: Processo onde o professor realiza avaliações digitais que são determinadas durante o processo UC02 pelo gerente. O professor precisa ser aprovado nestes testes para ser aceito no sistema.

**UC04 Busca professores**: Processo onde o cliente procura um professor que atende seus requisitos no sistema da BrainForHire.

**UC05 Cria proposta**: Processo que ocorre quando o cliente encontra um professor adequado durante o UC04. Serve para formalizar um acordo entre o aluno e o professor, onde o aluno determina detalhes do serviço como dias que ocorrerão a aula e preço a ser pago.

**UC06 Aceita proposta**: Processo do professor onde ele recebe uma proposta de um aluno. O professor deve analisar se a proposta do aluno está de acordo com o que foi combinado e ao professor aceitar a proposta, ele se compromete a realizar as aulas solicitadas pelo aluno.

**UC07 Altera agendamento**: Processo realizado pelo professor e pelo aluno para alterar a data ou horário de uma aula caso algo inesperado ocorra.

**UC08 Registra aulas realizadas**: Processo realizado pelo professor para ele registrar as aulas que ele realiza e permitir que o sistema e o aluno acompanhe o progresso do serviço sendo realizado.

**UC09 Emite relatório de aulas**: Processo realizado pelo gerente para ele emitir relatórios que determinam o funcionamento da empresa e permite os gestores analisarem se os serviços estão em correto andamento.