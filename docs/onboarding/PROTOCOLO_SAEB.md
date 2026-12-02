# Protocolo SAEB v2.0: guia passo a passo

Este guia explica o protocolo em linguagem direta e diz **o que fazer em cada etapa**. Ele **não substitui** o desenho
completo em [`protocolo_saeb/PROTOCOLO.md`](../../protocolo_saeb/PROTOCOLO.md), que traz todas as justificativas e é a
fonte da verdade. Se os dois divergirem, vale o `PROTOCOLO.md`.

## 1. O que o protocolo quer responder

Gerar questões com o **Qwen3-4B + LoRA**, avaliá-las com um **juiz automático (G-Eval)** e com **professores de
Matemática**, e comparar os dois. As perguntas de pesquisa:

| | Pergunta |
|---|---|
| **P1** | Que fração das questões, por ano, atinge o núcleo e intenção de uso ≥ 4 segundo professores? |
| **P2** | Quanto o G-Eval concorda com os professores, comparado à concordância entre os próprios professores? |
| **P3** | A qualidade varia entre anos e entre habilidades? (descritivo) |
| **P4** | Em quais critérios o G-Eval mais diverge dos professores? |
| **P5** | Como filtro de pré-revisão, que ganho de precisão o juiz dá e a que custo de itens válidos descartados? |

A pergunta central é a **P2**: o protocolo existe para medir se o juiz automático pode ser confiável.

## 2. O Saeb e os códigos das habilidades

O **Saeb** (Sistema de Avaliação da Educação Básica) é a avaliação nacional em larga escala, aplicada pelo **Inep**. As
habilidades avaliadas estão na **Matriz de Referência de Matemática do Saeb** (Inep, 2022), com códigos como `5N1.5`
(5º ano, Números) e `9N2.1`.

O que você precisa saber:

- Os itens do Saeb têm **4 alternativas (A a D)**. O nosso gerador produz 5 (A a E); o protocolo deriva uma versão de 4
  (seção 4).
- O **Saeb não avalia o 1º ano**. As questões do 1º ano são alinhadas só à **BNCC** (códigos `EF01MA06`, `EF01MA08`).
  No texto de um artigo, escreva "questões alinhadas à BNCC e, no 2º, 5º e 9º anos, às habilidades da Matriz de
  Referência de Matemática do Saeb", **nunca** "itens do Saeb".
- No gerador, as habilidades aparecem como `H03`, `H06` etc.: são a numeração da Matriz Saeb–BNCC **dentro de cada
  ano**. A tabela que liga `H**` ao código oficial está em `protocolo_saeb/config/equivalencia_habilidades.csv`, e os
  oito códigos foram conferidos contra o PDF do Inep.
- Em dúvida sobre o texto de uma habilidade, **a fonte da verdade é o PDF oficial do Inep**, não este guia.

## 3. As 10 células

Uma **célula** é um par (ano, habilidade de operação). São 10, em `config/celulas.json`:

| Ano | Habilidade | Código Matriz Saeb | Operação | Questões |
|---|---|---|---|---|
| 1º | EF01MA06 | (BNCC apenas) | adição | 20 |
| 1º | EF01MA08 | (BNCC apenas) | adição e subtração | 20 |
| 2º | H06 | 2N1.7 | adição e subtração | 20 |
| 2º | H08 | 2N2.1 | adição e subtração | 20 |
| 5º | H03 | 5N1.5 | adição e subtração | 10 |
| 5º | H04 | 5N1.6 | multiplicação e divisão | 10 |
| 5º | H05 | 5N2.1 | adição e subtração | 10 |
| 5º | H06 | 5N2.2 | multiplicação e divisão | 10 |
| 9º | H02 | 9N2.1 | quatro operações com reais | 20 |
| 9º | H06 | 9N1.5 | quatro operações com reais | 20 |

**40 questões por ano, 160 no total.** O 5º ano tem 4 células de 10 para que os quatro anos pesem igual. O 2º ano foi
acrescentado **depois** dos resultados do 1º, 5º e 9º; isso deve ser declarado no artigo.

## 4. Versão de 4 alternativas

O gerador devolve 5 alternativas; o Saeb usa 4. O script `09_derivar_4_alternativas.py` aplica uma transformação
**determinística**, sem descartar nenhuma questão:

1. Remove uma alternativa que não seja a chave nem a que contém o resultado da resolução.
2. Reordena as alternativas para **balancear a letra do gabarito** (10 em cada letra A a D por ano).
3. Reescreve referências a letras na resolução (nas 160 não havia nenhuma).

`questoes.jsonl` (geração original) **nunca é alterado**. As questões que o juiz e os professores veem são as de
`questoes_saeb4.jsonl`. O relatório está em `dados/geracoes/DERIVACAO_4_ALTERNATIVAS.md`.

Por que isso importa: antes da derivação, 36,9% dos gabaritos caíam na letra A e 18,3% das questões tinham "Nenhuma
das alternativas" na letra E. É herança do corpus de treino, e não um defeito do protocolo.

## 5. Os 6 critérios

Todos avaliados como o professor vê o item. A ordem é a da planilha (Q1 a Q7):

| Q | Critério | Tipo | Núcleo |
|---|---|---|---|
| Q1 | `resolucao_correta` | sim/não | sim |
| Q2 | `gabarito_coerente` | sim/não | sim |
| Q3 | `resposta_unica` | sim/não | sim |
| Q4 | `dados_suficientes` | sim/não | sim |
| Q5 | `aderencia_ano_habilidade` | sim/não | não |
| Q6 | `intencao_uso` | Likert 1 a 5 (TAM) | não, mas é o **desfecho principal** |
| Q7 | motivo da reprovação | texto livre | só nas reprovações |

- **Núcleo aprovado** = os quatro critérios do núcleo aprovados (a questão está matematicamente utilizável).
- **Aprovado** = sim, ou nota ≥ 4 no Likert.
- `intencao_uso` responde: *"eu usaria em sala, no máximo com pequenos ajustes?"* É o critério do artigo-base, para
  podermos comparar.

## 6. As etapas, uma a uma

Todos os comandos rodam dentro de `protocolo_saeb/`. Cada passo **retoma de onde parou**.

| # | Etapa | Comando | Gera | Precisa de |
|---|---|---|---|---|
| 0 | Ambiente e testes | `make setup test verificar` | `.venv`, `requirements.lock` | Python 3.10 a 3.13 |
| 1 | Gerar 160 questões | `make servidor-gerador` (terminal 1) e `make gerar` | `dados/geracoes/questoes.jsonl` | llama-server, GGUF base + LoRA |
| 2 | Checar estrutura | `make estrutura` | `dados/avaliacao_auto/estrutura.jsonl` | nada |
| 3 | Verificação aritmética | `make aritmetica` | `aritmetica.jsonl` | nada |
| 4 | Versão de 4 alternativas | `make derivar` | `questoes_saeb4.jsonl` | etapa 3 |
| 5 | Contaminação (opcional) | `make contaminacao TREINO=arquivo.jsonl` | `contaminacao*.json*` | arquivo de treino |
| 6 | Subir e testar o juiz | `make juiz-iniciar`, `make juiz-testar` | `JUIZ OK` | Ollama + `gpt-oss:20b` |
| 7 | G-Eval | `make geval` | `geval.jsonl` | etapa 6 |
| 8 | **Selar o juiz** | `make congelar` | `config/CONGELADO.json` | etapa 7 |
| 9 | Folhas dos professores | `make amostra PROFESSORES="P1 P2 P3"` | `dados/humana/` | etapa 8 |
| 10 | Análise e taxonomia | `make analisar taxonomia` | `resultados/resumo.*`, `dados/taxonomia/` | planilhas preenchidas |

**Atenção à memória:** o gerador (~3 GB) e o juiz (~13 GB) **não rodam juntos** em um computador de 16 GB. Gere
primeiro, desligue o `llama-server` e só então suba o Ollama.

### O que significa "selar"

`make congelar` grava hashes (SHA-256) de `config/`, `modelo/`, das questões e do `geval.jsonl`, além das versões de
Python, DeepEval e do juiz. Isso prova que **o juiz foi fechado antes de qualquer professor ver uma folha**, evitando
que as notas do juiz sejam ajustadas olhando as dos professores. A tag `protocolo-v2.0` aponta para o commit do selo.

## 7. Avaliação humana

- **Todos os professores avaliam todos os itens** (mínimo de 3), cada um em ordem própria e em blocos de 40.
- **Âncoras:** em cada bloco, 2 itens se repetem mais adiante com outro código, para medir a consistência do professor
  consigo mesmo. São 160 itens + 8 âncoras = 168 linhas por professor, cerca de 2 minutos por item.
- **Cega:** a planilha não mostra nota do G-Eval, dificuldade pedida, subtema nem modelo. Os códigos são anônimos e
  **diferentes por professor**.
- **Calibração:** 10 itens fora da amostra (`dados/humana/calibracao.csv`) discutidos em grupo antes de começar. Depois,
  sem conversa. Quem criou o modelo não avalia.
- **Perfil dos professores:** licenciatura em Matemática e experiência no ano. Registre formação e experiência no artigo,
  **sem nomes**.
- **Referência humana por item:** a maioria (2 de 3), estrita. Unanimidade e "pelo menos um" entram como análise de
  sensibilidade.

`dados/humana/chave.csv` liga (professor, código) ao item. **Nunca vai para os professores** e está no `.gitignore`
do protocolo. Entregue apenas os arquivos `folha_*.csv`.

> **Estado da coleta:** o desenho prevê as 160 questões por 3 professores. A coleta em andamento usa um formulário
> Google com parte das questões. Confirme com a coordenação o formulário vigente e quais professores já responderam
> antes de planejar a análise.

## 8. Análise

Ordem de leitura dos resultados (script `05_analisar.py`):

1. **Geração:** % de questões estruturalmente válidas e número de tentativas, por ano.
2. **Aprovação por ano, operação, célula e critério**, com IC 95% de Wilson, para juiz e professores.
3. **Teto humano:** concordância *entre professores* (κ de Fleiss, α de Krippendorff e AC1). **Se for baixa, ela é o
   teto e o juiz não pode ser julgado contra eles.** Reporte isso antes de qualquer conclusão sobre o juiz.
4. **Juiz × professores:** AC1 de Gwet como medida primária, com κ, p0 e índices de prevalência e viés ao lado. Compara
   o AC1 do juiz contra um professor com o AC1 entre professores, com IC 95% por bootstrap.
5. **Spearman** entre a média dos professores e a nota do juiz, **só descritivo**.
6. **Triagem (P5):** o juiz, a verificação aritmética e os dois combinados como filtros contra o núcleo aprovado pela
   maioria: sensibilidade, especificidade, VPP, VPN e fração de itens válidos descartados.
7. **Taxonomia de falhas** (`make taxonomia`): cada reprovação em uma de cinco causas (conta ou conceito errado, gabarito
   incoerente, mais de uma alternativa correta, enunciado mal posto ou sem dados, inadequação ao ano ou habilidade).

**Por que AC1 e não κ de Cohen:** as notas do juiz ficam quase só nos extremos e a aprovação passa de 70% dos dois
lados, o que deflaciona o κ (paradoxo da prevalência). O AC1 não sofre disso.

**O que não fazer:** usar κ de Cohen como único coeficiente, tratar correlação como prova de concordância, fazer teste de
hipótese por célula (há 10 a 20 itens) ou calcular α de Cronbach entre critérios feitos para serem distintos.

## 9. O que já temos

Aprovação pelo juiz, versão de 4 alternativas (`protocolo_saeb/resultados/resumo.md`):

| Ano | Intenção de uso ≥ 4 | Núcleo aprovado pelo juiz |
|---|---|---|
| 1º | 87,5% (35/40) | 87,5% (35/40) |
| 2º | 85,0% (34/40) | 85,0% (34/40) |
| 5º | 60,0% (24/40) | 62,5% (25/40) |
| 9º | 45,0% (18/40) | 45,0% (18/40) |
| **Total** | **69,4% (111/160)** | **70,0% (112/160)** |

A intenção de uso já considera o **teto** (núcleo reprovado limita a nota em 2). Sem o teto, a nota bruta do juiz
aprova 117 de 160 (73,1%).

Verificação aritmética: 81,2% dos itens são verificáveis, e 17,7% dos verificáveis têm erro (23 de 130), concentrados no
5º ano (9 de 33) e no 9º ano (11 de 27).

Contaminação: a maior similaridade com o treino curado foi 0,28 (exata) e 0,41 ("de molde"), abaixo do limiar de 0,8
fixado antes de olhar os resultados.

Esses números são **do juiz**. A parte humana ainda não foi analisada.

## 10. Ameaças à validade (as mais importantes)

Lista completa na seção 8 do [`PROTOCOLO.md`](../../protocolo_saeb/PROTOCOLO.md). Em resumo:

- Um modelo, um treino (seed 44) e um juiz.
- Notas do juiz concentradas em 1, 2 e 5: limita Pearson, Spearman e κ ponderado.
- Notas de `dados_suficientes` e `aderencia_ano_habilidade` reaproveitadas da versão de 5 alternativas.
- A versão de 4 alternativas é uma transformação: a letra do gabarito foi balanceada por código.
- **Contaminação** não coberta contra os 299 itens da avaliação preliminar: evitar a palavra "inéditas".
- Gerador e juiz podem partilhar vieses de dados sintéticos.
- A aderência é medida com o rótulo à vista, sujeita a ancoragem.
- Professores avaliam texto: não há teste com alunos.
- A verificação aritmética não interpreta o enunciado: uma resolução que calcula corretamente a conta errada passa.

## 11. Regras de ouro

1. **Depois de gerar,** não edite `dados/geracoes/`.
2. **Depois de selar,** não mude critérios, passos, modelo do juiz nem esforço.
3. **Passos do juiz** só se ajustam com as sondas sintéticas, nunca com as questões geradas.
4. **Não misture** notas de juízes ou esforços diferentes no mesmo arquivo.
5. **Declare cada desvio** do artigo-base (juiz, esforço `low`, contexto de 8192, ausência de log-probabilidades).
6. **Sem seleção pós-geração:** a chamada só se repete quando a estrutura falha (até 3 tentativas), e as tentativas são
   registradas.

## 12. Perguntas frequentes

**Posso gerar novas questões?** Só como uma nova versão do protocolo, com outra pasta de saída e outro selo. As 160
atuais são o objeto de estudo.

**Por que o juiz não é o Qwen?** Para não avaliar o modelo com os próprios vieses. Usamos `gpt-oss:20b`, de outra família.

**Por que `intencao_uso` fica em no máximo 2 quando o núcleo reprova?** Uma questão com erro de conta não deveria ser
"usável em sala". O teto é aplicado em código (`comum.intencao_com_teto`), e a nota bruta do juiz é guardada.

**O G-Eval travou no meio.** Rode `make geval` de novo: os pares já gravados são pulados. Se travar sempre no mesmo
item, confira se o Ollama subiu com contexto de 8192 (`make juiz-iniciar`).

**Como cito o protocolo?** Pela tag `protocolo-v2.0` e pelo `config/CONGELADO.json`.
