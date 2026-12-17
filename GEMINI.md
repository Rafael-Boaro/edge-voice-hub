# Instruções Permanentes para Agentes Gemini (`GEMINI.md`)

Este arquivo contém as regras permanentes e obrigatórias do repositório **Edge Voice Hub** (espelhadas em `AGENTS.md`). Siga-as em todas as tarefas de planejamento, implementação, testes, ML e firmware.

---

## 1. Zero SQL Arbitrário

- **Nunca permitir SQL gerado por LLM** nem consultas dinâmicas construídas por concatenação de strings.
- Toda operação de banco de dados no `SQLite` passa **estritamente por funções determinísticas** com entrada e saída validadas via **Pydantic**, utilizando exclusivamente queries SQL parametrizadas.
- Alterações de schema ou assinatura de função devem ser refletidas em `docs/ARCHITECTURE.md`.

---

## 2. Guardrail de Saúde (Modo `SAUDE`)

- **Nunca inventar dosagem, posologia, diagnóstico ou recomendação médica.**
- Dúvidas sobre medicamentos devem responder **somente com base na tabela fechada `bulas_faq`** (além dos agendamentos/histórico cadastrados localmente).
- Qualquer pergunta fora da base fechada ou que solicite orientação clínica deve ser **recusada com segurança**, declarando ausência da informação na base local e orientando procurar médico, farmacêutico ou a bula oficial.

---

## 3. Saída TTS Limpa (`tts_text`)

- Textos enviados ao `Piper TTS` (`tts_text`) devem ser **curtos, naturais em PT-BR** e **totalmente livres de Markdown, emojis, marcadores de lista e símbolos técnicos**.
- Evitar caracteres ou abreviações que causem leitura artificial no TTS; manter `tts_text` independente das abreviações compactas do OLED.

---

## 4. Arquitetura Híbrida (Online Local + Fallback Offline)

- Preservar **compatibilidade total** entre o **Modo Online Local** (FastAPI) e o **Modo Fallback Offline** (`flash_cache.json` para leitura autônoma + `offline_queue.json` como fila *store-and-forward*).
- Eventos enfileirados offline devem ser **idempotentes** (com `client_event_id` único e timestamp ISO-8601) para sincronização segura sem duplicação no SQLite.
- Manter paridade estrita do contrato JSON entre `simulator/` e `firmware/`.

---

## 5. Padrão do Display OLED 128x64 Bicolor (SSD1306)

Respeitar sempre a geometria física do OLED 0,96" bicolor (128x64 px) tanto no Simulador Desktop quanto no Firmware:

- **Topo (`0–15 px`, amarelo):** `oled_top` — modo ativo (`SAUDE`/`FOCO`), status de conexão (`LAN`/`OFF`) e relógio.
- **Centro (`16–51 px`, azul):** `oled_body` — informação principal, menu ou confirmação em poucas linhas curtas.
- **Rodapé (`52–63 px`, azul):** `oled_footer` — legendas curtas de ação para o direcional 5D e botões físicos.
- Nunca desenhar texto atravessando a divisão física entre `y=15` (amarelo) e `y=16` (azul).

---

## 6. Regras Adicionais de Projeto

- **Air-gapped por padrão:** nenhuma chamada a APIs externas de nuvem em runtime.
- **Hardware ESP32-S3 N16R8:** seguir estritamente `firmware/PINOUT.md` (nunca usar GPIOs `26–37`, strapping `0, 3, 45, 46`, USB `19, 20`, UART0 `43, 44`, e preservar `GPIO 48` para o LED RGB embutido).
- **Verificação:** cobrir regras determinísticas, guardrails e sincronização offline com `pytest` em `tests/`, e manter `AGENTS.md` e `GEMINI.md` sincronizados.
