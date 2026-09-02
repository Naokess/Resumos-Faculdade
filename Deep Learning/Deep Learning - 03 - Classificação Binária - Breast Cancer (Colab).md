# Deep Learning — 03 · Classificação Binária — Breast Cancer (Colab)

> Fonte: Google Colab — notebooks **n2.ipynb** e **n3.ipynb** (título: "Classificação binária — Brest Cancer simples"), atividade prática da disciplina Deep Learning. Base de dados: **Breast Cancer Wisconsin (Diagnostic)** — UCI Machine Learning Repository ([archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)). Ambiente: pandas **2.2.3**, scikit-learn **1.6.1**, TensorFlow **2.20.0** (célula do notebook com `pip install tensorflow==2.16.1` comentada).
> Escopo: pipeline completo de classificação binária — carregamento e inspeção dos dados, divisão treino/teste, construção de uma rede neural no TensorFlow/Keras, treinamento e avaliação (acurácia e matriz de confusão).

---

## 1. Visão geral

A atividade treina uma **rede neural artificial densa** para classificar amostras de tumor de mama como **benigno (classe 0)** ou **maligno (classe 1)**, a partir de **30 medidas** extraídas de imagens de núcleos celulares (dataset de Wisconsin).

Os dois notebooks dividem a tarefa:

| Notebook | Conteúdo |
|----------|----------|
| **n2.ipynb** | Carregamento das bases (`entradas_breast.csv` → X e `saidas_breast.csv` → y), inspeção das dimensões e divisão treino/teste. |
| **n3.ipynb** | Construção do modelo Keras, compilação, treinamento (150 épocas) e avaliação com acurácia e matriz de confusão. |

---

## 2. Base de dados

**Breast Cancer Wisconsin (Diagnostic)** — 569 amostras, 30 atributos numéricos (medidas de núcleos celulares), 2 classes. As 30 features se agrupam em 10 medidas básicas (média), 10 desvios padrão (erro padrão) e 10 piores valores, para cada um destes descritores: radius, texture, perimeter, area, smoothness, compactness, concavity, concave_points, symmetry e fractal_dimension:

| Grupo | Colunas |
|-------|---------|
| **mean** (10) | radius_mean, texture_mean, perimeter_mean, area_mean, smoothness_mean, compactness_mean, concavity_mean, concave_points_mean, symmetry_mean, fractal_dimension_mean |
| **se** (10) | radius_se, texture_se, perimeter_se, area_se, smoothness_se, compactness_se, concavity_se, concave_points_se, symmetry_se, fractal_dimension_se |
| **worst** (10) | radius_worst, texture_worst, perimeter_worst, area_worst, smoothness_worst, compactness_worst, concavity_worst, concave_points_worst, symmetry_worst, fractal_dimension_worst |

### 2.1 Arquivos CSV locais (exports da atividade)

| Arquivo | Conteúdo | Linhas | Colunas |
|---------|----------|--------|---------|
| `f4.bin` (`entradas_breast.csv`) | Features — as 30 colunas acima, com cabeçalho | 1 cabeçalho + **569** linhas de dados | 30 |
| `f5.bin` (`saidas_breast.csv`) | Labels — coluna única de **0** (benigno) e **1** (maligno) | 570 linhas no arquivo local (357 × "1", 213 × "0") — os notebooks exibem y com **569** linhas (426 + 143), indicando uma linha a mais/artefato no export | 1 |

Exemplo da 1ª amostra no CSV de features: `17.99, 10.38, 122.8, 1001, 0.1184, 0.2776, 0.3001, 0.1471, 0.2419, 0.07871, ...` (radius_mean = 17.99, texture_mean = 10.38, perimeter_mean = 122.8, area_mean = 1001, …).

---

## 3. Pré-processamento (n2.ipynb)

1. **Carregamento** — `X = pd.read_csv('entradas_breast.csv')` e `y = pd.read_csv('saidas_breast.csv')`.
2. **Inspeção** — saídas do notebook: `X.shape = (569, 30)` (569 linhas × 30 colunas) e `y.shape = (569, 1)` (569 linhas × 1 coluna de rótulos 0/1).
3. **Divisão treino/teste** — `train_test_split(X, y, test_size=0.25)`:

| Conjunto | Features | Rótulos | Participação |
|----------|----------|---------|--------------|
| Treinamento | (426, 30) | (426, 1) | 75% |
| Teste | (143, 30) | (143, 1) | 25% |

Verificações:

$$\text{426 treino} + \text{143 teste} = 569 \text{ amostras} \quad \checkmark \qquad 426/569 \approx 0.7487 \approx 75\% \quad \checkmark$$

> ⚠️ Nota: o `train_test_split` é chamado **sem `random_state`**, portanto a partição varia a cada execução — isso explica as diferenças entre saídas de execuções diferentes registradas no notebook (ver seção 8).

---

## 4. Construção do modelo (n3.ipynb)

Arquitetura: **MLP de uma camada oculta** (Sequential), com 2 camadas densas:

```
InputLayer(shape=(30,))  →  Dense(16, ativação='relu', kernel_initializer='random_uniform')  →  Dense(1, ativação='sigmoid')
```

| Camada | Neurônios | Ativação | Inicializador | Parâmetros calculados |
|--------|-----------|----------|---------------|------------------------|
| Entrada (InputLayer) | 30 (features) | — | — | 0 |
| Oculta `dense_2` | 16 | ReLU | random_uniform | 30×16 + 16 = **496** |
| Saída `dense_3` | 1 | Sigmoid | — | 16×1 + 1 = **17** |

**Total de parâmetros: 513** (2.00 KB) — 513 treináveis, 0 não treináveis (conforme `model.summary()`).

O número de neurônios da camada oculta (16) seguiu a heurística de média entre entrada e saída:

$$\frac{30 + 1}{2} = 15{,}5 \rightarrow 16 \text{ neurônios} \quad \checkmark$$

Verificação dos parâmetros:

$$30 \times 16 = 480 \text{ pesos} \qquad 496 - 480 = 16 \text{ biases (oculta)} \qquad 496 + 17 = 513 \text{ total} \quad \checkmark$$

---

## 5. Compilação

```python
model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['binary_accuracy'])
```

| Parâmetro | Valor |
|-----------|-------|
| Otimizador | **Adam** (learning rate padrão 0.001; célula comentada no notebook propõe `learning_rate=0.001, clipvalue=0.5`) |
| Loss | **binary_crossentropy** (classificação binária) |
| Métrica | **binary_accuracy** |

---

## 6. Treinamento

```python
model.fit(X_treinamento, y_treinamento, batch_size=10, epochs=150)
```

| Hiperparâmetro | Valor |
|----------------|-------|
| Épocas | **150** |
| Batch size | **10** |
| Steps por época | **43** (426/10 = 42,6 → 43 batches: 42 × 10 + 1 × 6 amostras)  ✅ |

Trecho da execução registrada no notebook:

| Época | Loss (treino) | binary_accuracy (treino) |
|-------|---------------|--------------------------|
| 1 | 0.0579 | 0.9789 |
| 150 (final) | **0.0378** | **0.9859** |

---

## 7. Previsão e avaliação

Previsão com limiar: `previsoes = rede_neural.predict(X_teste)` e classe = `previsoes > 0.5` (probabilidade acima de 50% → classe 1/maligno). `previsoes` é um **array NumPy booleano** de **143 linhas × 1 coluna** (variáveis conforme o notebook: modelo `rede_neural`, previsões `previsoes`; `y_teste` é um DataFrame 143 × 1).

### 7.1 Acurácia

```python
accuracy_score(y_teste, previsoes)
```

$$\text{Acurácia} = 0.916083916083916 \approx 91{,}61\%$$

### 7.2 Matriz de confusão (execução atual registrada)

```python
confusion_matrix(y_teste, previsoes)   →   [[54, 4], [8, 77]]
```

Legenda do próprio notebook: **linha = classe real, coluna = classe prevista**; 1ª linha/coluna = classe 0 (benigno), 2ª linha/coluna = classe 1 (maligno).

| | Previsto Benigno (0) | Previsto Maligno (1) |
|---|---|---|
| **Real Benigno (0)** | 54 ✅ | 4 |
| **Real Maligno (1)** | 8 | 77 ✅ |

Verificação com a acurácia:

$$54 + 77 = 131 \text{ acertos} \qquad 4 + 8 = 12 \text{ erros} \qquad \frac{131}{143} = 0.916083916083916 \quad \checkmark$$

### 7.3 Métricas derivadas da matriz de confusão (não impressas no notebook)

| Métrica | Fórmula | Valor |
|---------|---------|-------|
| Precisão (classe 1) | TP/(TP+FP) = 77/(77+4) | 77/81 ≈ **0.9506** |
| Recall / Sensibilidade (classe 1) | TP/(TP+FN) = 77/(77+8) | 77/85 ≈ **0.9059** |
| F1-score | 2·P·R/(P+R) | ≈ **0.9277** |

### 7.4 Avaliação final com `model.evaluate()`

```python
loss, binary_accuracy = model.evaluate(X_teste, y_teste)
```

- **Loss (teste): 0.4296489357948303**
- **Binary accuracy (teste): 0.9160839319229126** ≈ 91,61% ✅

---

## 8. Sobre execuções anteriores do notebook

O notebook traz saídas armazenadas de uma **execução anterior** (partição aleatória diferente, sem `random_state`): na célula que soma a diagonal da matriz de confusão consta `30 + 96 = 126 acertos` e `14 + 3 = 17 erros`, com

$$\frac{126}{143} = 0.8811188811188811 \approx 88{,}11\% \qquad \frac{17}{143} = 0.11888111888111888 \approx 11{,}89\%$$

Esses valores correspondem a uma matriz de confusão anterior `[[30, 14], [3, 96]]`, diferente da execução final `[[54, 4], [8, 77]]` (131/143 = 91,61%). A conclusão pedagógica é que **a partição aleatória influencia ligeiramente a métrica final** — variando cerca de 88% a 92% de acurácia.

---

## 9. Conclusões

- Uma rede pequena (1 camada oculta com 16 neurônios, ReLU; saída sigmoide) já classifica o câncer de mama com **acurácia de ≈ 91,6%** no teste (131/143).
- **Overfitting evidente**: acurácia de treino final foi **98,59%** (loss 0.0378) vs. **91,61%** no teste (loss 0.4296) — a loss de teste (~0.43) é ~11× maior que a de treino. Com 150 épocas e nenhuma regularização/normalização, o modelo decora parcialmente o treino.
- Análise por classe (matriz de confusão): o modelo erra **4 benignos como malignos (falsos positivos)** e **8 malignos como benignos (falsos negativos)** — estes últimos são os erros mais custosos num diagnóstico.
- Sugestões naturais de melhoria: padronização/normalização das features, regularização (dropout), menos épocas com *early stopping*, tuning de batch size/otimizador.

---

## 10. Tabela-resumo de hiperparâmetros

| Etapa | Parâmetro | Valor (exato) |
|-------|-----------|---------------|
| Dados | Amostras / features | 569 × 30 |
| Split | test_size | 0.25 (426 treino / 143 teste) |
| Arquitetura | Camadas | Input(30) → Dense(16, ReLU) → Dense(1, sigmoid) |
| Pesos | Total / Treináveis | 513 / 513 (2.00 KB) |
| Compilação | Otimizador / Loss / Métrica | adam / binary_crossentropy / binary_accuracy |
| Treino | Épocas / batch_size / steps por época | 150 / 10 / 43 |
| Treino (época 150) | loss / acc | 0.0378 / 0.9859 |
| Teste | accuracy_score | 0.916083916083916 (131/143) |
| Teste | Matriz de confusão | [[54, 4], [8, 77]] |
| Teste | evaluate (loss / acc) | 0.4296489357948303 / 0.9160839319229126 |

---

## Ligações

- [[Deep Learning - 01 - Redes Neurais Artificiais (Slides 11-57)]]
- [[Deep Learning - 02 - Funções de Ativação (Colab)]]
- UCI — Breast Cancer Wisconsin (Diagnostic): https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

*Nota: valores extraídos diretamente das saídas executadas dos notebooks n2.ipynb e n3.ipynb (Google Colab); a fórmula Sigmoid usada na camada de saída e a ReLU na camada oculta estão detalhadas na nota 02.*