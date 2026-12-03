# Como continuar o projeto

Este repositório é a **referência** do trabalho feito até o handover. Quem dá continuidade ao projeto cria o **próprio
repositório independente**, partindo deste, e conduz a evolução lá. Este guia mostra como fazer isso sem perder o
histórico e como manter a reprodutibilidade.

## 1. Crie o seu repositório a partir deste

1. No GitHub, crie um repositório **vazio** na sua conta ou organização (sem README, sem licença, sem `.gitignore`).
2. Clone este repositório, aponte-o para o novo e envie o histórico e as tags:

```bash
git clone https://github.com/rafaelromwno/benchmark-SLMs.git meu-benchmark
cd meu-benchmark
git remote rename origin referencia
git remote add origin https://github.com/<seu-usuario>/<seu-repositorio>.git
git push -u origin main --tags
git remote -v
```

`origin` é o **seu** repositório (você escreve aqui). `referencia` é este repositório (você só lê daqui). Manter o
histórico e a tag `protocolo-v2.0` preserva a prova de que o juiz foi selado antes da coleta com professores.

3. Se o repositório de vocês for privado, não publique `protocolo_saeb/dados/humana/` enquanto a coleta estiver aberta.

## 2. Traga atualizações da referência (opcional)

```bash
git fetch referencia
git switch -c atualiza-referencia
git merge referencia/main
```

Revise o que entrou antes de integrar na sua `main`.

## 3. Trabalhe em branches

Uma branch por assunto, com prefixos como `feat/`, `fix/`, `docs/` e `data/`. Use pull requests **dentro do seu
repositório**, para ter revisão antes de integrar na `main`.

## 4. Commits

Uma mudança lógica por commit, no formato:

```
<tipo>: <resumo curto no imperativo>
```

Tipos usados no histórico: `feat`, `fix`, `docs`, `data`, `test`. Exemplos reais:

- `feat: derive balanced 4-alternative version of the questions without discarding any`
- `fix: skip failed judge calls and raise Ollama context to 8192 tokens`
- `docs: record judge context window, failure handling and score distribution`

Escreva a mensagem em inglês, só com o assunto na primeira linha.

## 5. Antes de integrar uma mudança

| Se você mexeu em... | Rode |
|---|---|
| `benchmark_slms/` ou `tests/` | `pytest` na raiz |
| `protocolo_saeb/` | `make test` dentro de `protocolo_saeb/` |
| só documentação | releia os links e confira os números contra os arquivos de origem |

## 6. Regras do protocolo SAEB (leia antes de editar qualquer arquivo de lá)

O protocolo v2.0 é **congelado** para que o resultado seja reprodutível. A tag `protocolo-v2.0` e o arquivo
`protocolo_saeb/config/CONGELADO.json` guardam os hashes.

- **Não edite** `config/criterios.json`, o modelo do juiz, o esforço de raciocínio, `dados/geracoes/` nem
  `dados/avaliacao_auto/geval.jsonl` na versão v2.0. Mudanças nesses pontos são uma **nova versão do protocolo**
  (por exemplo, v2.1), com novo selo e nova tag.
- **Nunca** ajuste os passos do juiz olhando as questões geradas. Só as sondas sintéticas de
  `scripts/00_testar_juiz.py` podem orientar ajustes.
- `dados/humana/chave.csv` liga o código da planilha ao item e **não pode ir para os professores** nem ser publicado
  antes do fim da coleta. Ele já está no `.gitignore` do protocolo.
- Mudanças que alteram números (por exemplo, recalcular notas) precisam de uma nota em `PROTOCOLO.md` ou `GEVAL.md`
  dizendo o que mudou e por quê.

## Boas práticas de pesquisa reprodutível

- Declare **tudo** que desvia do artigo-base (juiz, esforço de raciocínio, contexto, versões).
- Reporte intervalo de confiança, não só o ponto.
- Prefira anotar uma limitação a escondê-la: o protocolo v2.0 existe por causa das limitações apontadas na revisão.
- Cite este repositório e a tag `protocolo-v2.0` ao reutilizar dados ou código.
