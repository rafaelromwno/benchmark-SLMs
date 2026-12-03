# Onboarding: projeto MATHIA e benchmark-SLMs

Bem-vindo(a)! Esta pasta reúne o que você precisa para entender o projeto e começar a contribuir sem depender de
reuniões. Leia na ordem abaixo.

## Ordem de leitura

| # | Documento | Tempo | Para quê |
|---|---|---|---|
| 1 | [PROJETO_MATHIA.md](PROJETO_MATHIA.md) | 20 min | O que é o MATHIA, por que existe um benchmark e o que já foi feito (modelo, artigos, protocolo) |
| 2 | [DEEPEVAL.md](DEEPEVAL.md) | 30 min | O que é o DeepEval e o G-Eval, como usamos como juiz automático e como ler os resultados |
| 3 | [PROTOCOLO_SAEB.md](PROTOCOLO_SAEB.md) | 40 min | O protocolo v2.0 em linguagem direta: Saeb, células, critérios, análise e o que fazer em cada etapa |
| 4 | [`../../protocolo_saeb/PROTOCOLO.md`](../../protocolo_saeb/PROTOCOLO.md) | 40 min | O desenho metodológico completo, com todas as justificativas |
| 5 | [`../../CONTRIBUTING.md`](../../CONTRIBUTING.md) | 10 min | Criar o repositório próprio, branches, commits e regras do protocolo |

## Trilha sugerida para as primeiras semanas

Esta trilha é uma **sugestão**. Ajuste com a coordenação conforme o seu tempo e o seu computador.

**Semana 1: entender e preparar**
- [ ] Ler os documentos 1 a 3 da tabela acima.
- [ ] Ler a ficha do modelo: [huggingface.co/eltonsarmanho/qwen3-4b-questoes-matematica](https://huggingface.co/eltonsarmanho/qwen3-4b-questoes-matematica).
- [ ] Criar o repositório próprio a partir deste ([CONTRIBUTING.md](../../CONTRIBUTING.md)).
- [ ] Preparar o ambiente do protocolo (não baixa modelo nenhum):

```bash
cd protocolo_saeb
make setup test verificar
```

`make setup` cria o `.venv` e instala o DeepEval. `make test` roda os testes. `make verificar` mostra cada item com
`[OK]`, `[aviso]` (opcional, como o Ollama) ou `[FALHA]` (obrigatório). Sem os modelos baixados, `aviso` e algumas
`FALHA` são esperados nesta semana.

**Semana 2: DeepEval na prática**
- [ ] Seguir os exercícios do [DEEPEVAL.md](DEEPEVAL.md): ler as notas e as justificativas do juiz que já estão no
  repositório, sem rodar nada pesado.
- [ ] Se o seu computador tiver cerca de 16 GB de RAM, instalar o Ollama e rodar `make juiz-testar`.

**Semana 3: protocolo e dados**
- [ ] Rodar `make analisar` e ler `protocolo_saeb/resultados/resumo.md`.
- [ ] Ler `dados/taxonomia/resumo.json` e as causas de reprovação apontadas pelo juiz.
- [ ] Ler a seção 8 do `PROTOCOLO.md` (ameaças à validade) e escolher uma para investigar.

**A partir da semana 4: contribuir**
- [ ] Acompanhar a coleta com professores de Matemática (planilha de avaliação das questões).
- [ ] Quando as planilhas voltarem: `make analisar taxonomia` e escrever os resultados de concordância entre juiz e
  professores.
- [ ] Discutir com a coordenação a submissão de uma versão revisada do artigo (veja o prazo em
  [PROJETO_MATHIA.md](PROJETO_MATHIA.md#4-artigos)).

## Glossário rápido

| Sigla | Significado |
|---|---|
| **SLM** | *Small Language Model*: modelo de linguagem pequeno, que roda em um computador comum ou celular |
| **LLM** | *Large Language Model*: modelo de linguagem de grande porte |
| **LoRA / QLoRA** | Adaptador pequeno treinado por cima de um modelo congelado (QLoRA: sobre um modelo quantizado) |
| **GGUF** | Formato de arquivo do llama.cpp para rodar modelos offline |
| **Quantização (Q4_K_M)** | Reduz a precisão dos pesos para o modelo ocupar menos memória |
| **BNCC** | Base Nacional Comum Curricular |
| **Saeb** | Sistema de Avaliação da Educação Básica, avaliação nacional em larga escala |
| **Inep** | Instituto que aplica o Saeb |
| **Matriz de Referência** | Lista de habilidades avaliadas pelo Saeb, com códigos como `5N1.5` |
| **G-Eval** | Método em que um LLM avalia um texto seguindo passos de avaliação explícitos |
| **DeepEval** | Biblioteca Python que implementa o G-Eval e outras métricas |
| **Juiz** | O LLM que dá as notas no G-Eval (aqui, `gpt-oss:20b`) |
| **Núcleo** | Desfecho composto: resolução correta, gabarito coerente, resposta única e dados suficientes |
| **TAM** | *Technology Acceptance Model*: origem da escala de "intenção de uso" |
| **κ de Cohen / Fleiss** | Concordância entre avaliadores descontado o acaso |
| **AC1 de Gwet** | Concordância que não despenca quando quase todos aprovam (usamos como medida principal) |
| **IC 95%** | Intervalo de confiança de 95% |
| **TPS** | *Tokens per second*: velocidade de geração |
| **OSF** | *Open Science Framework*: onde se registra o pré-registro |
