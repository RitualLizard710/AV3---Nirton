# AV3 – Análises de Negócios com Uso de Big Data
## Violência letal no Brasil (jan–set/2026) – Banco VDE (Sinesp)

**Disciplina:** Análises de Negócios com Uso de Big Data
**Integrantes:** 
- Mauricio Castro
- Eduardo Sales
- Felipe Monteiro

**Vídeo de apresentação:** <!-- PREENCHER: link --> 

## 1. Objetivo
Investigar como a violência letal intencional (CVLI) evoluiu no Brasil de janeiro a setembro de 2026, onde se concentra e quão confiável é o dado, documentando todos os problemas de qualidade da base e as decisões de tratamento.

## 2. Fonte dos dados (obrigatório)
- **Dataset:** Banco VDE (Violência Letal e demais ocorrências) – Sinesp / Ministério da Justiça e Segurança Pública
- **Link específico do dataset:** https://www.gov.br/mj/pt-br/assuntos/sua-seguranca/seguranca-publica/estatistica/download/dnsp-base-de-dados/bancovde-2026.xlsx/view
- **Data de acesso/download:** <!-- PREENCHER: dd/mm/aaaa (data em que o arquivo foi baixado) -->
- **Arquivo/versão usado:** `BancoVDE 2026.xlsx` (aba `2026`), versão com dados de jan a set/2026, 20.671 KB. A página de origem foi atualizada em 26/11/2026 (21.020 KB) e pode conter meses posteriores, não usados neste trabalho.
- **Volume:** 618.206 registros × 14 variáveis; arquivo original 20,7 MB; 286,9 MB em memória (39,3 MB após ajuste de tipos).
- **Volume efetivamente processado:** 100% da base na importação, diagnóstico e limpeza; recorte temático de 202.644 linhas (CVLI, 32,8%) nas análises estatísticas.

## 3. Organização dos arquivos
| Arquivo | Descrição |
|---|---|
| `AV3_Violencia_Letal_VDE.ipynb` | Notebook (Google Colab) com o pipeline completo |
| `analise_vde.py` | Mesmo pipeline em formato de script |
| `requirements.txt` | Dependências |
| `resultados/tabelas/*.csv` | Tabelas geradas (01 a 13) |
| `resultados/figuras/*.png` | Gráficos gerados (f01 a f08) |
| `dados/` | Gerada na execução (Parquet bruto, tratado e recorte CVLI) |

## 4. Como executar
**Google Colab (recomendado):** abra o notebook → `Ambiente de execução > Executar tudo` → envie `BancoVDE_2026.xlsx` quando solicitado.

**Local:**
```bash
pip install -r requirements.txt
# coloque BancoVDE_2026.xlsx na mesma pasta
python analise_vde.py
```
Ordem de execução (notebook): 0 Configuração → 1 Importação → 2 Diagnóstico → 3 Limpeza → 4 Exploração/normalização → 5 Estatísticas.

## 5. Ambiente
Python 3.10+; pandas, numpy, scipy, matplotlib, pyarrow, openpyxl (ver `requirements.txt`).

## 6. Relação código ↔ resultados
| Saída | Seção do notebook |
|---|---|
| `01_diagnostico_colunas`, `f01` | 2 Diagnóstico |
| `04_registro_tratamento` | 3 Limpeza |
| `03_recorte_tematico` | 3.9 Recorte |
| `05_serie_mensal_cvli`, `f02` | 4.1 |
| `06_cvli_por_uf`, `f03` | 4.2 |
| `07_top15_municipios`, `08_normalizacao_concentracao`, `f04`, `f05` | 4.3–4.4 |
| `09_tendencia_por_uf`, `f06` | 5.4 |
| `10_sexo_por_evento`, `f07` | 5.5 |
| `11_correlacao_spearman`, `f08` | 5.6 |
| `12_intervencao_por_uf` | 5.10 |
| `13_resultados_testes` | 5.1–5.3, 5.5, 5.7–5.8 |
