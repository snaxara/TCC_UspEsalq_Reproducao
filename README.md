# Reproducao do TCC - Priorizacao de Backlog em Apps Bancarios

Este repositorio reune os arquivos minimos para reproduzir as principais saidas do trabalho:

- geracao do documento de backlog priorizado em Markdown
- geracao das figuras usadas no TCC (comparacao de modelos, SNA e visoes de backlog)
- disponibilidade do backlog completo em `.md` para consulta e auditoria

## Estrutura

- `scripts/`: scripts de reproducao
- `data/`: arquivos de entrada para os scripts
- `reports/`: metricas e relatorios gerados
- `Documentos/imagens_tcc/`: figuras exportadas pelos scripts
- `outputs/`: pasta reservada para artefatos adicionais

## Requisitos

Use Python 3.10+.

Instale dependencias:

```bash
pip install -r requirements.txt
```

## Como reproduzir

1. Gerar backlog priorizado a partir da base consolidada:

```bash
python scripts/generate_backlog_report.py --input functional_correlation_results.csv --output reports/backlog_priorizado_gerado.md --model gpt-4o
```

2. Gerar figura compacta do backlog para documentacao:

```bash
python scripts/gen_priorizacao_fig.py
```

3. Gerar figuras de comparacao de modelos:

```bash
python scripts/generate_model_comparison_charts.py
```

4. Gerar figuras de distribuicao e pipeline:

```bash
python scripts/generate_tcc_visualizations.py
```

5. Gerar figuras de SNA:

```bash
python scripts/generate_sna_visualizations.py
```

## Arquivo de backlog completo

O documento completo usado como referencia nesta entrega esta em:

- `reports/backlog_priorizado_completo.md`

Uma copia operacional para os scripts tambem esta em:

- `Documentos/backlog_priorizado.md`

## Observacao sobre escopo

Este repositorio foi mantido enxuto para reproducao academica. Ele prioriza a reexecucao das etapas de analise e visualizacao com os dados consolidados que sustentam os resultados apresentados no TCC.
