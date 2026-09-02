# Deep Learning — 02 · Funções de Ativação (Colab)

> Fonte: Google Colab — notebook **n1.ipynb** (título: "Funções de Ativação"), atividade prática da disciplina Deep Learning; executado com **NumPy 2.1.3** (código exige NumPy ≥ 1.25.2).
> Escopo: implementação em Python (com NumPy) e avaliação numérica de **6 funções de ativação** — Step, Sigmoid, Tangente Hiperbólica (tanh), ReLU, Softmax e Linear — com exemplos de aplicação e a finalidade de cada uma.

---

## Visão geral

O notebook **não treina nenhuma rede neural e não gera gráficos**: ele define cada função de ativação em Python e a **avalia numericamente** com valores de exemplo (chamadas diretas + execução no Colab). As propriedades de cada curva são explicadas nos comentários do código.

| # | Função | Faixa de saída | Uso (comentário do notebook) |
|---|--------|----------------|------------------------------|
| 1 | **Step** | {0, 1} | Problemas linearmente separáveis; "muito simples para deep learning" |
| 2 | **Sigmoid** | (0, 1) | Classificação com **duas classes** (retorna probabilidade) |
| 3 | **Tanh** (tangente hiperbólica) | (−1, 1) | Alguns problemas de **visão computacional** |
| 4 | **ReLU** | [0, +∞) | **Camadas ocultas** das redes neurais |
| 5 | **Softmax** | (0, 1), soma = 1 | Classificação com **mais de duas classes** (probabilidade por classe) |
| 6 | **Linear** | (−∞, +∞) | Problemas de **regressão** |

---

## 1. Step function

```python
def step_function(soma):
    if soma >= 1:
        return 1
    return 0
```

**Fórmula (função degrau):**

$$f(soma) = \begin{cases} 1, & \text{se } soma \geq 1 \\ 0, & \text{caso contrário} \end{cases}$$

**Propósito** (comentário do notebook): retorna zero ou um; é usada em problemas linearmente separáveis e bem simples — "que não é o caso dos problemas de deep learning, que são mais complexos".

**Exemplos executados no notebook:**

| Chamada | Saída | Conferência |
|---------|-------|-------------|
| `step_function(0.3)` | 0 | 0.3 < 1 → 0 ✅ |
| `step_function(10)` | 1 | 10 ≥ 1 → 1 ✅ |
| `step_function(0.5)` | 0 | 0.5 < 1 → 0 ✅ |

---

## 2. Sigmoid

```python
def sigmoid_function(soma):
    return 1 / (1 + np.exp(-soma))
```

**Fórmula:**

$$f(x) = \frac{1}{1 + e^{-x}}$$

**Propósito** (comentário do notebook): utilizada para problemas de classificação com **somente duas classes**; retorna uma **probabilidade entre 0 e 1**.

**Exemplos executados no notebook:**

| Chamada | Saída | Conferência |
|---------|-------|-------------|
| `sigmoid_function(2)` | 0.8807970779778823 | 1/(1+e⁻²) = 1/1.13534 = 0.88080 ✅ |
| `sigmoid_function(30)` | 0.9999999999999065 | e⁻³⁰ ≈ 9.36×10⁻¹⁴ → 1/(1+9.36×10⁻¹⁴) ≈ 0.9999999999999064 ✅ |
| `sigmoid_function(1)` | 0.7310585786300049 | 1/(1+e⁻¹) = 1/1.36788 = 0.73106 ✅ |

Note o **efeito de saturação**: entradas muito grandes (30) empurram a saída para muito perto de 1, sem nunca atingir exatamente 1.

---

## 3. Tangente Hiperbólica (tanh)

```python
def tahn_function(soma):
    return (np.exp(soma) - np.exp(-soma)) / (np.exp(soma) + np.exp(-soma))
```

(O nome da função no código é `tahn_function` — grafia do próprio notebook.)

**Fórmula:**

$$f(x) = \frac{e^{x} - e^{-x}}{e^{x} + e^{-x}} = \tanh(x)$$

**Propósito** (comentário do notebook): retorna valores **entre −1 e 1** e é utilizada em alguns problemas de **visão computacional**.

**Exemplos executados no notebook:**

| Chamada | Saída | Conferência |
|---------|-------|-------------|
| `tahn_function(-18)` | −0.9999999999999996 | tanh(−18) ≈ −1 (saturação em −1) ✅ |
| `tahn_function(18)` | 0.9999999999999996 | tanh(18) ≈ 1 (saturação em +1) ✅ |
| `tahn_function(0.9)` | 0.7162978701990244 | tanh(0.9) = 0.71630 ✅ |

Diferente da sigmoid, a tanh **também retorna valores negativos** (faixa simétrica em torno de 0).

---

## 4. ReLU (Rectified Linear Unit)

```python
def relu_function(soma):
    if soma >= 0:
        return soma
    return 0
```

**Fórmula:**

$$f(x) = \max(0, x) = \begin{cases} x, & \text{se } x \geq 0 \\ 0, & \text{se } x < 0 \end{cases}$$

**Propósito** (comentário do notebook): retorna valores maiores que zero; se o valor enviado for negativo, ele é **zerado**; é a função utilizada nas **camadas ocultas** das redes neurais.

**Exemplos executados no notebook:**

| Chamada | Saída | Conferência |
|---------|-------|-------------|
| `relu_function(-5)` | 0 | −5 < 0 → 0 ✅ |
| `relu_function(0)` | 0 | 0 ≥ 0 → devolve 0 ✅ |
| `relu_function(100000008797)` | 100000008797 | positivo → devolve o próprio valor ✅ |
| `relu_function(100)` | 100 | positivo → devolve o próprio valor ✅ |

---

## 5. Softmax

```python
def softmax_function(x):
    ex = np.exp(x)
    return ex / ex.sum()
```

**Fórmula** (para a classe $i$ entre $n$ classes):

$$f(x_i) = \frac{e^{x_i}}{\sum_{j=1}^{n} e^{x_j}}$$

**Propósito** (comentário do notebook): retorna uma **probabilidade para cada uma das classes**; é utilizada em problemas de classificação com **mais de duas classes**. As probabilidades somam 1.

**Exemplos executados no notebook:**

| Chamada | Saída | Conferência |
|---------|-------|-------------|
| `softmax_function([7.0, 2.0, 1.3])` | [0.99001676, 0.00667068, 0.00331256] | soma = **1.00000000** ✅ (classe com logit 7 domina: ~99%) |
| `softmax_function([2.0, 2.0, 5.3])` | [0.03434934, 0.03434934, 0.93130132] | soma = **1.00000000** ✅ (logit 5.3 domina: ~93%); classes 2.0 e 2.0 empatadas ✅ |

Verificação do primeiro caso: $e^{7} = 1096.63$, $e^{2} = 7.39$, $e^{1.3} = 3.67$; soma = 1107.69; $1096.63/1107.69 = 0.99002$ ✅ (segue o mesmo raciocínio para as demais classes).

---

## 6. Linear

```python
def linear_function(soma):
    return soma
```

**Fórmula:**

$$f(x) = x$$

**Propósito** (comentário do notebook): retorna o próprio valor que é enviado, **positivo ou negativo**; é utilizada em problemas de **regressão**.

**Exemplos executados no notebook:**

| Chamada | Saída | Conferência |
|---------|-------|-------------|
| `linear_function(-15)` | −15 | devolve −15 ✅ |
| `linear_function(764765)` | 764765 | devolve 764765 ✅ |
| `linear_function(198798)` | 198798 | devolve 198798 ✅ |

---

## Tabela-resumo das fórmulas

| Função | Fórmula | Faixa | Uso típico |
|--------|---------|-------|------------|
| Step | $f(s) = 1$ se $s \geq 1$, senão $0$ | {0, 1} | Problemas linearmente separáveis (perceptron clássico) |
| Sigmoid | $f(x) = \dfrac{1}{1 + e^{-x}}$ | (0, 1) | Classificação binária (probabilidade de 1 classe) |
| Tanh | $f(x) = \dfrac{e^{x} - e^{-x}}{e^{x} + e^{-x}}$ | (−1, 1) | Camadas ocultas, visão computacional |
| ReLU | $f(x) = \max(0, x)$ | [0, ∞) | Camadas ocultas (padrão em DL) |
| Softmax | $f(x_i) = \dfrac{e^{x_i}}{\sum_j e^{x_j}}$ | (0, 1), Σ = 1 | Camada de saída multiclasse |
| Linear | $f(x) = x$ | (−∞, ∞) | Camada de saída de regressão |

---

## Observações

- **Nenhum gráfico no notebook** — as funções são demonstradas por avaliação numérica (tabelas acima), não por plotagem.
- O notebook exige **NumPy ≥ 1.25.2** (linha comentada `#!pip install numpy==1.25.2`); a execução registrada usou **2.1.3**.
- Sequência didática: quanto mais simples a função (step), menos adequada para DL; a progressão mostra funções contínuas (sigmoid/tanh), depois a ReLU (padrão para camadas ocultas) e por fim softmax/linear, que **especializam a camada de saída** conforme o tipo de problema (classificação binária vs multiclasse vs regressão).
- A **step** está diretamente ligada à nota 01 (perceptron: saída 1 se soma ≥ 1); a **sigmoid** será a ativação de saída do modelo de classificação binária da nota 03.

---

## Ligações

- Nota relacionada: [[Deep Learning - 01 - Redes Neurais Artificiais (Slides 11-57)]] (neurônio artificial, funções soma e step, sigmóide e derivada $y(1-y)$).
- Próxima atividade prática: [[Deep Learning - 03 - Classificação Binária - Breast Cancer (Colab)]] (usa sigmoid na saída e ReLU na camada oculta).

---

*Nota: as saídas numericamente exibidas pelo notebook (valores de sigmoid, tanh, softmax, step, ReLU e linear) foram conferidas por cálculo independente e batem com as fórmulas acima.*