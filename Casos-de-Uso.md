# Diagrama
![Casos de Uso](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/Caso_de_uso/casosdeuso.drawio.png)

# Descrição:

## Atores:
**Professor**: São os provedores de serviço. Eles recebem solicitações de alunos para leciona-los em aulas particulares.

**Alunos**: Solicitam aulas particulares de professores através do aplicativo.

**Gerente**: Gerenciam o funcionamento da empresa. São responsáveis por validar o conhecimento dos professores e gerenciam os dados no sistema para garantir o correto funcionamento do serviço.

## Casos de uso:
**Validação de professor (Professores e Gerente)**: Processo de cadastro de um professor no sistema. Os professores se cadastram no sistema e precisam realizar exames para mostrar que possuem um conhecimento mínimo em sua área escolhida. Os gerentes são responsáveis por supervisionar esse processo.

**Atualizar o certificado e conhecimentos (Professores)**: Atualizam seu perfil com novos conhecimentos. Quando alunos buscam um professor, os conhecimentos são importantes para o sistema direcionar os professores para a busca.

**Negociar acordo (Professores e alunos)**: Alunos procuram por professores pelo sistema de busca e ambos precisam criar um acordo via conversa para que seja seguido e pago. No final, é registrado no sistema esse acordo.

**Cadastra-se no app (Alunos)**: Processo de cadastro que alunos seguem para serem registrados no sistema (Professores também se cadastram, mas seu cadastro envolve muitas outras coisas, então esse processo está no caso de uso Validação de professor)

**Consultar aulas (Alunos, professores e gerente)**: Consulta as aulas que estão agendadas e as aulas que já ocorreram para que todos possam acompanhar/ter provas sobre os serviços que estão sendo realizados.

