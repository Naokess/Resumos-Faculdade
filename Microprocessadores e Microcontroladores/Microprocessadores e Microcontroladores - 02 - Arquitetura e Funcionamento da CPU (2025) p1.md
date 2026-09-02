# Microprocessadores e Microcontroladores — 02 · Arquitetura e Funcionamento da CPU (2025) parte 1

> Fonte: `Microprocessador_CPU_2025_Aula02p1.txt` — slides "Microprocessador (CPU)", Aula 02 (2025), parte 1, Prof. Dr. José Augusto Real
> Escopo: modelos de arquitetura de computadores (Von Neumann, Harvard, híbrida), barramentos (dados, endereços, controle), organização do computador básico, CPU básica (registradores, ULA, UC, DataPath), relógio da CPU, ciclo de instrução (buscar–decodificar–executar), simulador JASPer e comparação Von Neumann × Harvard

---

## O que é um Microprocessador (CPU)?

- São **circuitos integrados** que constituem a **unidade central de processamento (CPU)** de um computador ou dispositivo eletrônico.
- Executam **instruções armazenadas na memória**, processando dados e controlando dispositivos periféricos.
- Tornaram possível a criação de **computadores pessoais**, **dispositivos móveis** e uma infinidade de eletrônicos do cotidiano.

## Organização da aula (roteiro deste deck)

1. Modelos de Arquitetura de Computadores
2. Principais arquiteturas: **Von Neumann, Harvard, Híbrida**
3. Microprocessadores Modernos
4. **GPU**
5. Histórico
6. Arquiteturas **RISC e CISC**
7. Comparando Arquiteturas: **RISC-V, ARM e x86**
8. Métricas de Desempenho de Processadores

---

## Modelos de Arquitetura de Computadores

- Relacionados às **diferentes maneiras como os componentes** de um sistema computacional — CPU, memória e dispositivos de entrada/saída — **são organizados e interconectados**.
- Esses modelos determinam **como as instruções são executadas** e **como os dados são processados e transferidos** dentro do sistema.

---

## Arquitetura de Von Neumann

### Vantagens do modelo Von Neumann

| Vantagem | Descrição |
|----------|-----------|
| **Simplicidade de projeto** | Há uma única memória para dados e instruções → design de hardware mais simples → menores custos de fabricação |
| **Flexibilidade de programação** | Programas podem ser facilmente modificados (instruções e dados na mesma memória) — facilita tarefas como a **automodificação de código** |
| **Uso de recursos de memória** | Apenas uma unidade de memória é necessária → economia de espaço físico e custos |
| **Simplicidade do barramento** | O mesmo barramento é utilizado para acessar dados e instruções |

### Desvantagens do modelo Von Neumann

- **Gargalo de Von Neumann:** dados e instruções compartilham o mesmo barramento → o sistema fica limitado pela velocidade de transferência de dados.
- **Segurança:** misturar instruções e dados na mesma memória pode introduzir vulnerabilidades, como a **execução acidental de dados como se fossem código**.
- **Eficiência:** quando a execução rápida de instruções é crucial, é menos eficiente, pois é preciso **alternar constantemente entre leitura de dados e de instruções**.

### Características da arquitetura de Von Neumann

1. **Natureza das informações:** dados e instruções são de **mesma natureza**;
2. **Memória única:** dados e instruções compartilham a mesma memória; existe um registrador que discrimina dados e instruções — o **Contador de Programas (PC)**;
3. **Barramento único:** nele trafegam dados e instruções → causa o **Gargalo de Von Neumann**;
4. **Execução sequencial:** instruções são lidas e executadas uma após a outra (salvo desvios condicionais);
5. **Unidade de controle (UC):** responsável por buscar instruções na memória, decodificá-las e executá-las;
6. **Aplicação:** é a arquitetura **mais utilizada nos computadores pessoais**.

### Memória e dispositivos E/S

- **Conteúdo:** Dados; e Conteúdo: Instruções e Dados.
- A memória é organizada em **células**; os dispositivos de E/S têm **portas**.
- Acesso: células da memória e **portas de entrada e saída** (as linhas de endereço também endereçam as portas de E/S).

---

## Barramentos do Processador

### Dados
- Fornecem um **caminho para a transferência de dados** entre os módulos do sistema.
- Tipicamente **32, 64 ou 128 linhas** (largura do barramento).
- Exemplo dado nos slides: se o barramento de dados tem largura de **8 bits** e cada instrução tem tamanho de **16 bits**, o processador terá que **acessar duas vezes o módulo de memória em cada ciclo de instrução**.

$$16\ \text{bits} \div 8\ \text{bits} = 2\ \text{acessos por ciclo}$$ ✅ (conferido: instrução de 16 bits ÷ barramento de 8 bits = 2 acessos)

- Normalmente o barramento de dados é **bidirecional**.

### Endereços
- Utilizadas para **designar a fonte ou o destino** dos dados transferidos.
- A **largura** do barramento de endereços determina a **capacidade máxima de memória do sistema**.
- Em geral, as linhas de endereço também são empregadas para **endereçar as portas de E/S**.
- Tipicamente as linhas de endereço são **unidirecionais**.

### Controle
- Usadas para **controlar o acesso e a utilização** das linhas de dados e de endereço.
- Como as linhas de dados e endereço são compartilhadas por todos os componentes, deve existir uma maneira de controlar sua utilização (memória ou E/S?).
- Linhas de controle típicas incluem comandos para:

| # | Comando |
|---|---------|
| 1 | Escrita na memória |
| 2 | Leitura de memória |
| 3 | Escrita em porta de E/S |
| 4 | Leitura em porta de E/S |
| 5 | Confirmação de transferência de dados |
| 6 | Requisição do barramento |
| 7 | Concessão do barramento |
| 8 | Requisição de interrupção |
| 9 | Confirmação de interrupção |
| 10 | Relógio |
| 11 | Inicialização |

---

## Organização de um Computador Básico

```
        ┌────────────────┐        ┌────────────────┐        ┌────────────────┐
        │      CPU       │        │    Memória     │        │ Dispositivos   │
        │ (trata info da │◄──────►│ (armazena      │◄──────►│ de Entrada e   │
        │  memória)      │ barram.│  programas e   │ barram.│ Saída (mundo   │
        └────────────────┘        │  dados)        │        │ externo)       │
                                  └────────────────┘        └────────────────┘
        ┌─────────────────────────────────────────────────────────────────┐
        │          Barramentos externos (via de comunicação de           │
        │          alto desempenho por onde circulam os dados)            │
        └─────────────────────────────────────────────────────────────────┘
```

- **Unidade Central de Processamento (CPU):** responsável pelo tratamento das informações armazenadas em memória (programas em código de máquina e dados).
- **Memória:** responsável pela armazenagem dos programas e dos dados.
- **Dispositivos de Entrada e Saída:** responsáveis pelas entradas e saídas de dados do computador, ou seja, pelas **interações entre o computador e o mundo externo**.
- **Barramentos Externos:** via de comunicação de **alto desempenho** por onde circulam os dados tratados pelo computador.

---

## CPU Básica — Principais Componentes

Diagrama de blocos descrito nos slides (registradores e funções):

```
        ┌──────────────────────────────────────────────────────┐
        │                      CPU                              │
        │                                                       │
        │   PC ──► endereço da próxima instrução                │
        │   IR ──► instrução em execução                        │
        │   SP ──► topo da pilha de dados                       │
        │   Registradores de propósito geral (rascunho da ULA)  │
        │   ULA ──► operações aritméticas e lógicas             │
        │   Registrador de estado (flags) ──► característica     │
        │            do último resultado da ULA                 │
        │   UC ──► gera as ações para executar a instrução      │
        │   MAR ──► controla o barramento de endereços          │
        │   MBR ──► controla o barramento de dados              │
        └──────────────────────────────────────────────────────┘
```

| Registrador/Componente | Função |
|------------------------|--------|
| **PC** (Contador de Programa) | Registrador que aponta para o endereço de memória da **próxima instrução a ser executada** |
| **IR** (Registrador de Instrução) | Armazena a instrução que está sendo **executada no momento** |
| **SP** (Stack Pointer) | Registrador que aponta para o **topo da pilha de dados** |
| **Registradores de propósito geral** | Usados como **memória de rascunho da ULA**; armazenam temporariamente somente dados |
| **ULA (ALU)** | Realiza as **operações aritméticas e lógicas** no processador |
| **Registrador de estado (flags)** | Seus bits informam a **característica do último resultado** obtido na operação na ULA |
| **UC** (Unidade de Controle) | Unidade do processador que possui a função de **gerar as ações para a execução de uma instrução**; inclui as funções de **busca e decodificação** |
| **MAR** | Controla o **barramento de endereços** (entrada/saída de informações do processador) |
| **MBR** | Controla o **barramento de dados** (entrada/saída de informações do processador) |

**DataPath** — representa o conjunto: **ULA + Registradores + Barramentos Internos**.

> Slides também trazem: "Conjunto de Registradores/Funções da ULA" e "Exemplo: Processador 8086".

---

## Relógio da CPU

- O relógio (**clock**) da CPU é um **sinal eletrônico que sincroniza todas as operações internas** do processador.
- Define a **velocidade com que a CPU executa instruções** e realiza operações.

**Unidades de medida da frequência** ($f = 1/T$, onde $T$ é o período):

$$f = \frac{1}{T}$$

- $1\ \text{Hertz (Hz)} = 1$ ciclo por segundo
- $10^6\ \text{Hz} = 1\ \text{MHz}$
- $10^9\ \text{Hz} = 1\ \text{GHz}$
- Exemplo dos slides: a frequência do processador **i9-14900KS pode alcançar 6,2 GHz**.

### Relógio da CPU: observações

Quanto mais alta a frequência do clock:
- **Mais geração de calor** — aumenta significativamente a geração de calor nos processadores;
- **Consumo energético maior** — eleva o consumo de energia, impactando a eficiência dos dispositivos;
- **Limitações físicas dos materiais** — impõem um limite prático para a velocidade máxima dos processadores.

- O aumento do clock (**overclocking**) melhora o desempenho, mas possui **limitações físicas** que determinam um limite máximo.
- **Os desempenhos entre processadores não podem ser comparados utilizando-se apenas a frequência do relógio** (por quê? — execução por ciclo, arquitetura e IPC diferem entre modelos).
- Os processadores modernos podem **aumentar ou diminuir a frequência do relógio** quando necessário.
- Slide "Clock e a memória" e "Instruções e ciclo de relógio: x86": em determinadas arquiteturas, **uma instrução é executada em vários ciclos de relógio**.

---

## CPU: como uma instrução é executada?

Os processadores baseados em uma máquina de Von Neumann realizam a operação conhecida como **Ciclo de Instrução**:

```
        Buscar ────► Decodificar ────► Executar
        (Fetch)      (Decode)          (Execute)
        "fetch-decode-execute"
```

O ciclo consiste em:
1. **Apanhar a próxima instrução** e armazená-la no registrador de instruções (**IR**);
2. **Incrementar o contador de programa (PC)** para apontar para a próxima instrução;
3. **Decodificar a instrução**, isto é, determinar o tipo de instrução;
4. Se a instrução utiliza posição de memória, **calcular a nova posição**:
   - Gerar novos **ciclos de máquina** para apanhar esses dados e armazená-los nos registradores; ou
   - **Buscar dados nos registradores da CPU**;
5. **Executar a instrução**;
6. **Voltar ao passo inicial**.

### Simulador JASPer

- **JASPer** é um pacote de aprendizagem auxiliado por computador que visa **ensinar fundamentos de processador**.
- É **totalmente livre** para download e utilização.
- Apresenta uma **CPU hipotética simples** como uma exibição animada dos registradores e caminhos de dados (**DataPath**) associados, permitindo examinar as atividades do processador na execução das instruções de máquina.

---

## Modelo Harvard

**Separação de memória:** memória **separada para instruções e dados**.

**Vantagem geral:** maior eficiência e desempenho em certas aplicações.

### Vantagens do modelo de Harvard
- **Velocidade:** memórias separadas para dados e instruções podem ser **acessadas simultaneamente** → maior velocidade de processamento.
- **Eficiência:** não há necessidade de alternar entre a leitura de dados e de instruções → maior eficiência em certos tipos de aplicações.
- **Segurança:** a **separação física** de dados e instruções minimiza o risco de dados serem executados como código.

### Desvantagens do modelo de Harvard
- **Complexidade de design:** duas memórias separadas e barramentos distintos tornam o hardware mais complexo e caro.
- **Flexibilidade reduzida:** com as memórias separadas, a capacidade de **modificar programas em tempo real** pode ser limitada em comparação com Von Neumann.
- **Custo:** a duplicação de memórias e barramentos aumenta custo e consumo de energia.

---

## Principais características: Von Neumann × Harvard

| Von Neumann | Harvard |
|-------------|---------|
| Programas e dados compartilham o **mesmo espaço de memória** | **Memória separada** para instruções e dados |
| **Um único barramento** para acessar memória → pode haver gargalo (*bottleneck*) quando dados e instruções precisam ser acessados simultaneamente | **Barramentos separados** para instruções e dados → acesso simultâneo e mais rápido |
| Pode ser **mais lento** devido ao gargalo do compartilhamento do barramento de memória | Tipicamente **mais rápido** (lê instruções e dados ao mesmo tempo) |
| Amplamente adotado em sistemas de **propósito geral** | Mais eficiente, **comum em sistemas de tempo real e microcontroladores** |
| Mais simples; **menor custo** de design e implementação | Mais complexo; exige a **gestão de dois conjuntos** de memórias e barramentos |

## Evolução dos modelos

```
   Modelo Von Neumann          Modelo Harvard              Modelos Modernos
   (arquitetura clássica,      (arquitetura com memória    (sistemas híbridos:
    memória única)              separada p/ instruções      versões aprimoradas
                                e dados)                    com barramentos
                                                            de sistema)
           1                           2                         3
```

- **1 → 2:** do modelo clássico de memória única (Von Neumann) para a separação completa de memórias (Harvard).
- **3:** os **modelos modernos** são **sistemas híbridos** — versões aprimoradas de Von Neumann **com barramentos de sistema**.

---

## Atividade (dos slides)

- Pesquisar na internet os **sistemas computacionais comerciais** que são da arquitetura **Von Neumann**.
- Fazer o mesmo para a arquitetura **Harvard**.
- Refletir: o que foi observado na pesquisa? Por que isso acontece?

*(Resposta esperada na discussão: a maioria dos computadores pessoais usa Von Neumann/Híbrido, enquanto microcontroladores e sistemas embarcados adotam Harvard — eficiência e acesso simultâneo.)*