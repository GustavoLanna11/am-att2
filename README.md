# 🩺 Classificação de Câncer de Mama com KNN

Este projeto aplica o algoritmo de Aprendizado de Máquina **K-Nearest Neighbors (KNN)** para identificar se um tumor de mama é **Maligno** ou **Benigno**, utilizando o dataset clássico *Breast Cancer Wisconsin*.

## 📋 Requisitos da Atividade
O projeto foi estruturado para cumprir os seguintes critérios:
- Exploração de dados (Shape, Features e Classes).
- Visualização da distribuição das variáveis.
- Pré-processamento com escalonamento de atributos.
- Otimização do hiperparametro $K$ (testando valores de 1 a 20).
- Relatório de métricas finais (Precision, Recall, F1-Score).

---

## 🛠️ Tecnologias e Ferramentas
*   **Gerenciador de Pacotes:** [uv](https://astral.sh/uv) (extremamente rápido e eficiente).
*   **Linguagem:** Python 3.12+
*   **Bibliotecas:** `scikit-learn`, `pandas`, `numpy`, `matplotlib`, `seaborn`.

---

## 🚀 Como Executar o Projeto

1.  **Clone o repositório:**
```bash
    git clone [https://github.com/seu-usuario/nome-do-repositorio.git](https://github.com/seu-usuario/nome-do-repositorio.git)
    cd nome-do-repositorio
```

2.  **Sincronize o ambiente com o `uv`:**
O `uv` lerá o arquivo `pyproject.toml` e criará o ambiente virtual automaticamente com as versões corretas.
```bash
    uv sync
```

3.  **Abra o Notebook:**
Você pode abrir o arquivo `atividade_knn.ipynb` diretamente no **VS Code** (selecionando o kernel `.venv`) ou via navegador:
```bash
    uv run jupyter notebook
```

---

## 📊 Principais Insights
- **StandardScaler:** Indispensável neste dataset, pois features como `area` e `smoothness` possuem ordens de grandeza drasticamente diferentes.
- **Melhor K:** Através da curva de acurácia, identificamos que o valor de **K=11** oferece o melhor equilíbrio entre viés e variância, evitando empates na classificação.

---

Gustavo Lanna - 2026
