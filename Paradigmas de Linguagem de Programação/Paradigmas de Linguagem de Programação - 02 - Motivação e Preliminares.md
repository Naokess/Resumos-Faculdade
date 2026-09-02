# Paradigmas de Linguagem de Programação — 02 · Motivação e Preliminares

> **Fonte:** Slides *Paradigmas de Linguagens de Programação — Motivação e Preliminares* (Aula 02; extração em `/tmp/notas_faculdade/pdfs/Aula_02_-_Paradigmas_de_Linguagem_de_Programação_-_Motivação_e_Preliminares.txt`), Prof. Maurício Aldenor Souza dos Santos (UNAMA).
> **Escopo:** Case de escolha equivocada de linguagem; Seção 1.2 — domínios de programação (científicas, empresariais, IA e web); critérios para avaliação de linguagens — legibilidade, facilidade de escrita, confiabilidade e custo; atividades (questões 01 e 02) resolvidas; tarefa de casa (vídeo "Programação através de Paradigmas"); próxima aula.

---

## 1. Motivação: a escolha equivocada da linguagem

Suponha um programador que precisa decidir qual linguagem usar para um **App simples de Android**: apenas **3 telas deslizantes**, sem cadastro, sem objetos 3D, sem interações complexas e sem cálculos matemáticos a implementar.

Ele implementou o App em **C# usando o Unity 3D** — uma *game engine* que possui **motor gráfico embutido**, que nesse caso **não é utilizado**. Resultado: o App ficou com **50 MB no lugar dos 2 MB** que deveria ter.

**Quais foram os problemas que levaram a essa escolha equivocada?**

- Ferramenta **superdimensionada** para o domínio do problema (um motor de jogos para um App de 3 telas);
- O motor gráfico embutido não foi utilizado, mas **engordou o APK** (25× maior);
- Faltou avaliar o **domínio da aplicação** (Seção 2) e os **critérios de avaliação de linguagens** (Seção 3) antes da escolha — tema de toda a Aula 02.

---

## 2. 1.2 — Domínios de programação

Linguagens de programação foram desenvolvidas para **objetivos diferentes** — cada domínio tem características e linguagens próprias:

| Domínio | Década | Características | Exemplos |
|---|---|---|---|
| **Aplicações científicas** | 40 | Cálculos aritméticos de ponto flutuante; matrizes e vetores; eficiência era o objetivo | FORTRAN, ALGOL 60 |
| **Aplicações empresariais** | 50 | Linguagem de negócios; relatórios e operações com decimais | COBOL |
| **Inteligência Artificial (IA)** | — | Computação simbólica; listas ligadas; flexibilidade | Lisp, Prolog, C, Python |
| **Software para a Web** | — | — | PHP, JavaScript |

> **Observação:** este é o ponto onde o *histórico de linguagens* aparece no curso — FORTRAN e ALGOL 60 (científicas, década de 40), COBOL (empresarial, década de 50), Lisp/Prolog (IA) e PHP/JavaScript (web).

---

## 3. Critérios para avaliação de linguagens

Os quatro critérios gerais de avaliação de uma linguagem de programação:

1. **Legibilidade**
2. **Facilidade de escrita**
3. **Confiabilidade**
4. **Custo**

---

## 4. Legibilidade

Facilidade com que os programas podem ser **lidos e entendidos** (auxilia na manutenção; orientado a pessoas, não a máquinas).

| Fator | Descrição | Exemplo |
|---|---|---|
| **Simplicidade** | Linguagens com muitas construções básicas são mais difíceis de aprender que as com poucas | finalizar comando |
| **Multiplicidade de recursos** | Mais de uma maneira de realizar a mesma operação | — |
| **Ortogonalidade** | Capacidade de usar vários recursos em combinações arbitrárias com resultados consistentes; uma mudança em algo não afeta as outras coisas (não há relação de dependência) | Lisp mais ortogonal; Java tem muitos comandos e complexidade |
| **Tipos de dados** | O significado da sentença auxilia no entendimento | dados booleanos: `TimeOut = 1` × `TimeOut = true` |
| **Projeto da sintaxe (forma)** | Palavras especiais e seu uso no programa | `while`, `class`, `for`, `if` |
| **Semântica (significado)** | Divisão por zero; operações entre string e números; palavras na forma correta, mas sem sentido | — |

---

## 5. Facilidade de escrita

Medida do **quão facilmente uma linguagem pode ser usada para criar programas para o domínio** (ex.: interface gráfica entre Visual Basic e C; Delphi e Pascal).

- **Simplicidade e ortogonalidade:** é melhor ter um **número menor de construções primitivas** (INTEIRO, REAL, LÓGICO e TEXTO). OBS: em Java, só o inteiro tem 4 tipos (`byte`, `short`, `int` e `long`) — quando preciso de pouco espaço, mais só tenho um tipo primitivo.
- **Expressividade:** existência de **operadores poderosos** que permitem muitas computações de forma conveniente.

---

## 6. Confiabilidade

Um programa é confiável quando **está de acordo com suas especificações em todas as condições**.

| Fator | Descrição | Exemplo |
|---|---|---|
| **Verificação de tipos** | Execução de testes para detectar erros de tipos; quanto mais cedo o erro for detectado, mais barato será o reparo | Java em tempo de compilação |
| **Tratamento de exceções** | Habilidade do programa de interceptar erros em tempo de execução, tomar medidas corretivas e continuar — melhora a confiabilidade | `try/catch` |
| **Apelidos (aliases)** | Quando é possível ter um ou mais nomes acessando a **mesma célula de memória** (ponteiros) — ⚠️ **CUIDADO** | — |

- **Legibilidade e facilidade de escrita também influenciam a confiabilidade:** quanto mais fácil é escrever um programa, maior a probabilidade de ele estar correto.

---

## 7. Custo

Componentes do custo de uma linguagem:

- Treinar programadores;
- Escrever o programa;
- **Otimização** (diminuir tamanho do código e aumentar velocidade);
- Implementação;
- Portabilidade.

> Os custos **mais importantes** são: desenvolvimento de programas, **manutenção** e **confiabilidade**.

---

## 8. Atividades resolvidas

### Questão 01 — Relacione as colunas

A adequação de linguagens de computadores a aplicações específicas é uma prática importante devido aos objetivos diversos com que as linguagens são desenvolvidas. Relacione:

1. Aplicações Científicas
2. Aplicações Empresariais
3. Inteligência Artificial
4. Software para Web

| Sentença | Domínio | Justificativa (Aula 02) |
|---|---|---|
| ( ) Linguagem LISP (final da década de 1950), Python | **3** — IA | Lisp/Python: computação simbólica, listas ligadas, flexibilidade |
| ( ) Linguagem COBOL | **2** — Empresariais | COBOL: linguagem de negócios, relatórios, decimais (década de 50) |
| ( ) Linguagem FORTRAN | **1** — Científicas | FORTRAN: ponto flutuante, matrizes/vetores, eficiência (década de 40) |
| ( ) PHP e HTML | **4** — Web | PHP/JavaScript: software para a web |

Sequência: **3, 2, 1, 4** → alternativa **d)** ✅ (conferido: sequência 3,2,1,4 = letra d)

### Questão 02 — Cientistas de dados

Os cientistas de dados lidam com grande quantidade de dados que precisam ser trabalhados para gerar insights. Quais linguagens são primordialmente utilizadas (ou em grande crescimento) para esse processamento?

a) FORTRAN e C++ · b) C e Assembly · c) PHP e Java Script · **d) LISP e PYTHON** · e) COBOL e OBJECT PASCAL

**Resposta: d) LISP e Python** ✅ (conferido: o slide usa LISP/Python como exemplo do domínio de IA/computação simbólica e flexibilidade — as demais opções reúnem linguagens de domínios científico/empresarial/sistema)

---

## 9. Tarefa de casa

Fazer em casa um **resumo crítico** do vídeo *"Programação através de Paradigmas"*: https://www.youtube.com/watch?v=Pg3UeB-5FdA (ativar a **legenda e a tradução automática** para português).

---

## 10. Próxima aula

SEBESTA, Robert W. **Conceitos de Linguagens de Programação**. 11. edição. Porto Alegre: Bookman, 2018 — **Capítulo 1 (Preliminares)**, disponível em https://integrada.minhabiblioteca.com.br/#/books/9788582604694/ — **PÁGINAS: de 1 até 30**.

---

## 11. Bibliografia básica e complementar (apoio)

| Obra | Link (Minha Biblioteca) |
|---|---|
| PERKOVIC, Ljubomir. **Introdução à Computação Usando Python — Um Foco no Desenvolvimento de Aplicações** [BV:MB]. 1ª ed. Rio de Janeiro: LTC, 2016 | https://integrada.minhabiblioteca.com.br/#/books/9788521630937/ |
| SEBESTA, Robert W. **Conceitos de Linguagens de Programação** [BV:MB]. 11ª ed. Porto Alegre: Bookman, 2018 | https://integrada.minhabiblioteca.com.br/#/books/9788582604694/ |
| TUCKER, Allen; NOONAN, Robert. **Linguagens de Programação: Princípios e Paradigmas** [BV:MB]. 2ª ed. Porto Alegre: AMGH, 2014 | https://integrada.minhabiblioteca.com.br/#/books/9788563308566/ |