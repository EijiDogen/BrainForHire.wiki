# Caso de uso: Envia mensagem

Identificador: UC04

### Atores
Principal: Usuário (Autor)

Secundário: Usuário (Destinatário)

### Sumário
Processo onde usuário envia uma mensagem para outro usuário. Esse processo envolve um aluno enviar uma mensagem para um professor, ou um professor enviar uma mensagem para um aluno.

## 
Complexidade: Média 

Pós-Condições:	Mensagem de autor é enviada para destinatário.
  
## Pré-Condições
1. Usuário deve estar autenticado no sistema.
2. Usuário deve ter pelo menos um contato em sua lista de contato.
3. Usuário deve estar na página de contatos.


## Fluxo Principal 

1. Usuário inicia processo de enviar mensagem.
2. Sistema mostra uma lista de seus contatos.
3. Usuário seleciona um usuário para enviar mensagem.
4. Sistema abre uma janela de chat e resgata qualquer mensagem que já foi trocada entre o autor e destinatário.
5. Usuário (autor) escreve e envia uma mensagem.
6. Sistema prepara a mensagem para ser enviada e registra na conversa o envio da mensagem.
7. O usuário destinatário é notificado do envio da mensagem.
8. O usuário autor pode ver pelo chat que sua mensagem foi enviada.
9. O usuário autor encerra o processo de enviar mensagem.

## Fluxo alternativo 
**9a. O usuário autor decide enviar outra mensagem.<br>**
9a1. Retorna ao passo 5 do fluxo principal<br>