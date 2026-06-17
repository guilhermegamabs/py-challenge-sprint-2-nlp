# Challenge Sprint 2 — PLN / Consulta Semântica

**FIAP × Forzy — Grupo CodeX** · Projeto: Gêmeo Digital para Motores Industriais

## Integrantes

| Nome | RM |
|------|----|
| Guilherme Gama | RM565293 |
| Bruno Fernandes Nascimento | RM552574 |
| Edgar Lódula de Assis | RM565260 |
| Júlia Aben-Athar | RM566325 |
| Igor Thiago Nakajima Vieira | RM563632 |

## Objetivo

Estruturar atributos textuais e termos técnicos do cadastro de equipamentos para viabilizar **consultas semânticas simples** sobre o ativo, conectando linguagem natural à camada de visualização operacional do Digital Twin.

## Estrutura do repositório

```
challenge-sprint-2/
├── sprint2_pln_consulta.ipynb      # Notebook Colab principal (entregavel)
├── dados/
│   ├── corpus_estendido.csv        # Corpus de 8 ativos (estende schema Sprint 1)
│   ├── consultas_teste.json        # 18 consultas-teste com gold-set
│   ├── glossario_pt_en.json        # Glossario PT/EN reusado da Sprint 1 (sinonimos)
│   └── templates_frase.md          # Templates de frase documentados
├── index/                          # Artefatos FAISS gerados pelo notebook
│   ├── faiss.index
│   └── meta.pkl
├── Challenge Sprint 2 - ...txt     # Enunciado oficial
└── README.md                       # Este arquivo
```

## Entregáveis (rubrica)

| Critério | Peso | Onde |
|----------|------|------|
| Modelo de embeddings escolhido e justificado | 25% | Seção 3 do notebook |
| Qualidade e métricas do módulo de busca | 35% | Seções 7–9 do notebook + `consultas_teste.json` |
| Templates de linguagem natural | 20% | Seção 10 do notebook + `dados/templates_frase.md` |
| Integração com Sprint 1 | 20% | Seção 12 do notebook + esta seção |

## Integração com a Sprint 1

Arquivos da Sprint 1 reutilizados (caminhos relativos a este projeto):

| Artefato Sprint 1 | Caminho | Uso |
|-------------------|---------|-----|
| `corpus_estruturado.csv` | schema-base reaplicado em `dados/corpus_estendido.csv` | Mesmos campos + `ativo_id` para multi-ativo |
| `glossario_pt_en.json` | versionado em `dados/glossario_pt_en.json` (path original tentado em fallback) | Sinônimos PT/EN na expansão de query |
| Pipeline NLP (sprint1_pln_corpus.ipynb) | decisões reaplicadas no notebook | NFKD, expansão de abreviações, sem stemming |

## Como rodar

### Colab
1. Upload do diretório `challenge-sprint-2` (ou clone do repo). A pasta `dados/` já inclui o `glossario_pt_en.json`.
2. (Opcional) Se o repo da Sprint 1 estiver lado-a-lado, o glossário original é detectado em fallback automaticamente.
3. Execute célula a célula. Dependências instaladas pela célula 0.

### Local
```bash
pip install sentence-transformers faiss-cpu pandas numpy scikit-learn jupyter
jupyter lab sprint2_pln_consulta.ipynb
```

## Resultados resumidos

- **Modelo**: `paraphrase-multilingual-MiniLM-L12-v2` (sentence-transformers, 384-dim).
- **Corpus indexado**: 8 ativos / 112 vetores (índice híbrido nivel-campo + nivel-ativo).
- **FAISS**: `IndexFlatIP` com normalização L2 (cosseno).
- **Busca híbrida**: semântica (FAISS) + reforço lexical ponderado por IDF + filtro/ordenação estruturada para consultas numéricas e de localização (`220V`, `maior temperatura`, `mais potente`, `baixa rotação`, `área 3`).
- **Consultas-teste**: 18 em 5 categorias (literal, operador, en_abreviacao, coloquial, filtro_numerico).
- **Métricas globais** (P@k / R@k):

  | k | P@k | R@k |
  |---|-----|-----|
  | 1 | 0.944 | 0.815 |
  | 3 | 0.444 | 1.000 |
  | 5 | 0.267 | 1.000 |

  > P@3/P@5 são limitados por construção: a maioria das consultas tem 1 único ativo relevante, então o teto de P@3 é 0.333. O sinal relevante é P@1 (top-1 correto) e R@k (recall alto).

## Limitações declaradas

- Corpus fictício de 8 ativos. Métricas servem p/ validar o pipeline, não p/ benchmark absoluto.
- Filtro numérico estruturado cobre tensão, temperatura, potência (CV), rotação e polos via regex sobre TAG/leitura; atributos novos exigem estender `ATRIBUTO_KW`/`construir_atributos`.
- Glossário PT/EN versionado cobre ~36 termos do domínio; variações coloquiais complementadas por dicionário mínimo documentado.
