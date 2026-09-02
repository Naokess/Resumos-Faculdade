# Paradigmas de Linguagem de Programação — 03 · Motivação e Preliminares (parte 2)

> **Fonte:** Slides *Paradigmas de Linguagens de Programação — Motivação e Preliminares* (Aula 03; extração em `/tmp/notas_faculdade/pdfs/Aula_03_-_Paradigmas_de_Linguagem_de_Programação_-_Motivação_e_Preliminares.txt`), Prof. Maurício Aldenor Souza dos Santos — UNAMA.
> **Escopo:** Continuação das preliminares (parte 2). Divisão com a Nota 02: a Aula 02 traz case de escolha de linguagem, domínios de programação e critérios de avaliação; a Aula 03 **acrescenta** trade-offs no projeto de linguagens, implementação (compilação e interpretação), léxico/sintaxe/semântica e os erros correspondentes, sistemas híbridos (bytecode), Just-in-Time, pré-processador, ambientes de programação e a atividade prática (Hello World em C, Python e Java).

---

## 1. Motivação: modem 5G — o que importa, compilação ou execução?

A escolha da linguagem começa pelos **requisitos do problema**. Exemplo dado na aula: um modem **5G** precisa **decodificar dados a uma taxa muito alta** — nesse cenário, o que importa mais: o **tempo de compilação** ou o **tempo de execução**? Em sistemas de altíssima taxa de dados, o desempenho em tempo de execução tende a ser o fator crítico — o que leva a optar por linguagens compiladas (ver seção 3).

## 2. Trade-offs: conflitos entre critérios

Nem sempre é possível maximizar todos os critérios (Aula 02) ao mesmo tempo — há **conflitos de escolha** (trade-offs):

| Conflito | Exemplo | Observação |
|---|---|---|
| **Confiabilidade × custo de execução** | Java (demora na execução, **mais confiável**) × PHP (mais leve, **menos confiável**) | mais verificação custa tempo |
| **Facilidade de escrita × legibilidade** | C (mais difícil de escrever, contudo mais fácil a leitura) × Pascal (fácil de escrever, mais difícil de entender) | ex.: uso de `go to` em Pascal dificulta a leitura |

## 3. Compilação

**Compilador**: programa que traduz o **código-fonte inteiro** para uma **linguagem-destino**; se o destino for a **linguagem de máquina**, o resultado é um **programa executável** pronto para rodar.

**Exemplos de linguagens tipicamente compiladas:** C, COBOL, C++, Pascal, Swift, Fortran.

### 3.1 Vantagens da compilação

| Vantagem | Descrição |
|---|---|
| Alto desempenho | código traduzido diretamente para a máquina |
| Otimização | o compilador pode otimizar o código gerado |
| Distribuição | entrega do executável **sem o código-fonte** |
| Detecção de erros | erros são detectados **antes da execução** |
| Boa utilização de recursos | adequada a SO, servidores e aplicações de alto desempenho |

### 3.2 Desvantagens da compilação

| Desvantagem | Descrição |
|---|---|
| Tempo de compilação | cada build consome tempo |
| Menor portabilidade do executável | o executável é específico de plataforma |
| Ciclo de desenvolvimento | é necessário **recompilar após cada alteração** |

## 4. Níveis da linguagem: léxico, sintaxe e semântica

| Nível | Analogia | Descrição |
|---|---|---|
| **Léxico** | **idioma** | palavras e símbolos válidos da linguagem |
| **Sintaxe** | **gramática (regra)** | regras de estruturação das sentenças |
| **Semântico** | **significado** | o que a sentença significa/comportamento resultante |

### 4.1 Erros de cada nível

| Tipo de erro | O que é | Exemplo/consequência |
|---|---|---|
| **Erros léxicos** | palavras-chave mal escritas ou símbolos inadequados | usar um símbolo que não existe no "idioma" |
| **Erros de sintaxe** | estruturação da gramática violada | o código **não pode ser interpretado corretamente** |
| **Erros semânticos** | código gramaticalmente correto, mas com divergência entre a **intenção do programador** e o **comportamento real** | o programa roda, mas faz o que não se esperava |

## 5. Interpretação

**Interpretador**: traduz **instrução por instrução** e **executa imediatamente** cada uma — não gera um executável antecipadamente.

**Exemplos de linguagens tipicamente interpretadas:** PHP, JavaScript, Python, Ruby, Lua.

> **OBS (atenção):** interpretadas "puras" são raras hoje. Python (via **CPython**) é executado sobre uma **máquina virtual** usando **bytecode** (arquivos `.pyc`); **PyPy** usa **JIT**. Os **novos motores de JavaScript** também usam **JIT**. Ou seja, essas linguagens **podem usar etapas de compilação** para formatos intermediários ou máquinas virtuais.

### 5.1 Vantagens da interpretação

| Vantagem | Descrição |
|---|---|
| Desenvolvimento mais rápido | sem etapa de build/compilação |
| Facilidade para testar | executa direto |
| Portabilidade | roda em qualquer ambiente com o interpretador |
| Flexibilidade | ótima para prototipagem |
| Facilidade de aprendizado | ex.: Python |

### 5.2 Desvantagens da interpretação

| Desvantagem | Descrição |
|---|---|
| Desempenho | sobrecarga da interpretação em tempo de execução |
| Dependência do ambiente | exige o **interpretador instalado** |
| Consumo de recursos | memória e processamento |
| Erros só em execução | com tipagem dinâmica, alguns erros aparecem apenas ao rodar |

### 5.3 Analogia da aula: compilação × interpretação

> **Compilação** = traduzir o **texto inteiro** para o leitor **antes** de entregar.
>
> **Interpretação** = o **intérprete traduz durante a conversa**, à medida que fala.

| Critério | Compilação | Interpretação |
|---|---|---|
| Quando traduz | todo o código antes da execução | instrução por instrução, durante a execução |
| Produto | executável (linguagem de máquina) | nenhum executável antecipado |
| Desempenho | alto (código otimizado) | menor (sobrecarga em tempo de execução) |
| Detecção de erros | em tempo de compilação | geralmente em tempo de execução |
| Portabilidade | baixa (executável por plataforma) | alta (basta o interpretador) |

## 6. Sistemas híbridos: bytecode e máquinas virtuais

**Meio-termo** entre compilar e interpretar: traduzem a linguagem de alto nível para uma **linguagem intermediária** (bytecode) projetada para **facilitar a interpretação** — assim o código-fonte é **decodificado apenas uma vez**.

- **Perl**: exemplo clássico híbrido.
- **Java**: compilador gera **bytecode** (arquivos `.class`) independente de máquina; um **interpretador Java específico de cada máquina** traduz os bytecodes para linguagem de máquina. É a base do lema **"Write once, run anywhere"**.

## 7. Sistemas Just-in-Time (JIT)

**Compilação em tempo de execução** — combina interpretação e compilação:

1. O interpretador executa o programa;
2. Quando uma função é chamada **inúmeras vezes**, o motor **percebe a repetição**;
3. O trecho recorrente (**hot code**) é **compilado JIT** para **código de máquina otimizado**;
4. Evita-se múltiplas camadas de interpretação do mesmo trecho → **ganho de desempenho**.

## 8. Pré-processador

Processa **outro programa imediatamente antes de ser compilado**, seguindo instruções embutidas nos programas-fonte.
Uso comum: **especificar que o código de outro arquivo deve ser incluído** no programa.
**Exemplo:** a diretiva `#include` de **C**.

## 9. Ambientes de programação

| Ambiente | Linguagens suportadas |
|---|---|
| JBuilder | Java |
| Microsoft Visual Studio | .NET, C#, Visual Basic, JavaScript, C++ |
| NetBeans | Java, JavaScript, Ruby, PHP |
| Eclipse | Java, C/C++, PHP, ColdFusion, Python, Android |
| PyCharm | Python |
| QPython3 | Python para Android |
| VS Code | "Quase **TUDO**" |

## 10. Atividade prática

Criar um programa **Hello World** e um programa que imprima os **números de 1 a 1000** nas linguagens **C, Python e Java**, **verificando o tempo de execução** de cada um. Enviar o resultado via **Teams**.

> Conexão com a aula: comparar os tempos na prática é um jeito de observar o trade-off compilação × interpretação (seções 3 e 5).

## 11. Próxima aula

**SEBESTA, Robert W. — *Conceitos de Linguagens de Programação*, 11. ed., Bookman, 2018 — capítulo 2, páginas 30–35** (disponível via Minha Biblioteca, ISBN 9788582604694).

## 12. Bibliografia e materiais de apoio

- PERKOVIC, Ljubomir. *Introdução à Programação com Python.* LTC, 2016 (ISBN 9788521630937) — https://integrada.minhabiblioteca.com.br/books/9788521630937
- SEBESTA, Robert W. *Conceitos de Linguagens de Programação.* 11. ed. Bookman, 2018 (ISBN 9788582604694) — https://integrada.minhabiblioteca.com.br/books/9788582604694
- TUCKER, Allen B.; NOONAN, Robert E. *Linguagens de Programação: Princípios e Paradigmas.* 2. ed. AMGH, 2014 (ISBN 9788563308566) — https://integrada.minhabiblioteca.com.br/books/9788563308566
- Material sobre funcionamento do computador (UFPE): https://www.cin.ufpe.br/~if674cc/aulas/AulaInfraHW-FuncionamentoComputador.pdf
- Erros léxicos, sintáticos e semânticos (dev.to): https://dev.to/devsnorte/dominando-os-desafios-da-programacao-um-guia-para-os-erros-lexicos-sintaticos-e-semanticos-n3g