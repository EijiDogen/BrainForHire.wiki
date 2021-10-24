![Diagrama de Classe de Domínio](https://raw.githubusercontent.com/EijiDogen/BrainForHire/main/Diagrama_classe_dominio/diagramadeclassesdedominio.drawio.png)

## DICIONÁRIO DAS CLASSES

### PESSOA
Classe abstrata que possui todos os atributos básicos para os dados de uma pessoa, seja ela aluno, professor ou gerente.
| Atributo | Descrição |
| --- | --- |
| NOME| Nome completo da pessoa |
| CPF|Código de pessoa física |
| EMAIL| Email da pessoa |
| GÊNERO | Características que definem se o indivíduo é masculino ou feminino |
| TELEFONE| Número de contato |
| ENDEREÇO | Conjunto de dados que tornam possível sua localização |

### ALUNO
Classe que herda de pessoa, usada para os alunos (Clientes)
| Atributo | Descrição |
| --- | --- |
| SALDO | Saldo disponível na conta do aluno |

### PROFESSOR
Classe que herda de pessoa, usada para os professores (Provedores de serviço)
| Atributo | Descrição |
| --- | --- |
| CONHECIMENTOS | Área de sua expertise |
| CERTIFICADOS | Documentos que atestam sua expertise |
| NOTA| Nota que recebeu pelos serviços realizados |
| DISPONÍVEL| Define se o professor pode receber propostas|

### GERENTE
Classe que herda de pessoa, usada para os gerentes (Funcionários)
| Atributo | Descrição |
| --- | --- |
| DATA DE ADMISSÃO | Data em que ele entrou na empresa |
| DEPARTAMENTO | Área em que ele atua |
| SALÁRIO| Salário|

### PAGAMENTO
Classe que determina o pagamento do aluno para pagar uma aula agendada.
| Atributo | Descrição |
| --- | --- |
| VALOR | Valor a ser pago pelo aluno |
| VENCIMENTO | Data de vencimento do pagamento | 
| STATUS | Verificar se o pagamento já foi feito |

### PROPOSTA
Classe que possui os dados do acordo entre um aluno e professor.
| Atributo | Descrição |
| --- | --- |
| MATÉRIA | Matéria que será abordada na aula |
| STATUS | Verifica se a proposta foi aceita ou não |

### AULA
Classe que possui os detalhes das aulas individuais que serão realizadas para completar a proposta.
| Atributo | Descrição |
| --- | --- |
| DATA | Dia que será ministrada a aula |
| HORÁRIO | Horário da aula |
| PREÇO | Valor da aula |
| ENDEREÇO | Local em que será ministrada a aula |
| STATUS | Verifica se a aula já foi dada |

### CERTIFICADOS
Documentos que comprovam a formação e conclusão de curso de um professor
| Atributo | Descrição |
| --- | --- |
| EMISSOR | Órgão que emitiu o certificado |
| DATA | Data de emissão do certificado |
|CURSO| Curso do certificado|

### AVALIAÇÃO
Classe que representa o processo de avaliação que um gerente realiza para aprovar ou recusar o cadastro de um professor.
| Atributo | Descrição |
| --- | --- |
| DATA INÍCIO | Dia e horário que começa a avaliação |
| DATA TÉRMINO | Dia e horário que termina a avaliação |
| NOTA | Avaliação do rendimento do professor |
| STATUS | Verifica se o professor foi aprovado ou não |

### PROVA
Classe que representa uma avaliação digital que é composto por questões que serão realizadas pelo professor que deseja provar seu conhecimento em uma matéria.
| Atributo | Descrição |
| --- | --- |
| MATÉRIA | Matéria que será abordada |

### QUESTÕES
São as questões individuais que compõe uma prova.
| Atributo | Descrição |
| --- | --- |
| ENUNCIADO | Enunciado da questão |
| RESPOSTA PROF | Resposta dada pelo professor |
| RESPOSTA| Resposta correta|
| PESO | Impacto da questão na nota |
