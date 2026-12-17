# Regras Permanentes do Repositório (`AGENTS.md`)

Este documento define as **regras inegociáveis** que qualquer agente de IA ou desenvolvedor deve seguir ao trabalhar no projeto **Edge Voice Hub**. Estas diretrizes valem para todas as fases (backend, simulador, ML/evals, testes e firmware).

---

## 1. Zero SQL Arbitrário

- **Proibido gerar ou executar SQL produzido por LLM.** O modelo de linguagem (`Llama 3.2`) nunca escreve queries e nunca acessa o banco diretamente.
- Toda leitura ou escrita no `SQLite` deve passar **estritamente por funções determinísticas em Python**, com entrada e saída validadas por modelos `Pydantic`.
- Todas as queries internas às funções determinísticas devem ser fixas e parametrizadas (`?` / `:param`), proibindo qualquer concatenação ou interpolação de strings com dados de entrada.
- Novos casos de uso devem primeiro definir o contrato Pydantic e a função determinística correspondente em `docs/ARCHITECTURE.md` antes de serem implementados.

---

## 2. Guardrail de Saúde (Modo `SAUDE`)

- **Nunca inventar dosagem, posologia, intervalo de uso, diagnóstico ou recomendação médica.**
- Perguntas sobre medicamentos devem ser respondidas **exclusivamente com base na tabela fechada e auditada `bulas_faq`** (e nos registros cadastrados pelo próprio usuário para horários/doses).
- Se a pergunta estiver fora da base fechada, for ambígua ou pedir conduta clínica (ex.: *"posso dobrar a dose?"*, *"posso misturar com álcool?"* sem entrada validada na `bulas_faq`), o sistema deve **recusar com segurança**, informar que a informação não consta na base local de bulas e orientar a consulta a um médico, farmacêutico ou à bula oficial.
- Nunca permitir que o LLM "complete" lacunas de conhecimento médico com memória paramétrica.

---

## 3. Saída TTS Limpa (`tts_text`)

- Todo texto destinado ao sintetizador `Piper TTS` (`tts_text`) deve ser:
  - **Curto e direto**, em **português brasileiro (PT-BR) natural**.
  - **100% livre de Markdown** (sem `**`, `*`, `#`, `` ` ``, blocos de código, links ou listas com `-` / `•`).
  - **Livre de emojis e símbolos estranhos** (sem `✅`, `⚠️`, `->`, `|`, `/`, `%` isolados ou abreviações truncadas que soem mal na fala).
- Preferir frases faláveis de forma natural (ex.: `"25 reais e 50 centavos"` ou `"25 reais"` em vez de `"R$25,50"` quando houver risco de leitura truncada; `"14 horas e 30 minutos"` ou `"14 e meia"` em vez de `"14:30h"`).
- Manter separação estrita entre o texto compacto de tela (`oled_top`, `oled_body`, `oled_footer`) e o texto falado (`tts_text`).

---

## 4. Arquitetura Híbrida (Online Local + Fallback Offline)

- O sistema deve manter **compatibilidade total** entre:
  - **Modo Online Local:** ESP32-S3 ou Simulador comunicando-se via HTTP/JSON com o servidor local FastAPI.
  - **Modo Fallback Offline:** operação autônoma usando `flash_cache.json` (leitura local de alarmes, agendamentos e FAQs essenciais) e `offline_queue.json` (fila *store-and-forward* de eventos registrados offline).
- Toda mutação passível de ocorrer offline (confirmar dose, adiar dose, registrar gasto/tarefa simples) deve carregar um identificador único gerado no cliente (`client_event_id` + timestamp ISO-8601) para garantir **sincronização idempotente** no servidor (sem duplicidade em reenvios).
- O **Simulador Desktop** (`simulator/`) e o **Firmware ESP32-S3** (`firmware/`) devem consumir exatamente o mesmo contrato JSON definido em `docs/ARCHITECTURE.md`.

---

## 5. Padrão do Display OLED 128x64 Bicolor (SSD1306)

O display físico é um **OLED 0,96" SSD1306 128x64 bicolor** com divisão fixa de hardware em duas cores. Todo layout (no simulador e no firmware) deve respeitar rigorosamente as 3 zonas:

| Zona | Coordenada Y | Cor Física | Campo JSON | Uso Padrão |
| --- | --- | --- | --- | --- |
| **Topo** | `0–15 px` (16 px) | **Amarelo** | `oled_top` | Modo (`SAUDE`/`FOCO`), status de rede (`LAN`/`OFF`), relógio |
| **Centro** | `16–51 px` (36 px) | **Azul** | `oled_body` | Conteúdo principal, alerta, confirmação ou menu (até 3–4 linhas curtas) |
| **Rodapé** | `52–63 px` (12 px) | **Azul** | `oled_footer` | Dicas curtas de ação dos botões físicos / direcional 5D |

- Nenhum elemento de texto pode cruzar a fronteira física entre o pixel `15` (amarelo) e o pixel `16` (azul).
- Respeitar a densidade legível de caracteres (até ~16 caracteres/linha com fonte 8px ou ~21 caracteres/linha com fonte 6px) para evitar truncamento imprevisível.

---

## 6. Diretrizes Complementares de Engenharia

- **Fonte da verdade de arquitetura e hardware:** consultar e manter atualizados `docs/ARCHITECTURE.md` (contratos e schemas) e `firmware/PINOUT.md` (pinos GPIO permitidos para ESP32-S3 N16R8).
- **Segurança de hardware:** nunca atribuir periféricos aos GPIOs `26–37` (Flash/PSRAM Octal), `0, 3, 45, 46` (strapping), `19, 20` (USB nativo), `43, 44` (UART0) ou reutilizar o `GPIO 48` (reservado para o LED RGB embutido).
- **Operação 100% offline:** não introduzir dependências de APIs em nuvem, telemetria externa ou chamadas de rede fora da LAN/localhost em tempo de execução.
- **Testabilidade:** toda função determinística, validação Pydantic, fluxo de fallback offline e guardrail de saúde deve ser coberto por testes automatizados (`tests/`) e, na Fase 2, validado no Golden Evaluation Set (`ml/evals/`).
- **Consistência documental:** manter `AGENTS.md` e `GEMINI.md` sincronizados sempre que uma regra permanente for revisada.
