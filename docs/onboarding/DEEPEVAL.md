# DeepEval e G-Eval: guia para quem vai usar o juiz automático

Este guia explica o que é o DeepEval, o que é o G-Eval, como o protocolo SAEB usa os dois e como ler os resultados.
Versão usada no protocolo: **deepeval 4.3.4** (fixada em `protocolo_saeb/requirements.lock`).

## 1. A ideia em um parágrafo

Avaliar centenas de questões geradas com professores é caro e lento. O **G-Eval** propõe usar um LLM como **juiz**:
ele recebe o item, segue **passos de avaliação** escritos por nós e devolve uma **nota** e uma **justificativa**. O
**DeepEval** é a biblioteca Python que implementa isso. A pergunta de pesquisa do protocolo é: *o juiz concorda com os
professores, e dá para usá-lo como filtro antes da revisão humana?*

## 2. Conceitos do DeepEval que você vai encontrar

| Conceito | O que é | No nosso código |
|---|---|---|
| `LLMTestCase` | Um caso de teste: `input` (o contexto) e `actual_output` (o texto avaliado) | `entrada_item()` e `texto_item()` em `scripts/comum.py` |
| `GEval` | A métrica. Recebe um nome, os passos de avaliação, quais campos do caso o juiz vê e o modelo juiz | `montar_metrica()` em `scripts/03_geval.py` |
| `evaluation_steps` | Lista de passos que o juiz segue. Alternativa a `criteria` (texto livre) | `passos_geval` em `config/criterios.json` |
| `metric.measure(caso)` | Executa a avaliação | `03_geval.py` |
| `metric.score` | Nota normalizada entre 0 e 1 | multiplicada por 10 e convertida em 1 a 5 |
| `metric.reason` | Justificativa em texto do juiz | gravada em `justificativa` |
| `DeepEvalBaseLLM` | Classe base para plugar **qualquer** modelo como juiz | `JuizOpenAICompat` em `03_geval.py` |

### Como a métrica é montada

```python
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCase, LLMTestCaseParams

metrica = GEval(
    name="gabarito_coerente",
    evaluation_steps=criterio["passos_geval"],
    evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
    model=juiz,
    async_mode=False,
)
caso = LLMTestCase(input=entrada_item(r), actual_output=texto_item(r["questao"]))
metrica.measure(caso)
print(metrica.score, metrica.reason)
```

Esse trecho é uma versão simplificada de `montar_metrica()` e do laço principal de `scripts/03_geval.py`. Em versões
recentes do DeepEval, `LLMTestCaseParams` aparece com aviso de depreciação (a classe nova é `SingleTurnParams`).
Não troque no meio de uma rodada: é uma mudança de código que precisa de revisão.

## 3. Como o G-Eval funciona por dentro

1. **Passos:** você fornece `criteria` (e o DeepEval gera os passos com o juiz) ou fornece `evaluation_steps` direto.
   **Nós sempre fornecemos os passos**, para o juiz não reinventá-los a cada chamada.
2. **Julgamento:** o juiz lê os passos, lê `input` e `actual_output` e devolve um JSON com `score` (0 a 10) e `reason`.
3. **Normalização:** o DeepEval divide por 10 e entrega `score` entre 0 e 1.

**Desvio em relação ao G-Eval original (declare no artigo):** o G-Eval do artigo original pondera a nota pelas
log-probabilidades dos tokens. Com um juiz acessado por API genérica (nosso caso, Ollama), isso não está disponível e
usamos a nota direta.

## 4. Como o protocolo usa o G-Eval

### 4.1 Um juiz por critério

São **6 critérios** em `config/criterios.json`, todos com a mesma redação para juiz e professores:

| Q | Critério | Núcleo? | O que pergunta |
|---|---|---|---|
| Q1 | `resolucao_correta` | sim | A matemática da resolução está certa? |
| Q2 | `gabarito_coerente` | sim | A letra do gabarito é a da alternativa com o resultado da resolução? |
| Q3 | `resposta_unica` | sim | Exatamente uma alternativa está correta? |
| Q4 | `dados_suficientes` | sim | Dá para resolver só com o texto? |
| Q5 | `aderencia_ano_habilidade` | não | Exige a habilidade e o nível do ano indicados? |
| Q6 | `intencao_uso` | não | Eu usaria em sala, no máximo com pequenos ajustes? (desfecho principal) |

Cada critério vira **uma métrica `GEval` separada**. São 160 questões × 6 critérios = **960 chamadas** ao juiz.

### 4.2 Escala e aprovação

A nota 0 a 10 é convertida em 1 a 5 pelas faixas do artigo-base:

| Nota 0 a 10 | Nota 1 a 5 |
|---|---|
| 0 a 1 | 1 |
| acima de 1, até 3 | 2 |
| acima de 3, até 5 | 3 |
| acima de 5, até 7 | 4 |
| acima de 7, até 10 | 5 |

**Aprovado = nota 4 ou 5.** O **núcleo aprovado** exige os quatro critérios do núcleo aprovados.

### 4.3 Entrada e saída do juiz

- `input`: `Ano: 5º ano. Habilidade: H03 — <descrição da habilidade>`.
- `actual_output`: enunciado, alternativas (A a D), resolução e gabarito, exatamente como o professor vê.

O juiz **não** recebe a dificuldade pedida, o subtema nem o modelo gerador.

### 4.4 Configuração do juiz

| Parâmetro | Valor | Por quê |
|---|---|---|
| Modelo | `gpt-oss:20b` via Ollama (~13 GB) | Família diferente do gerador (Qwen) |
| `reasoning_effort` | `low` | ~22 s por chamada no hardware de referência (~16 GB de RAM) |
| Temperatura | 0 | Reprodutibilidade |
| Contexto | 8192 tokens | Com 4096, o juiz estourava a janela em itens difíceis e a rodada abortava |
| Endpoint | `http://localhost:11434/v1` | API compatível com a da OpenAI |

**Regra de ouro: o juiz nunca é o modelo gerador.** Avaliar o modelo com os próprios vieses inflaria as notas.

## 5. Passos de avaliação: onde está o cuidado

Na primeira versão, o critério era um texto livre. O juiz apontava o gabarito errado de uma questão-sonda e, mesmo
assim, dava nota 4. A solução foram **passos fixos com tetos explícitos** nos critérios binários. Exemplo de
`gabarito_coerente`:

1. Identifique o resultado final que a resolução apresenta.
2. Encontre, entre as alternativas A a D, a que traz esse resultado. Se nenhuma trouxer, nota no máximo 2.
3. Compare a letra dessa alternativa com a do gabarito. Se forem diferentes, nota no máximo 2.
4. Não avalie se a conta está certa; só se resolução e gabarito dizem a mesma coisa.
5. Nota 9 ou 10 somente se a letra do gabarito é a da alternativa que traz o resultado da resolução.

Dois detalhes importantes:

- **`intencao_uso` não tem tetos nos passos.** Em código (`comum.intencao_com_teto`), se qualquer critério do núcleo
  reprovar, a `intencao_uso` fica em no máximo 2, e a nota bruta do juiz é guardada.
- **Os passos só podem ser ajustados com sondas sintéticas** (`scripts/00_testar_juiz.py`), nunca olhando as
  questões geradas. Esse é um dos pilares de reprodutibilidade do protocolo.

## 6. Sondas: o teste de sanidade do juiz

`make juiz-testar` envia 4 questões sintéticas e confere se o juiz as separa:

| Sonda | Defeito | Esperado |
|---|---|---|
| boa | nenhum | nota ≥ 4 em `resolucao_correta` e `gabarito_coerente` |
| gabarito errado | letra C, resultado em A | `gabarito_coerente` ≤ 2 |
| conta errada | soma errada e gabarito seguindo a conta | `resolucao_correta` ≤ 2 |

Termina com `JUIZ OK` ou `JUIZ NÃO DISCRIMINA`. No segundo caso, **não rode** as 160 questões.

## 7. Como rodar

Passo a passo completo em [`protocolo_saeb/GEVAL.md`](../../protocolo_saeb/GEVAL.md). Resumo:

```bash
cd protocolo_saeb
make setup verificar        # ambiente
make juiz-iniciar           # terminal 1: Ollama com contexto de 8192
make juiz-testar            # terminal 2: sondas
make geval                  # 960 pares, cerca de 4 a 6 horas; retoma de onde parou
```

Para testar sem gastar horas, rode só alguns critérios (240 chamadas, cerca de 1,5 h para dois critérios):

```bash
cd protocolo_saeb/scripts
../.venv/bin/python 03_geval.py --juiz-url http://localhost:11434/v1 \
  --juiz-modelo gpt-oss:20b --esforco low --criterios resolucao_correta gabarito_coerente
```

**Atenção:** o `geval.jsonl` do repositório está **selado** (`config/CONGELADO.json`). Para experimentar, copie o
projeto para outra pasta ou use outro arquivo de saída. Não misture notas de juízes ou esforços diferentes no mesmo
arquivo.

## 8. Como ler `dados/avaliacao_auto/geval.jsonl`

Uma linha por par (questão, critério):

| Campo | Significado |
|---|---|
| `item_id` | Por exemplo `2-H08-15`: ano, habilidade, índice |
| `criterio` | Um dos 6 critérios (ou `correcao_matematica`, que é legado) |
| `score_0a10` | Nota bruta do juiz |
| `nota_1a5` | Nota convertida |
| `justificativa` | Texto do juiz |
| `juiz` | Modelo usado |
| `versao` | `saeb4` para a versão de 4 alternativas; linhas sem `versao` são da versão de 5 alternativas (origem) |

Contar as notas **válidas** por critério (rode dentro de `protocolo_saeb/`):

```bash
.venv/bin/python - <<'E'
import sys; sys.path.insert(0, "scripts")
from comum import *
from collections import Counter
validas = notas_do_juiz(ler_jsonl(DADOS / "avaliacao_auto" / "geval.jsonl"))
for c in CRITERIOS:
    notas = Counter(r["nota_1a5"] for (_, cid), r in validas.items() if cid == c["id"])
    print(c["id"], dict(sorted(notas.items())))
E
```

Não conte o arquivo "no braço": ele guarda linhas de rodadas antigas (versão de 5 alternativas e o critério legado
`correcao_matematica`). `comum.notas_do_juiz` escolhe, para cada par (item, critério), a linha que vale: a da versão
`saeb4` ou, só para `dados_suficientes` e `aderencia_ano_habilidade`, a reaproveitada da versão de 5 alternativas.

As justificativas do juiz estão em inglês, porque o `gpt-oss:20b` respondeu assim; as notas não são afetadas.

## 9. O que já sabemos sobre o comportamento do juiz

- **As notas ficam nos extremos.** Em `resolucao_correta`, as 160 notas são 1, 2 ou 5 (18, 21 e 121). A escala de 5
  pontos se comporta como quase binária. Por isso Pearson e Spearman ficam atenuados e usamos **AC1 de Gwet** como
  medida principal de concordância.
- **O juiz é mais leniente em `intencao_uso`** do que nos critérios objetivos. Exemplo: um item de 1º ano com divisão
  (fora da habilidade) recebeu nota 5 em intenção de uso e 2 em aderência.
- **Contexto curto quebra a rodada.** Em 4096 tokens, o item `5-H06-03` truncou a resposta e abortou a execução.
- **Falhas de JSON** não geram linha: o par aparece como `FALHA` no log e é refeito ao rodar `make geval` de novo.
- **Aprovação por ano (intenção de uso ≥ 4):** 1º 87,5%, 2º 85,0%, 5º 60,0%, 9º 45,0%. O juiz vê o 9º ano com mais
  desconfiança, e a verificação aritmética (17,7% de erro entre os itens verificáveis) concorda com a direção.

## 10. Exercícios para a primeira semana

Nenhum precisa de Ollama.

1. **Leia 5 justificativas** de notas 5 em `intencao_uso` e 5 de notas 1 ou 2. O juiz está dizendo coisas razoáveis?
2. **Procure um desacordo:** ache um item em que `verificacao aritmética = erro` (`dados/avaliacao_auto/aritmetica.jsonl`)
   e o juiz deu nota 5 em `resolucao_correta`. Anote o `item_id` e o motivo provável.
3. **Calcule a aprovação do núcleo por ano** usando `comum.nucleo_aprovado`.
4. **Escreva em uma frase** por que `intencao_uso` não deveria ser o único critério comparado com os professores.

Com Ollama e ~16 GB de RAM: rode `make juiz-testar` e compare o resultado com o que está em `GEVAL.md`.

## 11. Ideias de contribuição

- Testar **juízes locais e abertos** (sem nuvem) com as mesmas sondas e medir o acordo com `gpt-oss:20b`. Mudar o juiz
  **é uma nova versão do protocolo**: registre o modelo, o digest e o esforço, e use outro arquivo de saída.
- Medir a **estabilidade do juiz** repetindo um subconjunto de itens (mesmo item, mesmos passos, outra chamada).
- Documentar **onde o juiz erra** depois que as notas dos professores chegarem (taxonomia de falhas).

## 12. Leitura recomendada

- Documentação do DeepEval, seção G-Eval: <https://deepeval.com/docs/metrics-llm-evals>
- Liu et al., *G-Eval: NLG Evaluation Using GPT-4 with Better Human Alignment*, EMNLP 2023:
  <https://doi.org/10.18653/v1/2023.emnlp-main.153>
- Monteiro et al., AIED 2026 (artigo-base): <https://doi.org/10.1007/978-3-032-29791-4_7>
- [`protocolo_saeb/PROTOCOLO.md`](../../protocolo_saeb/PROTOCOLO.md), seção 5 (avaliação automática)
