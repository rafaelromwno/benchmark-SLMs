# benchmark-SLMs

Benchmark de **Small Language Models (SLMs)** que rodam offline para gerar questões de Matemática de múltipla escolha
alinhadas à BNCC e ao Saeb. Faz parte do projeto **MATHIA**, uma plataforma para professores da Educação Básica que
precisa funcionar em escolas com pouca ou nenhuma conexão.

O repositório reúne duas frentes que se complementam:

| Frente | Pergunta que responde | Onde |
|---|---|---|
| **Benchmark de modelos** | Qual SLM cabe em um celular de 4 GB de RAM e entrega JSON válido, rápido e estável? | [`benchmark_slms/`](benchmark_slms) e [`resultados/`](resultados) |
| **Protocolo SAEB** | As questões geradas pelo modelo ajustado (Qwen3-4B + LoRA) servem para uso em sala? O juiz automático (G-Eval) concorda com professores? | [`protocolo_saeb/`](protocolo_saeb) |

> **Chegou agora?** Comece por [`docs/onboarding/`](docs/onboarding/README.md): contexto do projeto, trilha de
> primeiros passos, guia do DeepEval e guia do protocolo SAEB.

## Mapa do repositório

```
benchmark-SLMs/
├── README.md                  este arquivo
├── CONTRIBUTING.md            como criar o seu repositório e continuar o projeto
├── pyproject.toml             pacote benchmark_slms (comando benchmark-slms)
├── benchmark_slms/            código do benchmark (CLI, runner, avaliação, relatórios)
├── tests/                     testes do pacote (pytest, na raiz)
├── resultados/                resultados por modelo e perfil, mais quadro_principal.json
├── logs/                      logs de execução (não versionados)
├── protocolo_saeb/            projeto independente do protocolo SAEB (ambiente, testes e Makefile próprios)
│   ├── PROTOCOLO.md           desenho, critérios e análise (leitura obrigatória)
│   ├── GEVAL.md               como rodar o juiz automático
│   ├── config/                células, parâmetros e critérios (congelados)
│   ├── scripts/               pipeline numerado de 00 a 09
│   ├── dados/                 questões geradas, notas do juiz, verificações
│   └── resultados/            resumo.md e resumo.json
└── docs/onboarding/           guias para quem está entrando no projeto
```

O pacote `benchmark_slms` e o `protocolo_saeb` **não dependem um do outro**. Cada um tem seus testes: `pytest` na
raiz roda só `tests/`; o protocolo usa `make test` dentro de `protocolo_saeb/`.

## Frente 1: benchmark de modelos

### Instalação

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

### Uso

```bash
benchmark-slms
```

Abre um menu interativo: catálogo de modelos, download (Hugging Face), benchmark, leaderboard e checagem de ambiente.

**Primeira vez:** 11 (ambiente) → 7 (login HF, se precisar) → 9 ou 10 (baixar e testar) → 5 (leaderboard).

Modelos ficam em `modelos_local_gguf/`, resultados em `resultados/` e logs em `logs/`.

### Perfis de inferência

Só a temperatura varia; `top_p`, `top_k` e `repeat_penalty` ficam congelados.

| Perfil | Temperatura | top_p | top_k | repeat_penalty |
|---|---|---|---|---|
| `balanceado` | 0,7 | 0,80 | 20 | 1,00 |
| `criativo` | 1,3 | 0,80 | 20 | 1,00 |

Cada modelo roda **10 execuções com seeds fixas** por perfil. Os números do `quadro_principal.json` trazem intervalo
de confiança de 95% (Wilson), e a unidade de análise é a execução.

### Critério `apto_mathia`

RAM < 2 GB · TPS ≥ 5 · sem crash/OOM · offline · ≥ 60% de JSON válido · tempo médio ≤ 90 s.

O veredito é **derivado dos dados** (`benchmark_slms/evaluation/veredito.py`), nunca preenchido à mão.

### Resultados em uma olhada

Perfil `balanceado`, 10 execuções por modelo. "Utilizáveis" é a taxa de saídas aceitas pelo avaliador
(`benchmark_slms/evaluation/metrics.py`). A coluna de RAM mostra o pico máximo observado.

| Modelo | Utilizáveis (IC 95%) | TPS (mediana) | RAM (pico) |
|---|---|---|---|
| Gemma 2 2B (Q4_K_M) | 66,0% [56,3 a 74,5] | 8,6 | 2,9 GB |
| SmolLM3 3B | 64,0% [54,2 a 72,7] | 7,7 | 3,2 GB |
| Qwen2.5 1.5B Instruct | 59,0% [49,2 a 68,1] | 14,6 | 1,8 GB |
| Qwen2.5 3B Instruct | 59,0% [49,2 a 68,1] | 7,2 | 2,8 GB |
| Qwen3 0.6B | 58,0% [48,2 a 67,2] | 25,5 | 1,0 GB |

Só os modelos com RAM de pico abaixo de 2 GB cabem no celular de 4 GB (aqui, Qwen2.5 1.5B e Qwen3 0.6B). A tabela
completa, com todos os modelos e os dois perfis, está em
[`resultados/quadro_principal.json`](resultados/quadro_principal.json). Modelos com 0% de utilizáveis (TinyLlama 1.1B,
phi-2, Qwen2.5-Math 1.5B, Qwen1.5 1.8B e SmolLM2 135M) não produziram o JSON pedido neste protocolo.

## Frente 2: protocolo SAEB

Gera **160 questões** (40 por ano: 1º, 2º, 5º e 9º) com o Qwen3-4B + LoRA, avalia com **G-Eval (DeepEval)** e prepara
a **revisão por professores de Matemática**. É a adaptação, para o nosso modelo, do protocolo do artigo de Monteiro et
al. (AIED 2026).

Estado atual (tag [`protocolo-v2.0`](https://github.com/rafaelromwno/benchmark-SLMs/tree/protocolo-v2.0)):

| Etapa | Estado |
|---|---|
| Geração das 160 questões | feita |
| Verificação aritmética e checagem de contaminação | feitas |
| Versão de 4 alternativas (A a D) | feita |
| G-Eval com 6 critérios | feito e selado (`config/CONGELADO.json`) |
| Avaliação por professores | em coleta |
| Análise de concordância e de triagem | depende da coleta |

Aprovação pelo juiz (intenção de uso, nota ≥ 4, com o teto do núcleo aplicado): 1º ano 87,5% · 2º ano 85,0% · 5º ano 60,0% · 9º ano 45,0%.

Para rodar, veja [`protocolo_saeb/README.md`](protocolo_saeb/README.md) e o guia
[`docs/onboarding/PROTOCOLO_SAEB.md`](docs/onboarding/PROTOCOLO_SAEB.md).

## Onde está cada coisa

| Quero... | Vá para |
|---|---|
| entender o projeto MATHIA e o que já foi feito | [`docs/onboarding/PROJETO_MATHIA.md`](docs/onboarding/PROJETO_MATHIA.md) |
| aprender o DeepEval e o G-Eval | [`docs/onboarding/DEEPEVAL.md`](docs/onboarding/DEEPEVAL.md) |
| entender o protocolo SAEB passo a passo | [`docs/onboarding/PROTOCOLO_SAEB.md`](docs/onboarding/PROTOCOLO_SAEB.md) |
| ver o desenho metodológico completo | [`protocolo_saeb/PROTOCOLO.md`](protocolo_saeb/PROTOCOLO.md) |
| rodar o juiz automático | [`protocolo_saeb/GEVAL.md`](protocolo_saeb/GEVAL.md) |
| continuar o projeto em um repositório próprio | [`CONTRIBUTING.md`](CONTRIBUTING.md) |

## Modelo avaliado

O gerador do protocolo SAEB é o Qwen3-4B (Q4_K_M) com um adaptador LoRA, publicado em
[huggingface.co/eltonsarmanho/qwen3-4b-questoes-matematica](https://huggingface.co/eltonsarmanho/qwen3-4b-questoes-matematica).
A ficha do modelo declara a base de treino, os hiperparâmetros e as limitações. Em resumo: 71,6% das questões passaram
no critério de núcleo na avaliação preliminar com professor (a meta era 80%), então **toda questão ainda precisa de
revisão humana**.

## Licença e citação

O repositório ainda não tem arquivo de licença. Antes de reutilizar código ou dados fora do grupo de pesquisa, fale com
a coordenação. Para citar o protocolo, use a tag `protocolo-v2.0` e o `protocolo_saeb/config/CONGELADO.json`.
