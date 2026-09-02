# Autômatos — 03 · Autômatos Finitos

> Fonte: `Aula_3_-_Automatos_Finitos.txt` (deck "Autômatos Finitos", slides 3–56; Belém, setembro de 2026) — Prof. Dr. Diego Abreu
> Escopo: introdução aos autômatos finitos (AFD, AFND e AFND com transição em vazio), funcionamento, diagrama de transição de estados, memória de informação, notação tabular, equivalência AFDN ↔ AFD e exemplos — apenas o que consta no texto extraído

---

## Visão geral do deck

| Bloco | Assunto | Slides |
| ----- | ------- | ------ |
| A | Roteiro da Aula 3 | 3 |
| B | Autômatos Finitos: visão geral e exemplos de AFD | 4–7 |
| C | Autômato Finito Determinístico (AFD): definição e funcionamento | 8–14 |
| D | AFD: exemplos e memória de informação | 15–34 |
| E | AFND: definição, determinismo × não-determinismo, aceitação/rejeição | 35–45 |
| F | AFND: notação tabular, equivalência AFDN ↔ AFD | 46–48 |
| G | AFND com transição em vazio | 49–52 |
| H | Hierarquia de Chomsky e exemplos finais | 53–56 |

---

## A. Roteiro da Aula (slide 3)

- Revisão da Aula 3
- Autômatos Finitos
- Gramáticas Regulares
- Conjuntos e Expressões Regulares

## B. Autômatos Finitos — visão geral (slides 4–7)

Slide 4 lista os três modelos estudados:

- **Autômatos Finitos Determinísticos (AFD)**
- **Autômatos Finitos Não-Determinísticos (AFND)**
- **Autômatos Finitos Não-Determinísticos com transição em vazio**

**AFD: Exemplo (5 e 7)** — exemplos de AFD em figura. **Autômatos Finitos (6)** — introdução ao conceito.

## C. AFD — definição e funcionamento (slides 8–14)

- **Autômatos Finitos Determinístico (AFD) (8–11):** quatro slides com a definição formal do AFD (conjunto de estados, alfabeto, função de transição, estado inicial, estados finais) — conteúdo exibido em figuras
- **AFD: Funcionamento (12):** como o autômato processa a entrada
- **AFD: Movimentação (13):** leitura da cadeia símbolo a símbolo na fita
- **AFD: Diagrama de Transição de Estados (14):** representação do autômato como grafo — **diagrama de estados** (círculos para estados, setas rotuladas para transições; conteúdo em figura)

**Processamento de cadeias:** o autômato começa no estado inicial, lê a cadeia da fita de entrada símbolo a símbolo (movimentação do cursor), aplica a função de transição a cada passo e aceita a cadeia se termina em um estado final (slides 12–14; detalhes em figura).

## D. AFD — exemplos e memória (slides 15–34)

- **AFD: Exemplo (15–16, 28–30, 32–34)** — exemplos resolvidos de AFD (conteúdo em figura)
- Slides 17–27: exemplos/ilustrações sem título extraído
- **AFD: Memória de Informação (31):** o estado do AFD **guarda informação** sobre o que foi lido até o momento da cadeia — é essa "memória" que permite reconhecer padrões

*Obs.: o exemplo clássico do autômato que reconhece cadeias **terminadas em 01** não aparece no texto extraído (os exemplos estão em figuras) — não foi incluído por não constar na fonte.*

## E. AFND — definição, determinismo e aceitação (slides 35–45)

- **Autômatos Finitos Não-Determinístico (35–36):** definição do AFND (conteúdo em figura)
- **Computação Determinística × Não-Determinística (37–39):** no determinístico, para cada (estado, símbolo) há **no máximo uma** transição; no não-determinístico pode haver **múltiplas escolhas** (conteúdo em figura)
- **AFND: Aceitação e Rejeição (40):** critério de aceitação do AFND (conteúdo em figura)
- **AFND: Exemplo (41–45):** exemplos resolvidos (conteúdo em figura)

## F. AFND — notação tabular e equivalência AFDN ↔ AFD (slides 46–48)

- **AFND: Determinismo × Não-Determinismo (46):** síntese comparativa
- **AFND: Notação Tabular (47):** a função de transição representada em **tabela** (linhas = estados, colunas = símbolos, células = conjunto de estados destino)
- **Equivalência entre AFDN e AFD (48):** **todo AFND (AFDN) pode ser convertido em um AFD equivalente** — mesma linguagem reconhecida (conteúdo em figura, é o teorema central do bloco)

## G. AFND com transição em vazio (slides 49–52)

- Slide 49: checklist do bloco (✓ AFD, ✓ AFND, seguinte: AFND com transição em vazio)
- **AFND com transição em vazio (50–52):** transições rotuladas com $\epsilon$ (sem consumir símbolo da entrada); amplia o poder de expressão do AFND (conteúdo em figura)

## H. Hierarquia de Chomsky e exemplos finais (slides 53–56)

- **Hieraquia de Chomsky (53):** posição das linguagens regulares na hierarquia de Chomsky (grafia do original; conteúdo em figura)
- **Exemplos: AFD e AFDN (54):** exemplos lado a lado dos dois modelos
- **AFD (55)** e **AFDN (56):** exemplos finais de cada modelo (conteúdo em figura)

---

*Nota: as definições formais (quádrupla/quíntupla do AFD, função de transição, diagramas) estão exibidas em figuras nos slides e não aparecem no texto extraído — o resumo preserva a estrutura do deck e as informações textuais disponíveis.*