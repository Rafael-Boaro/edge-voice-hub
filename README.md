# Edge Voice Hub

Assistente de voz **100% offline (air-gapped)** baseado em **ESP32-S3 N16R8** acoplado a um servidor local em Python (`Faster-Whisper` → `Llama 3.2 fine-tuned` via `Ollama` → `SQLite determinístico` → `Piper TTS`).

Projetado para privacidade total, baixa latência em rede local e continuidade operacional mesmo quando o servidor local está fora do ar, por meio de uma **arquitetura híbrida** com cache local (`flash_cache.json`) e fila *store-and-forward* (`offline_queue.json`).

---

## Visão Geral da Arquitetura

- **Dispositivo Edge (ESP32-S3 N16R8 ou Simulador Desktop):** captura áudio por *Push-to-Talk* (V1) ou *Wake Word* local com ESP-SR (V2), exibe telas em um OLED 0,96" bicolor estilo portátil, sinaliza estados via LED RGB e reproduz áudio TTS em falante integrado.
- **Servidor Local Python (Air-Gapped):**
  1. **STT Local:** `Faster-Whisper` transcreve o áudio em PT-BR sem depender de nuvem.
  2. **Roteamento Semântico:** `Llama 3.2` (*fine-tuned* e servido via `Ollama`) extrai intenção e argumentos estruturados (JSON), sem nunca gerar SQL arbitrário.
  3. **Execução Determinística:** camada Python validada com `Pydantic` executa funções fechadas sobre `SQLite`.
  4. **Síntese de Voz Local:** `Piper TTS` gera resposta falada curta e natural em PT-BR.
- **Fallback Offline (Modo Autônomo):** se o servidor local estiver inacessível, o dispositivo consulta `flash_cache.json` (próximos horários, alarmes e respostas essenciais) e grava ações locais em `offline_queue.json` para sincronização idempotente assim que a conexão local retornar.

Para diagramas detalhados, contrato JSON e modelagem de dados, consulte [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Modos de Operação (Menu Estilo Game Boy)

A navegação principal é feita no display OLED 128x64 bicolor usando o **Módulo Direcional 5D** e os **2 Push Buttons**, alternando entre dois modos independentes:

### Modo 1 — `SAUDE` *(Portfólio principal)*
**Companheiro de Medicação e Bulas**
- Alarmes de horário de medicação com feedback visual (OLED + LED) e sonoro.
- Confirmação, adiamento (*snooze*) e consulta ao histórico de doses tomadas.
- Esclarecimento de dúvidas exclusivamente sobre uma **base fechada e auditada de bulas (`bulas_faq`)**, com guardrail rígido: o sistema nunca inventa posologia, dosagem ou orientação médica e recusa com segurança qualquer pergunta fora da base.

### Modo 2 — `FOCO` *(Portfólio + uso diário)*
**Capturador Zero Distração**
- Registro ultrarrápido de **gastos** por voz ou atalho físico, sem precisar pegar o celular.
- Captura e listagem de **tarefas** rápidas do dia.
- **Timers de estudo e descanso** (blocos de foco / Pomodoro) com sinalização discreta no OLED e no LED RGB.

---

## Hardware do Projeto

| Componente | Especificação | Função |
| --- | --- | --- |
| Microcontrolador | **ESP32-S3 DevKitC-1 N16R8** (16 MB Flash / 8 MB Octal PSRAM) | Unidade principal Wi-Fi/BLE, dupla interface I2S e LED RGB embutido |
| Microfone | **INMP441** (MEMS I2S, **estritamente 3,3V**) | Captação de voz digital com baixo ruído |
| Amplificador + Alto-falante | **MAX98357A** (I2S, 5V) + **Falante 40mm** | Reprodução de áudio TTS e alertas sonoros |
| Display | **OLED 0,96" I2C SSD1306 128x64 bicolor** (Amarelo 0–15px / Azul 16–63px) | Interface visual estilo Game Boy |
| Navegação | **Módulo Direcional 5D** (Cima, Baixo, Esquerda, Direita, Centro) | Navegação em menus, listas e confirmação |
| Botões físicos | **2× Push Buttons 12x12mm** | Botão 1: *Push-to-Talk* (PTT) · Botão 2: Ação rápida |

O mapa completo e validado de pinos GPIO está documentado em [firmware/PINOUT.md](firmware/PINOUT.md).

---

## Estrutura do Repositório

```text
edge-voice-hub/
├── AGENTS.md                 # Regras permanentes de engenharia para agentes
├── GEMINI.md                 # Regras permanentes para agentes Gemini
├── README.md                 # Visão geral do projeto e roadmap
├── requirements.txt          # Dependências Python (base Fase 1 + futuras comentadas)
├── docs/
│   └── ARCHITECTURE.md       # Fluxos ASCII, contrato JSON, schema SQLite e funções
├── firmware/
│   ├── PINOUT.md             # Pinagem validada para ESP32-S3 DevKitC-1 N16R8
│   ├── v1_micropython/       # Futuro firmware V1 em MicroPython
│   └── v2_esp_idf/           # Futuro firmware V2 em C++ com ESP-SR
├── server/                   # Futuro backend local (FastAPI + SQLite + regras determinísticas)
├── simulator/                # Futuro simulador desktop do ESP32-S3 (OLED + LED + controles + mic)
├── ml/
│   ├── datasets/             # Futuro dataset JSONL para fine-tuning do Llama 3.2
│   └── evals/                # Futuro Golden Evaluation Set (50–100 casos)
└── tests/                    # Futuros testes automatizados com pytest
```

---

## Roadmap em Fases

- **Fase 0 — Ambiente e Documentação *(atual)*:** diagnóstico local, árvore de diretórios, regras de engenharia (`AGENTS.md` / `GEMINI.md`), arquitetura (`docs/ARCHITECTURE.md`), pinagem (`firmware/PINOUT.md`), `.gitignore`, `requirements.txt` inicial e `.venv`.
- **Fase 1 — Backend Determinístico + Simulador Desktop:** API FastAPI, banco SQLite com funções determinísticas validadas por Pydantic (modos `SAUDE` e `FOCO`), contrato OLED/TTS, fallback offline (`flash_cache.json` + `offline_queue.json`), simulador desktop em Tkinter e testes automatizados com `pytest`.
- **Fase 2 — Pipeline de Voz Offline + Fine-Tuning e Evals:** integração de `Faster-Whisper`, `Ollama` (`Llama 3.2`) e `Piper TTS`; criação do dataset JSONL em `ml/datasets/`, ajuste fino e validação rigorosa com o Golden Evaluation Set (50–100 casos) em `ml/evals/`.
- **Fase 3 — Firmware V1 (MicroPython no Hardware Real):** execução no ESP32-S3 N16R8 com INMP441, MAX98357A, OLED SSD1306 bicolor, direcional 5D, botões físicos e sincronização *store-and-forward*.
- **Fase 4 — Firmware V2 (C++ ESP-IDF + ESP-SR):** migração para ESP-IDF em C++ com detecção de *wake word* offline embarcada (ESP-SR), menor latência e otimização de consumo.

---

## Preparação do Ambiente Local (Fase 0 / Fase 1)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

> **Nota:** as dependências pesadas de áudio e inferência (`sounddevice`, `scipy`, `faster-whisper`, `ollama`, `piper-tts`) estão documentadas e comentadas em `requirements.txt` para serem habilitadas na Fase 2.

---

## Documentação de Referência

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Fluxos online/offline, contrato JSON do display/áudio, modelagem SQLite e funções determinísticas.
- [firmware/PINOUT.md](firmware/PINOUT.md) — Pinagem validada para ESP32-S3 DevKitC-1 N16R8 e cuidados elétricos.
- [AGENTS.md](AGENTS.md) e [GEMINI.md](GEMINI.md) — Regras permanentes de desenvolvimento e segurança do repositório.
