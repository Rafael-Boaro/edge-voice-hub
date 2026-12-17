# Arquitetura do Edge Voice Hub

Este documento descreve a arquitetura lógica, os fluxos online e de fallback offline, o contrato JSON padrão de resposta para display/áudio, a modelagem planejada do banco SQLite e as assinaturas das funções determinísticas dos modos `SAUDE` e `FOCO`.

---

## 1. Visão Geral

O **Edge Voice Hub** opera 100% em rede local (*air-gapped*), sem dependências de nuvem. O dispositivo edge (hardware **ESP32-S3 N16R8** ou **Simulador Desktop** em Python/Tkinter) compartilha exatamente a mesma API HTTP/JSON com o servidor local **FastAPI**.

Princípios estruturantes:
1. **Zero SQL arbitrário:** o LLM nunca gera SQL; ele apenas classifica intenções e extrai argumentos validados por `Pydantic` para funções determinísticas.
2. **Guardrail clínico no modo `SAUDE`:** dúvidas sobre medicamentos são respondidas exclusivamente pela base fechada `bulas_faq`, com recusa segura fora da base.
3. **Continuidade offline (*store-and-forward*):** quedas de Wi-Fi ou desligamento do PC servidor não interrompem alarmes críticos nem registros rápidos no dispositivo.

---

## 2. Fluxo Completo (Modo Online Local)

```text
+-------------------------------------------------------------------------+
|               DISPOSITIVO EDGE (ESP32-S3 N16R8 / SIMULADOR)             |
|                                                                         |
|  [Botao PTT / Mic INMP441]   [Direcional 5D + Botao Acao]               |
|             |                             |                             |
|             v                             v                             |
|     Audio WAV (16kHz PCM)         Comando Estruturado                   |
+-------------+-----------------------------+-----------------------------+
              |                             |
              |   HTTP / LAN Local (JSON / Multipart WAV)
              v                             v
+-------------------------------------------------------------------------+
|                  SERVIDOR LOCAL PYTHON (FastAPI - Air-Gapped)           |
|                                                                         |
|  1. Entrada de Voz (/api/v1/voice)       1b. Entrada Direta (/command)  |
|     |                                        |                          |
|     v                                        |                          |
|  [Faster-Whisper (STT local PT-BR)]          |                          |
|     | texto transcrito                       |                          |
|     v                                        |                          |
|  [Llama 3.2 Fine-Tuned via Ollama]           |                          |
|     | JSON estruturado: {mode, intent, args} |                          |
|     +--------------------+-------------------+                          |
|                          |                                              |
|                          v                                              |
|         [Roteador + Validacao Pydantic (Strict Schema)]                 |
|                          |                                              |
|            +-------------+-------------+                                |
|            |                           |                                |
|            v                           v                                |
|   [Funcoes Deterministicas]    [Guardrail SAUDE]                        |
|   - Modo SAUDE (doses/bulas)   - Busca fechada em bulas_faq             |
|   - Modo FOCO (gastos/tarefas  - Recusa segura fora da base             |
|     e timers)                                                           |
|            |                           |                                |
|            +-------------+-------------+                                |
|                          v                                              |
|              [SQLite Local (Queries Parametrizadas)]                    |
|                          |                                              |
|                          v                                              |
|        [Formatador de Resposta: OLED 3 zonas + TTS limpo + LED]         |
|                          |                                              |
|            +-------------+-------------+                                |
|            |                           |                                |
|            v                           v                                |
|    [Payload JSON Padrao]      [Piper TTS (PT-BR offline)]               |
|    oled_top / oled_body /     Gera audio PCM/WAV curto                  |
|    oled_footer / tts_text /   sem markdown ou simbolos                  |
|    led_color                                                            |
+------------+---------------------------+--------------------------------+
             |                           |
             v                           v
+-------------------------------------------------------------------------+
|               DISPOSITIVO EDGE (ESP32-S3 N16R8 / SIMULADOR)             |
|  - Renderiza OLED 128x64 bicolor (Amarelo 0-15px / Azul 16-63px)        |
|  - Aciona LED RGB (GPIO 48 / Simulador)                                 |
|  - Reproduz audio via MAX98357A + Falante 40mm (ou placa de som no PC)  |
+-------------------------------------------------------------------------+
```

---

## 3. Fluxo de Fallback Offline (*Store-and-Forward*)

Quando o dispositivo não alcança o servidor local (timeout HTTP, Wi-Fi desconectado ou PC desligado), ele alterna automaticamente para o **Modo Fallback Offline**:

```text
+-------------------------------------------------------------------------+
|                DISPOSITIVO EDGE EM MODO FALLBACK OFFLINE                |
|                                                                         |
|  [Healthcheck / Requisicao HTTP] ---> FALHA / TIMEOUT                   |
|                |                                                        |
|                v                                                        |
|  Estado muda para OFF (oled_top exibe "OFF", LED amarelo discreto)      |
|                |                                                        |
|     +----------+--------------------------------------+                 |
|     |                                                 |                 |
|     v (Leitura local)                                 v (Escrita local) |
|  [flash_cache.json]                       [Acao do Usuario Offline]     |
|  - Proximos horarios de medicacao         - Confirmar/adiar dose        |
|  - Lista resumida de tarefas              - Concluir tarefa             |
|  - Respostas essenciais de bulas          - Iniciar/parar timer local   |
|     |                                     - Registrar evento rapido     |
|     v                                                 |                 |
|  Alarme e exibicao local                              v                 |
|  funcionam normalmente                  Grava item em [offline_queue.json]
|  (beep/bipe + OLED + LED)               com:                            |
|                                         - client_event_id (UUID/hash)   |
|                                         - occurred_at (ISO-8601)        |
|                                         - action + payload              |
+-------------------------------------------------------+-----------------+
                                                        |
                  [Reconexao com Servidor Local Detectada]
                                                        |
                                                        v
+-------------------------------------------------------------------------+
|                  SINCRONIZACAO IDEMPOTENTE (FastAPI)                    |
|                                                                         |
|  1. Dispositivo envia lote: POST /api/v1/sync com offline_queue.json    |
|  2. Servidor valida cada evento via Pydantic                            |
|  3. SQLite verifica client_event_id UNIQUE:                             |
|     - Novo: aplica mutacao e registra evento                            |
|     - Ja processado: ignora duplicata com sucesso (idempotente)         |
|  4. Servidor retorna confirmacao dos IDs aplicados + novo snapshot      |
|  5. Dispositivo remove itens confirmados da offline_queue.json          |
|     e atualiza flash_cache.json com os dados mais recentes              |
+-------------------------------------------------------------------------+
```

---

## 4. Contrato JSON Padrão de Resposta (Display / Áudio / LED)

Toda resposta de interação enviada pelo servidor FastAPI (ou sintetizada localmente em fallback offline) para o Simulador Desktop ou ESP32-S3 deve aderir a este contrato canônico:

### 4.1 Campos Obrigatórios do Contrato

```json
{
  "oled_top": "SAUDE LAN 08:00",
  "oled_body": "Losartana 50mg\nDose confirmada!\nProx: 20:00",
  "oled_footer": "OK:Menu  PTT:Voz",
  "tts_text": "Dose de Losartana 50 miligramas confirmada. A proxima dose e as 20 horas.",
  "led_color": "green"
}
```

| Campo | Tipo | Zona / Destino | Restrições e Regras |
| --- | --- | --- | --- |
| `oled_top` | `string` | OLED Topo (`0–15 px`, **amarelo**) | Linha única, sem quebra de linha (`\n`). Recomendado até 16–20 chars (modo + status `LAN`/`OFF` + hora/estado). |
| `oled_body` | `string` | OLED Centro (`16–51 px`, **azul**) | Até 3 linhas separadas por `\n` (máx. ~16–20 chars por linha), nunca cruzando a faixa amarela ou o rodapé. |
| `oled_footer` | `string` | OLED Rodapé (`52–63 px`, **azul**) | Linha única curta com atalhos do direcional 5D e botões (ex.: `OK:Tomar  B2:Adiar`). |
| `tts_text` | `string` | `Piper TTS` (áudio PT-BR) | Frase curta e natural em PT-BR; **sem Markdown, emojis, barras ou símbolos técnicos**. Pode ser `""` quando a ação for silenciosa. |
| `led_color` | `string` | LED RGB (`GPIO 48` / Simulador) | Enum padronizado de cor semântica (ver tabela abaixo). |

### 4.2 Paleta Semântica de `led_color`

| Valor `led_color` | RGB Sugerido (Brilho Moderado) | Significado Semântico |
| --- | --- | --- |
| `off` | `(0, 0, 0)` | Em espera / modo economia |
| `blue` | `(0, 40, 120)` | Ouvindo voz (PTT ativo) ou processando comando |
| `green` | `(0, 100, 30)` | Ação confirmada / sucesso |
| `yellow` | `(110, 80, 0)` | Atenção / modo fallback offline / lembrete adiado |
| `red` | `(120, 10, 10)` | Alarme de medicação vencido / erro / recusa de segurança |
| `purple` | `(80, 15, 110)` | Resposta de bula (`SAUDE`) ou sessão de foco ativa (`FOCO`) |
| `cyan` | `(0, 90, 100)` | Pausa/descanso de timer ou sincronização em andamento |

### 4.3 Exemplo de Recusa Segura no Modo `SAUDE`

```json
{
  "oled_top": "SAUDE LAN 14:22",
  "oled_body": "Fora da base\nde bulas local.\nConsulte medico.",
  "oled_footer": "OK:Voltar PTT:Voz",
  "tts_text": "Nao encontrei essa informacao na base local de bulas. Por seguranca, nao posso orientar dosagem ou uso clinico. Consulte um medico, farmaceutico ou a bula oficial.",
  "led_color": "red"
}
```

### 4.4 Envelope Estendido (Opcional para Transporte de Áudio / Metadados)

Em endpoints HTTP que também retornam metadados operacionais ou referência ao áudio WAV gerado pelo Piper, os 5 campos acima permanecem no nível principal (ou em objeto `display_audio` espelhando o mesmo contrato), podendo acompanhar campos auxiliares opcionais como `mode`, `intent`, `audio_url`, `requires_sync` e `server_time`.

---

## 5. Modelagem Planejada do Banco SQLite

> **Nota:** o esquema abaixo documenta a modelagem planejada para a Fase 1. Nenhuma tabela será manipulada por SQL dinâmico; todo acesso ocorrerá via funções determinísticas parametrizadas.

### 5.1 Tabelas do Modo `SAUDE`

```sql
-- Cadastro de medicamentos do usuario
CREATE TABLE medications (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    name            TEXT NOT NULL,                 -- Ex: "Losartana Potassica"
    normalized_name TEXT NOT NULL UNIQUE,          -- Ex: "losartana" (busca deterministica)
    dosage_label    TEXT NOT NULL,                 -- Ex: "50 mg (1 comprimido)"
    notes           TEXT DEFAULT '',
    active          INTEGER NOT NULL DEFAULT 1,    -- 1 = ativo, 0 = inativo
    created_at      TEXT NOT NULL                  -- ISO-8601 UTC/local
);

-- Horarios recorrentes de administracao
CREATE TABLE dose_schedules (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    medication_id   INTEGER NOT NULL REFERENCES medications(id),
    scheduled_time  TEXT NOT NULL,                 -- Formato "HH:MM" (ex: "08:00")
    days_of_week    TEXT NOT NULL DEFAULT '1234567', -- 1=Seg .. 7=Dom
    active          INTEGER NOT NULL DEFAULT 1
);

-- Historico de doses confirmadas, adiadas ou puladas
CREATE TABLE dose_logs (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    medication_id   INTEGER NOT NULL REFERENCES medications(id),
    schedule_id     INTEGER REFERENCES dose_schedules(id),
    scheduled_for   TEXT NOT NULL,                 -- ISO-8601 da janela prevista
    status          TEXT NOT NULL CHECK (status IN ('taken', 'snoozed', 'skipped')),
    recorded_at     TEXT NOT NULL,                 -- ISO-8601 do evento real
    source          TEXT NOT NULL CHECK (source IN ('online', 'offline_sync')),
    client_event_id TEXT UNIQUE                    -- Garante idempotencia na sincronizacao
);

-- Base fechada e auditada de bulas (fonte unica para duvidas clinicas/farmaceuticas)
CREATE TABLE bulas_faq (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    medication_key  TEXT NOT NULL,                 -- Ex: "losartana", "dipirona"
    topic           TEXT NOT NULL,                 -- Ex: "armazenamento", "esquecimento", "efeitos_comuns"
    keywords        TEXT NOT NULL,                 -- Termos normalizados separados por virgula
    short_oled_text TEXT NOT NULL,                 -- Resumo ja adaptado para 3 linhas no OLED
    tts_answer      TEXT NOT NULL,                 -- Resposta limpa validada para Piper TTS
    source_ref      TEXT NOT NULL,                 -- Referencia da bula oficial / revisao
    active          INTEGER NOT NULL DEFAULT 1
);
```

### 5.2 Tabelas do Modo `FOCO`

```sql
-- Captura rapida de gastos (valores armazenados em centavos inteiros para evitar erro de float)
CREATE TABLE expenses (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    amount_cents    INTEGER NOT NULL CHECK (amount_cents > 0),
    category        TEXT NOT NULL DEFAULT 'geral', -- Ex: "alimentacao", "transporte", "mercado"
    description     TEXT NOT NULL,
    occurred_at     TEXT NOT NULL,                 -- ISO-8601
    source          TEXT NOT NULL CHECK (source IN ('online', 'offline_sync')),
    client_event_id TEXT UNIQUE
);

-- Captura rapida de tarefas
CREATE TABLE tasks (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    title           TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'done', 'cancelled')),
    priority        TEXT NOT NULL DEFAULT 'normal' CHECK (priority IN ('low', 'normal', 'high')),
    due_at          TEXT,                          -- Opcional ISO-8601
    created_at      TEXT NOT NULL,
    completed_at    TEXT,
    source          TEXT NOT NULL CHECK (source IN ('online', 'offline_sync')),
    client_event_id TEXT UNIQUE
);

-- Sessoes de estudo e descanso (Pomodoro / blocos de foco)
CREATE TABLE focus_sessions (
    id               INTEGER PRIMARY KEY AUTOINCREMENT,
    session_type     TEXT NOT NULL CHECK (session_type IN ('study', 'rest')),
    label            TEXT NOT NULL DEFAULT 'Foco',
    duration_minutes INTEGER NOT NULL CHECK (duration_minutes BETWEEN 1 AND 180),
    started_at       TEXT NOT NULL,
    ends_at          TEXT NOT NULL,
    finished_at      TEXT,
    status           TEXT NOT NULL CHECK (status IN ('running', 'completed', 'cancelled')),
    client_event_id  TEXT UNIQUE
);
```

### 5.3 Tabela de Controle de Sincronização Offline

```sql
-- Auditoria de eventos recebidos via offline_queue.json (idempotencia global)
CREATE TABLE sync_audit (
    client_event_id TEXT PRIMARY KEY,
    action_type     TEXT NOT NULL,
    received_at     TEXT NOT NULL,
    result_status   TEXT NOT NULL CHECK (result_status IN ('applied', 'duplicate', 'rejected')),
    detail          TEXT DEFAULT ''
);
```

---

## 6. Assinaturas Previstas das Funções Determinísticas

Todas as funções recebem modelos `Pydantic` validados e retornam `HubResponse` (contendo `oled_top`, `oled_body`, `oled_footer`, `tts_text`, `led_color`) ou modelos específicos de sincronização.

### 6.1 Modo `SAUDE`

| Função Determinística | Entrada (Pydantic) | Comportamento Previsto |
| --- | --- | --- |
| `get_next_medication(query: NextMedQuery)` | `now: datetime` | Consulta `dose_schedules` + `dose_logs` do dia e retorna a próxima dose pendente ou atrasada. |
| `confirm_dose(payload: ConfirmDoseInput)` | `medication_name: str`, `scheduled_for: datetime \| None`, `recorded_at: datetime`, `client_event_id: str \| None` | Registra `status='taken'` em `dose_logs` de forma idempotente e informa a próxima dose. |
| `snooze_dose(payload: SnoozeDoseInput)` | `medication_name: str`, `snooze_minutes: int` (`5..60`), `recorded_at: datetime`, `client_event_id: str \| None` | Registra `status='snoozed'` e reprograma aviso local. |
| `get_dose_history(query: DoseHistoryQuery)` | `medication_name: str \| None`, `date_range_days: int` (`1..30`) | Retorna resumo das doses tomadas/pendentes no período solicitado. |
| `query_bula_faq(query: BulaFaqQuery)` | `medication_name: str`, `question_topic: str`, `raw_question: str` | Busca determinística **estritamente em `bulas_faq`**. Sem correspondência validada, retorna resposta padronizada de recusa segura (`led_color="red"`). |

### 6.2 Modo `FOCO`

| Função Determinística | Entrada (Pydantic) | Comportamento Previsto |
| --- | --- | --- |
| `add_expense(payload: AddExpenseInput)` | `amount_cents: int`, `description: str`, `category: str = "geral"`, `occurred_at: datetime`, `client_event_id: str \| None` | Grava gasto em `expenses` e confirma valor + categoria em linguagem natural para TTS. |
| `get_expense_summary(query: ExpenseSummaryQuery)` | `period: Literal["today", "week", "month"]`, `category: str \| None` | Soma `amount_cents` no período e retorna total resumido no OLED e TTS. |
| `add_task(payload: AddTaskInput)` | `title: str`, `priority: Literal["low", "normal", "high"] = "normal"`, `due_at: datetime \| None`, `client_event_id: str \| None` | Insere tarefa pendente em `tasks` e confirma captura rápida. |
| `list_tasks(query: ListTasksQuery)` | `status: Literal["pending", "done"] = "pending"`, `limit: int = 5` | Lista tarefas mais relevantes formatadas para tela 128x64 e resumo falado curto. |
| `complete_task(payload: CompleteTaskInput)` | `task_id: int \| None`, `title_match: str \| None`, `completed_at: datetime`, `client_event_id: str \| None` | Marca tarefa como `done` e confirma conclusão. |
| `start_focus_timer(payload: StartTimerInput)` | `session_type: Literal["study", "rest"]`, `duration_minutes: int` (`1..180`), `label: str = "Foco"`, `started_at: datetime` | Encerra timer anterior em aberto (se configurado) e inicia novo bloco em `focus_sessions`. |
| `stop_focus_timer(payload: StopTimerInput)` | `session_id: int \| None`, `reason: Literal["completed", "cancelled"] = "cancelled"`, `finished_at: datetime` | Finaliza ou cancela a sessão ativa e informa tempo decorrido. |

### 6.3 Sincronização e Cache Offline

| Função Determinística | Entrada (Pydantic) | Comportamento Previsto |
| --- | --- | --- |
| `sync_offline_queue(batch: OfflineSyncBatch)` | `device_id: str`, `events: list[OfflineQueueEvent]` | Processa eventos em ordem cronológica com idempotência por `client_event_id`, registrando resultado em `sync_audit`. |
| `build_flash_cache(query: FlashCacheQuery)` | `now: datetime`, `horizon_hours: int = 24` | Gera snapshot compacto para `flash_cache.json` contendo próximas doses, tarefas pendentes prioritárias e FAQs essenciais. |

---

## 7. Decisões Técnicas Registradas (Resumo)

- **Valores monetários em centavos (`INTEGER`):** evita erros de arredondamento de ponto flutuante no SQLite e facilita validação Pydantic.
- **Dois barramentos I2S dedicados no ESP32-S3 (`I2S0` para microfone, `I2S1` para alto-falante):** elimina conflitos de clock/taxa de amostragem entre INMP441 e MAX98357A tanto no MicroPython (V1) quanto no ESP-IDF (V2).
- **Simulador Desktop antes do hardware (Fase 1 -> Fase 3):** permite validar fluxo completo, ergonomia do OLED 128x64 bicolor, lógica de fallback offline e suíte `pytest` sem depender de montagem física imediata.
- **Golden Evaluation Set (Fase 2):** 50–100 casos versionados em `ml/evals/` para medir taxa de roteamento correto, aderência ao schema Pydantic, limpeza de TTS e 100% de respeito ao guardrail clínico do modo `SAUDE`.
