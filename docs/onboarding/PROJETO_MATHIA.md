# O projeto MATHIA, em uma leitura

## 1. O problema

Professores da Educação Básica gastam muito tempo montando provas e listas de exercícios. Modelos de linguagem na
nuvem ajudam, mas dependem de internet estável e têm custo por uso, e muitas escolas públicas não têm nenhum dos dois.

**Pergunta central do projeto:** um modelo de linguagem pequeno, rodando no celular ou no computador do professor, **sem
internet**, consegue gerar questões de Matemática boas o bastante para uso em sala?

## 2. O que é o MATHIA

O MATHIA é uma plataforma educacional de Matemática alinhada à BNCC. Hoje ela tem três frentes:

| Frente | O que faz | Estado |
|---|---|---|
| **Geração online** | O professor pede questões por habilidade; a API consulta o contexto da BNCC (grafo Neo4j), chama o Gemini e devolve questões em `PENDING_REVIEW`. O professor aprova ou rejeita cada uma. | Em produção |
| **IA offline (SLM)** | Um modelo local assume a geração quando não há internet. Meta de hardware: celular com 4 GB de RAM, em que a IA dispõe de cerca de 2 GB de pico. | **Este repositório** |
| **Correção offline** | OMR lê as marcações do gabarito e OCR lê o cabeçalho, no aparelho. | Benchmark próprio |

Todas as questões geradas passam pela revisão do professor antes de chegar aos alunos. Por isso o objetivo do modelo
offline é **reduzir o trabalho do professor**, não substituí-lo.

## 3. O que já fizemos

### 3.1 Benchmark de SLMs (`benchmark_slms/`, `resultados/`)

- Catálogo de modelos pequenos candidatos (de 135 milhões a 4 bilhões de parâmetros), todos em GGUF quantizado.
- Dois perfis de inferência (`balanceado` e `criativo`), 10 execuções com seeds fixas por modelo e perfil.
- Métricas de viabilidade (RAM de pico, tokens por segundo, tempo, falhas) e de qualidade da saída (JSON válido,
  gabarito presente), com intervalo de confiança de 95%.
- Um veredito `apto_mathia` derivado dos dados.

Resultado em uma frase: **nenhum modelo passou de 66% de saídas utilizáveis no perfil balanceado**, e os que cabem em
2 GB de RAM (Qwen2.5 1.5B, Qwen3 0.6B) ficam perto de 58 a 59%. Os números completos estão em
`resultados/quadro_principal.json`.

### 3.2 Modelo refinado: Qwen3-4B + LoRA

Para melhorar a qualidade, o grupo ajustou o **Qwen3-4B** (QLoRA, r=16, alpha=32) com 2.846 exemplos de questões no
estilo Saeb. O modelo roda como GGUF (base Q4_K_M, 2,5 GB, mais um adaptador LoRA de 66 MB) e devolve JSON com
enunciado, alternativas, resolução, gabarito e dificuldade.

Ficha pública: [huggingface.co/eltonsarmanho/qwen3-4b-questoes-matematica](https://huggingface.co/eltonsarmanho/qwen3-4b-questoes-matematica).

Avaliação preliminar, cega, com um professor de Matemática (299 questões): **71,6% passaram no critério de núcleo**
(214/299, IC 95% de 66,2 a 76,4). A meta era 80%. A ficha do modelo declara que o ganho do ajuste fino sobre o modelo
sem ajuste aparece mais no formato da saída do que na correção matemática.

### 3.3 Protocolo SAEB v2.0 (`protocolo_saeb/`)

Reproduz, com o nosso modelo, o desenho do artigo de referência (veja a seção 4), corrigindo a principal limitação dele
(um único avaliador humano). Gera 160 questões, avalia com G-Eval em 6 critérios e prepara a avaliação por
professores. Detalhes em [PROTOCOLO_SAEB.md](PROTOCOLO_SAEB.md).

## 4. Artigos

| Artigo | Papel no projeto | Situação |
|---|---|---|
| **Monteiro et al., AIED 2026** (*Quality of Mathematical Question Generation with Lightweight LLMs*) | **Artigo-base.** Gemma 2 2B em um celular, 160 questões aritméticas da BNCC (1º ao 3º ano), avaliação dupla: uma pedagoga (Likert 1 a 5, intenção de uso) e o G-Eval. Concordância fraca entre as duas (r = 0,31; κ = 0,26). | Publicado (CCIS 3032, pp. 92 a 106) |
| **Nosso artigo de benchmark, submetido ao LAK27** | Benchmark de SLMs offline para gerar questões da BNCC em português do Brasil. | **Não aceito** (taxa geral de aceite de 25,9%). A revisão incentiva uma versão revisada em workshop pré-conferência do LAK27, com **prazo em 11/12/2026**. Nem todos os workshops aceitam submissões. |
| **Artigo do modelo refinado + protocolo SAEB v2.0** | Concordância entre professores e juiz automático e utilidade de triagem, com o Qwen3-4B + LoRA. | Em construção. Depende da coleta com professores. |

### O que a revisão do LAK27 disse

**Pontos fortes:** problema relevante (escolas com pouca conexão), foco em modelos abertos, português do Brasil e BNCC,
protocolo bem especificado e reproduzível, e a distinção entre "saída bem formatada" e "questão matematicamente
correta".

**Pontos fracos, e como o protocolo v2.0 responde:**

| Crítica dos revisores | Resposta no protocolo v2.0 |
|---|---|
| Qualidade pedagógica não foi avaliada | 6 critérios, incluindo aderência à habilidade e intenção de uso (escala TAM) |
| Gabarito correto em apenas 36,5% no melhor modelo; "viável" soa forte | Tom moderado; critérios separados para resolução e gabarito |
| Auditoria de correção pouco descrita | Verificação aritmética determinística, com a cobertura reportada (81,2%) |
| Avaliadores eram da computação, sem instrumento nem concordância | Professores de Matemática, instrumento documentado, mesma redação do juiz, κ/α/AC1 |
| Metodologia incompleta (habilidades, séries, idioma do prompt) | Células fixas em `config/celulas.json`, prompt de produção congelado, tudo versionado |
| Faltou comparação e teste em sala | Registrado como limitação e como trabalho futuro |

## 5. Linha do tempo resumida

1. **Benchmark de SLMs offline** (4 GB de RAM) com catálogo de modelos e cenários de teste.
2. **Modelo refinado** Qwen3-4B + LoRA publicado no Hugging Face, com avaliação preliminar por professor.
3. **Leitura do artigo AIED 2026** e decisão de reproduzir o protocolo duplo (humano e automático) com o nosso modelo.
4. **Protocolo v1** (120 questões, 3 anos), depois **v2.0**: 160 questões, 4 anos (1º, 2º, 5º, 9º), 6 critérios,
   juiz selado e tag `protocolo-v2.0`.
5. **Resultado do LAK27** (não aceito) e reorientação para uma versão revisada.
6. **Agora:** coleta com professores de Matemática, análise de concordância e escrita.

## 6. Onde estão os materiais

| Material | Onde |
|---|---|
| Código e dados | este repositório |
| Modelo e ficha | [Hugging Face](https://huggingface.co/eltonsarmanho/qwen3-4b-questoes-matematica) e [TreinamentoModeloQuestoes](https://github.com/eltonsarmanho/TreinamentoModeloQuestoes) |
| Artigo-base, apresentações e relatórios semanais | pasta compartilhada do projeto no Google Drive (link na apresentação de boas-vindas) |

## 7. O que você pode fazer

As frentes em aberto estão listadas na trilha do [README do onboarding](README.md). Em resumo:

1. **Coleta com professores:** acompanhar o formulário, a calibração e a devolução das planilhas.
2. **DeepEval:** tornar o juiz mais reprodutível (por exemplo, testar juízes locais e abertos, sem nuvem) e documentar o
   comportamento em cada critério.
3. **Análise:** concordância entre juiz e professores (AC1, κ, α), triagem e taxonomia de falhas.
4. **Escrita:** versão revisada do artigo, respeitando o prazo e a política de cada workshop.

Se algo aqui estiver desatualizado, corrija no seu repositório e, se fizer sentido, avise a coordenação.
