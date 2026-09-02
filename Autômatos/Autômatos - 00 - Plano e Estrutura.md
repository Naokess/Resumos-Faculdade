# Autômatos — 00 · Plano e Estrutura

> Fonte: `Aula_0_-_Plano_e_Estrutura_-_Automatos.txt` (33 slides) — deck de abertura de "Linguagens Formais e Autômatos", Prof. Dr. Diego Abreu, Belém, 24 de Agosto de 2026
> Escopo: apresentação da disciplina, ementa, competências, metodologia, avaliação, bibliografia e cronograma — apenas o que consta no deck

---

## Visão geral do deck

| Bloco | Assunto | Slides |
| ----- | ------- | ------ |
| A | Apresentação do professor | 3 |
| B | Roteiro e contexto da disciplina no curso | 4–7 |
| C | Ementa | 8 |
| D | Estrutura e competências específicas | 9–10 |
| E | Conteúdo programático | 11 |
| F | Metodologia de ensino | 12–17 |
| G | Horário | 18 |
| H | Avaliação — frequência e atestado | 19–20 |
| I | Avaliação — notas, 2ª chamada e pontuação | 21–23 |
| J | Histórico de turmas anteriores e exemplos de provas | 24–26 |
| K | Bibliografia / conteúdo recomendado | 27–28 |
| L | Acessos (Unama, Teams, WhatsApp) | 29–31 |
| M | Contatos do professor e cronograma | 32–33 |

---

## A. Apresentação e contexto

**Professor:** Prof. Dr. Diego Abreu
- Engenheiro da Computação (UFPA / TU DUBLIN)
- Mestre em Ciência da Computação (PPGCC-UFPA)
- Doutor em Ciência da Computação (PPGCC-UFPA)
- Analista Sênior na RNP; áreas de atuação: 5G, IA, Segurança, Comunicação e Computação Quântica
- Contato: <https://www.linkedin.com/in/abreudiego>

**Roteiro da aula (4):** Apresentação da Disciplina · Regras do Jogo · Metodologia Ubíqua
**Contexto (5–7):** disciplina ao final do curso — "Estamos Quase no Final!"

## B. Ementa da disciplina (slide 8)

- Alfabetos e linguagens
- Linguagens, gramáticas e expressões regulares, autômatos finitos
- Linguagens e gramáticas livre do contexto e autômatos de pilha
- Propriedades das Linguagens de Livre Contexto
- Linguagens sensíveis ao contexto
- Estudos de Casos

## C. Competências específicas (slide 10)

- Aprender a distinguir os diversos tipos de linguagens formais e seus **reconhecedores**
- Ser capaz de **projetar linguagens e gramáticas** para representação/formalização de processos
- Ser capaz de **especificar reconhecedores** para linguagens que se apresentem
- Ser capaz de recorrer à **literatura especializada** para conhecimento adicional

## D. Metodologia de ensino (slides 12–17)

- **Aulas Presenciais** — realizadas de forma síncrona e mediada; mediação por diferentes ferramentas e estratégias (atividades teóricas e/ou práticas)
- **Aulas Teóricas** — slides, conteúdos, material e fórum no Teams; participação em aula; anotações no caderno = **visto do professor**
- **Aulas Práticas** — ferramentas, trabalhos, apresentações; ferramenta citada: *Automata Lab* (<https://diegoabreuswb.github.io/automata-lab/>)

## E. Horário (slide 18)

**Segundas-feiras, das 18:30 às 21:10.**

## F. Avaliação

### Frequência (slides 19–20)
- Chamada às **19:30** → horário máximo de chegada no dia da prova
- Responder a chamada e assinar a lista; atrasado → assinar a lista e verificar a chamada com o professor ao final da aula
- Falta → enviar **comprovante da justificativa por email** ao professor
- **Atestado médico não autoriza abono automático** da falta; deve conter: nome completo do aluno, identificação do médico com CRM, carimbo, data e tempo de afastamento (muitas vezes exigem o **CID**); o professor anexa o atestado no sistema da Unama, que é avaliado e pode abonar as faltas
- Prazo: **05 dias** após o dia da falta

### Notas (slide 21)
| Média Parcial | Situação |
| ------------- | -------- |
| $\geq 7{,}0$ | **APROVADO** |
| $\geq 4{,}0$ e $< 7{,}0$ | **AVALIAÇÃO FINAL** |
| $< 4{,}0$ | **REPROVADO** |

- Frequência mínima obrigatória: **75%** da carga horária prevista
- **Avaliação Final:** Média Final = média aritmética simples entre Média Parcial e a Nota da Avaliação Final
  - Média Final $\geq 5{,}0$ → **APROVADO**; Média Final $< 5{,}0$ → **REPROVADO**

### 2ª chamada (slide 22)
- Só existe **uma** 2ª chamada; conteúdo: 1ª e 2ª avaliação; quando → ver cronograma; como pedir → direto com o **coordenador do curso**

### Prova e pontuação (slide 23)
- **1ª Avaliação:** Prova **8 pts** — 10 questões (6 subjetivas valendo 1 pt + 4 objetivas valendo 0,5 pt) ✅ (conferido: 6×1 + 4×0,5 = 8) + **Trabalho: 2 pts** + Pontuação Extra (x pts — trabalhos/atividades realizados, atividades em sala "visto", trabalhos entregues pelo Teams)
- **2ª Avaliação:** **10 pts** — 10 questões subjetivas + Pontuação Extra (x pts)

### Turmas anteriores (slide 24)
**86%** e **91%** de aprovação nas turmas anteriores. Slides 25–26: exemplos de provas.

## G. Bibliografia / conteúdo recomendado (slides 27–28)

1. RAMOS, M. V. M.; NETO, J. J.; VEGA, I. S. *Linguagens Formais: Teoria, Modelagem e Implementação*. Porto Alegre: Bookman, **2009**.
2. MENEZES, P. B. *Linguagens Formais e Autômatos*. 6ª edição. Porto Alegre: Bookman, **2011**.
3. SIPSER, Michael. *Introdução à Teoria da Computação*. 2ª edição. São Paulo: Cengage Learning – Pioneira, **2007**.
4. HOPCROFT, J. E.; ULLMAN, J. D.; MOTWANI, R. *Introdução à Teoria de Autômatos, Linguagens e Computação*. 2ª edição. Rio de Janeiro: Elsevier, **2002**.
5. LEWIS, H. R.; PAPPADIMITRIOU, C. H. *Elements of the Theory of Computation*. Englewood Cliffs: Prentice-Hall, **1981**.
6. SHIELDS, M. W. *An Introduction to Automata Theory*. Oxford: Blackwell Scientific Publications, **1987**.
7. SALOMA, A. *Formal Languages*. New York: Academic Press, **1973**.

Complemento: livros + slides de referência disponíveis no **Teams**.

## H. Acessos

- **Sistema da Unama (29):** verificar acesso e turma correta; monitorar frequência, plano de aula e notas
- **Teams (30):** verificar acesso e turma; monitorar trabalhos assíncronos, atividades de aula, arquivos/slides, material híbrido e prévia das notas
- **Grupo do WhatsApp (31):** avisos, slides, etc.

## I. Contato e cronograma

- **Contato do professor (32):** chat do Teams
- **Cronograma de aulas (33):** apresentado no slide — **sujeito a mudanças** (atenção destacada no deck)

---

*Nota: os slides 9 (Estrutura da Disciplina), 11 (Conteúdo Programático) e 33 (Cronograma) têm o conteúdo em figuras/imagens — a extração de texto reteve apenas os títulos.*