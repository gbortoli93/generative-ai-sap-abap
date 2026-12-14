# Cenário 03

> **Nota de transcrição:** o documento acadêmico representa a combinação como `[Prompt-base]` seguida do texto abaixo. Para reproduzir, utilize o conteúdo integral de `prompt-base.md` antes deste cenário. Confira os arquivos originais do experimento para eventuais diferenças de pontuação, espaços e quebras de linha.

Cenário 3:
Crie um programa ABAP que consulte documentos de venda utilizando as tabelas VBAK e VBAP.
O programa deve:
- permitir filtro por número do documento de venda (VBELN);
- realizar INNER JOIN entre VBAK e VBAP;
- retornar os campos VBELN, ERDAT, AUART, POSNR, MATNR e KWMENG;
- exibir o resultado usando CL_SALV_TABLE;
- tratar o caso de ausência de registros.
