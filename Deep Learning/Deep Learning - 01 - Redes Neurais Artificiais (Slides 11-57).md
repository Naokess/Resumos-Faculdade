# Deep Learning — 01 · Redes Neurais Artificiais (Slides 11–57)

> Fonte: `Deep Learning 11-57 .pdf` (47 páginas, 3,7 MB) — material do curso "Deep Learning A Z" de Sergio Henrique Andrade
> Escopo: slides 11–57 do deck original — Aplicações de DL, Neurônio Biológico/Artificial, Perceptron, MLP, Sigmoide, XOR, Gradiente, Delta e Backpropagation

---

## Visão geral do deck

| Bloco | Assunto | Slides |
| ----- | ------- | ------ |
| A | Aplicações práticas de Deep Learning (13 exemplos com fonte) | 1–13 |
| B | "Por que só agora?" — dados, GPU, algoritmos + gráfico das redes neurais | 14 |
| C | RNA: neurônio biológico → neurônio artificial → operador E | 15–22 |
| D | Perceptron de uma camada e sua limitação (separabilidade linear) | 23–24 |
| E | REDES MULTICAMADA (MLP) + função sigmoide | 25–26 |
| F | XOR: forward pass completo da rede (4 entradas) | 27–34 |
| G | Erro, gradiente (mínimo local/global), derivada da sigmoide | 35–38 |
| H | Cálculo do delta: saída e camada escondida | 39–45 |
| I | Backpropagation: ajuste dos pesos (momento + taxa de aprendizado) | 46–47 |

**Fluxo central do deck:** fazer a propagação (forward) → medir o erro → calcular os deltas (da saída para a camada escondida) → ajustar os pesos (backpropagation) → repetir até o erro mínimo.

---

## A. Aplicações práticas de Deep Learning

Cada aplicação vem acompanhada da fonte original nos slides.

**Aplicação 1 — Visão computacional e linguagem**
- **Reconhecimento de objetos (Google)** — tecnologia de reconhecimento de objetos detalhada em 2014 (engadget.com/2014/09/08/google-details-object-recognition-tech).
- **Speech-to-text** — guia de início rápido com deep learning (taygan.co/blog/2018/02/09/getting-started-with-speech-to-text).
- **Tradução (NVIDIA)** — exemplos oficiais de deep learning (developer.nvidia.com/deep-learning-examples).

**Aplicação 2 — Sociedade, saúde e infraestrutura**
- **Rastreamento de terroristas (Iomniscient)** — sistema de vigilância usado por forças policiais para rastrear suspeitos (zdnet.com/article/tracking-terrorists-with-iomniscient).
- **Detecção de câncer de pele (Stanford)** — pesquisa de Esteva et al. publicada na Nature (cs.stanford.edu/people/esteva/nature): rede **Inception v3** classificadora treinada com **751 classes** de lesões; exemplo dos slides: **92% lesão melanocítica maligna vs 8% benigna**.
- **DeepMind reduziu em 40% o gasto com refrigeração** dos data centers do Google usando ML para controlar o resfriamento (deepmind.com/blog/deepmind-ai-reduces-google-data-centre-cooling-bill-40).

**Aplicação 3 — Ciência, comunidade e jogos**
- **Plantas (Frontiers)** — artigo científico sobre visão de plantas com deep learning (frontiersin.org/articles/10.3389/fpls.2016.01419/full).
- **TensorFlow Dev Summit 2017** — destaques das aplicações da comunidade (towardsdatascience.com/what-happened-at-the-tensorflow-dev-summit-2017-part-1-3-community-applications-77fb5ce03c52).
- **Poker: IA venceu humanos** (2017) — primeira vez que IA vence humanos no pôquer (sciencemag.org/news/2017/03/artificial-intelligence-goes-deep-beats-humans-poker).

**Aplicação 4 — Transporte, arte e geração**
- **Carros autônomos** — estado da arte em meados de 2017 (oppmax.com/blog/state-self-driving-car-mid-2017-report).
- **Composição musical** — deep learning como apoio à composição (highnoongmt.wordpress.com/2015/08/11/deep-learning-for-assisting-the-process-of-music-composition-part-1).
- **GAN (Redes Adversárias Gerativas)** — dl4j: generative-adversarial-network (deeplearning4j.org/generative-adversarial-network).
- **Filme gerado a partir de texto** — algoritmo de rede neural para criar filmes a partir de texto (analyticsvidhya.com/blog/2018/02/neural-network-algorithm-making-movies-from-text).

---

## B. A pergunta central: "por que só agora?"

Slide com o gráfico da evolução: **"Se as redes neurais datam de 1950, por que somente agora elas têm desempenho superior aos outros algoritmos?"**

A resposta implícita (e o roteiro do resto do curso): **dados massivos** (Big Data) + **poder computacional** (GPUs) + **algoritmos** (novas arquiteturas e técnicas como a própria backpropagation).
O slide mostra o gráfico *"The Mostly Complete Chart of Neural Networks"* (fonte: towardsdatascience.com) com as principais arquiteturas e seus criadores ao longo da história (perceptron, MLP, RNN, LSTM, CNN, etc.).

---

## C. RNA — do biológico ao artificial

### Neurônio biológico
Um neurônio real é composto de:
- **Dendritos** — recebem os sinais de outros neurônios.
- **Corpo celular** — processa os sinais recebidos.
- **Axônio** — conduz o sinal de saída.
- **Terminais do axônio** — fazem a conexão com o próximo neurônio.
- **Sinapse** — a "ligação" entre neurônios (a informação flui de um neurônio para outro através dela).

### Neurônio artificial (modelo matemático)
O neurônio artificial imita esse fluxo em 3 passos:

1. **Entradas** $x_1, x_2, \dots, x_n$, cada uma com um **peso** $w_1, w_2, \dots, w_n$ (peso = "força" da conexão).
2. **Função soma:** $soma = \sum_{i} x_i \cdot w_i$ (somatório das entradas × pesos).
3. **Função de ativação** aplicada ao resultado → **saída**.

**Função degrau (step function):**
- se $soma \geq 1$ → saída = **1**
- caso contrário → saída = **0**

### Exemplo 1 (slide): entrada (1, 7, 5)
| | x | w | x·w |
|-|--|--|-----|
| | 1 | 0.8 | 0.8 |
| | 7 | 0.1 | 0.7 |
| | 5 | 0 | 0.0 |
| **Soma** | | | **1.5** |

$1.5 \geq 1$ → **saída = 1** ✅ (conferido: 0.8 + 0.7 + 0 = 1.5)

### Exemplo 2 (slide): entrada (−1, 7, 5)
| | x | w | x·w |
|-|--|--|-----|
| | −1 | 0.8 | −0.8 |
| | 7 | 0.1 | 0.7 |
| | 5 | 0 | 0.0 |
| **Soma** | | | **−0.1** |

$−0.1 < 1$ → **saída = 0** ✅ (conferido: −0.8 + 0.7 + 0 = −0.1)

---

## D. Operador "E" (AND) — o treinamento do neurônio

Tabela verdade do **AND** (linearmente separável):

| x1 | x2 | y |
|----|----|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Regra de aprendizado do perceptron (atualização dos pesos):**

$$peso(n+1) = peso(n) + taxaAprendizagem \times entrada \times erro$$

Onde $erro = respostaCorreta - respostaCalculada$.

**Exemplo dos slides (pesos inicializados em 0, taxa = 0.1):**
- Caso (1, 1, 1): $peso(n+1) = 0 + (0.1 \times 1 \times 1) = 0.1$
- Em seguida os slides mostram o operador E com pesos = **0.5** treinando caso a caso (atualizando os pesos conforme entradas e erros).

---

## D. Perceptron de uma camada — e sua limitação

O perceptron de uma única camada **só consegue resolver problemas linearmente separáveis**.

Os slides trazem 4 gráficos (funções de 2 variáveis x,y, com pontos 0/1):
- **NOR** (saída 1 apenas em (0,0)) → **separável** por uma reta ✅
- **OR / AND** → separáveis ✅
- **XOR** (saída 1 em (0,1) e (1,0)) → **NÃO é linearmente separável** ❌
- **XNOR** (saída 1 em (0,0) e (1,1)) → **NÃO é linearmente separável** ❌

Conclusão: para separar dados não-lineares é preciso **mais de uma camada** → a MLP.

---

## E. REDES MULTICAMADA (MLP)

Arquitetura mostrada nos slides: **Entradas** ($x_1, x_2$) → **Pesos** → **Camada oculta (escondida)** — bloco de neurônios $\Sigma f$ — → **Pesos** → **Função soma + Função de ativação** → **Saída**.

- O poder não-linear vem da **camada oculta** entre entrada e saída.
- Cada neurônio da camada oculta faz: soma ponderada ($\Sigma$) + função de ativação ($f$).

### Função SIGMOIDE
$$y = \frac{1}{1 + e^{-x}}$$

Propriedades (slide):
- Retorna valores **entre 0 e 1** (por isso serve para probabilidade/classificação binária).
- $x$ muito alto → $y \approx 1$; $x$ muito pequeno → $y \approx 0$.
- **Não retorna valores negativos.**
- Sua derivada é limpa: $\frac{dy}{dx} = y(1-y)$ (essencial para a backpropagation).

---

## F. OPERADOR "XOR" — caso completo com a rede

Tabela verdade do **XOR**: saída 1 apenas quando as entradas diferem.

| x1 | x2 | y |
|----|----|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### A rede usada nos slides (MLP 2-3-1)

- **Entrada:** $x_1, x_2$
- **Camada escondida:** 3 neurônios ($h_1, h_2, h_3$)
- **Saída:** 1 neurônio

**Pesos da camada escondida** (matriz $W_{entrada \to oculta}$):

| de ↓ para → | h1 | h2 | h3 |
|-------------|----|----|----|
| x1 | −0.424 | −0.740 | −0.961 |
| x2 | 0.358 | −0.577 | −0.469 |

**Pesos da camada de saída** ($W_{oculta \to saída}$): $w_{out} = [−0.017, −0.893, 0.148]$

### Forward pass — passo a passo (todos os valores conferidos)

**Entrada (0, 0):**
| neurônio | soma | ativação σ(soma) |
|----------|------|------------------|
| h1 | 0·(−0.424) + 0·0.358 = **0** | 0.500 |
| h2 | 0·(−0.740) + 0·(−0.577) = **0** | 0.500 |
| h3 | 0·(−0.961) + 0·(−0.469) = **0** | 0.500 |
- Soma de saída: $0.5·(−0.017) + 0.5·(−0.893) + 0.5·0.148 = −0.381$
- **Saída:** $\sigma(−0.381) = 0.406$ ✅ (bate com a tabela de erro)

**Entrada (0, 1):**
| neurônio | soma | ativação σ(soma) |
|----------|------|------------------|
| h1 | 0·(−0.424) + 1·0.358 = **0.358** | 0.589 |
| h2 | 0·(−0.740) + 1·(−0.577) = **−0.577** | 0.360 |
| h3 | 0·(−0.961) + 1·(−0.469) = **−0.469** | 0.385 |
- Soma de saída: $0.589·(−0.017) + 0.360·(−0.893) + 0.385·0.148 = −0.275$
- **Saída:** $\sigma(−0.275) = 0.432$ ✅

**Entrada (1, 0):**
| neurônio | soma | ativação σ(soma) |
|----------|------|------------------|
| h1 | 1·(−0.424) + 0·0.358 = **−0.424** | 0.396 |
| h2 | 1·(−0.740) + 0·(−0.577) = **−0.740** | 0.323 |
| h3 | 1·(−0.961) + 0·(−0.469) = **−0.961** | 0.277 |
- Soma de saída: $0.396·(−0.017) + 0.323·(−0.893) + 0.277·0.148 = −0.254$
- **Saída:** $\sigma(−0.254) = 0.437$ ✅

**Entrada (1, 1):**
| neurônio | soma | ativação σ(soma) |
|----------|------|------------------|
| h1 | 1·(−0.424) + 1·0.358 = **−0.066** | 0.484 |
| h2 | 1·(−0.740) + 1·(−0.577) = **−1.317** | 0.211 |
| h3 | 1·(−0.961) + 1·(−0.469) = **−1.430** | 0.193 |
- Soma de saída: $0.484·(−0.017) + 0.211·(−0.893) + 0.193·0.148 = −0.168$
- **Saída:** $\sigma(−0.168) = 0.458$ ✅

---

## G. ERRO

$$erro = respostaCorreta - respostaCalculada$$

| Entrada | Esperado | Calculado | Erro |
|---------|----------|-----------|------|
| (0,0) | 0 | 0.406 | **−0.406** |
| (0,1) | 1 | 0.432 | **0.568** |
| (1,0) | 1 | 0.437 | **0.563** |
| (1,1) | 0 | 0.458 | **−0.458** |

**Média absoluta dos erros (MAE):** $(0.406 + 0.568 + 0.563 + 0.458) / 4 = 1.995 / 4 = \mathbf{0.49}$ ✅

---

## H. GRADIENTE (descida do gradiente)

**Objetivo do treinamento:** minimizar a função de custo/erro $C(w_1, w_2, \dots, w_n)$ — encontrar a **combinação de pesos que produz o menor erro** possível.

**Como:** usando **derivadas parciais** para descobrir o *declive* da curva de erro em cada peso e "descer" na direção que reduz o erro.

- Slide mostra a curva de erro em **3D** (superfície de custo) com o caminho da descida do gradiente até o vale.
- **Mínimo LOCAL:** ponto baixo da curva, mas não o menor de todos — o algoritmo pode "ficar preso" nele.
- **Mínimo GLOBAL:** o menor valor possível da função de erro (o ponto ideal).
- Convexidade: superfície **convexa** (uma "tigela") tem um único mínimo global; superfície **não-convexa** tem vários mínimos locais (caso real das redes profundas).

### Derivada da função sigmoide
$$d = y \cdot (1 - y)$$

Essa derivada é usada para calcular o quanto cada neurônio "contribuiu" para o erro.

---

## I. CÁLCULO DO DELTA (retropropagação do erro)

### Delta da camada de saída
$$\Delta_{saída} = Erro \times DerivadaSigmoide$$

| Saída | Erro | Derivada y(1−y) | **Delta** |
|-------|------|-----------------|-----------|
| 0.406 | −0.406 | 0.406·0.594 = 0.241 | −0.406·0.241 = **−0.098** |
| 0.432 | 0.568 | 0.432·0.568 = 0.245 | 0.568·0.245 = **0.139** |
| 0.437 | 0.563 | 0.437·0.563 = 0.246 | 0.563·0.246 = **0.139** |
| 0.458 | −0.458 | 0.458·0.542 = 0.248 | −0.458·0.248 = **−0.114** |

(Todos os valores conferidos ✅)

### Delta da camada escondida
$$\Delta_{escondida} = DerivadaSigmoide \times peso \times \Delta_{saída}$$

O delta de cada neurônio escondido = derivada da sua ativação × peso da conexão × delta do neurônio de saída (o erro é **propagado para trás**, da saída para a entrada).

**Exemplo dos slides:** $0.25 \times (−0.893) \times (−0.098) = 0.022$ ✅
(0.25 = derivada de um neurônio escondido com ativação 0.5; −0.893 = peso da conexão com a saída; −0.098 = delta da saída no caso (0,0)).

Padrão dos demais casos (slides): no caso (1,0) com delta 0.139: h1 ≈ −0.001, h2 ≈ −0.027, h3 ≈ 0.004; no caso (1,1) com delta −0.114: h1 ≈ 0.000, h2 ≈ 0.017, h3 ≈ −0.003 — deltas pequenos (a rede já está razoavelmente treinada).

---

## J. BACKPROPAGATION — ajuste dos pesos

$$peso(n+1) = peso(n) \times momento + (entrada \times delta \times taxaAprendizagem)$$

**Hiperparâmetros do exemplo:** $momento = 1$ e $taxaAprendizagem = 0.3$

**Pesos da camada de saída:**

| Peso antigo | novo | variação |
|-------------|------|----------|
| −0.017 | **−0.007** | +0.010 |
| −0.893 | **−0.886** | +0.007 |
| 0.148 | **0.154** | +0.006 |

**Pesos da camada escondida:**

| Peso antigo | novo | variação |
|-------------|------|----------|
| −0.424 | **−0.424** | 0 |
| 0.358 | **0.358** | 0 |
| −0.740 | **−0.743** | −0.003 |
| −0.577 | **−0.581** | −0.004 |
| −0.961 | **−0.961** | 0 |
| −0.469 | **−0.468** | +0.001 |

Os pesos da camada escondida mudam pouco nessa passada porque para a entrada (0,0) — usada no exemplo — as somas dos 3 neurônios escondidos são 0 e os deltas ficam pequenos.

---

## K. Fluxo completo do treinamento (resumo)

1. **Forward pass:** calcular as ativações da camada escondida e da saída (soma ponderada → sigmoide).
2. **Erro:** comparar saída calculada com a resposta correta.
3. **Delta de saída:** $erro \times derivada$ (derivada = $y(1-y)$).
4. **Delta escondida:** $derivada \times peso \times delta_{saída}$ (erro propagado para trás).
5. **Atualizar todos os pesos:** $peso(n+1) = peso(n) \cdot momento + (entrada \cdot delta \cdot taxa)$.
6. **Repetir** (épocas) até o erro ficar mínimo (descida do gradiente).

---

## L. Hiperparâmetros do exemplo

| Parâmetro | Valor |
|-----------|-------|
| Arquitetura | MLP 2–3–1 (2 entradas, 3 ocultos, 1 saída) |
| Função de ativação | Sigmoid ($\frac{1}{1+e^{-x}}$) |
| Decisão da step function | $soma \geq 1 \to 1$; senão 0 |
| Taxa de aprendizado | 0.3 (no exemplo do perceptron AND: 0.1) |
| Momento | 1 |
| Inicialização dos pesos (AND) | 0 |
| Erro médio final da XOR | 0.49 (antes de convergir) |

---

## M. Glossário rápido

| Termo | Significado |
|-------|-------------|
| **Peso (w)** | Força da conexão entre neurônios; é o que o treinamento ajusta |
| **Função soma** | $\sum x_i w_i$ — soma ponderada das entradas |
| **Ativação** | Função que decide a saída do neurônio (step, sigmoide...) |
| **Step function** | Ativação binária: 1 se soma ≥ 1, senão 0 |
| **Sigmoide** | Ativação contínua entre 0 e 1 |
| **Perceptron** | Rede de uma camada; só resolve problemas linearmente separáveis |
| **MLP** | Perceptron multicamada com camada oculta; resolve não-lineares (XOR) |
| **Erro** | $respostaCorreta - respostaCalculada$ |
| **Delta (δ)** | "Contribuição" de cada neurônio para o erro |
| **Gradiente** | Declive da curva de erro; guia a descida até o mínimo |
| **Mínimo local/global** | Ponto de menor erro da região / de toda a curva |
| **Taxa de aprendizado** | Tamanho do passo da atualização dos pesos |
| **Momento** | Fator que "mantém a direção" da atualização anterior |
| **Backpropagation** | Retropropagação do erro da saída para ajustar todos os pesos |

---

## Ligações

- Fontes das aplicações (links completos na seção A).
- Gráfico histórico das redes neurais: "The Mostly Complete Chart of Neural Networks" (towardsdatascience.com).
- Pesquisa de câncer de pele: Esteva et al., Nature — cs.stanford.edu/people/esteva/nature.
- DeepMind refrigeração: deepmind.com/blog/deepmind-ai-reduces-google-data-centre-cooling-bill-40.

---

*Nota: valores numéricos do forward pass, tabela de erros, deltas e derivadas foram conferidos por cálculo independente e batem com os slides.*