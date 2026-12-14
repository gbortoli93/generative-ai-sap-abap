# Protocolo experimental

## Objetivo
Avaliar a primeira resposta de três LLMs a oito cenários fictícios de desenvolvimento SAP ABAP, com foco em adequação técnica e qualidade da solução.

## Execução
- **Período:** 21 a 27 de junho de 2026.
- **GPT 5.5:** ChatGPT (identificador exibido: GPT 5.5).
- **Claude Sonnet 4.6:** Claude.ai (identificador exibido: Claude Sonnet 4.6).
- **Llama-3.3-70B:** Groq (identificador exibido: Llama-3.3-70B).
- **Sessões:** nova conversa para cada cenário, usando a mesma conta/sessão de acesso; personalização e memória interna não controladas.
- **Execuções:** uma por combinação modelo/cenário, totalizando 24.
- **Resposta:** somente a primeira, sem regeneração.
- **Feedback do compilador:** não retornado ao LLM.
- **Parâmetros:** temperatura, top-p, máximo de tokens, modo de raciocínio e outros parâmetros não foram alterados; seus valores não eram necessariamente visíveis.

## Ambiente e validação
SAP ERP 6.0 sobre SAP NetWeaver 7.4 SP11, sem SAP HANA; SGBD e versão não identificados. Foram realizados syntax check, ativação e execução/validação funcional quando aplicáveis. Objetos DDIC e de lock foram implementados. O cenário de User-Exit/BAdI não foi integrado ao processo standard, para evitar alteração do ambiente.

**Não foram preservados comprovantes documentais da validação no SAP.** O repositório disponibiliza apenas prompts, respostas originais, matrizes e documentação efetivamente preservados.

## Limitações
Uma execução por combinação; um único avaliador; cenários fictícios; ausência de comparação direta com desenvolvimento humano e de medição de produtividade; ausência de testes especializados de segurança; dependência das versões e plataformas disponíveis no período. Os materiais permitem rastreabilidade entre entrada, saída e pontuação, mas não reprodução garantida das mesmas respostas.
