# Microprocessadores e Microcontroladores — 01 · Introdução (2026)

> Fonte: `Microprocessadores_e_Microcontroladores_Aula01_2026.txt` — slides da Aula 01 da disciplina MICMIC, Prof. Dr. José Augusto Real (UFPA / UNAMA)
> Escopo: apresentação da disciplina, o que é microprocessador e microcontrolador, diferenças entre MP e MC, arquitetura interna básica (ULA, UC, registradores), barramentos, componentes e aplicações

---

## Visão geral da aula

Aula de apresentação da disciplina **"Microprocessadores e Microcontroladores" (MICMIC)**, ano 2026. O curso é **teórico-prático** e gira em torno de dois eixos:

- **Microprocessadores** — estudo por especificações comuns entre fabricantes, via estudo de caso: **Intel i9 14000 (14ª geração, Raptor Lake)**, **Core Ultra 9 285K**, **Core Ultra 7 270K Plus**, **AMD Ryzen 7000 (Zen 4)**.
- **Microcontroladores** — programação prática do **ESP32** (módulo baseado no microcontrolador ESP32, programado no **IDE do Arduino**) e do **Atmega 328**, com projetos com foco em **meio ambiente** (inclusive projetos para a **COP30**).

### Sobre o professor (Prof. Dr. José Augusto Real)
- Graduado em Engenharia Elétrica/Eletrônica — UFPa; Mestre em Engenharia de Controle e Automação — UFPA; Doutor em Engenharia de Controle e Robótica — COPPE-UFRJ.
- Servidor público (Analista de Tecnologia da Informação) da UFPA desde **1984**; Coordenador do Laboratório de Controle e Automação — ITEC/UFPA.
- Professor de Instituições de Ensino Superior privadas desde **2002**; Prêmio de mérito docente ano **2022.2** (UNAMA); mais de **5000 alunos** formados em diversas áreas (Computação e Engenharias).

---

## Objetivos da disciplina

- Apresentar as principais características dos microprocessadores e microcontroladores.
- Realizar comparações entre as diversas **famílias** de microprocessadores e microcontroladores.
- Realizar experimentos com o **ESP32**, que tratam:
  - Aquisição de dados de **sensores analógicos e digitais**;
  - Interfaces **sensores-atuadores** e modulação **PWM**;
  - Comunicação serial com fio: **SPI e I2C**;
  - Comunicação de dados sem fio: **WiFi e Bluetooth**;
  - **Programação concorrente e paralela**.
- Desenvolver projetos para a **COP30**.

## Metodologia de ensino

Abordagem **teórico-prática**:

| Tipo | Como |
|------|------|
| Aulas teóricas | Expositivas + estudo dirigido |
| Aulas práticas | IDE do Arduino + módulo baseado no microcontrolador **ESP32** + desenvolvimento de projetos |

## Ementa

Histórico dos microprocessadores e microcontroladores. **Arquitetura e organização de um microprocessador**. Conjunto básico de instruções de microprocessador. Estudo particularizado de um microprocessador. **Arquitetura e organização de um microcontrolador**. Famílias de microcontroladores. **Programação de microcontrolador**. Interrupções e Timers. Manipulando entradas e saídas digitais. **Conversores A/D e D/A**. Manipulando Saídas **PWM**. Projeto de hardware e software com microcontroladores.

---

## Plano de aula (12 aulas)

| Aula | Tema |
|------|------|
| 01 | Apresentação da disciplina; compreender a diferença entre microprocessadores e microcontroladores; história e evolução dos MP; diferença entre MP e MC; descrição geral e aplicações das principais arquiteturas: **ARM, RISC-V, x86** |
| 02 | Arquitetura básica de um microprocessador; analisar o funcionamento das **unidades de controle e processamento**; compreender o **ciclo de busca-execução** |
| 03 | Principais fabricantes e modelos atuais e populares; discussão em grupo sobre as arquiteturas mais utilizadas atualmente e suas vantagens; pesquisa sobre aplicações reais de microprocessadores modernos (**Core i9 Intel e Ryzen AMD**) |
| 04 | Apresentar o **ESP32**: características, funcionalidades e aplicações; configurar o ambiente de desenvolvimento (IDE Arduino) para o ESP32; criar e executar um programa simples (exemplo: **"Blink"**) |
| 05 | Arquitetura interna do ESP32; distribuição de **memória e periféricos integrados**; pinos **GPIO** e suas funções; configurar e utilizar os pinos GPIO para leitura e escrita; projetos práticos com LEDs e botões |
| 06 | Conectar e ler dados de **sensores analógicos e digitais**; controlar **atuadores** (motores, relés e servos); projeto integrado de sensores e atuadores |
| 07 | Protocolos de comunicação **SPI e I2C**; configurar o ESP32 para comunicação SPI/I2C; experimentos com módulos SPI e I2C |
| 08 | Uso de **temporizadores** no ESP32; implementar **interrupções** para criar eventos temporais e de hardware; projeto prático com temporizadores e interrupções |
| 09 | Conexão do ESP32 a uma rede **Wi-Fi**; projeto de **servidor web** simples; enviar e receber dados via Wi-Fi |
| 10 | **Bluetooth clássico e BLE** no ESP32; configurar e parear com outros dispositivos; projeto de comunicação Bluetooth |
| 11 | Sistema de **monitoramento remoto**: ler dados de múltiplos sensores e enviar para um servidor web; visualizar dados remotamente; implementar alertas |
| 12 | Sistema de **controle de dispositivos** via Wi-Fi ou Bluetooth; interface de controle via aplicativo ou página web; apresentar e avaliar os projetos |

---

## Avaliações

Datas conforme os slides (manhã / noite):

| Prova | Data (manhã) | Data (noite) | Composição |
|-------|--------------|--------------|------------|
| 1ª Avaliação | 07/10/2025 | 08/10/2026 | Teórica 50% + Prática 50% (resultados parciais dos projetos em sala + avaliação individual) |
| 2ª Avaliação | 02/12/2025 | 03/12/2026 | Teórica 50% + Prática 50% (apresentação dos projetos — seminários + avaliação individual) |
| 2ª Chamada | 09/12/2025 | 10/12/2026 | Teórica 100% |
| Avaliação Final | 16/12/2025 | 17/12/2025 | Teórica 100% |

## Softwares e Hardware

- Software recomendado na disciplina: **WOKWI** — simulador online → https://wokwi.com/
- Hardware: módulo microcontrolador **ESP32** (abordagem prática do processador e das interfaces).

### Atividades práticas com o ESP32
- Processador **dual-core Tensilica LX6**:
  - Escalonamento de processos; paralelismo de núcleos; concorrência; sincronização de processos;
- Memória: **520 KB de RAM e 4 MB de memória flash interna** (explorar as formas de armazenamento);
- Interfaces: **UART, SPI, I2C, I2S, ADC, DAC, PWM** (experimentos com cada interface);
- Desenvolver aplicações baseadas no ESP32 ou Arduino com foco em **meio ambiente**.

---

## Requisitos importantes (pré-requisitos)

**Organização e Arquitetura de Computadores**
- Operações Lógicas e Aritméticas; Processador; Pipeline; Superescalar;
- Conjunto de Instruções e Modo de Endereçamento; Memórias; Entrada/Saída.

**Sistemas Operacionais**
- Processos; Threads; Escalonamento; Sincronização (**semáforo**); **Deadlock**.

---

## O que é um Sistema Computacional?

- O **microprocessador** é um *componente* de um sistema computacional.
- O **microcontrolador** é um *sistema computacional completo, porém dedicado*.

## O que é um microprocessador?

- Um microprocessador, como estudado em disciplinas anteriores, é um **processador fabricado em um único chip**.
- Também conhecido como **CPU** ou **unidade central de processamento**.

### Nomenclatura de processadores (slides)
O slide mistura dois exemplos de nomenclatura:

| Exemplo | Significado |
|---------|-------------|
| **AMD Ryzen 9 9950X3D** | 12 núcleos e 24 threads (conforme o slide da Aula 01) |
| **"2 70 K 24"** (série Ultra, Intel) | 2 → Segunda Geração da série Ultra; 70 → diferenciação de chip dentro da linha Ultra; K → permite overclock; 24 → 8 P-Cores + 16 E-Cores |

$8 + 16 = 24$ ✅ (conferido: o "24" do modelo corresponde a 8 núcleos de desempenho + 16 núcleos de eficiência)

## Sistema Computacional Básico

- Uma **unidade lógica aritmética** (**ALU**/**ULA**) é um circuito digital usado para realizar **operações aritméticas e lógicas**.
- A CPU usa **registradores** para armazenar dados para operação com a ULA.
- Além da ULA e dos registradores, existe a **unidade de controle (UC)**, responsável por comandar os passos para a execução da instrução.

A UC é composta por:

| Sigla | Nome | Função |
|-------|------|--------|
| **IR** | Registrador de Instrução | Contém o código da instrução que está em execução |
| **DI** | Decodificador de Instruções | Decodifica/interpreta a instrução |
| **MAR** | Registrador de Endereço de Memória | Memória de armazenamento que contém o endereço da célula da RAM que está sendo acessada |
| **MDR (ou MBR)** | Registrador de Dados de Memória | Buffer para as informações (dado/instrução) que vão trafegar ou trafegaram no **barramento de dados** |

---

## Operação Básica do Microprocessador

```
        Fetch  ──►  Decode  ──►  Execute
    (buscar)      (decodificar)   (executar)
```

- Programa (instruções) e dados são armazenados na **memória**.
- Cada instrução é lida (buscada) da memória, interpretada (decodificada) e executada.
- A **Unidade Lógica Aritmética (ULA)** executa operações em dados.
- Os dados são transferidos entre **registrador, memória e E/S**.
- O **Contador de Programas (PC)** indica a localização atual do programa na memória e é **incrementado automaticamente** após cada instrução.
- Cada instrução pode levar **vários ciclos de clock** para ser executada.

## Principais diferenças arquitetônicas entre microprocessadores

*"O que diferencia um processador de outro?"*

| Categoria | Categoria |
|-----------|-----------|
| Tipo de arquitetura | Velocidade de execução da instrução |
| Comprimento da palavra de dados | Acesso direto à memória |
| Capacidade de endereçamento de memória | Registradores internos do processador (tamanho e função) |
| Número de núcleos | Tipo e formato das instruções |
| Litografia | Modos de endereçamento |
| Número de threads por núcleo | Aplicação |

---

## O que é um Microcontrolador?

- Um microcontrolador é um **sistema de computador funcional completo em um chip**.
- Ele contém **um ou mais núcleos de processadores**, com **memória interna ou externa** e diversos **periféricos de entrada/saída programáveis**.

### Organização de Microcontroladores (diagrama "single chip")

```
        RESET      CLOCK                         I/O
          │          │                            │
          ▼          ▼                            ▼
   ┌───────────────────────────────────────────────────┐
   │                  PROCESSOR                         │
   │                  ROM        RAM    I/O INTERFACE   │
   └───────────────────────────────────────────────────┘
          MICROCONTROLLER (SINGLE CHIP)

        PIO   INT   UART   SIO      GPT   PWM   WDT   AIO
```

### Microcontroladores: componentes

| Componente | Significado |
|------------|-------------|
| **CPU** | Central Processing Unit (com barramentos de dados de **4, 8, 16, 32 bit**) |
| **ROM (Memória Flash)** | Read Only Memory — armazenamento dos programas |
| **RAM** | Random Access Memory — armazenamento de dados dos registradores, pilha e dados temporários |
| **PIO** | Parallel I/O — conexão de relés, sensores etc. |
| **INT** | Entrada de interrupção (externa/interna) |
| **UART** | Universal Asynchronous Receiver Transmitter — comunicação serial |
| **GPT** | Temporizador de propósito geral — temporizar eventos |
| **PWM** | Pulse Width Modulator — acionamento de atuadores |
| **WDT** | Watch Dog Timer — reset automático |
| **AIO** | Analog I/O (ADC & DAC) — leitura e geração de sinais analógicos |

---

## Comparação: Microprocessador × Microcontrolador

| MICROPROCESSADOR | MICROCONTROLADOR |
|------------------|------------------|
| Processador onde as unidades **Registradores, ALU, Barramento e Unidade de Controle** são encapsuladas em um único circuito integrado | Sistema computacional completo, integrado em um mesmo componente: **CPU**, sistema de **clock** (sincroniza as atividades da CPU), **memórias** (instruções e/ou dados), **portas de Entrada e Saída** (comunicação da CPU com o mundo externo) |
| Os processadores baseados na arquitetura de **Von Neumann** são utilizados nos **computadores pessoais** | Integra ainda dispositivos de E/S específicos para automação e controle de processos: conversores **ADC** (analógico/digital), **DAC** (digital/analógico) e interfaces de saída **PWM** |

## Aplicações: Exemplos

| Microprocessadores | Microcontroladores |
|--------------------|--------------------|
| Computadores Pessoais e Laptops | Sistemas Embarcados e Automação |
| Servidores e Data Centers | Eletrodomésticos |
| Estações de Trabalho | Automação Predial |
| Dispositivos Móveis e Tablets | Indústria Automobilística |
| Jogos e TVs | IoT (Internet of Things) |
| Automação de alto desempenho | Equipamentos Eletrônicos |
| | Controle de Processos |

---

## O que é um Sistema Embarcado?

Um sistema computacional **embarcado** é:
- Um **sistema digital**;
- Utiliza **microprocessadores ou microcontroladores**;
- Possui **linguagem própria** para explorar as suas funcionalidades;
- Possui **interfaces e controladores**.

**O que NÃO é um sistema embarcado:**
- Um sistema computacional de **propósito geral** utilizado em processamento de dados (utiliza microprocessadores);
- Um software utilizado em PCs ou outros sistemas computacionais de propósito geral;
- Uma aplicação científica ou de negócios tradicional.

---

## Internet of Things — IoT

Slides dedicados à **Internet das Coisas (IoT)** e a **sugestões de aplicações** — tema central dos projetos práticos do curso (sensoriamento, monitoramento e controle remoto com ESP32).

---

## Metodologia de ensino das duas frentes

### Microprocessadores (estudo de caso — especificações comuns entre fabricantes)
Processadores estudados: **INTEL i9 14000 (14ª geração, Raptor Lake)**, **Core Ultra 9 285K e Core Ultra 7 270K Plus**, **AMD Ryzen 7000 (Zen 4)**.
O **ESP32** ilustra os conceitos de: concorrência, paralelismo, núcleo, registradores, escalonamento, sincronização etc.

#### Características comuns para comparação

Arquitetura (denominações), tecnologia de fabricação (**litografia**), número de **núcleos e threads**, **frequência de clock**, **cache**, **consumo de energia**, **memória suportada**, **canais PCIe** (lanes e gerações), **gráficos integrados**, capacidades de **overclock**.

| Fabricante | Tecnologias adicionais |
|------------|------------------------|
| **INTEL** | Turbo Boost; Hyper-Threading; Deep Learning Boost; Suporte para **Optane Memory** (interface inteligente entre o processador e o HD/SSD para armazenar os programas mais usados com acesso mais rápido) |
| **AMD** | Precision Boost; Smart Access Memory; Suporte para **StoreMI** |

### Microcontroladores
Componentes de entrada e saída estudados:
- **Portas paralelas (GPIO)**;
- **Portas analógicas** (conversores **A/D e D/A**);
- **Portas seriais e comunicação** (WiFi, Bluetooth, UART, I2C e SPI);
- **Interrupções** (mascaráveis e não mascaráveis);
- Programação do microcontrolador **ESP32 e Atmega 328**;
- Aplicações práticas com ESP32 e Arduino.

---

## Bibliografia

**Básica**
- R. M. Ziller — *Microprocessadores*, Editora da UFSC.
- PEREIRA, F. — *Microcontroladores PIC: Técnicas Avançadas*, 5ª ed., Editora Érica, 2007.
- MONK, Simon — *Programação com Arduino: começando com sketches*, Porto Alegre: Bookman, 2013, 147 p. (Série tekne), ISBN 9788582600269.
- BAER, J. — *Arquitetura de Microprocessadores: do simples pipeline ao multiprocessador em chip*, LTC, 1ª ed., 2013, ISBN 9788521621782.

**Complementar**
- STALLINGS, W. — *Arquitetura e Organização de Computadores*, Makron Books, 5ª ed., 2002, 792 p., ISBN 8587918532.
- TANENBAUM, A. S. — *Organização Estruturada de Computadores*, Pearson Prentice Hall, 5ª ed., 2007.
- HENNESSY, J. L.; PATTERSON, D. A. — *Organização e Projeto de Computadores: A Interface Hardware/Software*, LTC.
- TOCCI, R. J.; WIDMER, N. S. — *Sistemas Digitais: Princípios e Aplicações*, Pearson Prentice Hall, ISBN 85-87918-20-6.
- MCROBERTS, Michael — *Arduino básico*, São Paulo: Novatec, 2011, 453 p., ISBN 9788575222744.
- SOUZA, D. J. — *Desbravando o PIC*, Editora Érica, 12ª ed., 2007, ISBN 8571948674.
- BANZI, Massimo — *Primeiros passos com o Arduino*, São Paulo: Novatec, 2011, 151 p., ISBN 9788575222904.