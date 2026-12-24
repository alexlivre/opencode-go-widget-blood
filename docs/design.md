# Design — OpenCode Go Blood Widget

Contrato do que deve ser verdade no fim. Decisões numeradas em `docs/DECISIONS.md`; evidência em `docs/research/blood-widget.md`. Este documento não prescreve corpo de função nem de teste.

## Contexto

- **Pedido:** HUD local que (1) mostra a cota do OpenCode Go — janelas de 5 horas, semanal e mensal — e (2) avisa quando o catálogo Go muda: modelo novo/removido ou valor de crédito mensal (`go.monthly_usage`) alterado. A chave da API pode ser adicionada, trocada e removida pela própria aplicação (D-20, D-21). A UI foi renovada com tema slate translúcido, modo compacto, opacidade ajustável e posicionamento por arrasto (D-23…D-26).
- **API OpenCode (S1–S5):** `GET https://opencode.ai/inference/go/v1/usage` (Bearer, percentual + `resetsAt`), `GET https://opencode.ai/inference/go/v1/models` (público; `data[]` com `id`, `name`, `go.monthly_usage.{go,go-plus,go-teams}`, `cost`). Exemplo verificado em 2026-12-24: `deepseek-v4.1-flash` → `monthly_usage.go = 100`, `cost` input `$0.15`/output `$0.60` por 1M tokens; `deepseek-v4.1-flash-fast` → `20`.
- **Ambiente alvo (S15):** Pop!_OS 26.04 LTS, desktop COSMIC 1.12 em Wayland; `cosmic-comp` expõe `zwlr_layer_shell_v1`. A máquina não tem `clang`, headers `-dev` nem Blood instalados (S15, S16).
- **Licença e publicação (S22, D-27):** o código e a documentação originais estão sob a MIT + NO CLAUDE License (MITNC-1.0, `LicenseRef-MITNC-1.0`) — source-available, não OSI — no repositório público <https://github.com/alexlivre/opencode-go-widget-blood>, com README em inglês, capturas e créditos; Blood (MIT) e wgpu-native (Apache-2.0/MIT) não são vendorizados e ficam sob suas licenças (`THIRD_PARTY_NOTICES.md`).
- **Linguagem (S6–S14):** Blood `v0.0.22` (MIT, pré-alpha). `pkg/ui` abre HUD layer-shell (`Window.open_layer`); `pkg/http` + `pkg/tls` fazem HTTPS; `std.json`/`std.sys` dão JSON, env e fs; `std.tasks` + `Shared<Mutex>` dão a task de polling (S10, S11). Aviso do projeto: criptografia/TLS sem auditoria (S9).

### Tecnologias decididas

| Tecnologia | Versão | Licença | O que resolve | Por que encaixa | Custo / ressalva |
|---|---|---|---|---|---|
| Blood (compilador, `std`, `pkg/ui`, `pkg/http`) | `0.0.22` (S6, S16) | MIT (S14) | linguagem, UI nativa GPU, HTTP/TLS/JSON/fs/tasks | pedido do usuário; `pkg/ui` já expõe layer-shell e o cliente HTTP cobre os dois GETs | pré-alpha sem retrocompatibilidade; TLS/cripto sem auditoria (S9); toolchain 132 MB e pré-requisitos de build |
| wgpu-native | `29.0.1.1` (S13) | Apache-2.0 (S13) | backend de renderização exigido pelo `pkg/ui` no Linux | requisito declarado do `pkg/ui/README.md`; asset oficial Linux x86_64 disponível | zip de 16 MB fora das paths do sistema + wrapper `BLOOD_CC`; dep de build, não de runtime do projeto |
| API OpenCode Go (`opencode.ai/inference/go/v1`) | documentada em 2026-12-24 (S1, S2) | serviço (não é software) | cota (percentual e reset) e catálogo (`monthly_usage`, `cost`) | única fonte oficial; `models` é público; `usage` aceita a chave do assinante | `monthly_usage` é limite equivalente por modelo, não saldo; catálogo pode mudar de forma (parser tolerante + baseline versionada) |

## Objetivo e escopo

Um binário Blood, sem instalador de sistema, iniciado pelo usuário no COSMIC, que:

1. Exibe um painel layer-shell sempre visível (camada `Top`, sem roubar teclado, sem reservar área): 360 × 512 pt no layout padrão ou 328 × 232 pt no compacto, opacidade ajustável, no canto inferior direito por padrão ou em posição salva; três medidores de cota na ordem **5 horas** (`rolling`), **Semanal** (`weekly`), **Mensal** (`monthly`) (no compacto, 5 horas largo + Semanal/Mensal lado a lado e linha de status do catálogo) e a lista de mudanças do catálogo no layout padrão.
2. Consulta a cota a cada 60 s com a chave do assinante (salva pelo widget ou `OPENCODE_API_KEY` do ambiente) e o catálogo a cada 900 s sem chave.
3. Persiste o snapshot normalizado do catálogo em JSON local, compara cada resposta com o snapshot anterior e transforma diferenças em eventos (adicionado, removido, crédito mudou, preço mudou).
4. Mostra os eventos no HUD com contador de não lidos e botão **Visto**; numa primeira execução (ou estado inválido) grava o baseline sem gerar alertas.
5. Permite adicionar, trocar e remover a chave da API em um diálogo próprio, aberto automaticamente quando não há chave e pelo botão **Chave** do HUD.
6. Permite encerrar pelo botão **Fechar**, parando o worker sem deixar processo pendente.

## Fora de escopo

- Applet nativo do `cosmic-panel`, extensão GNOME, bandeja ou Waybar.
- Notificação de desktop / DBus / `notify-send`.
- Gasto por modelo em tempo real (não existe no `/usage`; o percentual é da allowance compartilhada) e gráficos históricos.
- Console API (`/console/api/v2/usage/export`, CSV), inferência, WebSocket, imagens, embeddings, decisões.
- Múltiplos provedores, múltiplas contas, auto-update, empacotamento `.deb`/Flatpak.
- Rust, GTK, Electron, dependências fora de `std` + `pkg/ui` + `pkg/http` do próprio Blood.

## Invariantes

| # | Invariante | Consequência |
|---|---|---|
| I-1 | A chave da API (salva pelo widget ou `OPENCODE_API_KEY`) existe em memória, no header `Authorization` do GET de usage e, quando o usuário salva no diálogo, no arquivo irmão `api_key` (0600). | Nunca aparece em `state.json`, log, URL, mensagem de erro ou texto do HUD; o campo do diálogo mostra `*`. GET de models não leva `Authorization`. |
| I-2 | Rede e disco nunca rodam em `draw`/`on`; a UI lê apenas estado compartilhado. | Nenhum frame espera I/O; timeout de 20 s não congela o HUD. |
| I-3 | Baseline é silenciosa; só há evento na diferença entre dois snapshots válidos consecutivos. | Primeiro start/estado inválido/schema desconhecido → 0 eventos. |
| I-4 | `state.json` é escrito atomicamente com `schema_version: 1`; até 50 eventos; `seq` nunca reutilizado. | Leitura concorrente vê arquivo antigo ou novo, nunca parcial. |
| I-5 | Valor antigo nunca é exibido como atual depois de uma falha. | UI mostra erro + “desatualizado” + última atualização. |
| I-6 | O HUD não reserva área nem captura teclado. | `exclusive_zone: 0`, `keyboard: WaylandKeyboard.None`; fallback toplevel se não houver layer-shell. |
| I-7 | Só os campos de D-3 geram alerta. | Nenhum “evento” para mudança de descrição, flags ou capabilities. |
| I-8 | O binário só faz GET nos dois hosts/URLs do protocolo. | Nenhum POST/PUT; nenhum host além de `opencode.ai`. |
| I-9 | Preferências de UI vivem em `ui_prefs.json` (schema 1): opacidade 0,35–1,0 (padrão 0,92), flag compacta e posição `x`/`y` opcional; nunca contêm chave nem dados do catálogo. | Ausente/inválido → padrões; escrita atômica pelo worker; apagar o arquivo com o widget fechado restaura o padrão. |
| I-10 | O HUD tem layout padrão 360×512 e compacto 328×232; a opacidade altera só o alfa de fundos/superfícies/bordas (texto opaco); **Mover** persiste a posição e reabre na nova âncora; o HUD continua sem teclado. | UI headless + capturas de tela (S21); S-4b manual para interações de ponteiro. |

## Arquitetura

| Componente | Responsabilidade | Depende de |
|---|---|---|
| `main` | Resolve a chave (arquivo `api_key` > `OPENCODE_API_KEY`), o caminho de estado e `ui_prefs.json`; abre o diálogo de chave quando não há chave ou quando o HUD pede (**Chave**); carrega/valida `state.json` e as preferências de UI; abre a janela layer-shell no tamanho/posição salvos (ou 360×512 no canto inferior direito); consulta a área visível do display; cria o estado compartilhado e o worker; ao receber `resize_pending`, aplica `WindowHost.set_logical_size` + `EV_RESIZE`; ao fechar, sinaliza parada, junta o worker e persiste preferências pendentes; em **Chave** ou **Mover** (`reopen_move`), repete o ciclo com a chave/posição novas. | `std.sys.Env`, `std.sys.Fs`, `std.tasks`, `http.Client.Host`, `ui.WindowHost`, `ui.WaylandHost` |
| `worker` (task) | Agenda e executa os dois GETs; valida JSON; aplica `diff_catalog`; atualiza snapshot/eventos; persiste `state.json`; publica resultado/erro no compartilhado; persiste `ack` e `ui_prefs.json` (`prefs_dirty`/`prefs_rev`) dentro de 1 s e no flush final. | `pkg/http`, `std.sys.Env`, `std.sys.Fs`, `std.time` |
| `catalog` (puro) | Parsers, normalização do snapshot, `diff_catalog`, codificação/decodificação e validação do estado, retenção de 50 eventos, atribuição de `seq`. | `std`, `std.json` |
| `viewmodel` (puro) | Formatação UTC, textos de status/erro, rótulos de eventos, contagem de não lidos, seletor de estado de tela. | `catalog` |
| `ui` (puro) | `draw`/`on` sobre `Shared<Mutex<Visão>>`: renderiza o HUD padrão (360×512) e o compacto (328×232), cards de cota, seção de catálogo/status, botões **Mover**, **Chave**, **Mini**/**Normal**, **Visto**, **Fechar** e slider **Opacidade**; tick de 1 s via `Cmds.after`; `draw_setup`/`on_setup` desenham e tratam o diálogo de chave mascarado. | `pkg/ui`, estado compartilhado |
| `keyfile` (puro + FS) | Validação da chave (ASCII visível), máscara `*`, reconstrução da edição mascarada, resolução da fonte (salva > ambiente) e leitura/gravação/remoção do arquivo `api_key` (0600). | `std.sys.Fs`, `std.text` |
| `prefs` (puro + FS) | Codec/validação de `ui_prefs.json` (`opacity`, `compact`, `x`, `y`), clamp de opacidade, origem/clamp da posição na área visível e leitura/gravação atômica; nunca contém segredo. | `std.sys.Fs`, `std.json`, `std.f32` |

Fluxo principal:

```text
main → worker(task) ──GET usage/models──► opencode.ai
                     ├─ diff/persist ─────► state.json
                     └─ publica ──────────► Shared<Mutex<Visão>>
ui (tick 1s / clique) ──lê───────────────► Shared ⇒ draw
```

**Regra de concorrência (D-7).** O worker é uma task fornecida por `std.tasks.PoolTasks` no root; usa `http.Client.Host`; recebe um `Shared<Mutex<Visão>>` (cópia via `share()`) e um `CancelToken`/`WaitFlag` de parada. A janela é aberta com `ui.Window.open_layer(...)` + `ui.Scene` + `Window.run_with(...)`; `draw`/`on` capturam somente o `Shared` e o estado local da UI. O worker não escreve UI diretamente; a UI descobre mudanças no próximo tick. O worker verifica o pedido de parada entre operações e dorme de forma cancelável; `main` junta a task antes de retornar. **Spike S-2** deve provar esse padrão em `v0.0.22`; se não compilar, a decisão D-7 é reaberta antes de qualquer adaptação.

**Tipo do estado compartilhado (contrato):**

```text
Visão {
  quota: QuotaVisão {
    last_good: Option<QuotaSnapshot>,
    error: Option<UiError>,
    last_success_at: Option<u64>,   // unix segundos UTC
    last_attempt_at: Option<u64>,
    key_missing: bool
  },
  catalog: CatalogVisão {
    last_success_at: Option<u64>,
    error: Option<UiError>,
    persist_error: Option<UiError>,
    snapshot_present: bool,
    next_seq: u64,
    ack_seq: u64,
    events: Vec<CatalogEvent>       // até 50, ordem crescente de seq
  },
  ack_dirty: bool,                  // setado pela UI; worker persiste e limpa
  quit: bool                        // setado pelo botão Fechar; worker encerra
}
```

Campos de UI adicionados a `Visão`: `prefs: UiPrefs { opacity, compact, x, y }`, `prefs_dirty`, `prefs_rev`, `resize_pending`, `reopen_move`, `drag_active`, `screen_w`, `screen_h`; `UiState` guarda `drag_active`/`drag_base_x`/`drag_base_y` (estado efêmero do arrasto).

`UiError { kind: UiErrorKind, message: str, http_status: Option<u16> }`, com `UiErrorKind` em `{ Network, Timeout, Unauthorized, Forbidden, RateLimited, InvalidResponse, Http, State }`. `message` é exibível, curta, em português, sem token nem corpo bruto além de `error.message` do servidor.

## Protocolo

### Requisições

| Uso | Método e URL | Cabeçalhos | Timeout / limite | Cadência |
|---|---|---|---|---|
| Cota | `GET https://opencode.ai/inference/go/v1/usage` | `Authorization: Bearer <OPENCODE_API_KEY>`, `Accept: application/json`, `User-Agent: opencode-go-widget-blood/0.1` | total 20 000 ms (connect 5 000, headers 10 000, idle 10 000), corpo ≤ 65 536 bytes | no start e a cada 60 s |
| Catálogo | `GET https://opencode.ai/inference/go/v1/models` | `Accept: application/json`, `User-Agent: opencode-go-widget-blood/0.1` (sem `Authorization`) | total 20 000 ms, corpo ≤ 4 194 304 bytes | no start e a cada 900 s |

- A chave efetiva é a salva pelo widget em `.../opencode-go-widget-blood/api_key` (validada como ASCII visível, sem espaços) se existir; senão `std.sys.Env.var("OPENCODE_API_KEY")` (também validada). Sem nenhuma das duas: `key_missing = true` → **nenhuma** requisição de `usage` é feita e não é erro de rede. Remover a chave salva volta a usar o ambiente, se definido.
- Sem `Retry-After`, falha → próxima tentativa no próximo tique do timer correspondente (60 s / 900 s). `429` com `Retry-After` Δ segundos → próxima tentativa em `max(intervalo, Δ)` (Δ inválido ou ausente → intervalo). Sem retry interno na mesma tentativa.
- Usar tempo monotônico para intervalos; relógio de parede (unix s UTC) só para exibição e `detected_at`/`fetched_at`.
- Implementação: cada requisição é uma tentativa única via `http.ClientFetch(http.ClientFetchConfig.default())` fornecido no `main` (`ClientFetch` é single-hop, sem pool nem redirecionamentos; um 3xx é erro `HTTP 3xx`), executada pelo worker num `http.Client` compartilhado. `Retry-After` só altera a cadência em `429`.

### JSON de `usage` (200) — validação

```json
{
  "usage": {
    "rolling": { "status": "ok", "percent": 30, "resetsAt": "2026-11-21T15:00:00.000Z" },
    "weekly":  { "status": "rate-limited", "percent": 100, "resetsAt": "2026-11-23T00:00:00.000Z" },
    "monthly": { "status": "ok", "percent": 50, "resetsAt": "2026-12-01T00:00:00.000Z" }
  }
}
```

- `usage.rolling`, `usage.weekly`, `usage.monthly` obrigatórios e são objetos.
- `status`: string não vazia (valor desconhecido é aceito e exibido como recebido).
- `percent`: inteiro `0..100`; fora disso ou tipo errado → resposta inválida.
- `resetsAt`: string não vazia; formato exibido conforme UI (não bloqueia a validação se não for parseável como ISO).
- Campos extras ignorados. `usage` ausente, formato errado ou JSON inválido → `InvalidResponse`.

### JSON de `models` (200) — validação e normalização

```json
{
  "data": [
    { "id": "deepseek-v4.1-flash", "name": "DeepSeek V4.1 Flash 1214",
      "go": { "monthly_usage": { "go": 100, "go-plus": 200, "go-teams": 105 } },
      "cost": { "text": { "input": { "price": 0.15, "cache": { "read": 0.003 } }, "output": { "price": 0.6 } } } }
  ]
}
```

- Topo: objeto com `data` array; itens que não sejam objeto ou sem `id` string não vazia → resposta inválida; `id` duplicado → inválida.
- `name`: string; vazio/ausente → normalizado para o próprio `id`.
- `go` e `go.monthly_usage`: objetos opcionais; `null` (ou ausente) significa "sem planos". Chaves monitoradas: `go`, `go-plus`, `go-teams`; cada uma, se presente dentro do objeto, deve ser número finito; ausente = plano não presente no snapshot; valor não numérico ou `null` dentro de `monthly_usage` → resposta inválida. O payload real de 2026-12-24 traz `go.monthly_usage: null` em `iceman-contributor-free` e `beam-contributor` (S17). Outras chaves de `go`/`monthly_usage` ignoradas.
- `cost`: qualquer valor JSON válido (normalmente objeto), ausente ou `null`; `null` é normalizado para "sem preço" (equivalente a ausente), objetos comparados sem ordem de chaves, arrays em ordem, números por valor.
- Campos extras ignorados; a ordem dos itens em `data` é irrelevante (mapa por `id`).
- **Guarda de catálogo vazio:** `data: []` com snapshot anterior não vazio → `InvalidResponse` (não gera `removed` em massa). `data: []` sem snapshot anterior → snapshot vazio válido.

### Mapa de erros → `UiError`

| Situação | `kind` | `message` exibida (exata) | Ação |
|---|---|---|---|
| Chave ausente/vazia | — (`key_missing`) | `OPENCODE_API_KEY não definida` | não chamar `/usage` |
| HTTP 401 em usage | `Unauthorized` | `Chave ausente ou inválida (401)` | manter último `last_good`, marcar desatualizado |
| HTTP 403 | `Forbidden` | `Go indisponível (403): <error.message>`; sem `message` no corpo → `Go indisponível (403)` | idem |
| HTTP 429 | `RateLimited` | `Limite de consultas (429)` | idem + `Retry-After` |
| Outro status fora de 2xx | `Http` | `HTTP <status>` | idem |
| Timeout/erro de rede/TLS | `Timeout` ou `Network` | `Tempo esgotado` / `Falha de rede` | idem |
| Corpo > limite | `InvalidResponse` | `Resposta muito grande` | idem |
| JSON/topo/campos inválidos, catálogo vazio inesperado | `InvalidResponse` | `Resposta inválida (<endpoint>)` | idem |
| `state.json` ilegível ao carregar | — | log stderr `estado inválido, baseline nova` | baseline silenciosa |
| Falha ao gravar `state.json` | `State` | `Falha ao salvar estado` | manter in-memory; tentar de novo no próximo evento/ tick de ack |

Para 403, ler `error.message` se o corpo for JSON `{ "error": { "message": str } }` (exemplo oficial em S1); truncar em 120 caracteres. Nunca exibir corpo integral, headers ou token.

### Diff determinístico (D-12)

Assinaturas de contrato (puras; sem I/O):

```text
fn parse_usage(body: str) -> QuotaSnapshot fails { ParseError }
fn parse_catalog(body: str) -> CatalogSnapshot fails { ParseError }
fn diff_catalog(old: CatalogSnapshot, new: CatalogSnapshot, detected_at: u64, first_seq: u64) -> Vec<CatalogEvent>
fn apply_catalog_fetch(state: PersistedState, new: CatalogSnapshot, detected_at: u64) -> PersistedState
fn decode_state(text: str) -> Option<PersistedState>   // None = estado inválido
fn encode_state(state: PersistedState) -> str
```

Regras de `diff_catalog` (com `state` sem snapshot anterior ou `decode_state` inválido, `apply_catalog_fetch` não chama diff: grava baseline com 0 eventos):

1. Universo = ids de `old.models ∪ new.models`, em ordem crescente de bytes de `id`.
2. Id só em `new` → draft `Added` (`model_name = new.name`, `changes = []`).
3. Id só em `old` → draft `Removed` (`model_name = old.name`, `changes = []`).
4. Id em ambos:
   - `name` diferente → atualiza em silêncio, sem draft.
   - plano `p` em `go`, `go-plus`, `go-teams` (nesta ordem): presente/valor diferente de `old` para `new` (igualdade numérica) → entra em `changes` como `{plan, old: Some(valor) | None, new: Some(valor) | None}`. Se houver ao menos um → **um** draft `CreditChanged` com todos eles (`model_name = new.name`).
   - `cost` semanticamente diferente → **um** draft `PriceChanged` (`changes = []`, `model_name = new.name`).
5. Ordem de saída: por id crescente; para o mesmo id, `CreditChanged` antes de `PriceChanged`.
6. Atribuição: draft *i* recebe `seq = first_seq + i` e `detected_at` do fetch. `apply_catalog_fetch` anexa os novos eventos aos antigos, mantém no máximo os 50 de maior `seq`, atualiza `catalog` para `new` (com `fetched_at`), avança `next_seq` para `first_seq + drafts.len()` e preserva `ack_seq` se `ack_seq < next_seq` (sempre).
7. Idêntico → nenhum draft; `fetched_at` e snapshot são atualizados mesmo assim.

## Modelo de dados

Arquivo: `${XDG_STATE_HOME:-$HOME/.local/state}/opencode-go-widget-blood/state.json` (se `XDG_STATE_HOME` não for absoluto, usar o fallback). Diretório criado com `0700` se ausente (`create_dir_mode`; pais ausentes via `make_dir_all`); escrita com `std.sys.write_text` → `std.sys.Fs.write`, que no `SystemFs` usa `save_atomic` (temp no mesmo diretório, fsync e rename atômico). No mesmo diretório, opcionalmente, `${dir}/api_key` guarda a chave salva pelo diálogo em texto puro com permissão `0600` (uma linha, `\n` final; fora do `state.json`; removido pelo botão **Remover chave salva**). Um único `state.json`; sem banco.

Preferências de UI: arquivo irmão opcional `${dir}/ui_prefs.json` (`schema_version: 1`), gravado com `save_atomic` (`0600`, diretório `0700`), separado de `state.json` e `api_key`: `{"schema_version":1,"opacity":0.92,"compact":false,"x":null,"y":null}`. `opacity` é clampada em `0,35–1,0`; `compact` é booleano; `x`/`y` são inteiros opcionais (pt lógicos a partir do canto superior esquerdo; `null` = âncora inferior direita a 12 pt). Arquivo ausente, JSON inválido, versão diferente ou tipo errado → padrões (`0,92`, `false`, `null`, `null`) sem afetar catálogo/chave; a escrita é atômica e falhas são silenciosas (preferências não críticas). O worker persiste quando `prefs_dirty` com `prefs_rev` e faz flush final ao encerrar; `main` também grava como fallback.

| Entidade | Campos | Chave | Ciclo de vida |
|---|---|---|---|
| `PersistedState` | `schema_version: u32 = 1`, `next_seq: u64 ≥ 1`, `ack_seq: u64` (`0 ≤ ack_seq < next_seq`), `catalog: Option<CatalogSnapshot>`, `events: Vec<CatalogEvent>` (≤ 50) | arquivo | sobrevive a restart; corrompido → baseline |
| `CatalogSnapshot` | `fetched_at: u64` (unix s), `models: Map<id, ModelRecord>` | id | substituído a cada fetch válido |
| `ModelRecord` | `name: str`, `monthly_usage: Map<"go"\|"go-plus"\|"go-teams", f64>`, `cost: Option<Value>` | id | no snapshot |
| `CatalogEvent` | `seq: u64`, `detected_at: u64`, `kind: "added"\|"removed"\|"credit_changed"\|"price_changed"`, `model_id: str`, `model_name: str`, `changes: [{plan, old, new}]` | seq | retido: últimos 50 |
| `QuotaSnapshot` | `rolling`, `weekly`, `monthly` (`Meter {status: str, percent: u8, resets_at: str}`), `fetched_at: u64` | memória | não persiste |
| `UiPrefs` | `opacity: f32 = 0.92` (0,35–1,0), `compact: bool = false`, `x: Option<i32> = None`, `y: Option<i32> = None` | arquivo `ui_prefs.json` | ausente/inválido → padrões; apagar o arquivo restaura padrão |

Exemplo mínimo válido de `state.json` (campos presentes mesmo quando vazios):

```json
{
  "schema_version": 1,
  "next_seq": 2,
  "ack_seq": 0,
  "catalog": {
    "fetched_at": 1766540000,
    "models": {
      "muse-ember-1.1": {
        "name": "Muse Ember 1.1",
        "monthly_usage": { "go": 100 },
        "cost": null
      }
    }
  },
  "events": [
    { "seq": 1, "detected_at": 1766540000, "kind": "credit_changed",
      "model_id": "muse-ember-1.1", "model_name": "Muse Ember 1.1",
      "changes": [ { "plan": "go", "old": 60, "new": 100 } ] }
  ]
}
```

- `monthly_usage`: chaves ausentes quando o plano não está presente; `cost: null` e `cost` ausente são o mesmo “sem preço”.
- `changes` só é não vazio em `credit_changed`; ordem dos planos `go`, `go-plus`, `go-teams`. `old`/`new` ausentes são `null`.
- Decodificação é estrita ao schema: versão ≠ 1, `ack_seq` fora de `0 ≤ ack_seq < next_seq`, `events` com mais de 50 itens, `seq` não estritamente crescente, `seq` ≥ `next_seq`, ou evento com `kind` desconhecido → estado inválido (`decode_state → None`).
- **Ack:** UI clica **Visto** → `ack_seq = next_seq - 1`, `ack_dirty = true`; o worker persiste em ≤ 1 s e limpa a flag. Com nenhum evento, o botão fica desabilitado.
- **Reset manual do baseline:** apagar `state.json` (documentado no README).
- **Reset manual de preferências de UI:** apagar `ui_prefs.json` com o widget fechado → volta a opacidade 92%, layout padrão e canto inferior direito; `state.json` e `api_key` não são afetados.
- **Migração/rollback:** só existe `schema_version: 1`. Versão futura diferente → baseline silenciosa e sobrescrita. Rollback = apagar binário + `state.json`; não há serviço nem registro no sistema.

## Casos de borda e falhas

- **Primeiro start / estado ausente / corrompido / versão desconhecida:** catálogo ainda carrega “Verificando catálogo…” até o primeiro fetch; fetch válido grava baseline, 0 eventos, `next_seq` segue (1 se novo; se estado inválido, reinicia em 1).
- **`fetched_at` igual ou relógio para trás:** `seq` continua crescente; ordenação da lista por `seq` decrescente, sem depender do relógio.
- **Sem `OPENCODE_API_KEY`:** seção de cota mostra `OPENCODE_API_KEY não definida`; catálogo e alertas funcionam; nenhuma tentativa de usage.
- **401/403/429/5xx/timeout/JSON inválido:** último `QuotaSnapshot` (ou snapshot de catálogo/eventos) permanece visível, marcado **desatualizado**, com `Erro: <message>` e `Última atualização: …`; próxima tentativa conforme cadência/`Retry-After`.
- **`resetsAt` fora do ISO esperado:** quando o prefixo de 16 caracteres casar `YYYY-MM-DDTHH:MM`, exibir `<AAAA-MM-DD> <HH:MM> UTC` (trocando `T` por espaço e anexando ` UTC`); senão, exibir `Reseta: <resetsAt literal>`; nunca travar.
- **`status` desconhecido:** mostrar o texto cru; apenas `rate-limited` ganha o rótulo **LIMITE** e cor de alerta.
- **`percent` 0 ou 100:** barra vazia/cheia válidas; `rate-limited` com percentual < 100 ainda é exibido como limite.
- **Modelo sem `go`/`monthly_usage`/`cost`:** `monthly_usage` vazio, `cost` ausente; planos ausentes viram `old/new: null` se mudarem.
- **Mudança só de `name`:** snapshot atualizado, sem evento; eventos antigos mantêm o `model_name` da época.
- **Mudança só de `cost` (qualquer profundidade, inclusive `multipliers`):** um `PriceChanged`.
- **Vários modelos e/ou crédito+preço no mesmo fetch:** até 2 eventos por modelo; `seq` consecutivos na ordem de D-12.
- **Mais de 50 eventos históricos:** truncar os mais antigos; `next_seq` não recua; `ack_seq` pode ficar menor que o menor `seq` retido (não lidos = todos os retidos).
- **Catálogo vazio inesperado:** ver guarda no Protocolo; nenhum `removed`.
- **Falha ao gravar estado:** manter estado em memória; exibir `Falha ao salvar estado` na seção de catálogo; não gerar eventos duplicados (próximo fetch compara com o snapshot em memória, não com o arquivo).
- **Duas instâncias ao mesmo tempo:** não há lock; escrita atômica garante que não há arquivo parcial (perdedor sobrescrito). Não é suportado; documentado.
- **Suspensão da máquina:** sem “catch-up” de tiques; ao acordar, próximos fetches conforme monotônico adiado; nenhum timeout negativo.
- **Erro de TLS/permissão de rede:** mesmo fluxo de `Network`; nunca desabilitar verificação de certificado.

- **Preferências de UI ausentes/Inválidas:** opacidade, modo compacto e posição voltam aos padrões (`0,92`, padrão, canto inferior direito); nenhum erro é mostrado e `state.json`/`api_key` não mudam. Falha ao gravar `ui_prefs.json` é silenciosa e a UI continua com o valor em memória.
- **Arrasto cancelado ou sem deslocamento:** posição salva não muda, `reopen_move` fica falso e o HUD não fecha; `DragCancel` limpa `drag_active`.
- **Display indisponível ao arrastar:** se `window_display` não retornar área visível, a origem calculada é usada sem clamp; ao reabrir, o compositor posiciona pelas margens `top/left`.
- **Modo compacto com chave ausente/erro:** o layout compacto permanece 328×232 e mostra o card de estado/linha de erro; não há lista de eventos nem horários longos.

## Interface do widget

### Janela e posição

- Título `OpenCode Go Blood Widget`; `ui.Theme.dark()` com paleta slate própria (texto opaco; fundos/superfícies/bordas com alfa derivado de `prefs.opacity`); `SurfaceMode.FloatingPanel`; `WaylandOptions { layer: Some(.Top), exclusive_zone: 0, keyboard: .None, output: None }`.
- Layout **padrão**: 360×512 pt. Layout **compacto**: 328×232 pt. O tamanho inicial vem de `prefs.compact`; **Mini**/**Normal** alterna ao vivo via `WindowHost.set_logical_size(handle, w, h)` + `EV_RESIZE` sintético (sem reabrir), mantendo a âncora.
- Posição: se `prefs.x`/`prefs.y` existem, âncoras `top: Some(y)` e `left: Some(x)`; senão, âncora clássica `bottom: Some(12)`, `right: Some(12)`. Se `uses_layer_shell` for falso, a janela toplevel aberta pelo `open_layer` é aceita.
- **Mover** (botão/handle no cabeçalho): `View.on_drag` envia `DragStart`/`DragMove`/`DragEnd`/`DragCancel`; durante o arrasto o rótulo vira **Solte** e `drag_active` fica verdadeiro; nada é movido ao vivo. No `End`, a nova origem é `origem_atual + delta` arredondado e limitada à área visível do display (margem 4 pt; se o display não informar a área, não limita); o `main` grava `x/y`, fecha o HUD e reabre o layer surface com as âncoras `top/left` novas. `Cancel` ou delta zero não alteram nada. Motivo da aplicação no release: `pkg/ui v0.0.22` não expõe mudança de margem/âncora de uma layer surface existente na Wayland (D-26).
- **Mini** (layout padrão) / **Normal** (layout compacto): emite `Msg.ToggleCompact`, inverte `prefs.compact`, marca `prefs_dirty`/`resize_pending` e redimensiona ao vivo (D-25).
- **Chave**: emite `Msg.OpenSettings` (fecha o HUD, reabre o diálogo de chave e recria HUD/worker com a chave resolvida). **Fechar**: emite `Msg.Close` (para o worker e encerra).

### Layout padrão (360×512)

- Cabeçalho: ponto de status (verde com cota ok; vermelho com chave ausente/erro; âmbar enquanto carrega), título `Cota Go`, subtítulo `OpenCode Go`, e ações **Mover**, **Chave**, **Mini**, **Fechar**.
- **Cota Go**:
  - Sem dados e sem erro: `Consultando cota…`.
  - `key_missing`: `OPENCODE_API_KEY não definida`.
  - Com dados: três cards na ordem 5 horas / Semanal / Mensal, com ponto e preenchimento coloridos (5 horas azul, Semanal violeta, Mensal verde; `rate-limited`/limite em vermelho com selo `LIMITE`), rótulo, `status`, `NN%`, barra proporcional a `percent/100` e `Reseta: AAAA-MM-DD HH:MM UTC` (ou literal de `resetsAt` se fora do formato). Com erro: `Erro: <message>`, `Última atualização: AAAA-MM-DD HH:MM UTC` (ou `nunca`) e `desatualizado`.
- **Mudanças no catálogo** (card que ocupa o espaço restante): título, `Verificado AAAA-MM-DD HH:MM UTC` (ou `Verificando catálogo…` se nunca houve sucesso), `Erro: <message>`/`Falha ao salvar estado` quando aplicável; lista rolável com os eventos mais recentes primeiro (até 50, mesmo formato de linha abaixo) ou `Nenhuma mudança registrada desde o baseline.`; rodapé com `N não lido(s)` e botão **Visto** (desabilitado com 0 não lidos).
  - `added`: `Novo modelo: <model_name> (<model_id>)`
  - `removed`: `Removido: <model_name> (<model_id>)`
  - `credit_changed`: `Crédito: <model_name> — Go: <old> → <new>; Go Plus: …` (`go`→`Go`, `go-plus`→`Go Plus`, `go-teams`→`Go Teams`; valores `$` + número com casas mínimas; ausente → `sem valor`)
  - `price_changed`: `Preço: <model_name> — valores por token mudaram`
- Rodapé **Opacidade**: rótulo, slider de `0,35` a `1,0` com passo `0,05` (arrastável; teclado não chega ao HUD) e percentual inteiro (`92%` padrão). A mudança atualiza o alfa de fundos/superfícies/bordas imediatamente e persiste; o texto permanece opaco.

### Layout compacto (328×232)

- Mesmo cabeçalho, com **Normal** no lugar de **Mini**; ponto de status e título `Cota Go` sem subtítulo.
- **Cota**: card largo de **5 horas** no topo e, abaixo, **Semanal** e **Mensal** lado a lado (largura fixa 148 pt cada, como o esboço do usuário). Cada card mostra ponto colorido, rótulo, `NN%` e barra; sem `Reseta`, `status` textual nem selo `LIMITE` (limite é indicado por ponto/barra vermelhos). Sem dados/`key_missing`/erro: card de estado com a mesma mensagem do layout padrão (`Consultando cota…`, `OPENCODE_API_KEY não definida`, `Erro: <message>`).
- Linha de status do catálogo (altura fixa 26): `Erro: <message>`, `Falha ao salvar estado`, ou `N mudança(s) no catálogo` + **Visto** quando há não lidos, ou `Catálogo em dia`. A lista de eventos e os horários de verificação/última atualização ficam apenas no layout padrão.
- Rodapé **Opacidade** idêntico ao layout padrão.

### Tick e texto

- **Tick:** `Msg.Tick` a cada 1 000 ms via `Cmds.after(std.time.millis(1000), .Tick)` rearmada; o primeiro timer é semeado antes do loop com um `EV_KEY` Escape sintético (`Window.post_event`) ligado a `Msg.Start`, que agenda o primeiro `Tick` uma única vez (em `v0.0.22`, `Window.run_with`/`Scene` não expõem outra forma de semear timers). No tick a UI relê o `Shared<Mutex<Visão>>`, recalcula `unread` e redesenha. **Visto** chama `mark_all_seen` (define `ack_seq = next_seq - 1` quando `next_seq > 1` e `ack_dirty = true`); **Fechar** seta `quit` e emite `Cmds.quit()`.
- Todos os textos de timestamp são UTC, formato `YYYY-MM-DD HH:MM` (evento: `MM-DD HH:MM UTC`). Nenhum texto renderiza a chave.

### Diálogo de chave

- Janela própria `SurfaceMode.Standard` (460 × 310 pt, título `OpenCode Go Blood Widget — Chave da API`), com teclado normal; o HUD continua `keyboard: None`.
- Texto de fonte: `Em uso: chave salva no widget` quando existe `api_key`; senão `Em uso: variável de ambiente OPENCODE_API_KEY` quando há ambiente; senão `Nenhuma chave configurada.`
- Ajuda: `Cole a chave do OpenCode Go. Ela fica só neste computador, em arquivo api_key com permissão 0600, e é enviada apenas para /usage. A consulta ao catálogo não usa a chave.`
- Campo único mascarado: placeholder `Cole a chave da API`; o texto exibido é `*` por byte da chave em edição. O campo do `pkg/ui` em `v0.0.22` não tem modo senha, então cada edição emitida é reconstruída contra a máscara (inserir, colar, apagar, substituir seleção; apenas ASCII; entrada não-ASCII é ignorada) e o próximo quadro volta a mostrar só `*`.
- Botões: **Salvar** (valida e fecha; inválida → mensagem `Chave inválida. Use apenas caracteres visíveis ASCII, sem espaços.` e o diálogo continua), **Cancelar** (fecha sem alterar; `Escape` equivale), **Remover chave salva** (visível só quando `api_key` existe; apaga o arquivo e fecha). Gravar/remover o arquivo acontece no `main` depois do diálogo.
- Primeiro start sem `api_key` e sem ambiente: o diálogo abre antes do HUD. Se cancelar, o HUD abre com `key_missing` e `OPENCODE_API_KEY não definida`. Salvar grava `api_key` e inicia HUD/worker com a chave nova; remover apaga `api_key` e volta ao ambiente (ou `key_missing`).

## Segurança

- Segredo: a chave efetiva fica em memória e, se o usuário salvar pelo diálogo, em `api_key` (texto puro, `0600`, diretório `0700`) — opt-in explícito, nunca em `state.json`, log, URL ou texto do HUD; o campo do diálogo mostra `*`. Passada a `with_header("Authorization", "Bearer <chave>")` apenas no cliente de usage. Proibido imprimir/logar o valor ou header; mensagens de erro são fixas (tabela do Protocolo) e nunca incluem corpo de request.
- Estado: `state.json` contém apenas dados públicos do catálogo (nome, limites, preço), eventos e `ack_seq`; nenhum token ou header. Diretório `0700`.
- Preferências: `ui_prefs.json` contém apenas opacidade, modo compacto e coordenadas; nunca chave, token, catálogo ou eventos. Também `0600` no diretório `0700`.
- Rede: só HTTPS para `opencode.ai`; verificação de certificado do `pkg/tls` sempre ativa; sem download de conteúdo arbitrário, sem seguir redirecionamento para outro host (não usar `execute_with_redirects`; um 3xx é erro `HTTP 3xx`). Guardrails: sem `.Process`/`notify`, sem escrita HTTP, sem abrir URLs além das duas.
- Risco aceito e declarado: TLS/cripto do Blood são pré-alpha e não auditados (S9); para uso local e pessoal. Se o parse TLS falhar, o widget entra em estado de erro, não em bypass.
- Sem `unsafe`/FFI no código do projeto além do exigido pelo `pkg/ui` (`allow_ffi`, `allow_callbacks: ["blood_ui_live_relayout_cb"]`).

## Capacidade

- Tráfego: ≤ 1 GET/60 s (usage) + 1 GET/900 s (models) ≈ 64 requisições/h no pior caso. Respostas ≤ 64 KiB e ≤ 4 MiB. Estado ≤ ~1 MiB na prática (50 eventos + 42 modelos); límite duro dos arrays: 50 eventos.
- Memória/CPU: HUD parado; tick 1 s; redraw só quando algo muda ou a cada tick (barato). `wait_ms` do loop deve permitir disparo dos tiques com atraso ≤ 100 ms.
- Limites conhecidos: uma instância; sem persistência de histórico de cota; sem indicador de conexão além de erro/última atualização.

## Observabilidade

- UI: percentuais, status, timestamps de última atualização/sucesso e mensagens de erro normalizadas.
- stderr: somente avisos de estado (`estado inválido, baseline nova`, falha ao salvar/iniciar) sem dados sensíveis; sem logs por frame; sem arquivo de log.
- Não há métricas nem telemetria.

## Integração

- Fonte de dados: OpenCode Go (`opencode.ai`), conforme Protocolo; nenhuma outra integração.
- O README do projeto documenta o contrato de setup e execução; o binário não chama outros programas.
- Build (pré-requisitos, D-8/D-14): Blood `v0.0.22` via instalador oficial (`install.sh`, `~/.blood`, verificação SHA-256); `clang` ≥ 19; headers `-dev` de Wayland, XCB, xkbcommon, FreeType, HarfBuzz e Fontconfig; driver Vulkan (Mesa; `lavapipe`/`lvp` serve); `wgpu-native v29.0.1.1` (`wgpu-linux-x86_64-release.zip`, sha256 `95a4d90c…ec5a` publicado em S13) descompactado fora das paths do sistema + wrapper `BLOOD_CC` com `UI_LINUX_HAS_WGPU=1` conforme `pkg/ui/README.md`. Manifest: `Package { name: "opencode_go_widget_blood", entry: "opencode_go_widget_blood.main", toolchain: "0.0.22", deps: [ui (allow_ffi + allow_callbacks), http], grants… }`; usar `blood pkg add` para gerar `deps`/`grants` e `blood pkg lock`. Comandos: `blood check`, `blood test`, `blood build opencode_go_widget_blood.main -o ./opencode-go-widget-blood`.
- Instalação de pacotes de sistema (apt) e da toolchain exige autorização do usuário (fora do repositório).

## Operação

- Executar: `./opencode-go-widget-blood` (ou `blood run`) sem chave no ambiente: no primeiro start o diálogo **Chave da API** abre; cole a chave e clique **Salvar**. Alternativamente, `OPENCODE_API_KEY=... ./opencode-go-widget-blood` (ou `~/.config/environment.d/*.conf`/shell) dispensa o diálogo; uma chave salva pelo widget prevalece sobre o ambiente.
- Chave salva: `${XDG_STATE_HOME:-$HOME/.local/state}/opencode-go-widget-blood/api_key` (`0600`); o botão **Chave** do HUD reabre o diálogo para trocar ou **Remover chave salva** (apagar o arquivo com o widget fechado equivale).
- Aparência: **Mini**/**Normal** alterna o layout (redimensiona ao vivo); o slider **Opacidade** ajusta o fundo entre 35% e 100% (padrão 92%); **Mover** arrasta e solta o HUD em nova posição (aplicada ao soltar, com o HUD reaberto na mesma chave/estado). Preferências ficam em `${dir}/ui_prefs.json`; para redefinir, apague esse arquivo com o widget fechado (não afeta `state.json` nem `api_key`).
- Primeira execução: cria `state.json` (baseline) na primeira resposta válida de catálogo; sem alertas.
- Encerrar: botão **Fechar** (ou sinal do processo); worker é parado e estado pendente de ack é persistido antes de sair.
- Recuperar de alerta falso/corrupção: apagar `state.json` e reiniciar (baseline silenciosa); o `api_key` não é afetado. Para esquecer a chave salva, use **Chave** → **Remover chave salva** ou apague `api_key`.
- Troubleshooting: se o HUD não aparecer, verificar `uses_layer_shell` e logs; se a cota não carregar, verificar a chave e os códigos 401/403.

## Alternativas e trade-offs

| Alternativa | Por que foi descartada |
|---|---|
| Applet nativo `cosmic-panel` (libcosmic/Rust) | linguagem fora do pedido; exige ABI libcosmic; mais custo que o HUD layer-shell que `pkg/ui` já oferece (S7). |
| App GTK/libadwaita (Python) | não é Blood; dependência extra; janela comum sem âncora. |
| Waybar + script | Waybar não está instalado no COSMIC desta máquina. |
| Estimar cota pelas respostas de inferência (`usage.opencode.allowance`) | não agrega cota; exigiria ser o proxy de todo o tráfego (S4). |
| Export CSV da Console API para histórico | sem percentual de 5h/semanal; exige papel/escopo owner/admin (S5). |
| Notificações desktop via `notify-send` | sem API DBus no Blood; grant `.Process` só por isso; fora do escopo (S10). |
| Persistir também a última cota | desnecessário; cota é barata e o start já busca; evita valores velhos parecendo atuais. |

## Riscos

| Risco | Impacto | Mitigação |
|---|---|---|
| Toolchain v0.0.22 / `pkg/ui` não compila ou a janela não abre no Pop!_OS 26.04 | bloqueia tudo | spike S-1 com timebox; se falhar, reabrir D-5/D-14 antes de codar |
| HUD layer-shell não aparece/clica no COSMIC; padrão worker UI não compila | retrabalho na UI | spike S-2; fallback toplevel já previsto; não adaptar silenciosamente |
| TLS/crypto pré-alpha do Blood | falha de conexão ou risco de segurança | uso pessoal/local; erro explícito; nunca desativar verificação; S9 registra |
| API muda forma do JSON | falso positivo ou quebra | parser tolerante a campos extras + validação estrita dos campos usados + `InvalidResponse` preserva último estado |
| Lista vazia transitória | alertas falsos de remoção em massa | guarda de catálogo vazio (Protocolo) |
| Estado corrompido por queda | perda de alertas | escrita atômica; estado inválido → baseline silenciosa; `next_seq` monotônico |
| Corrida entre duas instâncias | perda de ack/evento | não suportado; escrita atômica; documentado |
| Vazamento de chave | exposição de credencial | I-1 + revisão AC-13; `api_key` só é gravado por opt-in do usuário, `0600`, fora do `state.json`, com botão de remoção |
| `api_key` em texto puro no disco local | leitura por outro processo do mesmo usuário | permissão `0600`/diretório `0700`, opt-in explícito, remoção pelo diálogo; não há cofre/DBus no escopo |
| Diálogo de chave sem campo senha nativo em `v0.0.22` | caractere digitado pode aparecer por um quadro antes de virar `*` | máscara aplicada a cada quadro; o texto persistido no campo é sempre `*`; S-4 valida manualmente |
| `pkg/http` sem exemplo de UI + task | integração desconhecida | S-2 prova antes; escopo do spike inclui `Shared` + `Cmds.after` |
| Opacidade muito baixa prejudica leitura sobre wallpaper claro | texto continua opaco, mas contraste do fundo cai | slider limitado a 35% mínimo; texto/sem alfa; padrão 92%; S-4b valida visualmente |
| `pkg/ui v0.0.22` não move layer surface ao vivo na Wayland | arrasto só reposiciona ao soltar | D-26 documenta; testado headless o roteamento de drag e em execução real a posição salva; S-4b valida o gesto real |
| `ui_prefs.json` inválido após edição manual | preferências voltam ao padrão sem aviso | decode estrito → defaults; não toca `state.json`/`api_key`; arquivo separado e atômico |

## Rastreabilidade das decisões

| Decisão | Onde aparece neste documento |
|---|---|
| D-1 | Objetivo e escopo; Interface do widget |
| D-2 | Interface do widget; Modelo de dados (ack) |
| D-3, D-12 | Protocolo › JSON de models e Diff determinístico |
| D-4 | Invariantes I-3; Modelo de dados; Casos de borda |
| D-5 | Contexto; Integração (build) |
| D-6 | Interface do widget; Invariantes I-6 |
| D-7 | Arquitetura (regra de concorrência; `Visão`) |
| D-8 | Modelo de dados; casos de borda |
| D-9 | Protocolo › Requisições; Capacidade |
| D-10 | Substituída por D-20; Invariantes I-1; Protocolo; Segurança |
| D-11 | Protocolo (validação, mapa de erros) |
| D-13 | Fora de escopo |
| D-14 | Critérios de aceite; Riscos; Integração |
| D-15 | Contexto; Rastreabilidade |
| D-16 | Interface do widget (Tick); Riscos |
| D-17 | Protocolo › Requisições; Segurança |
| D-18 | Protocolo › JSON de models; Casos de borda |
| D-19 | Critérios de aceite; Riscos; Review focus |
| D-20 | Protocolo › Requisições; Modelo de dados; Interface do widget › Diálogo de chave; Segurança |
| D-21 | Interface do widget; Objetivo e escopo; Operação |
| D-22 | Contexto; Operação (identidade OpenCode Go Blood Widget) |
| D-23 | Interface do widget › Layout padrão/compacto; Invariantes I-10 |
| D-24 | Modelo de dados › UiPrefs; Invariantes I-9; Operação |
| D-25 | Interface do widget › Janela e posição; Invariantes I-10; Riscos |
| D-26 | Interface do widget › Janela e posição (Mover); Casos de borda; Riscos |

## Critérios de aceite

Cada critério é verificável por teste puro (fixtures/stub), inspeção do binário/estado ou observação na sessão gráfica COSMIC. “Ver” = passo manual documentado no plano.

1. **AC-1 (build/spike S-1):** no Pop!_OS 26.04, com Blood `0.0.22`, toolchain e pré-requisitos do `README`, `blood check`, `blood test` e `blood build opencode_go_widget_blood.main -o ./opencode-go-widget-blood` terminam com sucesso; o binário abre a janela no COSMIC; `ui.smoke.main` abre janela antes do widget (prova do ambiente).
2. **AC-2 (HUD/spike S-2):** a janela do widget satisfaz Interface do widget (título, 360×512 no padrão / 328×232 no compacto, canto inferior direito a 12 pt por padrão ou `top/left` salvos, camada `.Top`, `exclusive_zone: 0`, `keyboard: .None`, sem roubar foco ao clicar); `uses_layer_shell` verdadeiro no COSMIC; fallback toplevel funciona quando layer-shell está ausente.
3. **AC-3 (cota ok):** com `OPENCODE_API_KEY` válida e stub/fixture do JSON de usage, os três medidores aparecem na ordem 5 horas/Semanal/Mensal com `percent`, barra, `status` e `Reseta: … UTC` idênticos ao fixture; requests levam `Authorization`, `Accept` e `User-Agent`; primeira consulta no start e seguinte em ~60 s (observado com relógio simulado no teste e no binário).
4. **AC-4 (erros de cota):** fixtures/observação para 401, 403 com `error.message`, 429 com `Retry-After`, 500, timeout e JSON sem `usage` → cada um mostra exatamente a mensagem da tabela do Protocolo, mantém o último valor marcado desatualizado e “Última atualização”; 429 agenda a próxima tentativa em `max(60 s, Retry-After)`; recuperação volta ao estado normal.
5. **AC-5 (sem chave):** com `OPENCODE_API_KEY` ausente/vazia: nenhuma requisição a `/usage`; seção mostra `OPENCODE_API_KEY não definida`; catálogo continua consultando e alertando.
6. **AC-6 (baseline):** sem `state.json` (ou inválido/versão 2), primeiro fetch válido de models grava baseline com 0 eventos (`events: []`, `next_seq: 1`, `ack_seq: 0`, snapshot normalizado) e sem selo de não lidos; fetch seguinte idêntico não cria evento (só atualiza `fetched_at`); reiniciar o processo não gera evento.
7. **AC-7 (diff):** com fixtures derivadas do payload real (ex.: `muse-ember-1.1` de `go: 60` para `go: 100`; `deepseek-v4.1-flash` adicionado; um modelo removido; um `cost` com `multipliers` alterado; campo ignorado como `description`/`featured` alterado), `diff_catalog` retorna exatamente os eventos e ordem especificados, com `changes` e `old`/`new`/`null` corretos; `apply_catalog_fetch` atribui `seq` consecutivos, retém até 50, atualiza snapshot e nunca recua `next_seq`.
8. **AC-8 (catálogo vazio):** `data: []` com snapshot anterior não vazio → `InvalidResponse`, nenhum `removed`, snapshot antigo mantido; `data: []` sem snapshot → baseline vazio válido.
9. **AC-9 (persistência):** caminho respeita `XDG_STATE_HOME` e fallback `~/.local/state`; diretório criado se ausente; gravação é atômica (teste com FS simulado ou observação: nenhum JSON parcial); `decode_state` rejeita versão errada, `seq` não crescente, `events > 50` fora de ordem, `kind` desconhecido; estado inválido → baseline silenciosa; falha de escrita → `Falha ao salvar estado` e operação em memória continua sem duplicar eventos.
10. **AC-10 (ack):** eventos com `seq > ack_seq` produzem selo `N não lido(s)`; clicar **Visto** zera o selo, preserva o histórico, grava `ack_seq = next_seq - 1` em ≤ 1 s; após reiniciar, continuam sem não lidos; botão desabilitado sem eventos.
11. **AC-11 (retenção/round-trip):** 51+ eventos → só os 50 de maior `seq` permanecem; `encode_state` e `decode_state` fazem round-trip exato para o estado de exemplo e para estados vazios (com `catalog: null` e `events: []`).
12. **AC-12 (interface):** todos os estados e textos da Interface do widget são exercitáveis nos layouts padrão e compacto (carregando, ok, erro, desatualizado, sem chave, lista vazia, lista cheia com rolagem, status do catálogo no compacto) e conferem literalmente com o spec; a lista está em ordem decrescente de `seq`.
13. **AC-13 (segurança):** inspeção (grep/busca) mostra que o token nunca é armazenado/logado/renderizado, `state.json` não contém token, GET de models não envia `Authorization`, e o código do projeto não usa `.Process`, DBus, nem métodos HTTP além de GET; todas as URLs são as duas do Protocolo.
14. **AC-14 (escopo/tech):** dependências do `package.blood` são somente `ui` e `http` (first-party, `.Blood`), toolchain fixada em `0.0.22`; nenhuma dependência Rust/GTK/Electron/terceiros; nenhuma chamada de rede/fs em `draw`/`on`.
15. **AC-15 (responsividade):** com endpoint em stub lento/inalcançável (timeout), cliques nos botões e atualização dos rótulos de tempo continuam acontecendo dentro de ~1 s; fechar a janela encerra o worker e junta a task em até 2 s.
16. **AC-16 (chave na aplicação):** sem `api_key` e sem ambiente, o diálogo de chave abre antes do HUD; digitar/colar no campo mascarado (só `*`), **Salvar** válido grava `api_key` (`0600`) e o worker/HUD passam a usá-la (precedência sobre `OPENCODE_API_KEY`); **Remover chave salva** apaga `api_key` e volta ao ambiente ou `key_missing`; **Cancelar** não altera nada; chave vazia/com espaço/não-ASCII é recusada com a mensagem de erro; `state.json`, HUD e stderr nunca contêm a chave; **Chave** reabre o diálogo e recria o HUD/worker; o arquivo e seu diretório nascem `0600`/`0700`.
17. **AC-17 (UI/UX, opacidade, compacto e posição):** no layout padrão (360×512) e no compacto (328×232) todos os cards/controles são renderizados (3 cards de cota no padrão; 5 horas largo + Semanal/Mensal no compacto; **Mover**, **Chave**, **Mini**/**Normal**, **Visto**, **Fechar**, slider **Opacidade**); `ToggleCompact` altera `prefs.compact` e emite resize lógico + `EV_RESIZE`; o slider altera `prefs.opacity` (clamp 35–100%, passo 5%, padrão 92%) e a opacidade só afeta fundos/superfícies/bordas; `DragStart/Move/End` persistem `x/y` clampados à tela, marcam `reopen_move` e o `main` reabre na posição salva, enquanto `DragCancel`/delta zero não mudam nada; `ui_prefs.json` faz round-trip (`0600`, `0700`) e arquivo ausente/inválido cai nos padrões sem afetar `state.json`/`api_key`; o worker persiste preferências pendentes e limpa `prefs_dirty`; a suíte cobre os 58 testes e a execução real mostra os dois layouts, 70–90% de opacidade, posição salva e resize ao vivo.

## Review focus

- Conferir se `Visão`/`Shared<Mutex>` em `draw`/`on` realmente compila em `v0.0.22` (spike S-2) e se o custo de `with_mutex` no tick é aceitável; se não, adaptar mecanismo mantendo I-2.
- Verificar que a guarda de catálogo vazio e o tratamento de `InvalidResponse` nunca geram alerta em massa.
- Verificar os limites de `with_max_response_bytes` (64 KiB/4 MiB) contra o payload real atual de `models` (2ª fonte: `curl` de 2026-12-24 baixou 42 modelos).
- Conferir que a chave não aparece em mensagens de erro (403/401) nem em log de stderr.
- Confirmar que `Retry-After` e cadência usam tempo monotônico e que suspensão não produz rajada de requisições.
- Validar os textos literais da UI e os formatos UTC contra os critérios AC-3/4/12.
- Conferir manualmente (S-4) o diálogo de chave: foco/teclado na janela Standard do COSMIC, colar/teclar a chave mascarada, **Salvar**, **Remover chave salva**, **Cancelar**, e o botão **Chave** do HUD reabrindo o ciclo.
- Conferir manualmente (S-4b) a nova UI: cliques em **Mini**/**Normal**, **Visto**, **Fechar**, arrasto do slider **Opacidade** e arrasto do handle **Mover** até soltar em outra posição (o reposicionamento é aplicado ao soltar); confirmar persistência em `ui_prefs.json` após reiniciar e com o HUD fechado.
