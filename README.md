a/Downloads\Nova pasta (2)\Projeto_Gabriel_Kaue\README.md → b/Downloads\Nova pasta (2)\Projeto_Gabriel_Kaue\README.md
@@ -0,0 +1,223 @@
+# 🗳️ Análise de Sentimentos - Eleições 2022 (Lula vs Bolsonaro)
+
+Projeto acadêmico de **Web Scraping + Análise de Sentimentos** em comentários do YouTube sobre a eleição presidencial brasileira de 2022 (Lula vs Bolsonaro).
+
+---
+
+## 📊 Resultados Principais
+
+| Candidato | Comentários | Positivo | Neutro | Negativo |
+|-----------|-------------|----------|--------|----------|
+| **Lula** | 615 (67,5%) | 47,3% | **25,9%** | 26,8% |
+| **Bolsonaro** | 296 (32,5%) | **50,7%** | 15,9% | **33,4%** |
+
+**Conclusão**: Bolsonaro tem mais comentários positivos **E** mais negativos → comentários mais polarizados. Lula tem mais neutros. Diferença estatisticamente significativa (qui-quadrado: χ²=12,28, p=0,0022), mas moderada.
+
+---
+
+## 📁 Estrutura do Repositório
+
+```
+.
+├── projeto_sentimentos_eleicoes.ipynb    # Notebook principal (código completo)
+├── relatorio_tecnico.pdf                 # Relatório técnico completo (PDF)
+├── base_final_sentimentos.csv            # Dados finais com sentimentos classificados
+├── base_limpa.csv                        # Dados após limpeza (intermediário)
+├── comentarios_brutos.csv                # Dados brutos da API (NÃO versionado - ver .gitignore)
+├── requirements.txt                      # Dependências Python
+├── .gitignore                            # Arquivos ignorados pelo Git
+└── README.md                             # Este arquivo
+```
+
+---
+
+## 🛠️ Tecnologias Utilizadas
+
+| Categoria | Ferramentas |
+|-----------|-------------|
+| **Linguagem** | Python 3.10+ |
+| **Coleta** | `requests` + YouTube Data API v3 (oficial, autorizada) |
+| **Dados** | `pandas`, `numpy` |
+| **Limpeza** | `re` (regex), `NLTK` (stopwords PT-BR) |
+| **NLP/ML** | `transformers` + `torch` + `cardiffnlp/twitter-xlm-roberta-base-sentiment` |
+| **Visualização** | `matplotlib`, `seaborn` |
+| **Estatística** | `scipy` (qui-quadrado) |
+| **Ambiente** | Jupyter Notebook |
+
+---
+
+## 🚀 Como Executar
+
+### 1. Clone o repositório
+```bash
+git clone https://github.com/SEU_USUARIO/analise-sentimentos-eleicoes-2022.git
+cd analise-sentimentos-eleicoes-2022
+```
+
+### 2. Crie ambiente virtual e instale dependências
+```bash
+python -m venv venv
+source venv/bin/activate  # Linux/Mac
+# ou .\venv\Scripts\activate  # Windows
+
+pip install -r requirements.txt
+```
+
+### 3. Configure a API Key do YouTube
+Crie um arquivo `.env` na raiz (não versionado):
+```env
+YOUTUBE_API_KEY=sua_chave_aqui
+```
+
+No notebook, a chave é carregada via:
+```python
+import os
+from dotenv import load_dotenv
+load_dotenv()
+API_KEY = os.getenv("YOUTUBE_API_KEY")
+```
… omitted 145 diff line(s) across 1 additional file(s)/section(s)
