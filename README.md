# Data Lake - Olympic Medals

## Descrição
Este projeto implementa um Data Lake estruturado para armazenar e processar dados relacionados às medalhas olímpicas ao longo dos anos.

---

## Estrutura do Data Lake

O Data Lake está organizado em três camadas principais:

### Raw
Contém os dados originais, exatamente como foram obtidos da fonte, sem qualquer modificação.

**Exemplos:**
- 1896_2022_medal_tally.csv
- 2024_medals_per_country.csv

---

### Processed
Contém dados tratados, limpos e transformados a partir da camada raw.

**Inclui:**
- Padronização de colunas
- Agrupamentos
- Consolidação de dados

---

### Analytics
Contém dados prontos para análise e consumo final.

**Inclui:**
- Rankings de medalhas
- Dados ordenados
- Informações agregadas

---

## Pipeline de Dados

O pipeline executa as seguintes etapas:

1. Leitura dos arquivos CSV da camada raw
2. Conversão para formato Parquet (otimizado)
3. Geração automática de metadados
4. Processamento e transformação dos dados
5. Geração de datasets analíticos

---

## Tecnologias Utilizadas

- Python
- Pandas
- Parquet (PyArrow/FastParquet)
- JSON para metadados

---

## Metadados

Cada dataset possui um arquivo JSON associado contendo:

- Nome do dataset
- Fonte
- Descrição
- Estrutura das colunas
- Quantidade de registros
- Data de coleta
- Preparação de dados para análise

---
