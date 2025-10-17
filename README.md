# ETL – Teste Técnico (Pentaho PDI)

## Requisitos
- Pentaho Data Integration 9.x
- Java 11 (LTS) recomendado

## Como executar
1. Abra `job_principal.kjb` no Spoon.
2. O parâmetro `BASE_DIR` já aponta para a pasta do `.kjb`. Não precisa configurar.
3. Clique em Run (▶). Os CSVs são gerados em `${BASE_DIR}`.

## Dataset
- `dataset_teste_de.csv` (separador `;`, encoding Windows-1252)

## Transformações
### Dimensões (Questão 8)
- `transformacao_dim_calendario.ktr` → `DIM_CALENDARIO.csv` (DATA, MES, ANO)
- `transformacao_dim_pdv.ktr` → `DIM_PDV.csv` (ID_PONTO_VENDA, NOME_PONTO_VENDA, PERFIL_PONTO_VENDA)
- `transformacao_dim_linha_produto.ktr` → `DIM_LINHA_PRODUTO.csv` (ID_LINHA_PRODUTO, NOME_LINHA_PRODUTO, MARCA_LINHA_PRODUTO)

### Fatos (Questões 9 e 10 – período 09/2020)
- `ft_disponibilidade.ktr` → `FT_DISPONIBILIDADE.csv`
  - Filtro: TIPO_COLETA='DISPONIBILIDADE', VALOR='SIM', MES=9, ANO=2020
  - Agrupa por: PDV + Linha + Mês + Ano
  - Métrica: contagem de linhas → `QTD_PRESENCA`
- `ft_disponibilidade_agregada.ktr` → `FT_DISPONIBILIDADE_AGREGADA.csv`
  - Agrupa por: PDV + Mês + Ano
  - Métrica: contagem (a partir de linhas únicas por PDV+Linha) → `QTD_PRESENCA`
- `ft_ponto_extra.ktr` → `FT_PONTO_EXTRA.csv`
  - Filtro: TIPO_COLETA='PONTO EXTRA', MES=9, ANO=2020
  - Conversão: VALOR → Integer
  - Agrupa por: PDV + Linha + Mês + Ano
  - Métrica: soma(VALOR) → `QTD_PONTO_EXTRA`
- `ft_ponto_extra_agregada.ktr` → `FT_PONTO_EXTRA_AGREGADA.csv`
  - Agrupa por: PDV + Mês + Ano
  - Métrica: soma(VALOR) → `QTD_PONTO_EXTRA`
