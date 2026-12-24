# AGENTS.md — OpenCode Go Blood Widget

Contrato de trabalho para agentes e pessoas neste repositório. Vale para toda alteração de código ou de documentação. Leia este arquivo antes de retomar o desenvolvimento em uma nova sessão.

## 1. O que é este projeto

HUD local para Pop!_OS 26.04 LTS (COSMIC/Wayland), escrito em Blood, que mostra a cota do OpenCode Go (janelas de 5 horas, semanal e mensal) e avisa quando o catálogo Go muda: modelo novo/removido, crédito mensal (`go.monthly_usage`) ou preço (`cost`). A chave da API pode ser adicionada, trocada e removida pela própria aplicação.

- Problema que resolve: acompanhar a cota Go e mudanças do catálogo sem abrir o console, e configurar a chave sem depender de terminal/variável de ambiente.
- Quem usa: o assinante do OpenCode Go neste desktop.
- Stack: **Blood `0.0.22`** (`toolchain: "0.0.22"`), com os pacotes first-party `pkg/ui` e `pkg/http`; `package.lock` fixa a tag `v0.0.22` no commit `0d07ddcf89721ce27cff19f8a346029fc0f28937`.
- Repositório e licença: público em <https://github.com/alexlivre/opencode-go-widget-blood> (branch `main`, D-27); código/documentação originais sob a MIT + NO CLAUDE License (MITNC-1.0, `LicenseRef-MITNC-1.0`; source-available, não OSI); README em inglês; dependências não vendorizadas (Blood MIT, wgpu-native Apache-2.0/MIT) e créditos/avisos em `THIRD_PARTY_NOTICES.md`.
- Estado: implementado e verificado contra a tag `v0.0.22` — `blood check`, **58 testes** e build passam; execuções ao vivo na Pop!_OS 26.04 gravaram baseline/eventos reais; a chave cadastrada pela UI carregou a cota real (S20); as novas UIs padrão/compacta, a opacidade de 70–90%, a posição salva e o resize ao vivo foram verificados em execução real com capturas de tela (S21). Resta a conferência manual residual **S-4b** no COSMIC (cliques em **Chave**/**Remover chave salva**/**Cancelar**, **Visto**, **Fechar**, **Mini**/**Normal**, arrastar o slider **Opacidade** e o handle **Mover** até soltar, e alerta de mudança ao vivo).

### Linguagem e documentação externa

- **Blood (linguagem):** <https://blood-lang.org/> — visão geral, guias e instalação.
- **Repositório oficial:** <https://github.com/anomalyco/blood> — MIT, pré-alpha; releases em <https://api.github.com/repos/anomalyco/blood/releases/latest>.
- **Referências dentro do clone do Blood:** `README.md`, `AGENTS.md`, `docs/guide/packages.md`, `docs/guide/concurrency.md`, `pkg/ui/README.md`, `pkg/http/README.md`, `pkg/ui/window/wayland.blood`, `pkg/ui/field/field.blood`.
- **APIs OpenCode Go:** <https://opencode.ai/docs/console/go/>, <https://opencode.ai/docs/console/api/models/>, <https://opencode.ai/docs/console/api/inference/>; endpoints usados: `https://opencode.ai/inference/go/v1/usage` (Bearer) e `https://opencode.ai/inference/go/v1/models` (público).
- **Dependência de build:** `wgpu-native v29.0.1.1` (Apache-2.0), asset `wgpu-linux-x86_64-release.zip`, sha256 `95a4d90c071005a98d03eab348beaa6b07e16eb00d1dcdb9f8348f75eb97ec5a`; exige `clang` ≥ 19 e headers `-dev` de Wayland, XCB, xkbcommon, FreeType, HarfBuzz e Fontconfig.

## 2. Fonte de verdade

Leia nesta ordem. O primeiro documento que responder vence; os seguintes só complementam.

1. `README.md` — entrada em inglês: como rodar, como adicionar a chave, capturas, licença, créditos e panorama de arquivos.
2. `AGENTS.md` — este contrato.
3. `docs/DECISIONS.md` — decisões numeradas **D-1 a D-27** e motivos; **D-10 foi substituída por D-20**; **D-22** registra a renomeação para OpenCode Go Blood Widget; **D-23…D-26** registram UI/UX, modo compacto, opacidade, preferências e posicionamento; **D-27** registra a licença, o repositório público e o README em inglês; S-4 residual.
4. `docs/design.md` — contrato: protocolo, modelo de dados, interface do HUD e do diálogo de chave, segurança, critérios de aceite.
5. `docs/research/blood-widget.md` — dossiê de evidência (S1–S22), inclusive links oficiais, spikes, benchmarks de UI, verificação ao vivo e pesquisa de licença/publicação.
6. `docs/plans/implementation.md` — estado atual, protocolo de retomada, toolchain local desta máquina, sessões e log.

Em conflito, código e testes vencem documento desatualizado. Corrija o documento na mesma tarefa.

## 3. Escopo

Dentro:

- HUD layer-shell sempre visível com cota 5h/semanal/mensal e seção **Mudanças no catálogo**.
- Polling de cota a cada 60 s (com chave) e catálogo a cada 900 s (sem chave), com baseline silenciosa e diff determinístico.
- Diálogo de chave da API em janela própria (cadastrar, trocar, remover), com arquivo `api_key` separado do `state.json`.
- Estado local atômico em `state.json` e persistência de eventos/ack; preferências de UI em `ui_prefs.json`.
- Dois layouts de HUD (padrão 360×512 e compacto 328×232), opacidade translúcida ajustável (slider 35–100%), drag handle **Mover** com reposicionamento persistido e resize lógico ao vivo.

Fora:

- Notificações desktop nativas, applet do painel COSMIC, gasto por modelo em tempo real, exportação CSV.
- Cofre/DBus/keyring de credenciais; lock contra duas instâncias.
- Novas dependências fora de `ui` e `http` sem decisão registrada.

Item fora de escopo não entra por conveniência: registre a mudança em `docs/DECISIONS.md` antes de executar.

## 4. Invariantes

Regras que não se quebram sem decisão registrada.

| # | Invariante | Como verificar |
|---|---|---|
| 1 | O HUD é uma janela layer-shell: 360×512 no layout padrão ou 328×232 no compacto, no canto inferior direito (`bottom: 12`, `right: 12`) ou em `top/left` salvos (`layer: Top`, `keyboard: .None`, `exclusive_zone: 0`). O diálogo de chave é uma janela `SurfaceMode.Standard` separada, com teclado normal. | `ui_tests.blood`, `main_tests.blood`; S18/S20/S21; S-4b manual |
| 2 | A chave efetiva é `api_key` salvo pelo widget (precedência) ou `OPENCODE_API_KEY`; nunca aparece em `state.json`, log, URL, HUD, captura ou texto renderizado. O campo do diálogo mostra `*` por byte e só ASCII visível é aceito. | `keyfile_tests.blood`, `main_tests.blood`, `ui_tests.blood`; inspecionar `state.json` em testes ao vivo sem exibir o valor |
| 3 | A chave só é enviada no header `Authorization: Bearer …` de `GET /inference/go/v1/usage`; `GET /inference/go/v1/models` não leva `Authorization`. | `worker_tests.blood` com `http.Client.Stub`; `catalog.blood`/`worker.blood` |
| 4 | `api_key` fica em `${XDG_STATE_HOME:-$HOME/.local/state}/opencode-go-widget-blood/api_key` (texto puro, `0600`, diretório `0700`), separado de `state.json` (`0600`), e só existe por opt-in do usuário. | testes de FS (`MemFs`/`SystemFs`); S19 |
| 5 | A cota só vem de `/inference/go/v1/usage`; alertas só nascem de diferenças entre snapshots válidos do catálogo; a primeira baseline é silenciosa e `state.json` corrompido vira `estado inválido, baseline nova`. | `catalog_tests.blood`, `worker_tests.blood`, `viewmodel_tests.blood` |
| 6 | O worker não bloqueia a UI: polling em task, publicação via `Shared<Mutex<Visão>>`, tick de 1 s com `Cmds.after`; `on_msg`/`on_setup` são puros e testáveis. | `main_tests.blood`, `worker_tests.blood`; tick do HUD coberto por teste |
| 7 | O `draw_widget` precisa de `v.key(Escape, ui.Mods{}, .Start)`; o `main` semeia o primeiro tick com `EV_KEY Escape` sintético + `w.post_event`. Sem isso o HUD não atualiza. | `ui.blood`/`main.blood`; teste de UI headless com `FrameKind` |
| 8 | `ui.Cmds.after(1000 ms, .Tick)` é o único relógio da UI; mensagens de erro são textos fixos da tabela de erros do design e timestamps são UTC (`YYYY-MM-DD HH:MM`). | `viewmodel_tests.blood`, `ui_tests.blood`, `worker_tests.blood` |
| 9 | Preferências de UI ficam em `${XDG_STATE_HOME:-$HOME/.local/state}/opencode-go-widget-blood/ui_prefs.json` (`schema_version: 1`, `0600`, diretório `0700`): apenas `opacity` (0,35–1,0, passo 0,05, padrão 0,92), `compact`, `x`/`y` opcionais; nunca contêm chave nem dados do catálogo. Ausente/inválido → padrões; worker persiste com `prefs_dirty`/`prefs_rev` e flush final. | `prefs_tests.blood`, `worker_tests.blood`, `main_tests.blood`; S21 |
| 10 | A opacidade altera apenas o alfa de fundo/superfícies/bordas (texto permanece opaco); **Mini**/**Normal** alterna ao vivo via `WindowHost.set_logical_size` + `EV_RESIZE`; **Mover** arrasta e reposiciona ao soltar, reabrindo o HUD em `top/left` salvos (sem mover layer surface ao vivo). | `ui_tests.blood` (layout/opacidade/drag), `main_tests.blood` (drag/clamp/compact), capturas S21; S-4b manual |
| 11 | Código e documentação originais ficam sob MITNC-1.0 (`LICENSE`, `LicenseRef-MITNC-1.0`, source-available) no repositório público `alexlivre/opencode-go-widget-blood`; dependências não vendorizadas mantêm suas licenças (Blood MIT, wgpu-native Apache-2.0/MIT) e seus avisos ficam em `THIRD_PARTY_NOTICES.md`; `.gitignore` mantém `.docs_cache/`, estado, `api_key` e build fora do Git. | `LICENSE`, `THIRD_PARTY_NOTICES.md`, `git status`/`git ls-files`; D-27/S22 |

## 5. Comandos

Fluxo documentado para uma instalação normal do Blood em `~/.blood` com headers em `/usr/include`:

| Comando | Para quê |
|---|---|
| `blood check` | Typecheck do projeto |
| `blood test` | Rodar a suíte (58 testes) |
| `blood build opencode_go_widget_blood.main -o ./opencode-go-widget-blood` | Gerar o binário |
| `./opencode-go-widget-blood` | Rodar na sessão gráfica; primeiro start sem chave abre o diálogo **Chave da API** |

Nesta máquina, em 2026-12-24, o Blood **não** está em `~/.blood`: a toolchain rootless e o worktree de verificação vivem em `/tmp/opencode` (que pode ser apagado em reboot). Os caminhos, o wrapper `BLOOD_CC` e o fluxo `sync_scratch.py` + `blood-v022` estão em `docs/plans/implementation.md` › Protocolo de retomada. Não invente comandos equivalentes; se o caminho não existir, reinstale conforme `README.md` / `docs/design.md` › Integração.

## 6. Convenções de código

- Linguagem e versão: Blood `0.0.22` (toolchain fixada em `package.blood`/`package.lock`).
- `let` já é mutável por padrão — **não existe `let mut`**. Use `let x: T = ...`.
- Use `is Enum.Variant` (sem ponto inicial depois de `is`), por exemplo `key_source(...) is KeySource.None`.
- Closures são inline em callbacks (`{ ... => ... }`, `|...|`); não guarde closure em variável local.
- Em `draw`/`on` de `Window.run_with`, não há `needs`; em `Shared.with_mutex`, o `{ mut x => ... }` é empréstimo de escrita que closures podem capturar.
- `?` funciona em testes; em produção trate erro com `try/catch` ou `match` como nos arquivos existentes.
- Campos de UI: `v.field(key, label, value, spec, send)` devolve o texto editado como `str`; `pkg/ui` em `v0.0.22` **não tem campo senha nativo** — mascare com `mask_key(draft)` e reconstrua a chave real com `apply_masked_edit`.
- `std.sys.Fs.write`/`std.sys.write_text` usam `save_atomic` (arquivo temporário no mesmo diretório, fsync, rename; criado `0600`); `create_dir_mode(..., 448)` é `0700`.
- Nomes e estilo: siga os arquivos existentes (`catalog.blood`, `viewmodel.blood`, `worker.blood`, `ui.blood`, `keyfile.blood`, `prefs.blood`, `types.blood`); parsers e funções puras ficam separados da camada de efeitos.
- Erros: mensagens fixas em português do design; nunca inclua corpo de request, token ou header em log/mensagem.
- Logs: apenas `MSG_STATE_INVALID` e falhas de abertura/salvamento genéricas no stderr; nunca imprima a chave.
- Testes: cada mudança de comportamento exige teste em `catalog_tests.blood`, `viewmodel_tests.blood`, `worker_tests.blood`, `ui_tests.blood`, `main_tests.blood`, `keyfile_tests.blood` ou `prefs_tests.blood`; use fixtures/`http.Client.Stub`/`MemFs` e chaves dummy (`sk-...`), nunca segredo real.
- Dependências: apenas `ui` e `http` (first-party do Blood). Mudança em `package.blood` (deps/caps/grants/toolchain) exige `blood pkg lock` e verificação na tag `v0.0.22`; não edite `package.blood` manualmente sem atualizar o lock.

### Armadilhas específicas do Blood já encontradas

- `v.key(Escape, ui.Mods{}, .Start)` em `draw_widget` + `EV_KEY` sintético no `main` é o que dispara o loop de `Cmds.after` e mantém a UI atualizando.
- `match move msg` como expressão já consome a mensagem; os braços que precisam de `str`/`Vec` devem clonar ou mover o dado, e `match` não pode usar `move` duas vezes sobre a mesma variável.
- No diálogo mascarado, o campo do `pkg/ui` recebe `mask_key(draft)`; o texto emitido pode conter caracteres fora da máscara (colagem/inserção/digitação) — `apply_masked_edit` reconcilia com a máscara e ignora não-ASCII.
- `std.json`/payload real: `go.monthly_usage: null` é normalizado para “sem planos”; `cost: null ≡ ausente` (D-18). Não trate `null` em `go` como modelo sem crédito.
- `XDG_STATE_HOME` só vale se começar com `/`; caso contrário use `$HOME/.local/state` (ou `.local/state` se `HOME` também não for absoluto).
- `pkg/http`/`pkg/tls`: TLS não auditado (uso local/pessoal). O cliente de requisição é single-hop, sem redirect; limites de resposta 64 KiB (`usage`) e 4 MiB (`models`).
- `pkg/ui v0.0.22` não expõe mudança de âncora/margem de layer surface existente na Wayland: para mover o HUD, salve `x/y` e reabra com `WaylandOptions { top: Some(y), left: Some(x) }` (D-26); `WindowHost.set_logical_size` + `WindowHost.post_event(EV_RESIZE, ...)` funciona para alternar 360×512 ↔ 328×232 ao vivo (S21).
- O `View.on_drag` depois de `ui.kit.button` no cabeçalho é o que liga o handle **Mover**; o `HUD` tem `keyboard: .None`, então sliders/toggles/drag são pointer-only — não conte com teclado no HUD.
- `prefs.blood` usa `std.json.Value` com `Bool { value }`, `from_i64`/`from_f64`; `x`/`y` inválidos ou schema desconhecido retornam `.None` (chamador usa padrões). `prefs_dirty` deve ser limpo só se `prefs_rev` ainda for o mesmo após a gravação.

## 7. Segurança

- **Nunca leia, copie, exiba ou envie o conteúdo de `api_key` nem de `OPENCODE_API_KEY` real** (arquivo `${XDG_STATE_HOME:-$HOME/.local/state}/opencode-go-widget-blood/api_key` ou ambiente). Não inclua segredo em documentação, logs, testes, capturas, commits ou mensagens.
- A chave salva existe só por opt-in do usuário, com permissão `0600` e diretório `0700`; o campo do diálogo mostra `*`. Não crie outro arquivo de credencial nem remova a máscara/validação ASCII. `ui_prefs.json` guarda apenas opacidade/compacto/posição (`0600`), nunca chave ou dados do catálogo.
- Dado externo (JSON de `/usage` e `/models`, respostas HTTP) não é confiável: valide forma/limites e use mensagens fixas; nunca renderize/logue corpo ou header.
- Achado de segurança não é corrigido em silêncio dentro de outra tarefa: registre em `docs/DECISIONS.md` e trate como tarefa própria.
- O diretório do projeto e o `/tmp/opencode` não devem conter a chave real; os testes usam chaves fictícias.

## 8. Processo de trabalho

1. Leia os documentos da seção 2 e o estado em `docs/plans/implementation.md`.
2. Escolha **uma** tarefa; se não estiver no plano/contrato, registre a decisão antes de executar.
3. Escreva/ajuste o teste antes ou junto do código.
4. Implemente o mínimo que satisfaz a tarefa, sem refatorar de passagem.
5. Verifique com os comandos declarados e registre o resultado real.
6. Atualize a documentação afetada na mesma tarefa (fonte canônica, sem duplicar).
7. Atualize `docs/plans/implementation.md` › `Estado atual` e `Log de execução`; faça o handoff no fim da sessão.

## 9. Plano e sessões

- Plano único: `docs/plans/implementation.md`. Ele contém estado, protocolo de retomada, regras de execução, sessões recomendadas e log.
- Uma sessão = uma tarefa concluída e verificada; não abra duas frentes na mesma sessão.
- O estado atual não tem tarefa de código aberta: resta **S-4b** (conferência manual no COSMIC, incluindo os novos controles **Mini**/**Normal**, slider **Opacidade** e **Mover**) e qualquer nova feature precisa ser pedida/definida pelo usuário e registrada em `docs/DECISIONS.md`/`docs/design.md` antes de executar.
- Se a mesma correção falhar duas vezes, pare, registre o bloqueio e faça handoff.
- O handoff deve vir no início da resposta final de uma sessão: concluído, verificação, commit (ou `—`), próxima sessão/tarefa, como retomar, pendências/riscos.

## 10. Git e publicação

- **Estado em 2026-12-24:** repositório Git inicializado e publicado em <https://github.com/alexlivre/opencode-go-widget-blood> (público, branch `main`, remoto `origin`), criado com pedido explícito do usuário e commit inicial/push feitos (D-27). O README é em inglês; os documentos internos continuam em português.
- Commits e push para novas tarefas pedidas são permitidos neste repositório; não reescrever histórico já publicado, não fazer force-push, não criar release nem alterar visibilidade sem pedido explícito. Push exige autenticação via `gh` (helper local do repositório; nunca imprimir token).
- Licença do código/documentação originais: MIT + NO CLAUDE License (MITNC-1.0, `LicenseRef-MITNC-1.0`) — source-available, não OSI; o GitHub exibe `Other`. Não relicenciar Blood (MIT) nem wgpu-native (Apache-2.0/MIT) nem remover `THIRD_PARTY_NOTICES.md`/créditos.
- Nunca commitar segredo, `api_key`, `state.json`, `ui_prefs.json`, `.docs_cache/`, artefato de build ou arquivo de ambiente real; o `.gitignore` cobre estado/cache/build. Conferir `git status` e `git ls-files` antes de cada commit.

## 11. Documentação

Toda documentação segue o kit `docs-authoring` (perfil `lite` em `docs/docs.config.json`): `README.md`, `AGENTS.md`, `docs/DECISIONS.md`, `docs/design.md`, `docs/plans/implementation.md` e `docs/research/blood-widget.md`. O `README.md` é em inglês (pedido do usuário, D-27); os demais documentos ficam em português do Brasil.

- Fato novo entra na fonte canônica; não duplique. Leia antes de escrever: `README.md` → `AGENTS.md` → `docs/DECISIONS.md` → `docs/design.md` → `docs/research/blood-widget.md` → `docs/plans/implementation.md`.
- Decisão vira linha numerada em `docs/DECISIONS.md`; evidência nova vira linha/seção S em `docs/research/blood-widget.md`; estado e handoff ficam no plano.
- O MCP de docs resolve raízes pelo diretório do projeto (`/home/macmxrl/code/alexlivre/opencode-go-widget-blood`); sempre passe `root` explícito quando a ferramenta pedir. O índice vive em `.docs_cache/` — não o recrie nem o apague sem necessidade.
- Queries no índice FTS quebram com `:`; para busca use 2–4 termos simples ou `OR` com sinônimos.
- Antes de escrever: `plan_doc_change` (role `readme`/`agents`/`decisions`/`design`/`plan`). Depois: `validate_doc` no arquivo alterado; periodicamente `docs_health`. Corrija erros; avalie avisos.
- Não editar `docs/attribution.json` nem aprovar trailers/diretivas de atribuição sem pedido do dono.

## 12. Quando estiver em dúvida

- Pergunte antes de inventar requisito, comando, URL, número, decisão ou arquivo que não foi verificado.
- Prefira a mudança menor que resolve o problema; não refatore de passagem.
- Em conflito de documentos, siga a ordem da seção 2.
- Sem resposta e sem risco de dano: registre a suposição no log e siga.
- Com risco de dano (dados, segurança, publicação, exclusão de credencial): pare e faça handoff.

## 13. Ambiente e privacidade

- Workspace local: `/home/macmxrl/code/alexlivre/opencode-go-widget-blood` (transferido de `/home/macmxrl/code/chat/gotemp-1495777153` em 2026-12-24).
- Estado em tempo de execução: `${XDG_STATE_HOME:-$HOME/.local/state}/opencode-go-widget-blood/state.json` (catálogo/eventos/ack), `ui_prefs.json` (opacidade/compacto/posição, sem segredo) e `api_key` opcional (`0600`) — nunca versionar nem exibir o `api_key`.
- O binário compilado local de referência desta máquina é `/tmp/opencode/opencode-go-widget-blood` (efêmero; se ausente, reconstrua).
