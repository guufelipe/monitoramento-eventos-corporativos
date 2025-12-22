# Monitoramento e análise de eventos corporativos

Projeto para ingestão, tratamento e análise de logs operacionais. A proposta é transformar dados brutos e heterogêneos (CSV, JSON, TXT) em informação útil para diagnóstico de performance e apoio à decisão.

---

## Visão geral e arquitetura

O objetivo é consolidar múltiplas fontes de dados em uma visão unificada da operação. O fluxo segue **ETL (Extract, Transform, Load)**, depois **EDA (Exploratory Data Analysis)** e, quando aplicável, **modelagem preditiva**.

---

## Estrutura do repositório

Estrutura atual deste repositório:

📁 projeto/
├── 📁 .venv/
│   └── (ambiente virtual Python)
│
├── 📁 data/
│   ├── 2024logs.json
│   ├── logs_24.txt
│   ├── logs_classificacoes.db
│   ├── logs_descricoes.db
│   ├── logs_eventos_base.db
│   ├── logs_origens.db
│   ├── logs_processados_2024.csv
│   └── logs2024.csv
│
├── 📁 graphs/
│   ├── 01_volumetria_por_categoria.png
│   ├── 02_heatmap_hora_dia.png
│   ├── 03_heatmap_unidade_a.png
│   ├── 04_heatmap_unidade_b.png
│   ├── 05_evolucao_temporal_volume.png
│   ├── 06_investigacao_apagao.png
│   ├── 07_performance_tempo_processamento.png
│   └── 08_gargalos_por_unidade.png
│
├── 📁 notebooks/
│   └── analise_logs.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt

---

## Pipeline de dados

1. Ingestão e carga
	Leitores lidam com diferenças de formatação e origem. Consolido CSV e JSON em DataFrames, faço parsing de registros em texto e integro informações proveniente de bancos quando necessário.

2. Tratamento e limpeza
	Padronizo nomes de colunas e tipos, trato valores ausentes e crio atributos úteis (por exemplo, desdobramentos de data/hora e medidas de tempo de processamento).

3. Análise exploratória (EDA)
	Investigo volumetria por unidade, distribuição temporal e tempos de resposta, destacando variações relevantes e outliers.

4. Modelagem (opcional)
	Quando aplicável, uso algoritmos de aprendizado de máquina para tarefas como detecção de anomalias ou previsão de demanda, treinados sobre os dados processados.

---

## Tecnologias utilizadas

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-Learn (para modelo isolation-forest) 
- Jupyter Notebook

---

## Como executar

Este projeto foi otimizado para ser executado diretamente na nuvem via **Google Colab**. Isso garante que todas as dependências e o ambiente de execução estejam corretos, sem necessidade de instalações locais.

### ☁️ Execução Rápida (Google Colab)

Você pode visualizar e executar o notebook interativo clicando no botão abaixo:

[![Abra no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1X_DgVNSpyInp6udPc25NyNQdYNg2bwh3?usp=sharing)

> **Link direto:** [Acessar Notebook no Google Colab](https://colab.research.google.com/drive/1X_DgVNSpyInp6udPc25NyNQdYNg2bwh3?usp=sharing)

**Instruções:**
1. Clique no link acima para abrir o notebook.
2. Certifique-se de estar logado em uma conta Google.
3. No menu superior, clique em **Ambiente de execução** > **Executar tudo** (ou *Runtime* > *Run all*).
4. O script processará os dados e salvará o arquivo final (`logs_processados_2024.csv`) na estrutura de arquivos do Colab.

---

## Principais insights e conclusões

Observações relevantes durante a análise:

- Disparidade de performance: a Unidade B apresenta latências superiores à Unidade A em horários de pico, indicando possível necessidade de reforço de infraestrutura.
- Padrões de erro: concentração em janelas específicas, possivelmente correlacionadas a rotinas de backup ou processamento em lote.
- Eficácia do modelo: quando utilizado, o modelo demonstra boa capacidade de generalização e antecipa picos de demanda com precisão satisfatória.

Este trabalho mostra como dados operacionais, quando tratados de forma consistente, sustentam decisões mais informadas sobre desempenho e capacidade.

---

## Autor

Desenvolvido por Gustavo Felipe A. Silva. Links: [Linkedin](https://www.linkedin.com/in/gustavofelipe-) | [GitHub](https://github.com/guufelipe)
