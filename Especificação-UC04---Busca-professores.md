Responsável: Renato Daros
RA: 22.219.018-3

Identificador: UC04 

Atores Principais: Aluno 

Secundário: Professor 

Sumário: O aluno procura o professor para ensinar a matéria que ele precisa, o sistema procura os professores disponíveis de acordo com as solicitações do aluno (como matéria, horários etc.) 

Complexidade: Média 

Pós-Condições: Aluno encontra o professor de sua preferência e inicia o caso de uso UC05 “Cria proposta”. 

Pontos de Inclusão:	Não há 

Pontos de Extensão	UC05 

 

*Busca Professores:  

Pré-condição 

Aluno precisa estar autenticado no sistema 

É necessário haver professores cadastrados no sistema 

 

Fluxo Principal 

Aluno escolhe buscar um professor 

Sistema pede os dados do professor que o aluno está buscando. 

O aluno informa os requisitos que deseja de professor: 

Matéria 

Valor máximo 

Formação do professor 

Experiência do professor 

Datas e horários preferidos 

Sistema verifica se os dados da busca estão coerentes. 

Sistema procura por um professor disponível de acordo com os critérios que o aluno estabeleceu. 

Sistema retorna uma lista de professores com suas informações acadêmicas, valores mínimos, e horários disponíveis. 

Aluno seleciona um professor para olhar suas informações, e entra em contato com ele para estabelecer um acordo. 

Sistema intermedia a conversa entre aluno e professor através de uma ferramenta de chat integrado. 

Aluno encerra o processo de busca e o caso de uso UC04 “Busca professor” encerra. 

 

Fluxos Alternativos 

9a. Aluno decide contratar o serviço de um professor 

	9a1. Aluno seleciona “Criar Proposta”. 

	9a2. Inicia UC05 – Criar Proposta 

 

Fluxo de exceção 

6a. Sistema não encontra um professor que atenda aos requisitos do aluno. 

	6a1. Sistema mostra a mensagem “Infelizmente não encontramos nenhum professor que atenda seus requisitos!” 

	6a2. Retorna ao passo 2 do fluxo principal. 