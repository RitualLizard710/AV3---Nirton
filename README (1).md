# AV3 – Análises de Negócios com Uso de Big Data
## Violência letal no Brasil (jan–set/2026) – Banco VDE (Sinesp/MJSP)

**Disciplina:** Análises de Negócios com Uso de Big Data

**Integrantes:**
- Mauricio Castro
- Eduardo Sales
- Felipe Monteiro

**Vídeo de apresentação:** <!-- PREENCHER: link do vídeo -->

---

## 1. Objetivo
Investigar como a violência letal intencional (CVLI) evoluiu no Brasil de janeiro a setembro de 2026, onde ela se concentra e quão confiável é o dado, documentando os problemas de qualidade da base e as decisões de tratamento.

## 2. Fonte dos dados
| Item | Informação |
|---|---|
| Dataset | Banco VDE – Sinesp / Ministério da Justiça e Segurança Pública |
| Link específico | https://www.gov.br/mj/pt-br/assuntos/sua-seguranca/seguranca-publica/estatistica/download/dnsp-base-de-dados/bancovde-2026.xlsx/view |
| Data do download | 26/10/2026 |
| Arquivo usado | `BancoVDE 2026.xlsx` (aba `2026`), versão com dados de jan a set/2026, 20.671 KB |
| Observação | A página de origem foi atualizada em 26/11/2026 (21.020 KB) e pode conter meses posteriores, que **não** foram usados |
| Volume | 618.206 registros × 14 variáveis; 20,7 MB em disco; 262,6 MB em memória (39,3 MB após ajuste de tipos) |
| Volume processado | 100% da base na importação, diagnóstico e limpeza; recorte de 202.644 linhas (CVLI, 32,8%) nas análises estatísticas |

## 3. Organização do repositório
```
├── README.md
├── requirements.txt
├── AV3_Violencia_Letal_VDE.ipynb     # notebook completo (importação, limpeza, análises)
├── resultados/
│   ├── tabelas/                      # 10 tabelas (.csv)
│   └── figuras/                      # 8 gráficos (.png)
└── dados/                            # criada na execução (Parquet); não versionada
```

## 4. Como executar
**Google Colab (recomendado)**
1. Abra `AV3_Violencia_Letal_VDE.ipynb` no Colab.
2. *Ambiente de execução > Executar tudo*.
3. Quando solicitado, envie o `BancoVDE_2026.xlsx` (baixado pelo link da seção 2).

**Local**
```bash
pip install -r requirements.txt
# coloque BancoVDE_2026.xlsx na mesma pasta do notebook e execute-o de cima para baixo
```

## 5. Ambiente
Python 3.10+ com pandas, numpy, scipy, matplotlib, pyarrow e openpyxl (versões mínimas em `requirements.txt`).

## 6. Relação entre o notebook e os resultados
| Seção do notebook | Conteúdo | Saídas |
|---|---|---|
| 1 | Importação | – |
| 2 | Diagnóstico de qualidade | `01_diagnostico_colunas`, `f01` |
| 3 | Limpeza e tratamento | `02_registro_tratamento` |
| 4.1 | Evolução mensal | `03_serie_mensal_cvli`, `f02` |
| 4.2 | UFs | `04_cvli_por_uf`, `f03` |
| 4.3 | Concentração municipal | `05_top15_municipios`, `f04` |
| 4.4 | Normalização | `f05` |
| 5.1 a 5.3 | Tendência, Friedman, Wilcoxon | `10_resumo_testes` |
| 5.4 | Tendência por UF | `06_tendencia_por_uf`, `f06` |
| 5.5 | Sexo das vítimas | `07_sexo_por_evento`, `f07` |
| 5.6 | Correlação entre crimes | `08_correlacao_spearman`, `f08` |
| 5.7 | Intervenção de agente do Estado | `09_intervencao_por_uf` |
| 5.8 e 6 | Outliers, sensibilidade e resumo | `10_resumo_testes` |
