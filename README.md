# Olympic Games Data Lake

## Visão Geral

Este Data Lake consolida e organiza dados históricos e contemporâneos dos Jogos Olímpicos, desde 1986 até Paris 2024. O projeto segue a arquitetura **Medallion** com três camadas principais: **Raw**, **Bronze** e **Gold**.

**Objetivo:** Centralizar dados olímpicos, garantir qualidade, integridade e fornecer análises consolidadas para stakeholders.

---

## 📊 Estrutura do Data Lake

```
olympics-datalake/
├── README.md                          # Este arquivo
├── metadata_schema.json               # Schema padrão de metadados
│
├── raw/                               # Camada Raw (dados brutos)
│   ├── olympics_historico.csv         # Eventos de atletas (1960-2020)
│   ├── olympics_paris2024.csv         # Quadro de medalhas Paris 2024
│   ├── noc_regions.csv                # Mapeamento de códigos NOC
│   ├── olympics_historico_metadata.json
│   ├── olympics_paris2024_metadata.json
│   └── noc_regions_metadata.json
│
├── bronze/                            # Camada Bronze (dados processados + Parquet)
│   ├── medalhas_1986_2024.parquet     # Dados de medalhas limpos e convertidos
│   ├── atletas_enriquecido.parquet    # Atletas com JOIN de país/região
│   ├── modalidades_1986_2024.parquet  # Contagem de eventos por modalidade
│   ├── medalhas_1986_2024_metadata.json
│   ├── atletas_enriquecido_metadata.json
│   └── modalidades_1986_2024_metadata.json
│
├── gold/                              # Camada Gold (análises e insights)
│   ├── analise_medalhas/
│   │   ├── quadro_medalhas_consolidado.csv      # Dataset consolidado
│   │   ├── top15_medalhas_por_tipo.png          # Visualização de barras
│   │   ├── scatter_ouro_vs_total.png            # Scatter plot
│   │   ├── distribuicao_medalhas_pie.png        # Gráfico de pizza
│   │   ├── relatorio_medalhas.txt               # Relatório textual
│   │   ├── metadata.json
│   │   └── notebook.ipynb
│   ├── analise_modalidades/
│   └── analise_genero/
│
└── notebooks/                         # Código Jupyter executável
    ├── 01_etl_raw_to_bronze.ipynb     # ETL: Raw → Bronze
    └── 02_analise_medalhas_gold.ipynb # Análises Gold
```

---

## 🗂️ Camadas e Responsabilidades

### **Camada Raw**
- **Propósito:** Armazenar dados brutos e originais sem processamento
- **Formato:** CSV, JSON
- **Conteúdo:**
  - `olympics_historico.csv` - 35 registros de atletas medalhistas de 1960 a 2020
  - `olympics_paris2024.csv` - Quadro de medalhas oficial de Paris 2024 (18 países)
  - `noc_regions.csv` - Tabela de lookup com 27 códigos NOC
- **Característica:** Cada arquivo possui um `_metadata.json` documentando estrutura, tipos e observações
- **Limpeza:** Nenhuma (dados originais)

### **Camada Bronze**
- **Propósito:** Dados processados, validados e em formato otimizado (Parquet)
- **Formato:** Parquet (compressão Snappy) + JSON de metadados
- **Processamento realizado:**
  - Conversão CSV → Parquet
  - Limpeza de tipos de dados
  - Remoção de duplicatas
  - **JOINs integrativos:**
    - `olympics_historico.csv` + `noc_regions.csv` = `atletas_enriquecido.parquet`
  - Agregações preliminares (modalidades por ano/temporada)
- **Qualidade:** Dados validados, sem nulos indesejados, tipos corretos

### **Camada Gold**
- **Propósito:** Análises finais, visualizações e insights para negócio
- **Conteúdo:**
  - Quadro de medalhas consolidado (1986-2024 + Paris 2024)
  - Visualizações: gráficos de barras, scatter plots, distribuições
  - Relatórios em texto e JSON
  - Metadados de análise com estatísticas
- **Usuários:** Analistas, executivos, dashboards

---

## 📋 Datasets Principais

### Raw Layer

| Dataset | Linhas | Colunas | Descrição |
|---------|--------|---------|-----------|
| `olympics_historico.csv` | 35 | 11 | Eventos de atletas com medalhas (1960-2020) |
| `olympics_paris2024.csv` | 18 | 6 | Quadro de medalhas Paris 2024 |
| `noc_regions.csv` | 27 | 3 | Mapeamento de códigos NOC para países |

### Bronze Layer

| Dataset | Linhas | Colunas | Origem | Tipo |
|---------|--------|---------|--------|------|
| `medalhas_1986_2024.parquet` | 35 | 11 | olympics_historico.csv | Parquet |
| `atletas_enriquecido.parquet` | 35 | 13 | olympics_historico + noc_regions | Parquet |
| `modalidades_1986_2024.parquet` | ~50 | 4 | olympics_historico (agregado) | Parquet |

### Gold Layer

| Dataset | Tipo | Descrição |
|---------|------|-----------|
| `quadro_medalhas_consolidado.csv` | CSV | Rankings consolidados com totalizações |
| `top15_medalhas_por_tipo.png` | Imagem | Visualização top 15 países |
| `scatter_ouro_vs_total.png` | Imagem | Correlação de medalhas |
| `distribuicao_medalhas_pie.png` | Imagem | Distribuição por tipo (ouro/prata/bronze) |
| `relatorio_medalhas.txt` | Texto | Análise escrita com estatísticas |

---

## 🔄 Fluxo de Dados (Data Lineage)

```
┌─────────────────────────────────────────────────────────────────┐
│                         RAW LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│  olympics_historico.csv    olympics_paris2024.csv  noc_regions  │
│         (35 linhas)              (18 linhas)        .csv        │
└──────────┬───────────────────────┬─────────────────┬────────────┘
           │                       │                 │
           │ [ETL: Limpeza,       │ [Agrupação]    │ [Dimensão]
           │  Conversão]          │                 │
           ▼                       ▼                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                        BRONZE LAYER                             │
├─────────────────────────────────────────────────────────────────┤
│  medalhas_1986_2024     atletas_enriquecido  modalidades_      │
│      .parquet               .parquet         1986_2024.parquet  │
│   (Parquet, Snappy)     (Parquet + JOIN)     (Agregado)        │
└──────────────────────┬──────────────────────┬────────────────────┘
                       │                      │
                       │ [Consolidação      │ [Análise]
                       │  + Paris 2024]     │
                       ▼                      ▼
         ┌───────────────────────────────────────────┐
         │         GOLD LAYER - Análises            │
         ├───────────────────────────────────────────┤
         │  Quadro de Medalhas Consolidado          │
         │  + Visualizações (3 gráficos)            │
         │  + Relatório textual + metadados         │
         └───────────────────────────────────────────┘
```

---

## 📄 Metadados

Todos os datasets possuem arquivo `_metadata.json` acompanhante documentando:

### Campos Padrão de Metadados

```json
{
  "dataset_name": "identificador_único",
  "description": "descrição completa",
  "source": "origem dos dados",
  "collection_date": "YYYY-MM-DD",
  "file_format": "CSV|Parquet|JSON",
  "total_records": 100,
  "fields": {
    "nome_campo": {
      "type": "string|integer|float|date",
      "description": "...",
      "nullable": true|false
    }
  },
  "observations": ["nota 1", "nota 2"],
  "lineage": {
    "sources": ["dataset1", "dataset2"],
    "transformations": ["join", "clean"]
  }
}
```

### Referência de Schema Técnico

Veja `metadata_schema.json` para especificação completa do JSON Schema utilizado, incluindo:
- Tipos de dados permitidos
- Campos obrigatórios
- Validações
- Exemplos

---

## 🚀 Como Usar

### 1. Explorar Dados Raw
```python
import pandas as pd

# Ler dados brutos
df = pd.read_csv('raw/olympics_historico.csv')
print(df.head())

# Verificar metadados
with open('raw/olympics_historico_metadata.json') as f:
    metadata = json.load(f)
print(metadata['description'])
```

### 2. Processar para Bronze (Parquet)
Executar o notebook `notebooks/01_etl_raw_to_bronze.ipynb`:
- Converte CSV para Parquet
- Realiza limpeza inicial
- Integra datasets (JOINs)
- Gera metadados automaticamente

### 3. Gerar Análises Gold
Executar o notebook `notebooks/02_analise_medalhas_gold.ipynb`:
- Consolida dados
- Gera visualizações
- Cria relatórios
- Salva em `gold/analise_medalhas/`

---

## 📊 Principais Métricas

Com base nos dados disponíveis (1986-2024 + Paris 2024):

| Métrica | Valor |
|---------|-------|
| **Total de Medalhas** | ~1,000+ |
| **Países/Regiões** | 27 |
| **Atletas Únicos** | 35+ (sample) |
| **Períodos (anos)** | 1960-2024 |
| **Picos de Medalhas** | Estados Unidos, China, Rússia |

---

## 🔐 Governança de Dados

### Qualidade
- ✅ Validação de tipos de dados
- ✅ Verificação de duplicatas
- ✅ Documentação de campos nulos
- ✅ Auditoria de transformações

### Versionamento
- Metadados rastreiam data de coleta e processamento
- Timestamps em cada transformação
- Lineage documentado para cada dataset

### Acesso
- Raw: Apenas para leitura (no-overwrite)
- Bronze: Processamento controlado via notebooks
- Gold: Consumo por dashboards/relatórios

---

## 🔄 Processo de Atualização

1. **Novos dados chegam** → Pasta `raw/` + arquivo `_metadata.json`
2. **ETL automático** → Notebook `01_etl_raw_to_bronze.ipynb`
3. **Validação** → Verificação de integridade e tipos
4. **Bronze atualizado** → Parquets versionados
5. **Análises geradas** → Notebook `02_analise_medalhas_gold.ipynb`
6. **Gold publicado** → Visualizações e relatórios prontos

---

## 📚 Documentação Adicional

- **metadata_schema.json** - Especificação técnica completa do schema
- **Notebooks comentados** - ETL e análises passo a passo
- **Metadados em cada camada** - Documentação específica por dataset

---

## 👥 Equipe e Contato

| Função | Responsável |
|--------|-------------|
| Data Engineering | Data Engineering Team |
| Data Analytics | Data Analytics Team |
| Governança | Data Governance Team |

---

## 📝 Histórico de Atualizações

| Data | Mudança | Versão |
|------|---------|--------|
| 2024-03-15 | Criação inicial + Raw | 1.0 |
| 2024-03-15 | ETL Bronze + Metadados | 1.1 |
| 2024-03-15 | Análises Gold + Visualizações | 1.2 |

---

## 📌 Próximos Passos

- [ ] Integração com Paris 2024 automática (após eventos)
- [ ] Dashboard de visualizações em tempo real
- [ ] Análise de modalidades por país e gênero
- [ ] Previsões de medalhas futuras (ML)
- [ ] Integração com sistema de BI corporativo

---

**Última atualização:** 2024-03-15 | **Versão:** 1.2 | **Licença:** Internal Use Only
