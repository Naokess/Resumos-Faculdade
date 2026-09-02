# Paradigmas de Linguagem de Programação — 05 · Leitura Complementar — Falhas Numéricas (BBC)

> **Fonte:** BARANIUK, Chris. *"As falhas numéricas que podem causar desastres"*. BBC Future / BBC News Brasil, **14 de maio de 2015** (extração de texto em `/tmp/notas_faculdade/pdfs/ARTIGO_Aula04_As_falhas_numéricas_que_podem_causar_desastres_-_BBC_News_Brasil.txt`). Versão em português: https://www.bbc.com/portuguese/noticias/2015/05/150513_vert_fut_bug_digital_ml · Original (BBC Future): http://www.bbc.com/future/story/20150505-the-numbers-that-lead-to-disaster
> **Escopo:** Resumo fiel do artigo — estouro de inteiros (*integer overflow*): o desastre do Ariane 5 (1996), a sonda Deep Impact, o Boeing 787 e o número 2.147.483.647, a "economia" de dados, efeitos inusitados (Civilization e Gangnam Style), o Bug do Milênio (Y2K), o problema do ano 2038 e os segundos bissextos; lições conectadas à disciplina (Aulas 02–04). Leitura complementar da Aula 04 (tipos, faixas de valores e risco de "estourar" a faixa).

---

## 1. Tese central do artigo

Computadores, programas e sistemas dependem de **números dentro de limites** — e, quando um número fica **longo demais para o sistema armazenar**, o resultado pode ser desastroso: foguetes explodindo, sondas espaciais desaparecendo, mísseis desviando do alvo, aviões com falha de energia. O artigo percorre **erros numéricos** famosos (chamados de **estouro de inteiros** — *integer overflow*) para mostrar que o problema é real, atual e recorrente.

> **Esclarecimento:** embora se pense primeiro em "ponto flutuante", o artigo trata de **estouro de inteiros** — contadores e registradores que atingem o valor máximo que conseguem armazenar.

## 2. O que é estouro de inteiros — a analogia do hodômetro

**Estouro de inteiros** = o número a armazenar é **longo demais para o sistema computacional** aguentar.

**Analogia do artigo (hodômetro de carro):** um hodômetro com máximo de **99.999** km; o carro percorre **105.350** km → o marcador **"vira" para 00.000** e passa a contar **5.350** km. O número "transbordou" o espaço disponível — e o valor mostrado fica semanticamente errado.

## 3. O desastre do Ariane 5 (4 de junho de 1996)

- **Data:** 4 de junho de **1996**; **1º voo** do foguete, **não tripulado**, com **4 satélites científicos caríssimos**.
- **Fato:** explodiu **39 segundos** após o lançamento → prejuízo de cerca de **US$ 370 milhões**.
- **Causa:** **não** foi falha mecânica nem sabotagem — foi um **bug de software**: o sistema se "sobrecarregou" ao tentar lidar com **números mais longos do que conseguia suportar**.
- **Mecanismo:** o software **herdado do Ariane 4** (geração anterior) capturou uma **inesperada medida de velocidade** do novo veículo (o Ariane 5 é **muito mais rápido** que o antecessor). Incapaz de processar um número tão grande, disparou a **sequência de autodestruição**.
- **Detalhe técnico:** o sistema usava registradores de **16 bits** → valor máximo **32.767**; acima disso, estouro.

> ✅ **Conferido:** valor máximo de 16 bits = $2^{15}-1$ = **32.767** (cálculo direto).

> Até o desastre, essas limitações numéricas **não eram vistas como problemáticas**.

## 4. Sonda Deep Impact (NASA — 2013)

- A **Nasa perdeu contato com a sonda Deep Impact em 2013**.
- **Suspeita relatada:** o software da sonda tenha alcançado um inteiro (ultrapassado um limite numérico) — mais um caso de "contador que estourou" em equipamento espacial.

## 5. O número 2.147.483.647 e o Boeing 787

- **2.147.483.647** é o **maior inteiro positivo** que cabe em um **registrador de 32 bits** (=$2^{31}-1$).
- **Boeing 787:** a **unidade de controle de distribuição de energia** aos motores pode entrar em **modo à prova de falhas** (desligando as turbinas) se for ligada por mais de **284 dias** — o **contador "estoura"** após esse período; a **FAA** (administração de aviação dos EUA) emitiu **diretriz** exigindo que as companhias reiniciassem o sistema periodicamente.
- **Observação citada no artigo:** em **centésimos de segundo**, **248 dias** = 2.147.483.647.

> ✅ **Conferido:** $2^{31}-1 = 2.147.483.647$. Em centésimos: 2.147.483.647 ÷ 100 = 21.474.836,47 s → ÷ 86.400 s/dia ≈ **248,6 dias** — bate com o "248 dias" do artigo. (O "284 dias" é o limite operacional citado na diretriz da FAA.)

## 6. Por que esses limites existem? A "economia" de dados

Os computadores **sempre buscaram eficiência**:

- **armazenamento** era caro no início;
- processar números grandes era **mais lento**;
- **contadores limitados** faziam o software rodar "com mais facilidade";
- foguetes teleguiados processam **enorme quantidade de números a grande velocidade** — pesos, velocidades, trajetórias, telemetria.

**Bill Scherlis** (*Carnegie Mellon*): *"Temos que reconhecer que, em termos de software, estamos sempre aproximando a realidade. A engenharia precisa encontrar um ponto de equilíbrio entre o custo de se ter uma contagem mais precisa e a eficiência com que o programa roda."*

## 7. Efeitos inusitados: videogame, música e YouTube

- **Civilization (jogo):** o pacifista **Gandhi tornou-se hostil** — um atributo de agressividade "estourou" (overflow) e inverteu o comportamento.
- **Gangnam Style (Psy):** em **dezembro de 2014**, o clipe **"quebrou" o contador de visitas do YouTube**, que estava programado até **2.147.483.647**.
- **Resposta do YouTube:** atualizou o sistema para suportar **mais de 9 quintilhões de visitantes**.

> ✅ **Conferido:** o novo limite do YouTube passou a ser $2^{63}-1 = 9.223.372.036.854.775.807$ ≈ **9,2 × 10^18** — ou seja, ~**9 quintilhões** (escala curta brasileira: quintilhão = 10^18), coerente com "mais de 9 quintilhões".

## 8. O Bug do Milênio (Y2K)

- Os registros datavam os anos com **apenas os dois últimos dígitos** (ex.: 99 = 1999); a maioria dos sistemas foi atualizada **antes de 1º de janeiro de 2000**.
- **Casos citados:** em **Delaware (EUA)**, **150 máquinas caça-níqueis** pararam; em **Ishikawa (Japão)**, um **equipamento de detecção de radiação** entrou em pane; alguns **sites exibiram "1º de janeiro de 19100"**.

## 9. O problema do ano 2038

- **William Porquet** (programador) avisou, há cerca de 15 anos (≈ ano 2000), sobre a "virada" seguinte.
- **3h14m07s da manhã de terça-feira, 19 de janeiro de 2038** (horário de Greenwich): a contagem de **segundos desde 1º de janeiro de 1970** ultrapassará o **valor máximo dos registradores** — vale dizer, $2^{31}-1$ segundos desde o "tempo zero" Unix.
- **Preocupação:** **softwares antigos** (ex.: redes de distribuição de serviços) e **equipamentos velhos em áreas remotas** — muitos ainda em uso.

> ✅ **Conferido:** $2^{31}-1$ segundos a partir de 1970-01-01T00:00:00Z = **2038-01-19T03:14:07Z** (cálculo verificado em Python) — exatamente a data/hora do artigo: **terça-feira, 19/01/2038, 03:14:07 GMT**.

## 10. Segundos bissextos — hora astronômica × hora atômica

- **Markus Kuhn** (Universidade de **Cambridge**, Grã-Bretanha): seria adicionado um **segundo extra em junho de 2015** para corrigir a **discrepância entre a hora astronômica** (rotação da Terra) **e a hora atômica** (relógios de alta precisão).
- A **rotação terrestre desacelera** gradualmente; eventos geológicos, como **terremotos**, alteram a velocidade — por isso o acréscimo varia.
- O **último segundo bissexto (2012)** já **deixou muitos computadores em pane**.

## 11. Lições do artigo e conexão com a disciplina

1. **Tipos têm faixas (Aula 04):** o tipo define a faixa de valores e as operações — ex.: `int` em Java vai de −2.147.483.648 a 2.147.483.647. Escolher o tipo certo é decisão de **projeto**, não detalhe.
2. **Precisão × eficiência é um trade-off (Aula 03):** como diz Scherlis, há um equilíbrio entre custo de contagem mais precisa e eficiência da execução — o mesmo tipo de conflito visto em compilação × interpretação e confiabilidade × custo.
3. **Confiabilidade (Aula 02):** em sistemas críticos (aviação, espaço, energia, saúde), validar **limites de dados** é requisito de confiabilidade — falhas de faixa não são detectadas por léxico, sintaxe ou semântica do código, e sim por **testes e projeto de dados**.
4. **Escopo temporal:** softwares antigos continuam em operação por décadas (2038, Y2K) — a escolha de hoje vira problema de manutenção amanhã.

## 12. Referência

- BARANIUK, C. *As falhas numéricas que podem causar desastres.* BBC News Brasil / BBC Future, 14 maio 2015. Disponível em: https://www.bbc.com/portuguese/noticias/2015/05/150513_vert_fut_bug_digital_ml (original: http://www.bbc.com/future/story/20150505-the-numbers-that-lead-to-disaster). Acesso conforme leitura da disciplina (Aula 04).