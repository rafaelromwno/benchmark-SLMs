# Como contribuir

Este guia vale para quem está entrando no projeto. O fluxo é: **fork, branch, commit pequeno, pull request**.

## 1. Faça um fork

Cada pessoa trabalha no próprio fork e propõe mudanças por pull request. Assim a `main` do repositório original só
muda depois de uma revisão.

1. Abra o repositório e clique em **Fork**, ou use o link direto:
   [github.com/rafaelromwno/benchmark-SLMs/fork](https://github.com/rafaelromwno/benchmark-SLMs/fork)
2. Clone o **seu** fork e cadastre o original como `upstream`:

```bash
git clone https://github.com/<seu-usuario>/benchmark-SLMs.git
cd benchmark-SLMs
git remote add upstream https://github.com/rafaelromwno/benchmark-SLMs.git
git remote -v
```

`origin` é o seu fork (você escreve aqui). `upstream` é o original (você só lê daqui).

## 2. Mantenha o fork atualizado

```bash
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```

`--ff-only` falha se o seu `main` tiver divergido. Isso é proposital: no `main` do seu fork não se commita direto.

## 3. Trabalhe em uma branch

```bash
git switch -c docs/explica-geval-passos
```

Uma branch por assunto. Prefixos sugeridos: `feat/`, `fix/`, `docs/`, `data/`.

## 4. Commits

Uma mudança lógica por commit, no formato:

```
<tipo>: <resumo curto no imperativo>
```

Tipos usados no histórico: `feat`, `fix`, `docs`, `data`, `test`. Exemplos reais do repositório:

- `feat: derive balanced 4-alternative version of the questions without discarding any`
- `fix: skip failed judge calls and raise Ollama context to 8192 tokens`
- `docs: record judge context window, failure handling and score distribution`

Escreva a mensagem em inglês, só com o assunto na primeira linha.

## 5. Antes de abrir o pull request

| Se você mexeu em... | Rode |
|---|---|
| `benchmark_slms/` ou `tests/` | `pytest` na raiz |
| `protocolo_saeb/` | `make test` dentro de `protocolo_saeb/` |
| só documentação | releia os links e os números contra os arquivos de origem |

## 6. Regras do protocolo SAEB (leia antes de editar qualquer arquivo de lá)

O protocolo é **congelado** para que o resultado seja reprodutível. A tag `protocolo-v2.0` e o arquivo
`protocolo_saeb/config/CONGELADO.json` guardam os hashes.

- **Não edite** `config/criterios.json`, o modelo do juiz, o esforço de raciocínio, `dados/geracoes/` nem
  `dados/avaliacao_auto/geval.jsonl` sem abrir antes uma issue e combinar uma nova versão do protocolo.
- **Nunca** ajuste os passos do juiz olhando as questões geradas. Só as sondas sintéticas de
  `scripts/00_testar_juiz.py` podem orientar ajustes.
- `dados/humana/chave.csv` liga o código da planilha ao item e **não pode ir para os professores** nem ser publicado
  antes do fim da coleta.
- Mudanças que alteram números (por exemplo, recalcular notas) precisam de uma nota em `PROTOCOLO.md` ou `GEVAL.md`
  dizendo o que mudou e por quê.

## 7. Abra o pull request

1. `git push -u origin docs/explica-geval-passos`
2. No GitHub, abra um PR do seu fork para `rafaelromwno/benchmark-SLMs`, branch `main`.
3. Descreva: o que mudou, por que mudou e como conferir.
4. Marque quem deve revisar e espere a aprovação antes de fazer o merge.

## Boas práticas de pesquisa reprodutível

- Declare **tudo** que desvia do artigo-base (juiz, esforço de raciocínio, contexto, versões).
- Reporte intervalo de confiança, não só o ponto.
- Prefira anotar uma limitação a escondê-la: o protocolo v2.0 existe por causa das limitações apontadas na revisão.
