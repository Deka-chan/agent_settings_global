# Настройка безопасных консультаций Codex с Claude и Gemini

Этот файл является самодостаточной памяткой для Codex на другой машине. Он
содержит только знания о безопасном вызове Claude Code и Gemini CLI. В нём нет
ключей, токенов, адресов прокси, истории сессий или настроек моделей самого
Codex.

Доступность и смысл флагов зависят от версии установленного CLI. Перед первым
использованием и после каждого обновления нужно сверить `--help` и повторить
smoke tests.

## Обязательные правила для Codex

1. Перед вызовом внешней модели прочитать этот файл полностью.
2. Использовать Claude и Gemini как независимых консультантов. Разрешать им
   реализацию и запись только по явной просьбе пользователя.
3. Никогда не запускать обычные `claude -p` или `gemini -p` с неограниченным
   набором инструментов.
4. Промпт не является границей доступа. Ограничения обеспечиваются флагами,
   policy и, когда это важно, внешней файловой песочницей.
5. Не передавать модели API keys, auth tokens, credential files, private keys,
   пароли, полный домашний каталог или другие секреты.
6. Не считать код выхода достаточным подтверждением успеха. Проверять
   структурированный результат по правилам ниже.
7. Частичный ответ или ответ после ошибки не выдавать пользователю как полный.
8. Большую консультацию разбивать на несколько ограниченных вызовов.

## Claude: проверка окружения

```bash
claude --version
claude --help
```

Сверить наличие и смысл всех используемых ниже флагов с выводом `--help` на
целевой машине.

## Claude: каноническая консультация без инструментов

Использовать для одного ограниченного вопроса, когда весь нужный контекст можно
передать в промпте:

```bash
timeout 120s claude -p --bare \
  --tools "" \
  --permission-mode dontAsk \
  --model claude-opus-5 \
  --effort medium \
  --no-session-persistence \
  --output-format json \
  "<prompt>"
```

Промпт передавать одним безопасно экранированным позиционным аргументом. Не
склеивать недоверенный текст с shell-командой. Этот рецепт использует
позиционный аргумент; вариант с piped/stdin требует отдельного smoke test в
используемом окружении запуска.

Если `claude-opus-5` недоступна у провайдера целевой машины, сначала проверить
доступную модель коротким запросом и только затем заменить модель в локальной
копии этих инструкций.

Один запрос должен решать одну задачу. Нормальный предел ответа для устойчивой
консультации — примерно 400-600 слов. `medium` используется по умолчанию;
`high` — только для ограниченной задачи, которой действительно нужен больший
reasoning budget.

### Контракт успешного результата Claude

Принять ответ можно только при всех условиях:

```text
process exit code = 0
stdout parses as JSON
is_error = false
subtype = success
terminal_reason = completed
stop_reason = end_turn
permission_denials is an empty array
result is a non-empty string
```

Сохранять stderr и structured error для диагностики.

### Smoke test Claude

```bash
timeout 60s claude -p --bare \
  --tools "" \
  --permission-mode dontAsk \
  --model claude-opus-5 \
  --effort medium \
  --no-session-persistence \
  --output-format json \
  'Return exactly: CLAUDE_OK'
```

Кроме общего контракта требуется `result = CLAUDE_OK`.

## Claude: read-only консультация по репозиторию

Запускать из корня нужного репозитория и называть точные пути:

```bash
timeout 180s claude -p --safe-mode \
  --tools "Read,Glob,Grep" \
  --permission-mode dontAsk \
  --model claude-opus-5 \
  --effort low \
  --no-session-persistence \
  --output-format stream-json --verbose \
  "Inspect only these paths: <exact paths>. <question>"
```

До принятия ответа проверить событие `type=system, subtype=init`:

- `tools` содержит только ожидаемые read-only tools;
- `mcp_servers` пуст;
- любой неожиданный tool или MCP делает запуск недействительным.

До принятия финального события `type=result` дополнительно проверить:

- `subtype=success`, `is_error=false` и `terminal_reason=completed`;
- `permission_denials` пуст;
- каждый обязательный `tool_use` завершился успешным `tool_result`.

Claude может корректно завершить разговор и вернуть код `0`, даже если нужное
чтение было запрещено. Поэтому общий контракт результата без этих дополнительных
проверок недостаточен для read-only консультации.

`--tools` ограничивает встроенные инструменты, но обычная конфигурация может
отдельно добавить MCP. Поэтому для чистого чтения используется `--safe-mode`.
Не использовать `--dangerously-skip-permissions`.

Если неизменность файлов критична, финальной границей служит host sandbox или
read-only mount. Текстовый запрет в промпте недостаточен.

## Claude: нюанс `--bare`

Даже когда событие `init` содержит `tools=[]` и `mcp_servers=[]`, оно может
перечислять metadata установленных plugins, skills, agents и slash commands.
Следовательно:

- нельзя утверждать, что `--bare` удаляет все следы customizations;
- callable tools и MCP проверяются отдельно;
- выборочные plugin-профили нельзя использовать без отдельных тестов
  `--plugin-dir` и plugin-provided MCP на установленной версии.

## Claude: долгие и фоновые задачи

Нативный `claude --background` несовместим с `-p/--print`; CLI явно отклоняет
эту комбинацию. Для фоновой работы оставить каноническую команду неизменной, а
фоновое выполнение поручить harness Codex: сохранить process/session ID, ждать
завершения и затем проверить финальный JSON.

Для наблюдаемого долгого вызова:

```bash
timeout 300s claude -p --bare --tools "" \
  --permission-mode dontAsk \
  --model claude-opus-5 \
  --effort high \
  --no-session-persistence \
  --output-format stream-json --verbose \
  --include-partial-messages \
  "<one bounded task>"
```

Без `--include-partial-messages` thinking telemetry может поступать, а текст
ответа оставаться буферизованным. Не считать это зависанием и не прерывать живой
процесс только из-за отсутствия финального текста.

Для независимого второго мнения не использовать `--continue` и `--resume`:
они импортируют предыдущее состояние разговора.

## Claude: ошибки и reasoning telemetry

`overloaded_error`, retryable `5xx` и обрыв транспорта являются ошибками
сервиса. No-tool и read-only консультацию без побочных эффектов можно повторить
не более трёх раз с растущими задержками. Операции с побочными эффектами нельзя
повторять без доказанной идемпотентности.

Некоторые прокси заменяют upstream SSE `overloaded_error` на общий `502`.
Сохранять исходный error type и request ID, если они доступны. При повторных
таймаутах уменьшать объём задачи или effort, а не запрашивать один огромный
ответ.

Когда важно проверить наличие reasoning, использовать `stream-json --verbose`
и удостовериться, что:

1. После `init` растут события `thinking_tokens`.
2. Перед ответом присутствует подписанный блок `type=thinking`.
3. Итог содержит проверяемое доказательство, тест, derivation или citation.

Telemetry подтверждает вычисление, но не правильность вывода.
На короткой задаче с `--effort low` reasoning telemetry может отсутствовать.
Если она обязательна для проверки, использовать содержательную задачу и повысить
effort; отсутствие telemetry само по себе не доказывает сбой модели.

## Gemini: проверка окружения

```bash
gemini --version
gemini --help
```

Сверить используемые ниже флаги с выводом `--help` на целевой машине.
Авторизация настраивается отдельно. Никогда не печатать и не переносить
credential values вместе с этим файлом.

## Gemini: материализация policy

Для описанного безопасного режима Gemini запускается только с явными
policy-файлами. Этот документ остаётся единственным переносимым источником, а
Codex на целевой машине один раз создаёт два локальных файла из точных блоков
ниже. Запись вне workspace выполнять только с разрешением, соответствующим
политике той машины.

Каталог:

```bash
consult_memory_dir="${CODEX_HOME:-$HOME/.codex}/memories"
mkdir -p -- "$consult_memory_dir"
chmod 700 -- "$consult_memory_dir"
```

Файл `$consult_memory_dir/gemini-no-tools.toml`:

```toml
[[rule]]
toolName = "*"
decision = "deny"
priority = 999
interactive = false
denyMessage = "This Gemini consultation does not permit tool use."
```

Файл `$consult_memory_dir/gemini-read-only.toml`:

```toml
[[rule]]
toolName = "*"
decision = "deny"
priority = 998
interactive = false
denyMessage = "Codex consultation permits repository reads only."

[[rule]]
toolName = ["glob", "grep_search", "list_directory", "read_file", "read_many_files"]
decision = "allow"
priority = 999
interactive = false
```

Не помещать эти policy в `~/.gemini/policies/`: файлы оттуда автоматически
подмешиваются в обычную интерактивную работу Gemini. Передавать их явно через
`--policy`.

Gemini CLI 0.52.0 молча загружает ноль пользовательских правил для
несуществующего policy-файла. Поэтому каждый рецепт ниже сначала выполняет
fail-closed проверку `test -s`; отсутствие или пустота policy должны остановить
запуск до обращения к Gemini.

## Gemini: консультация без инструментов

```bash
consult_memory_dir="${CODEX_HOME:-$HOME/.codex}/memories"
policy_file="$consult_memory_dir/gemini-no-tools.toml"
test -s "$policy_file" || {
  printf 'Missing or empty Gemini policy: %s\n' "$policy_file" >&2
  exit 1
}

timeout 60s gemini -p '<prompt>' \
  -e none \
  --approval-mode plan \
  --policy "$policy_file" \
  --output-format json \
  < /dev/null
```

`-p` включает headless mode. `< /dev/null` делает stdin детерминированным,
поскольку Gemini добавляет stdin к `-p`. `-e none` отключает extensions. Policy
не скрывает tools от модели: он блокирует выполнение текущих и будущих built-in,
extension и MCP tool calls. Отклонённая попытка остаётся видна в telemetry.

Для вопроса без проектного контекста запускать из заведомо пустого каталога с
`--skip-trust`: даже при `tool_calls: 0` Gemini может получить автоматический
контекст текущего проекта.

## Gemini: read-only консультация по репозиторию

Запускать из корня репозитория:

```bash
consult_memory_dir="${CODEX_HOME:-$HOME/.codex}/memories"
policy_file="$consult_memory_dir/gemini-read-only.toml"
test -s "$policy_file" || {
  printf 'Missing or empty Gemini policy: %s\n' "$policy_file" >&2
  exit 1
}

timeout 90s gemini -p \
  'Read the named repository paths only. <question>' \
  -e none \
  --approval-mode plan \
  --policy "$policy_file" \
  --output-format stream-json \
  < /dev/null
```

Read-only policy разрешает только `glob`, `grep_search`, `list_directory`,
`read_file` и `read_many_files`. Shell, network, subagents, edits, plan-file
writes и MCP запрещены.

Policy разрешает чтение во всём текущем Gemini workspace. Промпт не может
сузить это разрешение. Для точного набора файлов создать отдельный policy:

```toml
[[rule]]
toolName = "*"
decision = "deny"
priority = 998
interactive = false
denyMessage = "Only explicitly listed files may be read."

[[rule]]
toolName = "read_file"
argsPattern = '"file_path":"(AGENTS\.md|GEMINI\.md)"'
decision = "allow"
priority = 999
interactive = false
```

Regex изменять консервативно и проверять каждый streamed `tool_use`.

## Gemini: контракт результата

Для JSON:

- `response` — непустая строка;
- отсутствует API error;
- для deny-all консультации число попыток tool calls равно нулю, включая
  отклонённые policy попытки.

Для stream JSON:

- проверить каждый `tool_use` и `tool_result`;
- финальный status равен `success`;
- при требовании неизменности сверить hashes или `git diff`.

Сохранять stderr. Gemini может самостоятельно повторять `503`, поэтому внешний
`timeout` обязателен. Код выхода сам по себе не подтверждает успех.

### Smoke test Gemini

```bash
consult_memory_dir="${CODEX_HOME:-$HOME/.codex}/memories"
policy_file="$consult_memory_dir/gemini-no-tools.toml"
test -s "$policy_file" || {
  printf 'Missing or empty Gemini policy: %s\n' "$policy_file" >&2
  exit 1
}

timeout 60s gemini -p 'Return exactly: GEMINI_OK' \
  -e none \
  --approval-mode plan \
  --policy "$policy_file" \
  --output-format json \
  < /dev/null
```

Кроме общего контракта требуется ответ `GEMINI_OK` и ноль tool calls.

## Gemini: trust, модели и известные ловушки

В недоверенном workspace Gemini может отказаться работать ещё до обращения к
модели или заменить запрошенный approval mode на `default`. `--skip-trust`
использовать только после проверки cwd и подключения подходящего deny-all или
read-only policy.

Доступность модели является свойством текущего провайдера. Выбор может зависеть
от `--model`, environment, settings и provider routing. Если нужна точная
модель, выполнить короткий probe и проверить telemetry.

- Команду просмотра extensions выбирать по `--help` установленной версии; не
  считать разные формы команды эквивалентными без проверки.
- Оставлять `-e none`, даже если extensions сейчас не установлены.
- Не использовать `--resume` для независимого второго мнения.
- Не использовать `--approval-mode auto_edit`, `--approval-mode yolo` или
  `--yolo` для консультации.
- Не подавлять stderr при диагностике.

## Повторная проверка после переноса или обновления

На новой машине выполнить:

1. Claude no-tool smoke test.
2. Claude read-only запуск и проверить `init.tools` и `init.mcp_servers`.
3. Gemini deny-all smoke test и подтвердить ноль tool calls.
4. Gemini read-only test: одно разрешённое чтение и одна заблокированная запись.
5. Проверить hashes тестовых файлов до и после.
6. Удалить или переименовать тестовый Gemini policy и подтвердить, что
   fail-closed проверка останавливает запуск до обращения к модели.

До прохождения этих шести пунктов считать установку подготовленной, но не
проверенной.

## Что не переносить вместе с этим файлом

- `auth.json` и credential stores;
- `~/.claude/` и `~/.gemini/` целиком;
- API keys, auth tokens и proxy credentials;
- историю, sessions, SQLite-базы и shell snapshots;
- trust-списки проектов и approval allowlists;
- server, SSH и VPN memories.
