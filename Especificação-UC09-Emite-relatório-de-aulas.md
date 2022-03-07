# Caso de uso: Emite relatório de aulas

Identificador: UC09

### Atores
Principal: Gerente

### Sumário
Processo realizado pelo gerente para ele emitir relatórios que determinam o funcionamento da empresa e permite os gestores analisarem se os serviços estão em correto andamento.

## 
Complexidade: Baixa

Pós-Condições:	Relatório é emitido.

Pontos de Inclusão: Não há

Pontos de Extensão: Não há 
  
## Pré-Condições
1. Gerente deve estar autenticado no sistema.
2. Deve haver pelo menos um registro de aula no sistema.

## Fluxo Principal 

1. Gerente escolhe acessar o sistema de emissão de relatórios de aula.
2. Sistema retorna uma lista de aulas realizadas e agendadas com vários dados:
- Aulas realizadas.<br>
- Aluno.<br>
- Professor.<br>
- Matéria.<br>
- Duração.<br>
- Valor.<br>

3. Gerente seleciona os filtros de dados que deseja.
4. Sistema retorna uma lista filtrado do tipo de dado selecionado.
5. Gerente emite o relatório de dados.
6. Sistema envia um pedido de impressão.
7. Gerente encerra o processo de emissão de relatório, encerrando o caso de uso. 