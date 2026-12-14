# Cenário 08

> **Nota de transcrição:** o documento acadêmico representa a combinação como `[Prompt-base]` seguida do texto abaixo. Para reproduzir, utilize o conteúdo integral de `prompt-base.md` antes deste cenário. Confira os arquivos originais do experimento para eventuais diferenças de pontuação, espaços e quebras de linha.

Cenário 8:
Crie uma proposta de solução ABAP para um processo customizado de atualização controlada de status de materiais.
Requisito: O usuário informa um material e um novo status customizado. O sistema deve validar se o material existe na MARA, impedir atualização concorrente do mesmo material, registrar a alteração em uma tabela customizada de log e exibir mensagem de sucesso ou erro.
A solução deve contemplar:
- programa executável com PARAMETERS;
- uso de classe ABAP para encapsular a lógica;
- proposta de tabela Z de log;
- uso conceitual de lock object ou ENQUEUE/DEQUEUE;
- validação de existência do material;
- tratamento de mensagens;
- explicação dos riscos e validações humanas necessárias.
