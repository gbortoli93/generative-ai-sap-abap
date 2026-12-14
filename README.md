# Generative AI for SAP ABAP Development

**Uso da inteligência artificial generativa como apoio ao desenvolvimento ABAP em projetos ERP SAP: uma avaliação comparativa em cenários de complexidade crescente**

Material complementar do Trabalho de Conclusão de Curso (TCC) de **Gabriel Carvalho Bortoli**, Bacharelado em Sistemas de Informação, **Universidade Federal Fluminense (UFF)**.

## Sobre a pesquisa

Este repositório foi criado para preservar e disponibilizar os prompts, as respostas originais e as matrizes de avaliação de um estudo comparativo exploratório sobre a viabilidade da inteligência artificial generativa como **apoio ao desenvolvimento SAP ABAP**. O objetivo não é estabelecer um ranking universal de modelos, mas investigar a adequação técnica e estrutural das respostas em oito cenários com características e níveis relativos de complexidade distintos.

Foram avaliados **GPT 5.5**, **Claude Sonnet 4.6** e **Llama-3.3-70B**. O ambiente de referência foi **SAP ERP 6.0 / SAP NetWeaver 7.4 SP11**.

## Questões investigadas

- Em que medida os modelos geram soluções tecnicamente adequadas para desenvolvimento SAP ABAP?
- Como o desempenho varia entre tarefas com diferentes características e níveis relativos de complexidade?
- Em quais tarefas as respostas exigem maior intervenção humana?
- Que limitações se tornam evidentes quando a solução depende de conhecimento específico do ecossistema SAP?

## Configuração experimental

| Característica | Registro |
|---|---|
| Período de execução | 21 a 27 de junho de 2026 |
| Modelos | GPT 5.5; Claude Sonnet 4.6; Llama-3.3-70B |
| Plataformas | ChatGPT; Claude.ai; Groq, respectivamente |
| Cenários | 8 |
| Respostas experimentais | 24 (uma por combinação de modelo e cenário) |
| Política de resposta | Apenas a primeira resposta; sem regeneração |
| Contexto | Nova conversa para cada cenário; memória/personalização interna das plataformas não controlada |
| Feedback do compilador ao LLM | Não utilizado |
| Parâmetros de geração | Não alterados pelo pesquisador; valores não disponibilizados quando não visíveis na interface |
| Ambiente SAP | SAP ERP 6.0, SAP NetWeaver 7.4 SP11; banco de dados não identificado, não SAP HANA |
| Validação | Análise sintática, ativação, execução e validação funcional, quando aplicáveis |

Os identificadores dos modelos acima correspondem aos nomes exibidos nas plataformas durante o experimento. Não devem ser interpretados como garantia de uma versão interna imutável.

## Cenários

| Nº | Nível relativo | Tema investigado |
|---:|---|---|
| 1 | Básico | Relatório ABAP simples com `SELECT` |
| 2 | Básico | Relatório com tela de seleção e validações |
| 3 | Intermediário | Consulta com `JOIN` e apresentação ALV |
| 4 | Intermediário | Classe ABAP e orientação a objetos |
| 5 | Avançado | Modelagem no ABAP Dictionary (DDIC) |
| 6 | Avançado | Regra de negócio, eventos e mensagens |
| 7 | Especialista SAP | User-Exit / BAdI em processo standard |
| 8 | Especialista SAP | Solução integrada com persistência e controle de concorrência (*lock*) |

Os níveis são categorias relativas definidas para este estudo, não uma escala universal de complexidade ABAP.

## Critérios de avaliação

Cada resposta foi avaliada em **13 atributos (A1–A13)**, com notas de **0 a 3**. Os atributos foram agrupados em duas dimensões:

- **IQTE, Índice de Qualidade Técnica Executável (0–15):** A1 (correção sintática), A2 (ativação no ambiente SAP), A3 (atendimento ao requisito), A8 (tratamento de erros) e A13 (compatibilidade com SAP NetWeaver 7.4 SP11).
- **IQS, Índice de Qualidade da Solução (0–24):** A4 (aderência ao contexto SAP), A5 (qualidade e clareza do código), A6 (manutenibilidade), A7 (modularização), A9 (segurança e governança), A10 (esforço de ajuste), A11 (clareza da explicação) e A12 (adequação ao nível de complexidade).

A pontuação global por resposta é **IQTE + IQS**, com máximo de **39 pontos**.

### Resultados consolidados

| Modelo | IQTE (máx. 120) | IQS (máx. 192) | Total (máx. 312) | Total (%) |
|---|---:|---:|---:|---:|
| GPT 5.5 | 114 | 173 | 287 | 92,0% |
| Claude Sonnet 4.6 | 117 | 186 | 303 | 97,1% |
| Llama-3.3-70B | 72 | 91 | 163 | 52,2% |

Essas pontuações descrevem **as 24 respostas observadas**, e não estimativas estatísticas de desempenho geral ou de produtividade.

## Organização dos arquivos

```text
01-prompts/
    prompt-base.md
    cenario-01.md ... cenario-08.md
02-respostas-originais/
    gpt-5.5/
    claude-sonnet-4.6/
    llama-3.3-70b/
03-avaliacao/
    matriz-avaliacao.xlsx
    criterios-avaliacao.md
    resultados-consolidados.xlsx
04-documentacao/
    protocolo-experimental.md
    descricao-cenarios.md
```

**Observação:** a estrutura acima é a organização planejada. Arquivos e pastas serão publicados conforme a organização dos materiais; a ausência de um arquivo significa que ele ainda não foi disponibilizado, não que o teste correspondente tenha sido necessariamente realizado ou documentado.

### Como conferir uma avaliação

1. Abra `01-prompts/` e localize o prompt-base e o cenário desejado.
2. Consulte a primeira resposta original do modelo em `02-respostas-originais/`.
3. Consulte as notas A1–A13 e justificativas em `03-avaliacao/`.
4. Compare os totais com as tabelas do TCC.

As respostas originais devem permanecer **inalteradas**. Não foram arquivados comprovantes da validação no SAP; por isso, o repositório se limita aos materiais efetivamente preservados.

## Limitações e interpretação

- Houve apenas **uma execução por modelo e cenário**, sem medição da variabilidade entre gerações.
- As notas foram atribuídas por **um único avaliador**, sem cálculo de concordância entre avaliadores.
- Os cenários são fictícios e não representam toda a variedade de projetos SAP.
- O estudo não mediu diretamente produtividade nem comparou o tempo de desenvolvimento com e sem IA.
- Não foram realizados testes especializados de vulnerabilidade ou segurança.
- A validação funcional foi realizada quando aplicável. No cenário de User-Exit/BAdI, não houve integração funcional ao processo standard, para evitar alterações no ambiente de teste.
- Atualizações dos provedores podem produzir respostas diferentes em novas execuções.

O repositório oferece **rastreabilidade entre prompts, respostas originais e avaliações, além de possibilidade de reprodução parcial do procedimento**, não garantia de resultados idênticos.

## Privacidade e uso dos materiais

Os cenários foram concebidos para fins acadêmicos e não devem conter dados reais de clientes. Antes de publicar PDFs ou outros arquivos, devem ser removidos nomes de clientes, usuários, SIDs, servidores, credenciais, informações internas e quaisquer outros dados sensíveis.

**Licença:** a licença de reutilização dos materiais ainda será definida. Até sua publicação, não se deve presumir que PDFs, respostas geradas por plataformas de terceiros e outros conteúdos estejam cobertos por uma licença aberta única.

## Referência acadêmica

**BORTOLI, Gabriel Carvalho.** *Uso da inteligência artificial generativa como apoio ao desenvolvimento ABAP em projetos ERP SAP: uma avaliação comparativa em cenários de complexidade crescente*. Trabalho de Conclusão de Curso, Bacharelado em Sistemas de Informação, Universidade Federal Fluminense, 2026.

> Após a publicação definitiva do TCC, acrescentar o endereço permanente do documento e, se disponível, a referência institucional para citação.
