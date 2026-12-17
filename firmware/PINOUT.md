# Pinagem Validada — ESP32-S3 DevKitC-1 N16R8

Este documento define o mapeamento oficial de GPIOs do hardware do **Edge Voice Hub** na placa **ESP32-S3 DevKitC-1 N16R8** (16 MB Flash + 8 MB Octal PSRAM).

> **Aviso Crítico de Hardware:** O microfone **INMP441** opera **ESTRITAMENTE em 3,3V**. Alimentá-lo com 5V causa dano permanente ao componente. Já o amplificador **MAX98357A** é alimentado em **5V** (com lógica I2S compatível com 3,3V do ESP32-S3).

---

## 1. Pinos Proibidos ou Reservados (NÃO USAR para Periféricos)

Antes de qualquer alteração de pinagem, respeite rigorosamente as restrições elétricas da versão **N16R8**:

| Faixa / Pinos | Função Interna na ESP32-S3 N16R8 | Motivo da Restrição |
| --- | --- | --- |
| **GPIO 26 – 32** | Flash SPI interna (`SPI0`/`SPI1`) | Uso proibido; corrompe acesso à memória Flash. |
| **GPIO 33 – 37** | **PSRAM Octal (`OPI PSRAM`)** | Na versão **N16R8** (8 MB Octal PSRAM), os pinos **35, 36 e 37** aparecem no header da placa, mas estão ocupados pela PSRAM; usá-los causa travamento/panic. |
| **GPIO 0, 3, 45, 46** | Pinos de *Strapping* | Controlam modo de boot, tensão `VDD_SPI`, JTAG e ROM log; qualquer pull-up/pull-down externo pode impedir o boot. |
| **GPIO 19, 20** | USB OTG nativo (`USB_D-`, `USB_D+`) | Mantidos livres para gravação, CDC serial e debug USB nativo. |
| **GPIO 43, 44** | UART0 (`TX0`, `RX0`) | Mantidos livres para console serial, REPL MicroPython e logs de boot. |
| **GPIO 48** | LED RGB embutido (`WS2812` / NeoPixel) | **Reservado** exclusivamente para sinalização visual nativa da placa.* |

> *\*Nota de revisão de placa:* a maioria das placas **ESP32-S3 DevKitC-1 v1.0 / N16R8** utiliza o **GPIO 48** para o LED RGB embutido (algumas revisões v1.1 utilizam o **GPIO 38**). Por segurança, o **GPIO 38** também foi mantido livre na tabela abaixo caso a sua placa utilize a revisão v1.1.

---

## 2. Mapeamento Detalhado por Periférico

### 2.1 Microfone MEMS I2S — INMP441 (`I2S0`)
- **Alimentação:** **3,3V estritamente** (`3V3` da placa)
- **Canal:** Mono Esquerdo (`L/R` ligado ao `GND`)

| Pino do INMP441 | Conexão na ESP32-S3 | Barramento / Modo | Observação |
| --- | --- | --- | --- |
| `VDD` | `3V3` | Alimentação 3,3V | **NUNCA conectar em 5V** |
| `GND` | `GND` | Terra comum | — |
| `L/R` | `GND` | Seleção de canal | Fixa saída no canal esquerdo (*Left*) |
| `SCK` | **GPIO 4** | `I2S0_BCLK` (Saída) | Clock de bits do microfone |
| `WS` | **GPIO 5** | `I2S0_WS` / `LRCLK` (Saída) | Seleção de palavra (16 kHz) |
| `SD` | **GPIO 6** | `I2S0_DIN` (Entrada) | Dados PCM vindos do microfone |

### 2.2 Amplificador I2S — MAX98357A + Falante 40mm (`I2S1`)
- **Alimentação:** **5V** (`5V` / `VBUS`) para melhor volume e menor queda na linha de 3,3V
- **Barramento separado (`I2S1`):** evita conflitos de clock com o microfone (`I2S0`)

| Pino do MAX98357A | Conexão na ESP32-S3 | Barramento / Modo | Observação |
| --- | --- | --- | --- |
| `VIN` | `5V` | Alimentação 5V | Recomendado capacitor eletrolítico de 100–470 µF entre 5V e GND próximo ao módulo |
| `GND` | `GND` | Terra comum | — |
| `BCLK` | **GPIO 15** | `I2S1_BCLK` (Saída) | Clock de bits do amplificador |
| `LRC` | **GPIO 16** | `I2S1_WS` / `LRC` (Saída) | Seleção de canal/palavra |
| `DIN` | **GPIO 17** | `I2S1_DOUT` (Saída) | Dados de áudio enviados ao falante |
| `GAIN` | *Não conectado* | Ganho padrão 9 dB | Pode ser ajustado para `GND` (12 dB) ou resistor se necessário |
| `SD` | *Não conectado* | Modo padrão (ativo) | Mix `Left/2 + Right/2`; opcionalmente pode usar um GPIO livre para *mute/shutdown* |

### 2.3 Display OLED 0,96" I2C — SSD1306 128x64 Bicolor (`I2C0`)
- **Alimentação:** **3,3V**
- **Endereço I2C típico:** `0x3C` (confirmar via *I2C scan*)
- **Zonas físicas:** Topo `0–15 px` (amarelo), Centro `16–51 px` (azul), Rodapé `52–63 px` (azul)

| Pino do OLED | Conexão na ESP32-S3 | Barramento / Modo | Observação |
| --- | --- | --- | --- |
| `VCC` | `3V3` | Alimentação 3,3V | Compatível com lógica 3,3V nativa |
| `GND` | `GND` | Terra comum | — |
| `SDA` | **GPIO 8** | `I2C0_SDA` | Padrão comum na ESP32-S3 |
| `SCL` | **GPIO 9** | `I2C0_SCL` | Frequência sugerida: 400 kHz |

### 2.4 Módulo Direcional 5D (Navegação Estilo Game Boy)
- **Configuração elétrica:** `INPUT_PULLUP` interno no ESP32-S3 (lógica **ativa em LOW**; botão pressionado fecha para `GND`)
- **Debounce:** por software (25–50 ms) no firmware

| Direção / Pino | Conexão na ESP32-S3 | Modo GPIO | Função no Menu |
| --- | --- | --- | --- |
| `COM` / `GND` | `GND` | Terra comum | Referência das 5 chaves |
| `UP` (Cima) | **GPIO 10** | `INPUT_PULLUP` | Subir item / volume + |
| `DOWN` (Baixo) | **GPIO 11** | `INPUT_PULLUP` | Descer item / volume - |
| `LEFT` (Esquerda) | **GPIO 12** | `INPUT_PULLUP` | Voltar / alternar aba |
| `RIGHT` (Direita) | **GPIO 13** | `INPUT_PULLUP` | Avançar / detalhes |
| `MID` / `SET` (Centro) | **GPIO 14** | `INPUT_PULLUP` | Confirmar / abrir item |

### 2.5 Push Buttons 12x12mm (Botões Físicos Dedicados)
- **Configuração elétrica:** `INPUT_PULLUP` interno (ativo em `LOW`, segundo terminal ligado ao `GND`)
- **Vantagem RTC:** `GPIO 1` e `GPIO 2` são pinos **RTC_GPIO**, permitindo futuramente acordar o ESP32-S3 do *Deep Sleep* via interrupção externa (`ext0`/`ext1`).

| Botão | Conexão na ESP32-S3 | Modo GPIO | Função |
| --- | --- | --- | --- |
| **Botão 1 (PTT)** | **GPIO 1** | `INPUT_PULLUP` (RTC) | **Push-to-Talk:** segurar para gravar voz e soltar para enviar |
| **Botão 2 (Ação Rápida)** | **GPIO 2** | `INPUT_PULLUP` (RTC) | **Ação Rápida:** confirmar dose em alarme / iniciar-pausar timer / atalho de modo |

### 2.6 LED RGB Embutido (Feedback Visual)

| Componente | Conexão na ESP32-S3 | Protocolo | Observação |
| --- | --- | --- | --- |
| LED RGB Onboard | **GPIO 48** | WS2812 / NeoPixel | Reservado; verificar jumper de solda `RGB` na placa (v1.1 pode usar GPIO 38) |

---

## 3. Tabela Consolidada de GPIOs Utilizados

| GPIO | Periférico | Sinal | Tensão / Modo | Header DevKitC-1 |
| --- | --- | --- | --- | --- |
| **1** | Push Button 1 (12x12) | `BTN_PTT` | 3,3V / `INPUT_PULLUP` (RTC) | J3 |
| **2** | Push Button 2 (12x12) | `BTN_ACTION` | 3,3V / `INPUT_PULLUP` (RTC) | J3 |
| **4** | INMP441 (Mic) | `I2S0_SCK` | 3,3V / Saída | J1 |
| **5** | INMP441 (Mic) | `I2S0_WS` | 3,3V / Saída | J1 |
| **6** | INMP441 (Mic) | `I2S0_SD` | 3,3V / Entrada | J1 |
| **8** | OLED SSD1306 | `I2C0_SDA` | 3,3V / I2C Open-Drain | J1 |
| **9** | OLED SSD1306 | `I2C0_SCL` | 3,3V / I2C Open-Drain | J1 |
| **10** | Direcional 5D | `NAV_UP` | 3,3V / `INPUT_PULLUP` | J1 |
| **11** | Direcional 5D | `NAV_DOWN` | 3,3V / `INPUT_PULLUP` | J1 |
| **12** | Direcional 5D | `NAV_LEFT` | 3,3V / `INPUT_PULLUP` | J1 |
| **13** | Direcional 5D | `NAV_RIGHT` | 3,3V / `INPUT_PULLUP` | J1 |
| **14** | Direcional 5D | `NAV_CENTER` | 3,3V / `INPUT_PULLUP` | J1 |
| **15** | MAX98357A (Amp) | `I2S1_BCLK` | 3,3V lógica (módulo em 5V) | J1 |
| **16** | MAX98357A (Amp) | `I2S1_LRC` | 3,3V lógica (módulo em 5V) | J1 |
| **17** | MAX98357A (Amp) | `I2S1_DIN` | 3,3V lógica (módulo em 5V) | J1 |
| **48** | LED RGB Onboard | `RGB_WS2812` | Reservado interno | J3 |

### GPIOs Seguros Remanescentes (Livres para Expansão Futura)
- **Livres recomendados:** `GPIO 7`, `GPIO 18`, `GPIO 21`, `GPIO 38` *(livre também como reserva para LED RGB v1.1)*, `GPIO 47`.
- **Livres adicionais (JTAG padrão, utilizáveis como GPIO quando debug via USB nativo):** `GPIO 39`, `GPIO 40`, `GPIO 41`, `GPIO 42`.
- **Usos futuros sugeridos:** controle de *shutdown* (`SD`) do MAX98357A, leitura ADC de tensão de bateria (ex.: `GPIO 7` com divisor resistivo), buzzer passivo auxiliar ou leitor microSD.

---

## 4. Checklist Elétrico Antes de Energizar a Protoboard

1. **Conferir tensão do INMP441:** certificar-se com multímetro/inspeção visual que `VDD` do INMP441 está em **3,3V** e jamais na linha de 5V.
2. **Conferir alimentação do MAX98357A:** `VIN` em **5V** e alto-falante 40mm conectado apenas nos bornes `+` e `-` de saída (nunca ligar saída do amplificador ao `GND`).
3. **Terra comum (`GND`):** todos os módulos (ESP32-S3, INMP441, MAX98357A, OLED, Direcional 5D e Push Buttons) devem compartilhar o mesmo barramento `GND`.
4. **Fonte USB de boa corrente:** usar cabo USB de dados de boa qualidade (≥ 1A) para evitar *brownout reset* quando o Wi-Fi transmitir simultaneamente ao pico de áudio no falante 40mm.
5. **Validar `L/R` do INMP441:** garantir `L/R` aterrado em `GND` para que o canal configurado no firmware (`LEFT`) capture áudio válido.
