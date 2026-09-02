# Paradigmas de Linguagem de Programação — 01 · Apresentação

> **Fonte:** Slides *Paradigmas de Linguagens de Programação — Apresentação* (extração de texto em `/tmp/notas_faculdade/pdfs/Aula_01_-_Paradigmas_de_Linguagem_de_Programação_-_Apresentação.txt`), disciplina ministrada pelo Prof. Maurício Aldenor Souza dos Santos (UNAMA — Ciência da Computação / Análise e Desenvolvimento de Sistemas).
> **Escopo:** Identificação e contatos do professor e da instituição; NTEC e bolsas; ementa e objetivos da disciplina; bibliografia básica e complementar; Seção 1.1 — razões para estudar conceitos de linguagens de programação; atividade inicial; bibliografia de apoio da disciplina.

---

## 1. Identificação do professor

| Item | Dado |
|---|---|
| Nome | Maurício Aldenor Souza dos Santos |
| E-mail institucional | 040601707@prof.unama.br |
| Contato | (91) 99365-1313 (segunda a sexta) |
| Cursos | Ciência da Computação / Análise e Desenvolvimento de Sistemas |
| Instagram Computação UNAMA | https://www.instagram.com/computacaounamabelem |

---

## 2. Informações gerais (UNAMA)

- **Coordenação:** atendimento de segunda a sexta, das 8h às 12h e das 14h às 18h. Não mandar mensagem em finais de semana e feriados — o contato telefônico do professor **não é comercial, é pessoal**.
- **Financeiro:** 4009-3000.
- **WhatsApp CRA** (Central de Relacionamento com o Aluno): 99350-6780.
- **Documentos acadêmicos:** secretaria acadêmica, em frente à biblioteca.
- **Crédito estudantil:** pravaler.com.br.
- A maioria dos problemas é resolvida no **portal discente** (www.unama.br).
- ⚠️ **Atenção:** disciplinas **Híbridas (HBD)** são diferentes de disciplinas **DOL**.

## 3. NTEC — Núcleo de Trabalhabilidade, Empregabilidade e Carreiras

Serviços oferecidos ao aluno e à empresa:

- Análise / assinatura dos **estágios extracurriculares**;
- Suporte a empresa/aluno para **contratação de estagiários**;
- Captação e publicação de **vagas de estágio e emprego**;
- **Consultoria de carreira** individual e personalizada:
  - *Ajuste de currículo*: a psicóloga analisa junto com o aluno e ajusta o currículo, buscando atratividade para o mercado de trabalho;
  - *Preparação para entrevista*: dicas fundamentais para um bom desempenho em entrevista de emprego;
  - *Descubra seu perfil*: teste de personalidade para entender melhor o perfil profissional do aluno.

| Suporte para alunos | Suporte para empresas |
|---|---|
| CARREIRAS@SEREDUCACIONAL.COM | TRABALHABILIDADE@SEREDUCACIONAL.COM |

WhatsApp (acadêmico e administrativo): **(81) 3412-6237**

## 4. Bolsas, intercâmbio e mobilidade

A bolsa de iniciação científica do programa **PIC/PIBIC** concede um desconto de **50%** sobre o valor da mensalidade do curso, com **limite máximo de R$ 400,00 por mês**, pago na forma de **abatimento direto no boleto escolar**.

---

## 5. Ementa da disciplina

> Conceitos de linguagens de programação. Histórico e evolução das linguagens de programação. Linguagem de máquina e interpretadores. Introdução à compilação. Aspectos sintáticos e semânticos de linguagens de programação. Introdução aos Paradigmas de Programação. Linguagens de programação imperativas. Linguagens de programação lógica. Linguagens de programação funcionais. Estudo comparativo de linguagens.

A ementa já anuncia o percurso da disciplina: partir dos conceitos gerais e do **histórico das linguagens** (onde entram FORTRAN, COBOL, ALGOL e demais — tema das Aulas 02 e 03), passar pela **tradução para linguagem de máquina** (compilação/interpretação), pelos **aspectos sintáticos e semânticos**, e chegar aos **paradigmas** — imperativo, lógico e funcional — com estudo comparativo.

## 6. Objetivos da disciplina

- Converter problemas e/ou ideias em **soluções, aplicações e/ou ferramentas computacionais**;
- Conhecer o **processo de desenvolvimento** das linguagens de programação;
- Conhecer as **formas de tradução para linguagem de máquina**;
- **Entender os paradigmas de programação**;
- Prover conhecimentos para **definir o paradigma mais adequado para um projeto**.

### O que é um paradigma de programação?

Embora a definição formal seja construída ao longo do curso, o conceito central pode ser fixado já na apresentação: um **paradigma de programação** é um *modelo, estilo ou filosofia* de como estruturar a solução de problemas em código — define a forma de pensar, organizar e expressar algoritmos. A ementa aponta as **três grandes famílias** estudadas na disciplina:

| Família | Ideia central | Exemplos clássicos |
|---|---|---|
| **Imperativa** | Sequência de comandos que alteram o estado (variáveis) | FORTRAN, COBOL, Pascal, C, C++, Java |
| **Lógica** | Declaração de fatos e regras; computação por dedução | Prolog |
| **Funcional** | Avaliação de funções, sem estado mutável | Lisp |

(Tabela com base na ementa e bibliografia básica da disciplina — SEBESTA; o detalhamento de cada paradigma ocorre nas aulas seguintes.)

---

## 7. Bibliografia da disciplina

### Básica

- SEBESTA, Robert W. **Conceitos de Linguagens de Programação**. 11. edição. Porto Alegre: Bookman, 2018.
- PRATT, Terrence W.; ZELKOWITZ, Martin V. **Programming languages: design and implementation**. New Jersey: Prentice-Hall, 2001.
- VAREJÃO, Flavio. **Linguagens de Programação Java, C, C++ e outras: Conceitos e Técnicas**. CAMPUS, 2003.

### Complementar

- ANSELMO, Fernando. **Aplicando Lógica Orientada a Objetos em Java**. Editora Visual Books. Florianópolis, SC, 2003.
- BRATKO, Ivan. **Prolog: programming for artificial intelligence**. Boston: Addison-Wesley, 2001.
- FÉLIX, Rafael. **Programação Orientada a Objetos**. 1. ed. São Paulo: Pearson, 2017.

---

## 8. 1.1 — Razões para estudar conceitos de linguagens de programação

**Pergunta motivadora:** suponha um grupo de estudantes de diversas áreas — engenharia, economia, computação e saúde — discutindo a importância da programação de computadores para cada uma de suas áreas. Como os estudantes de cada área descreveriam essa importância?

O slide lista **seis razões**:

1. **Aumento da capacidade de expressar ideias** — ex.: aprender línguas estrangeiras (a diversidade de processos mentais favorece o desenvolvimento de software).
2. **Embasamento para escolher linguagens adequadas** — conhecendo uma gama de linguagens, o programador está mais capacitado a escolher a que melhor se adapta ao problema.
3. **Aumento da habilidade para aprender novas linguagens** — ex.: gramática portuguesa (quanto mais você conhece uma linguagem, mais fácil aprender uma segunda; além disso, linguagens de programação são dinâmicas — devemos estar preparados para aprender linguagens diferentes).
4. **Melhor entendimento da importância da implementação** — o melhor entendimento da linguagem leva à melhor habilidade de usá-la de forma inteligente (quais construções escolher), ex.: `se` ou `caso`.
5. **Melhor uso de linguagens já conhecidas** — dificilmente um programador conhece todos os recursos de uma linguagem; estudar os conceitos permite aprender partes desconhecidas.
6. **Avanço geral da computação** — nem sempre as linguagens mais populares são as melhores disponíveis; ex.: **ALGOL 60 × FORTRAN** (ALGOL tinha melhores sentenças e controle, contudo era difícil de ler e entender).

> OBS: talvez, se programadores fossem bem informados, linguagens melhores superassem as piores.

---

## 9. Atividade

- Fazer um **resumo do artigo** *"9 razões para aprender programação"*, disponível em: https://www.brasilcode.com.br/9-razoes-para-aprender-programacao/
- **Escrever na mão!** Pelo menos uma página (30 linhas).
- Enviar pelo **Teams** (apenas a foto ou digitalizado).

---

## 10. Bibliografia de apoio e vídeo da disciplina

Vídeo de apoio (abre o tópico "Motivação e Preliminares"): https://www.youtube.com/watch?v=mHW1Hsqlp6A

| Obra | Editora/Ano | Link (Minha Biblioteca) |
|---|---|---|
| PERKOVIC, Ljubomir. **Introdução à Computação Usando Python — Um Foco no Desenvolvimento de Aplicações** [BV:MB]. 1ª ed. Rio de Janeiro: LTC, 2016 | LTC, 2016 | https://integrada.minhabiblioteca.com.br/#/books/9788521630937/ |
| SEBESTA, Robert W. **Conceitos de Linguagens de Programação** [BV:MB]. 11ª ed. Porto Alegre: Bookman, 2018 | Bookman, 2018 | https://integrada.minhabiblioteca.com.br/#/books/9788582604694/ |
| TUCKER, Allen; NOONAN, Robert. **Linguagens de Programação: Princípios e Paradigmas** [BV:MB]. 2ª ed. Porto Alegre: AMGH, 2014 | AMGH, 2014 | https://integrada.minhabiblioteca.com.br/#/books/9788563308566/ |