# Diagrama
![Casos de Uso](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/Caso_de_uso/diagramaCasoDeUsoR2.drawio.png)

# Descrição:

## Atores:
**Professor**: São os provedores de serviço. Eles recebem solicitações de alunos para leciona-los em aulas particulares.

**Alunos**: Solicitam aulas particulares de professores através do aplicativo.

**Gateway de pagamento**: Serviço terceirizado. Utiliza-se a API desse serviço para realizar e autorizar pagamentos.

**Funcionário**: Funcionários da empresa cuja principal responsabilidade é validar documentos e fotos do cadastro de usuários no sistema e cadastro de novos conhecimentos para o professor.

## Casos de uso:
**UC01 Cadastra no sistema**: Processo de cadastro de um professor ou aluno no sistema que exige que o usuário forneça seus dados, foto de perfil e foto de seu documento de identidade.

**UC02 Adiciona conhecimento**: Processo onde o professor adiciona um novo conhecimento em seu portfolio para alunos encontra-los quando buscarem por esse conhecimento específico. É necessário que o professor mostre uma foto de um certificado para um funcionário validar se é autêntico.

**UC03 Busca professores**: Processo onde o aluno procura um professor que atende seus requisitos no sistema da BrainForHire. Se interessar por um professor, esse professor é adicionado à lista de contato do aluno.

**UC04 Envia mensagem**: Processo de envio de mensagem através de um sistema de chat. Geralmente ocorre após um aluno adicionar um professor à sua lista de contato para discutir o serviço a ser realizado ou para conversar sobre o material sendo lecionado entre as aulas.

**UC05 Cria proposta**: Processo que ocorre quando o cliente encontra um professor adequado durante o UC04. Serve para formalizar um acordo entre o aluno e o professor, onde o aluno determina detalhes do serviço como dias que ocorrerão a aula e preço a ser pago.

**UC06 Aceita proposta**: Processo do professor onde ele recebe uma proposta de um aluno. O professor deve analisar se a proposta do aluno está de acordo com o que foi combinado e ao professor aceitar a proposta, ele se compromete a realizar as aulas solicitadas pelo aluno.

**UC07 Altera agendamento**: Processo realizado pelo professor e pelo aluno para alterar a data ou horário de uma aula caso algo inesperado ocorra.

**UC08 Registra aulas realizadas**: Processo realizado pelo professor para ele registrar as aulas que ele realiza e permitir que o sistema e o aluno acompanhe o progresso do serviço sendo realizado.

**UC09 Emite relatório de aulas**: Processo realizado pelo gerente para ele emitir relatórios que determinam o funcionamento da empresa e permite os gestores analisarem se os serviços estão em correto andamento.