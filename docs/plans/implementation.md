# Plano de implementação — OpenCode Go Blood Widget

Estado de retomada para uma nova sessão. Fatos canônicos ficam em `README.md`, `AGENTS.md`, `docs/DECISIONS.md`, `docs/design.md` e `docs/research/blood-widget.md`; este arquivo registra o estado operacional, o que já foi verificado e como continuar.

## Estado atual

- **Sessão atual:** S6 — Repositório público, licença MITNC-1.0 e README em inglês (D-27) — concluída
- **Fase:** Publicado — validação manual residual
- **Tarefa atual:** — (implementação e publicação concluídas; 58 testes; S-4b manual residual)
- **Status:** done
- **Último commit:** commit inicial publicado em 2026-12-24 (hash no `git log`/GitHub)
- **Última verificação:** 2026-12-24 — na tag `v0.0.22`, `blood check widget-case` ok, `blood test widget-case` **58/58** e `blood build opencode_go_widget_blood.main -o /tmp/opencode/opencode-go-widget-blood` ok; execuções reais com capturas de tela mostram layout padrão (360×512, opacidade 90%), compacto (328×232, 70%, resize ao vivo via probe) e posição salva `x=120,y=90`; `ui_prefs.json` e `state.json` em diretório `0700` (`0600`); `docs_health` 0 órfãos/0 duplicatas; S6 publicou o repositório público com README em inglês, licença MITNC-1.0, capturas e créditos e validou os docs (0 erros; 2 avisos no README em inglês porque o kit exige os cabeçalhos `Documentos` e `Princípio central` em português)
- **Próxima tarefa:** S-4b (manual) — cliques/arrastos reais em **Chave** (**Remover chave salva**, **Cancelar**), **Visto**, **Fechar**, **Mini**/**Normal**, slider **Opacidade**, handle **Mover** e um alerta de mudança ao vivo no COSMIC; não há tarefa de código aberta
- **Próxima sessão:** S7 — validação manual residual S-4b ou nova mudança definida pelo usuário

### Onde está o projeto

- Caminho local: `/home/macmxrl/code/alexlivre/opencode-go-widget-blood` (transferido de `/home/macmxrl/code/chat/gotemp-1495777153` em 2026-12-24; renomeado para incluir `blood` em 2026-12-24, D-22).
- Repositório público: <https://github.com/alexlivre/opencode-go-widget-blood> (branch `main`, remoto `origin`), criado e publicado em 2026-12-24 com pedido explícito do usuário (D-27); licença do código/documentação originais: MITNC-1.0 (`LicenseRef-MITNC-1.0`, source-available), créditos/avisos em `THIRD_PARTY_NOTICES.md`.
- Idioma: `README.md` em inglês (pedido do usuário, D-27); os demais documentos ficam em português do Brasil.

### Estado funcional

- HUD layer-shell (`ui.blood` › `draw_widget`, `main.blood`) com dois layouts: padrão 360×512 (cards de cota + seção **Mudanças no catálogo**) e compacto 328×232 (5 horas largo, Semanal/Mensal lado a lado, linha de status do catálogo); cabeçalho com **Mover**, **Chave**, **Mini**/**Normal** e **Fechar**; rodapé com slider **Opacidade** (35–100%, padrão 92%, texto opaco); tick de 1 s via `Cmds.after` semeado por `EV_KEY Escape` sintético + `v.key(Escape, ui.Mods{}, .Start)`.
- Worker (`worker.blood`) consulta `/inference/go/v1/usage` a cada 60 s e `/inference/go/v1/models` a cada 900 s, persiste `state.json` e `ui_prefs.json` atomicamente e faz diff determinístico (`catalog.blood`).
- Chave pela aplicação (`keyfile.blood`, `draw_setup`, `on_setup`, loop de settings no `main`): diálogo `SurfaceMode.Standard` 460×310, campo mascarado (`*`), **Salvar**/`Cancelar`/`Remover chave salva`; precedência `api_key` > `OPENCODE_API_KEY`; sem chave abre o diálogo no primeiro start; botão **Chave** no HUD reabre o diálogo e recria HUD + worker. Decisões D-20/D-21 substituem D-10.
- Preferências/posição (`prefs.blood`): `ui_prefs.json` separado (schema 1, `opacity`, `compact`, `x`/`y`); leitura inválida → padrões; worker persiste com `prefs_rev`; **Mini**/**Normal** usa `WindowHost.set_logical_size` + `EV_RESIZE` ao vivo; **Mover** (`View.on_drag`) salva a origem clampada e o `main` reabre o HUD em `top/left` no release (D-24…D-26).
- Verificação: **58 testes** em `*_tests.blood` cobrem parsers/diff, viewmodel, worker com `http.Client.Stub`, UI headless (padrão/compacto/opacidade/drag routing), `on_msg`/`on_setup`, `keyfile`/FS e `prefs`; execuções ao vivo na tag `v0.0.22` gravam baseline/eventos reais, usam a chave salva sem vazá-la para `state.json` (S18–S20) e mostram em capturas os layouts, opacidade, posição salva e resize ao vivo (S21).
- Identidade (D-22, 2026-12-24): o projeto passou a se chamar **OpenCode Go Blood Widget**; pasta, pacote/namespace, binário, títulos e `User-Agent` levam `blood`; o diretório de estado foi movido de `~/.local/state/opencode-go-widget` para `~/.local/state/opencode-go-widget-blood` preservando `state.json`/`api_key`.
- Publicação e licença (D-27, S22): repo público `alexlivre/opencode-go-widget-blood`; `LICENSE` MIT + NO CLAUDE License (MITNC-1.0, source-available, não OSI); README em inglês com as quatro capturas em `assets/screenshots/`, créditos e `THIRD_PARTY_NOTICES.md`; `.gitignore` exclui `.docs_cache/`, estado, `api_key` e build.
- Validação manual concluída em 2026-12-24 15:01 (S20/S-4a): chave cadastrada pela UI no COSMIC, HUD visível no canto inferior direito e cota real de `/usage` (5h 0%, semanal 3%, mensal 16%, atualização 18:00 UTC).
- Validação manual residual (S-4b): cliques/arrastos reais em **Chave**, **Remover chave salva**, **Cancelar**, **Visto**, **Fechar**, **Mini**/**Normal**, slider **Opacidade** e handle **Mover**, além de alerta de mudança ao vivo. Nenhuma tarefa de código aberta.

## Protocolo de retomada

1. Ler, nesta ordem: `README.md` (inglês), `AGENTS.md`, `docs/DECISIONS.md` (D-20/D-21, D-27 e S-4), `docs/design.md`, `docs/research/blood-widget.md` (S18–S22) e este plano.
2. Confirmar o código e os testes no ambiente local. Nesta máquina, em 2026-12-24, o Blood foi instalado de forma rootless em `/tmp/opencode` e o projeto final usa `.Blood` no manifesto (o build é feito no worktree scratch da tag `v0.0.22`, porque fora do workspace o Blood rejeita includes externos). Enquanto `/tmp/opencode` existir:

   ```sh
   export PATH=/tmp/opencode/blood-root/bin:$PATH
   export BLOOD_CC=/tmp/opencode/wgpu-cc

   python3 /tmp/opencode/sync_scratch.py
   cp /tmp/opencode/blood/widget-case/*.blood /tmp/opencode/blood-v022/widget-case/
   cd /tmp/opencode/blood-v022

   blood check widget-case
   blood test widget-case
   blood build opencode_go_widget_blood.main -o /tmp/opencode/opencode-go-widget-blood
   ```

   Se `/tmp/opencode` não existir (reboot limpa `/tmp`), reinstale a toolchain conforme `README.md` / `docs/design.md` › Integração ou como rootless reproduzindo o setup de S18; o projeto em si não depende de `/tmp`. Numa instalação normal em `~/.blood`, use `blood check`, `blood test` e `blood build opencode_go_widget_blood.main -o ./opencode-go-widget-blood` na raiz do projeto.

3. Rodar a aplicação na sessão gráfica (COSMIC/Wayland):

   ```sh
   /tmp/opencode/opencode-go-widget-blood
   ```

   Sem `api_key` e sem `OPENCODE_API_KEY`, o primeiro start abre o diálogo de chave. Alternativa sem diálogo: `OPENCODE_API_KEY=... /tmp/opencode/opencode-go-widget-blood`. O binário local de referência é efêmero; se ausente, reconstrua.

4. Estado em tempo de execução: `${XDG_STATE_HOME:-$HOME/.local/state}/opencode-go-widget-blood/state.json` (catálogo/eventos/ack), `ui_prefs.json` (opacidade/compacto/posição, `0600`, sem segredo) e `api_key` opcional ao lado (`0600`). **Não ler nem exibir o conteúdo de `api_key` nem de `OPENCODE_API_KEY` real**; testes usam chaves fictícias. Para reiniciar o baseline do catálogo, apague `state.json` com o widget fechado; o `api_key` não é afetado.

5. Conferir S-4b manualmente (quando houver sessão gráfica): abrir o HUD, clicar **Chave**, testar **Cancelar**/Escape sem alterar, testar **Remover chave salva** (volta a `OPENCODE_API_KEY` ou a `key_missing`), clicar **Visto**/**Fechar**, alternar **Mini**/**Normal**, arrastar o slider **Opacidade**, arrastar **Mover** e soltar em outra posição (confirmar `ui_prefs.json` após reiniciar) e, opcionalmente, simular uma mudança no catálogo para ver o alerta ao vivo. Registrar a evidência em `docs/research/blood-widget.md` (próximo S, depois de S22) e fechar S-4b em `docs/DECISIONS.md`/README após o teste.

6. Para qualquer nova feature: primeiro definir escopo e decisão com o usuário (`docs/DECISIONS.md`/`docs/design.md`), depois implementar/testar/verificar e atualizar a documentação canônica na mesma tarefa. S-4b é apenas validação manual; não abra tarefa de código sem novo pedido.

## Regras de execução

- Linguagem e versão: **Blood `0.0.22`**, toolchain fixada em `package.blood` e `package.lock` (`v0.0.22`, commit `0d07ddcf89721ce27cff19f8a346029fc0f28937`). Manter somente as deps first-party `ui` e `http`; mudou o manifesto, rodar `blood pkg lock` e verificar na tag.
- Invariantes: HUD layer-shell 360×512 (padrão) / 328×232 (compacto), `keyboard: .None`, `exclusive_zone: 0`, posição padrão inferior direita ou `top/left` salvos; diálogo de chave em janela `Standard` separada; chave só em memória/`api_key` (`0600`) e no header `Authorization: Bearer` de `/usage`; catálogo sem auth; nunca em `state.json`, log, URL ou texto renderizado; campo sempre mascarado (`*`); preferências em `ui_prefs.json` (`0600`, sem segredo); opacidade 35–100% só em fundos/superfícies/bordas; **Mini**/**Normal** com resize lógico + `EV_RESIZE`; **Mover** reabre em `top/left` ao soltar.
- `state.json` é o único estado do catálogo e nasce de resposta válida; baseline inicial silenciosa; erros com mensagens fixas do design e sem corpo de request.
- Testes: toda mudança de comportamento exige teste em `*_tests.blood`; suíte atual = 58 testes. Verificação só é válida com `blood check` e `blood test` verdes na tag `v0.0.22`; registrar o resultado real. UI/posição/opacidade podem ser conferidas com capturas de tela via `cosmic-screenshot` em execução real (sem tocar no `api_key` real: usar `XDG_STATE_HOME` temporário e chave dummy).
- Documentação: seguir `docs-authoring` e `AGENTS.md` › Documentação; usar o MCP de docs com `root` explícito (`/home/macmxrl/code/alexlivre/opencode-go-widget-blood`), `plan_doc_change` antes, `validate_doc` depois. Não duplicar fatos; decisões em `docs/DECISIONS.md`, evidências em `docs/research/blood-widget.md`, estado neste plano.
- Git/publicação: repositório público `alexlivre/opencode-go-widget-blood` (branch `main`, D-27). Commits/push para tarefas pedidas são permitidos; não reescrever histórico publicado, criar release ou mudar visibilidade sem pedido. Nunca versionar `api_key`, `state.json`, `ui_prefs.json`, `.docs_cache/`, binários ou segredos; conferir `git status`/`git ls-files` antes do commit.
- Licença: código/documentação originais sob MITNC-1.0 (`LICENSE`); não relicenciar Blood (MIT) nem wgpu-native (Apache-2.0/MIT); manter `THIRD_PARTY_NOTICES.md`, créditos e notices no README.
- Sessão: uma tarefa por sessão; se a mesma correção falhar duas vezes, parar e fazer handoff. Atualizar `Estado atual` e `Log de execução` ao fim de cada sessão.
- Privacidade: nunca ler/exibir/copiar o conteúdo de `api_key` nem de chaves reais; testes usam valores fictícios. Não alterar configurações globais do sistema nem instalar pacotes fora do projeto sem autorização explícita.

## Sessões recomendadas

| Sessão | Escopo | Estado |
| :--- | :--- | :--- |
| S1 | Implementação inicial do HUD, catálogo, worker e testes (D-1…D-19; S17/S18) | concluída em 2026-12-24 (36 testes na versão inicial) |
| S2 | Chave da API pela UI (D-20/D-21), testes e validação ao vivo (S19); conferência manual parcial S20/S-4a | concluída; resta S-4b manual |
| S3 | Transferência para `/home/macmxrl/code/alexlivre/opencode-go-widget` e documentação de retomada (`AGENTS.md`, este plano) | concluída em 2026-12-24 |
| S4 | Renomeação completa para OpenCode Go Blood Widget (D-22): pasta, pacote, binário, títulos e estado; migração do estado | concluída em 2026-12-24 |
| S5 | Nova UI/UX, modo compacto, opacidade, preferências (`ui_prefs.json`) e posicionamento por arrasto (D-23…D-26; S21) | concluída em 2026-12-24 (58 testes + capturas reais) |
| S6 | Repositório público no GitHub, licença MIT + NO CLAUDE (MITNC-1.0), README em inglês com capturas e créditos (D-27; S22) | concluída em 2026-12-24 (commit inicial + push) |
| S7 | Validação manual residual S-4b no COSMIC e registro da evidência | próxima; sem código pendente |
| S8+ | Nova feature ou correção definida pelo usuário | não definida; não iniciar sem pedido e decisão registrada |

## Log de execução

| Data | Sessão | Tarefa | Resultado | Commit |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-24 | S1 | Implementação inicial do HUD, catálogo, worker e testes (D-1…D-19) | `blood check` ok, 36 testes na versão inicial, build e execuções ao vivo na tag `v0.0.22` (S18) | — |
| 2026-12-24 | S2 | Chave da API pela aplicação (D-20/D-21) e validação | 46 testes, build ok, S19; chave cadastrada pela UI e cota real do `/usage` em S20/S-4a; S-4b residual | — |
| 2026-12-24 | S3 | Transferir o projeto para `/home/macmxrl/code/alexlivre/opencode-go-widget` e documentar retomada | projeto movido; `AGENTS.md` e `docs/plans/implementation.md` criados; `sync_scratch.py` atualizado; docs validados | — |
| 2026-12-24 | S4 | Renomear widget/pasta/pacote/binário/estado para OpenCode Go Blood Widget (D-22) e migrar o estado | pasta renomeada; manifesto/namespace/títulos/`User-Agent`/estado atualizados; `state.json` + `api_key` movidos sem leitura; 46 testes e build ok; docs validados | — |
| 2026-12-24 | S5 | Nova UI/UX com layout padrão/compacto, opacidade, preferências e drag/posicionamento (D-23…D-26; S21) | `prefs.blood` + testes; `ui.blood` reescrito; main/worker/types atualizados; 58 testes, build ok; capturas reais (padrão 360×512, compacto 328×232 a 70%, resize ao vivo, posição `x=120,y=90`); docs validados | — |
| 2026-12-24 | S6 | Publicar repositório público, adotar licença MITNC-1.0, README em inglês com capturas e créditos (D-27; S22) | `LICENSE`, `README.md` em inglês, `THIRD_PARTY_NOTICES.md`, `assets/screenshots/` (4), `.gitignore`; repo `alexlivre/opencode-go-widget-blood` público, commit inicial e push; docs validados | commit inicial (ver GitHub) |
