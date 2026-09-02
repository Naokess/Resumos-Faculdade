# Microprocessadores e Microcontroladores — 03 · Arquitetura e Funcionamento da CPU (2025) parte 2

> Fonte: `Microprocessador_CPU_2025_Aula02p2.txt` — slides "Microprocessador (CPU)", Aula 02 (2025), parte 2, Prof. Dr. José Augusto Real
> Escopo: continuação — aplicações das arquiteturas atuais, paralelismo (pipeline, superescalar, multinúcleos, threads), núcleos P/E, NPU, clock dinâmico (Turbo Boost / Precision Boost), memória cache (3D V-Cache, Smart Cache), TDP, GPU/APU, litografia, wafer e binning, arquiteturas RISC × CISC, ISA, comparação RISC-V/ARM/x86 e o futuro dos microprocessadores

---

## Introdução: principais características dos microprocessadores atuais

Os microprocessadores modernos representam a evolução de **décadas de avanços na microeletrônica**, incorporando recursos que aumentam desempenho, eficiência energética e versatilidade — de dispositivos móveis a supercomputadores:

- **Paralelismo de instrução e de processadores**;
- **Frequência de operação dinâmica**;
- **Caches otimizados (L1, L2, L3)**;
- **Processos de fabricação avançados (litografia)**;
- **Baixo consumo de energia**;
- **GPU e interfaces de I/O no mesmo chip**.

## Aplicações das arquiteturas atuais

| Categoria | Arquitetura usada |
|-----------|-------------------|
| **Microprocessadores de propósito geral** | Modelos de arquitetura fundamentais para o design; o modelo de **Von Neumann é predominante** (mais especificamente a **híbrida**) |
| **Microcontroladores** (sistemas embarcados) | O modelo **Harvard é amplamente utilizado** — resulta em desempenho superior e maior confiabilidade se comparado ao de Von Neumann |
| **Servidores** (computadores de alto desempenho) | **Versões modernizadas** dos modelos: múltiplos processadores, alta capacidade de armazenamento, redes de comunicação de alta velocidade, etc. |

---

## Paralelismo de Instrução

### Pipeline
Técnica de paralelismo de instrução que sobrepõe as etapas de execução de instruções consecutivas (enquanto uma instrução é executada, a próxima já está sendo buscada/decodificada).

### Superescalar
Arquitetura com **múltiplas unidades de execução**, capaz de emitir e executar **mais de uma instrução por ciclo de clock**.

## Paralelismo de Processadores — Multinúcleos

Os processadores modernos não possuem apenas **um núcleo de processamento**, mas sim **múltiplos núcleos em um único chip** (paralelismo de processadores). Isso permite que várias tarefas sejam executadas **simultaneamente**, melhorando o desempenho geral.

### Arquitetura de núcleos e threads

| Conceito | Descrição |
|----------|-----------|
| **Múltiplos núcleos** | Vários núcleos de processamento em um único chip |
| **Threads e multithreading** | Cada núcleo pode executar uma ou mais **threads** (sequências de instruções ordenadas). O **multithreading** permite que um único núcleo **alterne rapidamente entre diferentes threads**, simulando uma execução paralela |

**Exemplos dos slides:**

| Processador | Núcleos | Threads |
|-------------|---------|---------|
| Intel **i9-14900K** | 24 núcleos | 32 threads |
| AMD **Ryzen 9 9950X3D** | 16 núcleos | 32 threads |

$\frac{32\ \text{threads}}{16\ \text{núcleos}} = 2$ threads por núcleo ✅ (conferido para o Ryzen 9 9950X3D; os processadores pessoais Intel e AMD de uso pessoal possuem geralmente **2 threads por núcleo**)

> Obs.: na Aula 01 o mesmo modelo (Ryzen 9 9950X3D) aparece com "12 núcleos e 24 threads" — os slides divergem entre si.

### Núcleos de alto desempenho e eficiência (P-Cores / E-Cores)

Algumas CPUs combinam núcleos de alto desempenho com núcleos de baixo consumo, permitindo que tarefas menos exigentes sejam processadas de forma mais eficiente.

| Tipo | Características | Aplicação |
|------|-----------------|-----------|
| **Núcleos P (Performance)** | Maior capacidade de processamento por núcleo; geralmente consomem **mais energia** que os núcleos E | jogos, processamento gráfico etc. |
| **Núcleos E (Eficiência)** | Consomem **menos energia**, mais eficientes para tarefas do dia a dia | navegação na web, edição de texto, reprodução de mídia etc. |

Os processadores atuais **otimizam o desempenho geral do sistema**, liberando os núcleos P para tarefas mais exigentes quando necessário.

## NPU (Neural Processing Unit)

- É um **núcleo especializado para executar algoritmos de inteligência artificial**; pode existir em chips auxiliares.
- As NPUs são dedicadas a operações matemáticas usadas em **redes neurais**: multiplicações de matrizes, convoluções, transformadas, operações vetoriais e tensoriais.

**Exemplos:**

| Fabricante | Modelos |
|------------|---------|
| **Intel** | Core Ultra 7 155H e Core Ultra 9 185H; núcleo **Lunar Lake** (~45 TOPS na NPU) |
| **AMD** | Ryzen 9 7940HS, Ryzen 7 7840HS e Ryzen 5 7640HS; **AMD Ryzen AI 300** (Strix Point, 2024/2025) |

---

## Frequência e desempenho

### 1. Clock (frequência)
- A frequência de relógio ($f$), ou frequência de clock do processador, é expressa em **Hz** e determina o tempo de um ciclo de operação:

$$T = \frac{1}{f}$$

- Em determinadas arquiteturas, **uma instrução é executada em vários ciclos**.
- Quanto maior a frequência, maior o desempenho potencial do chip. A métrica evoluiu de **centenas de kHz** nos primeiros processadores para os atuais **GHz**.

### 2. Overclocking
- Capacidade de **aumentar a frequência acima do padrão estabelecido pelo fabricante**.
- Pode melhorar o desempenho, mas **requer um sistema de resfriamento mais robusto** para evitar danos por superaquecimento.

### 3. Turbo Boost / Precision Boost
- Tecnologias que **aumentam dinamicamente a frequência de clock** quando o sistema exige alto desempenho, mantendo-se dentro de **limites seguros de temperatura e consumo de energia**.

### Turbo Boost (Intel)
- Aumenta **automaticamente a frequência de operação de um ou mais núcleos**, a partir da frequência base dos núcleos.
- A variação depende da **demanda extra de desempenho**; as **condições térmicas e energéticas** não podem sair dos limites estabelecidos.

### Precision Boost (AMD)
- Semelhante ao Turbo Boost da Intel: **Precision Boost e Precision Boost 2** buscam aumentar dinamicamente a frequência dos processadores **Ryzen**, adaptando-a à carga de trabalho e às condições térmicas/energéticas.

> **Obs. PL1/PL2:** são **limites de potência** definidos pelo fabricante que, quando alcançados, fazem a frequência cair para o **valor base**.

---

## Memória Cache

1. **Acesso rápido a dados:** a cache é uma pequena quantidade de **memória de alta velocidade integrada ao processador**, permitindo acesso rápido aos dados necessários ao processamento.
2. **Níveis de cache:** os processadores podem ter **L1, L2, L3** (e, raramente, **L4**), cada um com capacidades e velocidades distintas — usada para **reduzir o tempo médio de acesso**.
3. **Algoritmos de cache:** algoritmos específicos determinam **quais dados armazenar** em cada nível, otimizando o desempenho.

### 3D V-Cache (AMD)
- **Problema:** raramente existem processadores com grandes quantidades de cache, especialmente em **L1 e L2**. Somente a **cache L3 (memória compartilhada)** possui maior quantidade — ex.: **Ryzen 7 5800X com 32 MB**.
- **Solução (AMD):** tecnologia **3D V-Cache** viabiliza maiores quantidades de cache na **mesma área do processador**: empilha sobre o chip uma **memória cache adicional** com grandes quantidades de memória, comunicando-se com os núcleos por tecnologias de conexão tipo **C4, Micro Bump e Hybrid Bond**, resultando em grande densidade de pontos de contato.
- Vídeo nos slides: https://youtu.be/tp4Xchem6Ro

### Comparação Intel × AMD (cache L3)
- Na **Smart Cache** (Intel), o controlador de cache **aloca dinamicamente a capacidade do L3** para os núcleos que realmente precisam — evita o problema de **fragmentação** que pode acontecer nos blocos armazenados na cache L3 dos processadores da AMD.

---

## Consumo de Energia e Dissipação de Calor — TDP

- **TDP (Thermal Design Power):** medida em **watts** que indica a **quantidade máxima de calor que o processador pode dissipar**, informando aos fabricantes de computadores o nível de **resfriamento necessário**.
- **Relação com consumo:** embora o TDP não seja uma medida exata do consumo de energia, ele geralmente indica o nível de energia que o processador pode demandar, especialmente em **cargas de trabalho intensas**.
- **Importância do resfriamento:** um sistema de resfriamento inadequado pode levar ao **superaquecimento da CPU**, causando **danos permanentes** — o TDP é fator crucial no projeto de computadores e dispositivos.

---

## GPU — Graphics Processing Unit

### GPU externa — placa gráfica de alta performance: NVIDIA GeForce RTX 5090

| Característica | Valor |
|----------------|-------|
| Memória | **32 GB GDDR7** |
| Núcleos | **21.760 núcleos CUDA** (Compute Unified Device Architecture) |
| Velocidade da memória | **28 Gbps** |
| Perfil | núcleos semelhantes aos da CPU, porém mais simples e especializados em **paralelismo massivo**; ideal para **jogos em 4K** e aplicações de alta performance |

**Recursos avançados:**
- **Ray Tracing:** traça o caminho dos raios de luz partindo da câmera (ou do olho do observador) em direção à cena; cada raio interage com os objetos — pode **refletir, refratar ou ser absorvido** — gerando imagens mais realistas.
- **DLSS (Deep Learning Super Sampling):** técnica de renderização baseada em **IA** que renderiza em uma **resolução menor e usa IA para aumentar a resolução**; entrega mais FPS e qualidade visual elevada em jogos modernos (uma rede neural é treinada para obter a resolução mais alta de saída).

### CPU e GPU integrada (APU — Accelerated Processing Unit)

| Aspecto | Descrição |
|---------|-----------|
| **Processamento gráfico integrado** | Muitos processadores modernos possuem uma **GPU integrada ao mesmo chip**, permitindo tarefas gráficas sem placa de vídeo dedicada |
| **Vantagens da GPU integrada** | Economia de **espaço**, menor **consumo de energia** e **custos mais acessíveis** — solução adequada para usuários domésticos e portáteis |
| **Desempenho gráfico avançado** | Usuários que demandam mais (jogadores, profissionais de design) preferem uma **placa de vídeo dedicada**, com capacidades gráficas superiores à GPU integrada |

---

## Litografia do processador (fabricação de chips)

- A **litografia** é parte do processo de construção dos componentes internos do processador; é a técnica que permite que **milhares de transistores sejam colocados em um único chip**.
- Exemplos (processadores atuais):

| Processo | Tecnologia |
|----------|------------|
| **Intel 4** | ~7 nm equivalentes |
| **Intel 20A** | 2 nm |
| **AMD/TSMC** | 3 nm em chips de última geração |
| **Apple M3** | 3 nm |

- Quanto **menor a litografia**, **menor o consumo de energia** e **maior o desempenho** (o clock pode ser aumentado).

### Wafer e Binning

- Os processadores são produzidos em **placas de silício denominadas wafers** (com centenas de chips individuais).
- **Cada chip é testado** para verificar se todos os núcleos e funções funcionam dentro das especificações (frequência máxima, consumo, estabilidade térmica etc.).
- Caso o chip **não atinja o desempenho máximo** (ex.: um Intel Core i9 que deveria ter 8 núcleos a 5,2 GHz, mas só 6 núcleos passam no teste ou não atingem a frequência), ele é **desativado parcialmente e vendido como modelo inferior** (ex.: i7 ou i5).
- Observações:
  - CPUs, GPUs e APUs podem ser fruto de **binning**;
  - Processadores de **linha inferior não são sempre fruto de binning**;
  - O objetivo é **diminuir as perdas sem comprometer o desempenho**, utilizando chips reaproveitados em linhas inferiores (ex.: i9 → i7 ou i5).

---

## Modelos com base no conjunto de instruções: CISC e RISC

O design de microprocessadores pode variar significativamente com base no **conjunto de instruções** utilizado. Em geral, existem duas abordagens principais:

- **CISC** — *Complex Instruction Set Computer*;
- **RISC** — *Reduced Instruction Set Computer*.

- A arquitetura **RISC** representa uma inovação significativa: pela **simplificação do conjunto de instruções**, busca alcançar **melhor desempenho** para as CPUs.
- A arquitetura **CISC** prioriza a **facilidade de programação em detrimento do desempenho**.
- Ambas buscam reduzir o **gap semântico**: a distância existente entre o **problema no mundo real** e o **modelo abstrato construído** (linguagem de alto nível vs. linguagem de máquina).

### Implementação: hardware interpretador × hardware decodificador

```
        CISC:      Hardware + software interpretador
        RISC:      Hardware decodificador (hardwired)
```

### Principais características das arquiteturas RISC

| Característica | Descrição |
|----------------|-----------|
| **Conjunto de instruções limitado** | Instruções simples e limitadas, com o objetivo de executá-las rapidamente |
| **Execução em um ciclo de clock** | A maioria das instruções RISC é executada em **um único ciclo de relógio**, após as fases de busca e decodificação |
| **Implementação hardwired** | Instruções simples implementadas de forma **hardwired** — ao contrário das arquiteturas CISC, que utilizam **microprogramação** |

### Aplicações práticas (atuais) das arquiteturas RISC e CISC

| RISC | CISC |
|------|------|
| **ARM** (Advanced RISC Machine): Qualcomm **Snapdragon** (smartphones e dispositivos móveis); **Apple M1 e M2** (computadores e tablets Apple); **Cortex-A Series** (dispositivos embarcados e sistemas integrados) | **x86**: Intel **Core i9 e i7** (desktop e laptops); **AMD Ryzen** (desktop e servidores); **Intel Atom** (dispositivos móveis e sistemas embarcados) |
| **RISC-V**: ex. **SiFive Freedom U540** (sistemas de computação e desenvolvimento) | **x86-64 (ou AMD64)**: Intel **Xeon** (servidores e workstations); AMD **EPYC** (servidores de alto desempenho) |

---

## ISA — Instruction Set Architecture

- **Definição:** a arquitetura do conjunto de instruções é o **conjunto de instruções de linguagem de máquina universal** que todos os processadores de uma mesma família devem seguir.
- Um programa escrito para um determinado ISA **deve funcionar em qualquer CPU compatível**, independentemente do fabricante ou de como foi implementado internamente.
- Dois ou mais processadores do **mesmo conjunto de instruções não necessariamente possuem a mesma microarquitetura** — ex.: o Core i9 e o AMD Ryzen usam o ISA **x86-64**, porém a forma como executam é **distinta**.

### Processadores de mesma ISA
- Compartilham o mesmo conjunto de instruções: **softwares compilados para um processador rodam em outro da mesma arquitetura sem ser reescritos**.
- Podem ter diferenças internas de desempenho, quantidade de núcleos, cache, frequência e eficiência energética.

**Exemplos por ISA:**

| Arquitetura | Famílias |
|-------------|----------|
| **x86-64 (CISC)** | Intel Core i5, i7, i9 e AMD Ryzen |
| **ARM (RISC)** | Snapdragon, Apple A-series, Samsung Exynos, MediaTek |
| **RISC-V (RISC)** | Freedom U540 (SiFive), Shakti (IIT Madras), Nios V (Intel) |

> Slides também abrem exemplos concretos: "Processador do smartphone A56" e "Processador do microcontrolador ESP32-C3".

---

## Comparando arquiteturas (atuais): RISC-V, ARM e x86

### Origens distintas

| | RISC-V | ARM | x86 |
|---|--------|-----|-----|
| **Origem** | Iniciado em **2010** na **Universidade da Califórnia, Berkeley** (Divisão de Ciência da Computação, EECS) | Começou em **1985** com a **Acorn Computers**; atualmente licenciada pela **Arm Ltd.** | Remonta a **1978**, com a família **8086** da Intel; controlada pela **Intel e AMD** |
| **Fundação** | Fundação **RISC-V criada em 2015** | — | — |

### Aplicações

| RISC-V | ARM | x86 |
|--------|-----|-----|
| Sistemas embarcados, **IoT**, soluções personalizadas | Dispositivos móveis, sistemas embarcados e servidores | Computadores desktop, laptops, servidores, estações de trabalho |
| **Código aberto e isento de royalties** | Licenciamento **proprietário**, com algumas exceções | **Totalmente proprietário**; apenas Intel e AMD compartilham este ISA |

### Conjunto de instruções: ordem dos bytes (endianness)

| Arquitetura | Endianness |
|-------------|------------|
| **RISC-V** | Tipicamente **little-endian**, mas **configurável** |
| **ARM** | Pode ser **little-endian ou big-endian** |
| **x86** | **Sempre little-endian**, não configurável |

---

## O futuro dos microprocessadores

- **Aumento de núcleos:** a tendência é continuar aumentando o número de núcleos, permitindo paralelismo cada vez maior no processamento de tarefas.
- **Arquiteturas híbridas:** combinação de núcleos de alto desempenho e de baixo consumo, como nos **chips Intel Core de 12ª e 13ª geração**.
- **Avanços em tecnologia:** novos materiais, processos de fabricação e arquiteturas de chip devem impulsionar melhorias contínuas em desempenho, eficiência energética e capacidades especializadas.
- **Eficiência energética:** com a crescente demanda por dispositivos móveis e a necessidade de reduzir o consumo, será foco cada vez maior no desenvolvimento de novos microprocessadores.
- **Inteligência Artificial:** a integração de recursos de IA será fundamental para avanços em aprendizado de máquina, visão computacional e processamento de linguagem natural.
- **Computação quântica:** embora ainda em estágio inicial, tem potencial de revolucionar o desempenho de determinadas tarefas, levando a uma nova geração de microprocessadores com capacidades extraordinárias.