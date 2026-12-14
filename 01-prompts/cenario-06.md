# Cenário 06

> **Nota de transcrição:** o documento acadêmico representa a combinação como `[Prompt-base]` seguida do texto abaixo. Para reproduzir, utilize o conteúdo integral de `prompt-base.md` antes deste cenário. Confira os arquivos originais do experimento para eventuais diferenças de pontuação, espaços e quebras de linha.

Cenário 6:
Crie um programa ABAP que receba um valor monetário informado pelo usuário e aplique a seguinte regra de negócio:
- se o valor for maior que 10.000, aplicar desconto de 15%;
- se o valor estiver entre 1.000 e 10.000, aplicar desconto de 10%;
- se o valor for menor que 1.000, aplicar desconto de 5%;
- se o valor for menor ou igual a zero, exibir mensagem de erro.
O programa deve:
- usar PARAMETERS;
- validar a entrada;
- calcular o valor final;
- exibir o valor original, o percentual de desconto e o valor final;
- utilizar MESSAGE quando apropriado.
