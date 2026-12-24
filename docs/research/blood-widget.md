# Pesquisa — widget Blood para cota Go e catálogo de modelos

| Campo | Valor |
|---|---|
| Data | 2026-12-24 |
| Tier | 3 (projeto novo, arquitetura, alto risco) |
| Pergunta principal | É viável, no Pop!_OS 26.04 (COSMIC/Wayland), construir em Blood um widget sempre visível que mostre a cota Go (5h/semanal/mensal) e alerte modelo novo ou mudança de crédito/limite no catálogo? |
| Decisão que depende | D-1 a D-27 em `docs/DECISIONS.md` |
| Confiança | média — API e APIs do Blood verificadas em doc/código; compilação e execução na máquina são spike |

## Perguntas

| # | Ciclo | Pergunta | Muda qual decisão? | Status |
|---|---|---|---|---|
| Q1 | C1 | O COSMIC do Pop!_OS 26.04 aceita superfícies `wlr-layer-shell`? | D-5 | respondida |
| Q2 | C1 | `pkg/ui` do Blood abre uma superfície layer-shell (HUD) no Wayland? | D-5 | respondida |
| Q3 | C2 | Quais endpoints do OpenCode Go expõem cota e catálogo, com que autenticação e campos? | D-3, D-4, D-9 | respondida |
| Q4 | C2 | Blood tem cliente HTTP/TLS/JSON suficiente para esses endpoints? | D-6 | respondida (com ressalva de TLS não auditado) |
| Q5 | C3 | Onde persistir o snapshot do catálogo e como comparar sem alerta falso no restart? | D-6, D-10 | respondida |
| Q6 | C3 | Como rodar polling periódico sem travar a UI e sem I/O dentro de `on`/`draw`? | D-7 | parcial — primitivas existem, combinação não testada (spike S-2) |
| Q7 | C4 | Alerta de notificação desktop nativa é viável em Blood? | D-2 | respondida (cortado do escopo) |
| Q8 | C4 | A toolchain Blood v0.0.22 compila e roda UI no Pop!_OS 26.04 com os pacotes disponíveis? | D-8, D-11 | respondida — spike S-1 aprovado (S18; instalação rootless local) |
| Q9 | C5 | Licenças de Blood e das dependências de build permitem uso local? | D-11 | respondida — Blood MIT (S14); wgpu-native Apache-2.0 (S13) |
| Q10 | C5 | O HUD layer-shell fica visível e clicável no COSMIC (posição, foco, teclado)? | D-5 | respondida em parte — layer-shell ativo (S18) e HUD visível com dados reais (S20); cliques reais em **Visto**/**Fechar**/**Chave** ficam S-4 |
| Q11 | C3 | Como permitir que a chave da API seja adicionada/removida pela própria aplicação, sem terminal? | D-20, D-21 | respondida — diálogo `Standard` com campo mascarado e arquivo `api_key` 0600 (S19), cadastro manual pela UI e `/usage` real (S20); cliques em **Chave**/**Remover chave salva**/**Cancelar** ficam S-4 |
| Q12 | C4 | `pkg/ui v0.0.22` permite transparência/opacidade e resize ao vivo de um HUD layer-shell no Wayland? | D-23, D-24, D-25 | respondida — `Style` aceita alfa/opacidade, `FloatingPanel` chama `ui_gpu_enable_transparency` e `WindowHost.set_logical_size` + `EV_RESIZE` redimensiona no próximo frame (S21) |
| Q13 | C4 | É possível mover uma layer surface existente (margens/âncoras) ao vivo pelo `pkg/ui v0.0.22`? | D-26 | respondida — não há API pública; `Window.open_layer` só aplica `LayerRequest` na abertura; solução: salvar `x/y` e reabrir com `top/left` ao soltar (S21) |
| Q14 | C4 | Como tratar arrasto, modo compacto e preferências sem I/O em `draw`/`on`? | D-23…D-26 | respondida — `View.on_drag` no handle **Mover**, toggle/resize no `main` via `resize_pending`, `ui_prefs.json` separado persistido pelo worker com `prefs_dirty`/`prefs_rev` (S21) |
| Q15 | C6 | O projeto pode adotar a licença "MIT + NO CLAUDE" e ser publicado em repositório público? | D-27 | respondida — MITNC-1.0 (tag `v1.0`) permite uso e hospedagem pública; o código original pode adotá-la mantendo Blood (MIT) e wgpu-native (Apache-2.0/MIT) como deps não vendorizadas, sob suas licenças; GitHub mostra `Other`; S22 |

## Fontes

| # | Ciclo | Fonte | Tipo | Data/versão | O que sustenta | Confiança |
|---|---|---|---|---|---|---|
| S1 | C2 | <https://opencode.ai/docs/console/go/> | oficial | acessado 2026-12-24 | endpoints `/inference/go/v1/usage` e `/inference/go/v1/models`; forma do JSON de `usage`; limites 5h/semanal/mensal; chave pessoal/service account | alta |
| S2 | C2 | <https://opencode.ai/docs/console/api/models/> | oficial | acessado 2026-12-24 | listas de modelos; campos do `go` (`monthly_usage`, `training`, `zdr`, `limited_regions`); chave opcional | alta |
| S3 | C2 | <https://opencode.ai/inference/go/v1/models> | endpoint ao vivo (curl) | 2026-12-24, 42 modelos | forma real do payload; `deepseek-v4.1-flash` com `go.monthly_usage {go:100, go-plus:200, go-teams:105}` | alta |
| S4 | C2 | <https://opencode.ai/docs/console/api/inference/> | oficial | acessado 2026-12-24 | `usage.opencode.allowance`, `list_cost`, `billing_source`; custo/limite | alta |
| S5 | C2 | <https://opencode.ai/docs/console/api/usage-export/> | oficial | acessado 2026-12-24 | export CSV diário por modelo (Console API), auth owner/admin, `usage:read` | alta |
| S6 | C1/C4 | <https://github.com/anomalyco/blood> e <https://blood-lang.org/> | GitHub/oficial | release v0.0.22 publicada 2026-12-24; clone `main` 2026-12-24 | pré-alpha; instalação; requisitos de plataforma; UI nativa | alta (escopo), warning pré-alpha |
| S7 | C1 | `anomalyco/blood` @ clone 2026-12-24, `pkg/ui/README.md`; `pkg/ui/window/wayland.blood:1-95` | código/README | clone 2026-12-24 | `Window.open_layer`, `WaylandOptions`, listas de deps Linux (Clang 19+, wgpu-native v29) | alta |
| S8 | C1 | `anomalyco/blood`, `pkg/ui/host/abi.blood:44-83` | código | clone 2026-12-24 | `SurfaceMode.FloatingPanel` / `OverlayHud`; semântica de foco/teclado | alta |
| S9 | C2 | `anomalyco/blood`, `pkg/http/README.md`; `pkg/tls/README.md` | código/README | clone 2026-12-24 | `ClientRequest.get`, `with_header`, `with_timeout`, `json<T>()`; TLS 1.3 via pkg/tls (não auditado) | alta |
| S10 | C3 | `anomalyco/blood`, `pkg/ui/app.blood:46-104`; `pkg/ui/window/run.blood:196-298`; `pkg/ui/step.blood:1572-1614` | código | clone 2026-12-24 | `ui.run`/`Window.run_with`; `Cmds.after`; efectos `After`; `on`/`draw` sem `needs` | alta |
| S11 | C3 | `anomalyco/blood`, `docs/guide/concurrency.md`; `docs/guide/packages.md` | doc | clone 2026-12-24 | tasks/`fork`/`scope`, `Shared<Mutex>`; `package.blood` deps/caps/grants, `toolchain` pin | alta |
| S12 | C2 | `anomalyco/blood`, `std/json.blood:1-23`; `std/sys` via `README.md:69-79` | código/doc | clone 2026-12-24 | DOM dinâmico `std.json.Value`; `std.sys.Env`/`std.sys.Fs.read_text` | alta |
| S13 | C4 | <https://api.github.com/repos/gfx-rs/wgpu-native/releases/latest>; <https://api.github.com/repos/gfx-rs/wgpu-native/license> | release/API GitHub | v29.0.1.1 publicada 2026-06-23; licença consultada 2026-12-24 | asset `wgpu-linux-x86_64-release.zip` (15,96 MB, sha256 `95a4d90c…ec5a`); requisito v29 do `pkg/ui`; `LICENSE.APACHE` (Apache-2.0) | alta |
| S14 | C1 | `anomalyco/blood/LICENSE` | GitHub | clone 2026-12-24 | MIT, Copyright (c) 2026 Anomaly | alta |
| S15 | C4 | inspeção da máquina (ferramentas de leitura) | ambiente | 2026-12-24 | Pop!_OS 26.04 LTS, `XDG_CURRENT_DESKTOP=COSMIC`, Wayland; cosmic-panel/applets 1.12.0; `cosmic-comp` contém `zwlr_layer_shell_v1`; sem `clang`; `libvulkan1` + `mesa-vulkan-drivers`; `libwayland-client.so.0` presente, headers `-dev` ausentes; lista do `apt-cache` vazia | alta |
| S16 | C4 | <https://api.github.com/repos/anomalyco/blood/releases/latest> | release GitHub | v0.0.22, 2026-12-24T05:33:25Z | assets `blood-0.0.22-linux-x86_64.tar.gz` (132,1 MB) e `linux-arm64` (130,4 MB) | alta |
| S17 | C2 | `GET https://opencode.ai/inference/go/v1/models` (payload real) | endpoint ao vivo | 2026-12-24, 58 958 bytes, 42 modelos | `go.monthly_usage: null` em `iceman-contributor-free` e `beam-contributor`; os demais têm `go`/`go-plus`/`go-teams` inteiros | alta |
| S18 | C4 | implementação e verificação no Pop!_OS 26.04 (worktree da tag `v0.0.22`, commit `0d07ddc`) | ambiente + código | 2026-12-24 | Blood `0.0.22` (instalador oficial em root local), clang `19.1.7` (debs Ubuntu sem root), `wgpu-native v29.0.1.1` (sha256 conferido); `ui.smoke.main` PNG headless; probe layer-shell `uses_layer_shell=true`; 36 testes na versão inicial (46 após D-20/D-21, S19); binário compila e grava baseline/eventos reais em `state.json` | alta |
| S19 | C3 | feature de chave na aplicação (`keyfile.blood`, diálogo `draw_setup`, `on_setup`, `api_key`) | implementação + testes | 2026-12-24, tag `v0.0.22` | 46 testes passam; build compila; ao vivo: `api_key` salvo é lido e usado pelo worker (evento de diff persistido, chave ausente do `state.json`, arquivo `0600`), só ambiente não cria `api_key`, sem chave o primeiro start não cria `state.json` (diálogo antes do HUD); FS real grava o `api_key` em diretório `0700` | alta; cadastro manual pela UI e `/usage` real validados em S20; cliques no diálogo ficam S-4 |
| S20 | C3/C4 | observação manual na sessão gráfica (COSMIC): chave cadastrada pela UI e HUD ao vivo | captura de tela `2026-12-24_15-01.png` | 2026-12-24 15:01 (local; 18:01 UTC) | HUD layer-shell no canto inferior direito; **Cota Go** com 5 horas 0% (reseta 20:29 UTC), semanal 3% (reseta 2026-12-28 00:00 UTC), mensal 16% (reseta 2027-01-16 23:16 UTC); última atualização e catálogo verificado 18:00 UTC; nenhuma mudança desde o baseline; botão **Chave** visível; a chave não aparece na captura | alta para o fluxo validado; cliques em **Chave**/**Remover chave salva**/**Cancelar**/**Visto**/**Fechar** e alerta ao vivo ficam S-4 |
| S21 | C4 | nova UI/UX (`ui.blood`, `prefs.blood`, `main.blood`, `worker.blood`), modo compacto, opacidade, drag e resize | código + testes headless + capturas de tela da execução real | 2026-12-24 | 58 testes passam; build compila; capturas/homologação real: layout padrão 360×512 com 3 cards + catálogo/opacidade 90%, layout compacto 328×232 com 5 horas largo + Semanal/Mensal e opacidade 70% (resize ao vivo disparado por timer), posição salva em `x=120,y=90` (âncoras top/left), transparência do painel e texto legível; `ui_prefs.json` separado, `prefs_dirty`/`prefs_rev` e round-trip testados | alta para renderização/layout/resize/posição salva; arrasto/cliques reais de ponteiro ficam S-4b |
| S22 | C6 | licença MIT + NO CLAUDE (MITNC-1.0), créditos e publicação em repositório público | `the-shop/mitnc` tags `v1.0`/`v1.1` e README; `gfx-rs/wgpu-native` `v29.0.1.1`; `anomalyco/blood` `v0.0.22`; `anomalyco/opencode`; GitHub API/raw e `gh` | 2026-12-24 | MITNC-1.0 congelada em `v1.0` (commit `5230ebdd3ca877695d18482a0c079fd1074df595`); `main`/`v1.1` já é MITNC-1.1 "No Capture"; texto concede termos MIT exceto Excluded Parties (Anthropic, PBC etc.), admite hospedagem pública e é source-available (não OSI; GitHub `Other`); Blood MIT e wgpu-native Apache-2.0/MIT não vendorizados; repo público criado com LICENSE, README em inglês, 4 capturas, créditos e `THIRD_PARTY_NOTICES.md` | alta sobre o texto e a compatibilidade com deps não vendorizadas; não é aconselhamento jurídico; pendências de ponteiro seguem S-4b |

## Achados

### S1 — Cota Go: endpoint e contrato

- **Afirmação:** `GET https://opencode.ai/inference/go/v1/usage` com `Authorization: Bearer <chave>` devolve `{"usage":{"rolling":{...},"weekly":{...},"monthly":{...}}}`; cada medidor tem `status` (`ok` ou `rate-limited`), `percent` inteiro 0–100 e `resetsAt` ISO 8601. Sem chave → 401; chave sem Go → 403 (`EntitlementError`). A mesma chave do Go é a chave pessoal do assinante ou service account (Go Teams: qualquer membro).
- **Evidência:** S1 › Usage; exemplo JSON e tabela de erros.
- **Aplicabilidade:** base do medidor do widget; três barras + timestamps de reset; tratar 401/403 explicitamente.
- **Ressalva:** `percent` é percentual da allowance compartilhada, não dólares; não há gasto por modelo nesse endpoint.

### S2 — Catálogo Go: endpoint, campos e uso opcional de chave

- **Afirmação:** `GET https://opencode.ai/inference/go/v1/models` devolve `{data:[...]}`; cada item tem `id`, `name`, `go.monthly_usage.{go,go-plus,go-teams}`, `training`, `zdr`, `limited_regions`, `featured`, e `cost`. Sem chave traz todos os modelos públicos; com chave traz só o que o workspace pode usar. O limite mensal de cada modelo é “equivalente se usar só ele”; o consumo real drena a mesma allowance.
- **Evidência:** S2 › Inference model lists e Fields; S3 (payload real: `deepseek-v4.1-flash`, `go.monthly_usage.go=100`, `deepseek-v4.1-flash-fast` = 20).
- **Aplicabilidade:** o vigia consulta o catálogo **sem** chave; compara `go.monthly_usage` e `cost` por `id`.
- **Ressalva:** o catálogo público pode variar de região/disponibilidade; modelos “limited regions” aparecem nele como quaisquer outros.

### S3 — `usage` de resposta de inferência não serve de medidor global

- **Afirmação:** respostas de inferência trazem `usage.opencode.allowance`/`list_cost`, mas só para a requisição feita; não agregam a cota.
- **Evidência:** S4 › Cost.
- **Aplicabilidade:** o widget não pode estimar cota a partir de tráfego local; só o endpoint `/usage`.
- **Ressalva:** opcionalmente exibível como detalhe de uma requisição — fora de escopo.

### S4 — Export CSV existe, mas é Console API com escopo e não cota

- **Afirmação:** `GET https://opencode.ai/console/api/v2/usage/export?range=30d` exporta CSV diário por membro/provider/model com `cost_usd`, requer owner/admin ou service account com Usage › Read.
- **Evidência:** S5 › Authentication, Response, Limits.
- **Aplicabilidade:** citado como fora de escopo; serve para conferência manual de gasto.
- **Ressalva:** não traz percentual de 5h/semanal; é outro contrato.

### S5 — Blood UI abre HUD layer-shell no Wayland

- **Afirmação:** `ui.Window.open_layer(w, h, title, theme, mode, options)` é público e usa `wlr-layer-shell` quando `mode` é `.FloatingPanel`/`.OverlayHud`; `WaylandOptions` tem `layer` (`.Background/.Bottom/.Top/.Overlay`), âncoras/margens (`top/right/bottom/left`), `exclusive_zone`, `keyboard` (`.None/.OnDemand/.Exclusive`) e `output`. Sem layer-shell, cai para toplevel xdg.
- **Evidência:** S7 (`wayland.blood:1-95`, `pkg/ui/README.md`); S8 (`SurfaceMode`); S15 (`cosmic-comp` contém `zwlr_layer_shell_v1`).
- **Aplicabilidade:** HUD ancorado embaixo à direita, camada `.Top`, `exclusive_zone: 0`, sem teclado; sem remover textura/reserva.
- **Ressalva:** `.OnDemand` exige layer-shell v4; não foi verificado qual versão o COSMIC negocia — usar `.None` evita depender disso.

### S6 — Blood: HTTP/TLS/JSON existem; TLS é pré-alpha e não auditado

- **Afirmação:** `pkg/http` tem `ClientRequest.get(url).with_header(name, value)?`, `with_timeout(ClientTimeout{...})`, `with_max_response_bytes(n)`, `Client.execute(req)` → response com `filter_status_ok()?`, `json<T>()?`; TLS 1.3 via `pkg/tls`; `std.json` tem DOM dinâmico (`Value`). O README avisa: criptografia/TLS pré-alpha, sem auditoria, “do not use in production”.
- **Evidência:** S9; S12.
- **Aplicabilidade:** suficiente para GETs JSON com Bearer token no host `opencode.ai`; aceitamos o risco por ser ferramenta local pessoal.
- **Ressalva:** APIs mudam sem retrocompatibilidade; falhas de TLS entram no estado de erro da UI.

### S7 — UI do Blood é pura em `draw`/`on`; polling precisa de task + estado compartilhado

- **Afirmação:** `ui.run`/`Window.run_with` chamam `draw`/`on` sem `needs`; efeitos `Cmds.after(delay, msg)` disparam mensagens no loop. `std.tasks` traz `fork`, `scope`, `Shared<Mutex<T>>`, e a `run_with` aceita `wait_ms` de poll. Os guias mostram `provide { ... }` no root para serviços, `provide { std.sys.Host }` como bundle de I/O, e testes com `http.Client.Stub`.
- **Evidência:** S10 (`pkg/ui/window/run.blood:196-226,264-298`; `app.blood:95-104`; `step.blood:1576-1614`); S11 (`docs/guide/concurrency.md`, `docs/guide/packages.md`).
- **Aplicabilidade:** worker de polling em task que publica num `Shared<Mutex<...>>`; a UI lê o snapshot a cada tick e persiste/decide em código puro. Persistência e HTTP ficam fora de `draw`/`on`.
- **Ressalva:** não existe exemplo pronto no repo combinando `Window.run_with` + layer + task HTTP contínua; a integração é o spike S-2. Se `Shared.with_mutex` não for chamável em `on`, o padrão precisa ser revisto (ex.: `ui.App`/runner com envio de mensagens).

### S8 — Persistência: fs/Env disponíveis, com manifest e grants

- **Afirmação:** `std.sys.Fs.read_text`, `std.sys.write_text`/`write_atomic`, `std.sys.Env.var("...")`; programas declaram `deps`/`caps`/`grants` em `package.blood`; `blood pkg add` imprime as linhas de `deps`/`grants`; `toolchain: "X.Y.Z"` fixa a versão; `package.lock` pina conteúdo.
- **Evidência:** S11; S12.
- **Aplicabilidade:** estado em `$XDG_STATE_HOME/opencode-go-widget-blood/state.json` (fallback `~/.local/state/...`), escrita atômica; chave via `std.sys.Env.var("OPENCODE_API_KEY")`; manifest ganha só `ui` e `http` com permissões mínimas.
- **Ressalva:** `write_atomic` exige cuidar de diretório inexistente; formato exato de permissões não verificado nesta sessão.

### S9 — Build na máquina: pré-requisitos ausentes (spike)

- **Afirmação:** a máquina é Pop!_OS 26.04 LTS, COSMIC 1.12 Wayland; possui `libvulkan1`, `mesa-vulkan-drivers`, ICD `lvp_icd.json` (Vulkan por CPU) e `libwayland-client.so.0`; **não** tem `clang`, headers `-dev` de Wayland/XCB/xkbcommon/FreeType/HarfBuzz/Fontconfig, nem Blood instalado; `apt-cache policy` não retorna candidatos (lista local do apt vazia). A toolchain oficial Linux x86_64 v0.0.22 (132,1 MB) e o wgpu-native v29.0.1.1 linux-x86_64 (15,96 MB) existem.
- **Evidência:** S15; S16; S13; S7 (lista de pacotes do `pkg/ui/README.md`).
- **Aplicabilidade:** primeiro passo da execução é o spike S-1: instalar toolchain Blood (installer oficial em `~/.blood`, verifica SHA-256), `apt update` + dependências de build, wgpu-native com wrapper `BLOOD_CC`, compilar `ui.smoke.main` e abrir a janela no COSMIC.
- **Ressalva:** a versão exata do clang no repositório do Pop!_OS 26.04 não foi verificada (apt vazio); precisa ser ≥19 para a UI. Instalação de pacotes de sistema exige OK do usuário.

### S11 — wgpu-native: versão, asset e licença

- **Afirmação:** o último release do `wgpu-native` é `v29.0.1.1` (publicado 2026-06-23), com asset `wgpu-linux-x86_64-release.zip` (15 962 605 bytes, sha256 `95a4d90c071005a98d03eab348beaa6b07e16eb00d1dcdb9f8348f75eb97ec5a`); o GitHub identifica a licença do repositório como **Apache-2.0** (`LICENSE.APACHE`).
- **Evidência:** S13 (API do release e API de licença, 2026-12-24).
- **Aplicabilidade:** dependência de build do `pkg/ui` no Linux (v29), usada apenas para compilar/rodar localmente; compatível com uso pessoal.
- **Ressalva:** o endpoint de licença retorna o arquivo principal detectado; não foi feito inventário de eventuais arquivos de licença de terceiros empacotados no asset.

### S10 — Alertas: sem notificação desktop no std; confirmar apenas in-widget

- **Afirmação:** não foi encontrada API de notificação/DBus no `std`/`pkg` (busca por notify/notification/dbus só achou `ui.desktop.poll_notification_click`, específico de desktop e sem emissão). `std.sys.Process` existe, mas exigiria `notify-send` externo e grant `.Process`.
- **Evidência:** busca em `std/` e `pkg/` do clone (2026-12-24).
- **Aplicabilidade:** alertas vivem no próprio HUD (lista de mudanças + contador não lido + botão “Visto”); nada de DBus/`notify-send`.
- **Ressalva:** pode ser revisto depois com grant `.Process` se houver demanda.

### S17 — Payload real do catálogo traz `go.monthly_usage: null`

- **Afirmação:** em 2026-12-24 o payload de `/inference/go/v1/models` (42 modelos) inclui `iceman-contributor-free` e `beam-contributor` com `go.monthly_usage: null`; os demais modelos trazem valores inteiros para `go`, `go-plus` e `go-teams`. O tamanho do payload foi 58 958 bytes (cabe no limite de 4 MiB).
- **Evidência:** S17.
- **Aplicabilidade:** o parser normaliza `go`/`go.monthly_usage` nulos como "sem planos" em vez de rejeitar o catálogo (D-18); o teste de catálogo real passa com 42 modelos.
- **Ressalva:** `null` dentro das chaves monitoradas (`monthly_usage.go: null`) continua inválido.

### S18 — Verificação da implementação na Pop!_OS 26.04

- **Afirmação:** na tag `v0.0.22` (worktree `0d07ddc`), `blood check` passa, `blood test widget-case` executa 36 testes com 36 aprovados (versão inicial; 46 após a feature de chave, S19) e `blood build opencode_go_widget_blood.main` gera o binário. `ui.smoke.main` gera PNG headless; o probe de HUD layer-shell reporta `uses_layer_shell=true`; execuções do widget (sem chave) gravam `state.json` com baseline de 42 modelos num diretório `0700` (arquivo `0600`); uma edição simulada do snapshot gera `added`, `credit_changed` e `removed` persistidos; estado corrompido gera `estado inválido, baseline nova` no stderr e nova baseline; `XDG_STATE_HOME` relativo cai em `$HOME/.local/state`.
- **Evidência:** S18; comandos executados em `2026-12-24` com wrapper `BLOOD_CC` local (clang `19.1.7` + headers Ubuntu extraídos em diretório temporário + `wgpu-native` v29.0.1.1).
- **Aplicabilidade:** D-19; confirma D-5/D-6/D-7/D-8 na prática; o caminho de instalação padrão (`apt` + `~/.blood`) não foi usado porque `sudo` não estava disponível de forma não interativa.
- **Ressalva:** cliques reais no ponteiro (**Visto**/**Fechar**/**Chave**) não foram exercitados na sessão gráfica (S-4 residual); a chamada real a `/usage` com chave válida foi validada em S20. O worker e os mapas de erro foram cobertos por testes com `http.Client.Stub`.

### S19 — Chave da API pela própria aplicação

- **Afirmação:** em `2026-12-24`, na tag `v0.0.22`, `blood check` passa, `blood test widget-case` executa **46** testes com 46 aprovados e `blood build opencode_go_widget_blood.main` compila. A resolução de chave dá precedência a `${dir}/api_key` sobre `OPENCODE_API_KEY`; `api_key` é validado como ASCII visível (0x21–0x7e, ≤ 4096 bytes), gravado por `save_atomic` (arquivo `0600`, diretório `0700`) e apagado por **Remover chave salva**. Execuções ao vivo: com `api_key` pré-gravado e um snapshot antigo alterado, o worker usou a chave salva (tentou `/usage` e recebeu 401 com a chave de teste), gravou `credit_changed` no `state.json` sem conter a chave; só com `OPENCODE_API_KEY` no ambiente, `state.json` foi criado e nenhum `api_key` foi gravado; sem nenhuma fonte, o primeiro start não criou `state.json` (diálogo de chave antes do HUD). O diálogo (`draw_setup`) e seus estados (fonte, erro, botões) são exercitáveis em teste headless; o campo usa `*` por byte e `apply_masked_edit` reconstrói inserir/colar/apagar/substituir.
- **Evidência:** S19; `keyfile_tests.blood` (validação, máscara, edição, FS simulado), `ui_tests.blood` (diálogo headless), `main_tests.blood` (`on_setup`, `OpenSettings`), testes ao vivo acima; teste temporário com `std.sys.SystemFs` observou diretório `0700`.
- **Aplicabilidade:** D-20/D-21; resolve o pedido do usuário de adicionar a chave direto na aplicação sem alterar o `keyboard: None` do HUD.
- **Ressalva:** o cadastro manual da chave pela UI e a chamada real a `/usage` foram validados em S20; os cliques manuais em **Chave**, **Remover chave salva** e **Cancelar** no diálogo Standard do COSMIC (e em **Visto**/**Fechar**) permanecem em S-4. O `pkg/ui` em `v0.0.22` não tem campo senha nativo, então a máscara é aplicada a cada quadro e o caractere digitado pode aparecer por um quadro.

### S20 — Conferência manual: chave pela UI e cota real

- **Afirmação:** em 2026-12-24 15:01 (horário local; 18:01 UTC), o usuário cadastrou a `OPENCODE_API_KEY` diretamente pelo diálogo da aplicação no COSMIC e o HUD abriu com dados reais de `/usage`. A captura `2026-12-24_15-01.png` mostra o HUD layer-shell no canto inferior direito: **Cota Go** com 5 horas 0% (reseta 2026-12-24 20:29 UTC), semanal 3% (reseta 2026-12-28 00:00 UTC) e mensal 16% (reseta 2027-01-16 23:16 UTC); última atualização e catálogo verificado em 2026-12-24 18:00 UTC; nenhuma mudança registrada desde o baseline; botão **Chave** no cabeçalho. Confirma na prática a aparência/posição do HUD, o cadastro da chave pela UI e o uso real da chave salva em `/usage` (D-20/D-21); nenhum token aparece na captura.
- **Evidência:** captura de tela `2026-12-24_15-01.png` (fornecida pelo usuário; ver também S20 na tabela de fontes). A captura não documenta cliques em **Chave**, **Remover chave salva**, **Cancelar**, **Visto** ou **Fechar**, nem um alerta de mudança ao vivo.
- **Aplicabilidade:** S-4 (parcial); D-5, D-20, D-21.
- **Ressalva:** os itens não visíveis na captura permanecem como conferência manual residual (S-4); a permissão `0600` do `api_key` e o diretório `0700` foram observados em teste de FS da S19, não na captura.

### S21 — UI/UX, opacidade, modo compacto e posicionamento

- **Afirmação:** em 2026-12-24, na tag `v0.0.22`, `blood check` passa, `blood test widget-case` executa **58** testes com 58 aprovados e `blood build opencode_go_widget_blood.main -o /tmp/opencode/opencode-go-widget-blood` compila. A UI foi dividida em layout padrão (360×512) e compacto (328×232); o cabeçalho traz **Mover**, **Chave**, **Mini**/**Normal** e **Fechar**, o rodapé traz o slider **Opacidade** (35–100%, passo 5%, padrão 92%). Em execução real no COSMIC, capturas de tela mostraram: (a) layout padrão com 3 cards de cota, card de catálogo e trilho de opacidade a 90% próximo ao canto inferior direito; (b) layout compacto com **5 horas** em card largo e **Semanal**/**Mensal** lado a lado, a 328×232 e opacidade 70%, após resize ao vivo; (c) HUD reaberto na posição salva `x=120,y=90` usando âncoras `top/left`; o texto permaneceu opaco e legível sobre o fundo translúcido. Em teste headless, `View.on_drag` no botão **Mover** emitiu `DragStart`/`DragMove`/`DragEnd` (e `Cancel`) a partir de eventos de ponteiro; `on_msg` calculou/clampou a posição, marcou `prefs_dirty`/`reopen_move` e `ui_prefs.json` fez round-trip (`MemFs`) com persistência pelo worker.
- **Evidência:** S21; `prefs_tests.blood` (5 testes: clamp/percentual, encode/decode, rejeição de inválidos, FS e origem/clamp), `ui_tests.blood` (layout padrão/compacto, opacidade, slider, drag routing), `main_tests.blood` (`ToggleCompact`, `OpacityPct`, `DragStart/DragEnd`, clamp, cancelamento), `worker_tests.blood` (persistência de preferências), capturas de tela e probe temporário de resize ao vivo em `/tmp/opencode/shots*` (fora do repositório).
- **Aplicabilidade:** D-23…D-26; atende ao pedido de nova UI/UX, opacidade, modo compacto e movimentação; resolve Q12–Q14.
- **Ressalva:** a captura/execução real não exerceu gestos de ponteiro (cliques em **Mini**/**Normal**, **Chave**, **Visto**, **Fechar**; arrasto real do slider **Opacidade** e do handle **Mover** com reabertura em nova posição); esses caminhos foram cobertos por testes headless/puros e ficam em S-4b. O `pkg/ui v0.0.22` não move a layer surface ao vivo na Wayland (D-26), então o reposicionamento é aplicado ao soltar.


### S22 — Licença MIT + NO CLAUDE, créditos e publicação pública

- **Afirmação:** em 2026-12-24, a consulta ao repositório `the-shop/mitnc` (API, tags e arquivos crus) mostrou que a licença "MIT + NO CLAUDE" é a **MITNC-1.0** (SPDX `LicenseRef-MITNC-1.0`), congelada no tag `v1.0` (commit `5230ebdd3ca877695d18482a0c079fd1074df595`), enquanto o `main` e o tag `v1.1` atuais já trazem a **MIT + No Capture License (MITNC-1.1)**. O texto da MITNC-1.0 concede termos estilo MIT a qualquer pessoa ou entidade, exceto Anthropic, PBC e as demais Excluded Parties definidas na Seção 2, reserva direitos de mineração de texto/dados e diz expressamente que "merely hosting or publishing the Work on a public repository or website does not breach this section". O README do licenciante informa que a licença é **source-available**, não OSI/FSF, que o GitHub a exibe como `Other`, e que ela só deve ser aplicada a trabalho próprio, preservando licenças e avisos de dependências (MIT, Apache-2.0 etc.).
- **Encaixe no projeto:** código e documentação originais são do autor (Alex Santos / alexlivre); Blood `v0.0.22` é MIT (Anomaly, S14) e wgpu-native `v29.0.1.1` é Apache-2.0/MIT (gfx-rs, S13), ambos usados como dependência/ferramenta e **não vendorizados** no repositório (`package.lock` só fixa URLs/commits), portanto não precisam ser relicenciados; `THIRD_PARTY_NOTICES.md` preserva créditos e links. Assim, MITNC-1.0 pode ser usada no projeto, com a ressalva de que ele não é "open source" no sentido OSI e de que o texto não é aconselhamento jurídico.
- **Publicação:** com pedido explícito do usuário, o projeto foi inicializado como repositório Git (`main`), recebeu `.gitignore` (`.docs_cache/`, estado, `api_key`, build), `LICENSE` MITNC-1.0 com copyright do autor, `README.md` em inglês com as quatro capturas fornecidas em `assets/screenshots/`, seção de créditos e `THIRD_PARTY_NOTICES.md`; o commit inicial foi enviado para o repositório público <https://github.com/alexlivre/opencode-go-widget-blood> (D-27).
- **Evidência:** `the-shop/mitnc` tags `v1.0` e `v1.1` (`LICENSE`, `README.md`); `gfx-rs/wgpu-native` `v29.0.1.1` (`LICENSE.APACHE`, `LICENSE.MIT`); `anomalyco/blood` `v0.0.22` (`LICENSE`); `anomalyco/opencode` (`LICENSE`); `LICENSE`, `README.md` e `THIRD_PARTY_NOTICES.md` do projeto; `gh auth status`, `gh repo view` e `git push`; docs validados.
- **Ressalva:** foi usada a MITNC-1.0 (pedido literal do usuário), não a MITNC-1.1; a licença é customizada e restritiva a Excluded Parties, então o GitHub a classifica como `Other`; questões jurídicas formais exigem aconselhamento próprio.

## Candidatos

| Candidato | Licença | Último release | Issues | Stars | Encaixe | Veredito |
|---|---|---|---|---|---|---|
| Blood `pkg/ui` + `pkg/http` (v0.0.22) | MIT (S14) | v0.0.22, 2026-12-24 (S16) | ~1,4k abertas (página GitHub, 2026-12-24) | ~9k | HUD Wayland layer-shell; HTTP/TLS/JSON nativos; pré-alpha, sem exemplo pronto de UI+task HTTP | Adopt condicional (spike S-1/S-2) |
| Applet nativo `cosmic-panel` (libcosmic/Rust) | não verificada nesta sessão | `cosmic-applets 1.12.0` instalado | n/a | n/a | integração real ao painel; exige Rust/libcosmic, fora da linguagem pedida | Reject para esta fase |
| App GTK/libadwaita (ex.: Python) | n/a | — | — | — | janela normal; dependências novas; não é Blood | Reject |
| Waybar + script | n/a | — | — | — | Waybar não está instalado no COSMIC | Reject |
| Export CSV / Console API para exibição | oficial | S5 | n/a | n/a | não tem percentual 5h/semanal; escopo owner/admin | Reference (fora de escopo) |

## Síntese

- **Padrão consolidado:** a cota Go só é exposta por `GET /inference/go/v1/usage` (percentual e reset); o catálogo e limites por modelo por `GET /inference/go/v1/models`, público.
- **Dissenso:** nenhum entre fontes oficiais do OpenCode; o único conflito é expectativa do usuário (“$100 de crédito por modelo”): é limite mensal equivalente por modelo, não saldo separado (S1).
- **O que se aplica aqui:** HUD Blood layer-shell, polling worker + estado compartilhado, snapshot periódico do catálogo com diff e baseline silenciosa; alertas in-widget.
- **O que não se aplica:** notificações desktop, applet do painel, gasto por modelo em tempo real (não existe em `/usage`), CSV export.
- **Riscos:** (1) toolchain/UI não compilar no Pop!_OS 26.04 (spike S-1); (2) HUD layer-shell não aparecer/clicar no COSMIC (spike S-2); (3) integração UI pura + worker (spike S-2); (4) Blood pré-alpha/TLS não auditado; (5) resposta JSON mudar (mitigada por parser tolerante + snapshot versionado).

## Decisão

- **D-1…D-10:** ver `docs/DECISIONS.md`.
- **Alternativas rejeitadas:** applet nativo COSMIC (fora da linguagem pedida), GTK/Waybar (dependências e integração diferentes).
- **Por que:** o pedido foi Blood; os endpoints são simples (2 GETs JSON) e o `pkg/ui` já expõe layer-shell via API estável do próprio repo.
- **Consequências:** um binário Blood com worker + UI; estado JSON local; baseline inicial sem alertas; documentação do setup de build (clang 19+, wgpu-native).
- **Reversibilidade:** reversível — o contrato de dados (state schema) e endpoints são independentes do Blood; migrar para libcosmic depois não quebra o restante.

## Lacunas

- [x] S-1 (spike): toolchain v0.0.22 + clang 19.1.7 + headers `-dev` + wgpu-native v29.0.1.1 e `ui.smoke.main` — feito em S18 (rootless local; `apt`/`~/.blood` não usados).
- [x] S-2 (spike): HUD layer-shell no COSMIC e `Shared<Mutex>` + task + `Cmds.after` + `Window.run_with` — feito em S18 (probe `uses_layer_shell=true`; teste temporário do tick no HUD). Clique real fica S-4.
- [x] Correspondência clone `main` × tag `v0.0.22` — verificado no worktree `0d07ddc` (S18/S19); `package.lock` fixa a tag.
- [x] S-4a (manual, S20): chave cadastrada pela UI no COSMIC, HUD layer-shell visível no canto inferior direito e cota real de `/usage` carregada (5 horas 0%, semanal 3%, mensal 16%, atualização 18:00 UTC).
- [x] S-21 (automático + capturas, S21): UI padrão/compacta, slider de opacidade, preferências, drag headless, resize ao vivo e posição salva; 58 testes.
- [x] S-22 (pesquisa + publicação, S22): licença MIT + NO CLAUDE (MITNC-1.0) verificada e adotada; repo público, README em inglês, capturas e créditos.
- [ ] S-4b (manual, residual): cliques/arrastos reais em **Chave** (reabrir, **Remover chave salva**, **Cancelar**), **Visto**, **Fechar**, **Mini**/**Normal**, slider **Opacidade**, handle **Mover** (arrastar e soltar) e um alerta de mudança ao vivo no HUD no COSMIC.
