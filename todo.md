# Changes wanted by Wilhelm

## Working rules

- No heavy local runs: no full suites, no integration sweeps on this desktop. Run only the
  test files you changed; push and let CI (and the other machine) verify.
- Brood pushes use `--no-verify`; push brood first, then bedit, then bump BEDIT_REF in
  brood's .github/workflows/ci.yml to the new bedit sha (downstream smoke runs it).
- nest/cargo/make commands go through a hook (systemd-run) that expands `${VAR}`: put
  multi-step commands in a script file and run `sh script`; list test files literally.
- Before CI: `nest format --check`, `nest check --strict` on touched files (bedit's
  tests/strict_ratchet_test.blsp ceiling is 0), brood `scripts/banned-names.sh` (no other
  runtime/language named in forward-facing docs), `tests/process_wide_statics.rs` (every new
  static table listed).
- Layout complaints: change the rule, not the symptom, and LOOK at the result:
  `nest run tools/screenshot.blsp -- FILE OUT.png [W H] [--header-line] [--zoom PX SCALE] [--theme "Catppuccin Latte (light)"]`.

Design source for the UI work: reports/Editor UI design for bedit.md (+ research_notes/).

## Next
- [ ] **watch: Windows real-window Ctrl dropped (2026-11-20).** CI 6c04bb31: SendKeys `^(xs)` typed a plain `xs` into the file (one-chord fix 879c612b did not stop it). Runner or bedit's Windows frontend losing a held Ctrl? If it recurs, log the raw key events the frontend sees during the OS-input phase.

- [ ] **review leftovers (2026-11-19).** PHP nested `if (...):` alternative syntax doesn't nest (`:` stays a continuation so `case`/`default:` work); HEEx `fn … ->` inside a block can't be told from a clause (grammar parses the expression as one leaf, ADR-767); `:token-blocks` region indent is quadratic (2000-line HEEx 5.7 s); the window-edge string count is ~36 ms per slice on a 3 MB file (only before a tree, never per frame); Markdown restart cut inside a fence reads the closing `~~~` as an opener (known-gaps).
- [ ] **full review leftovers (2026-11-20).** Windows: `os/shell-quote` quotes POSIX but lines go to cmd.exe (brood); recover test's autosave warns "file already exists" (pre-existing). bshell filename completion inserts names unquoted. A REPL `face-set` on a :syntax/* face no longer rebuilds line caches (theme/generation only bumps on apply). Skipped commands: C-x 5 f/b/d, C-x r w/j window configs, C-x 8 RET by name, C-M-S-v key. dired operations split (optional). rg output cap in live search. `sentence-end-double-space` wraps one word early at the fill column (wants a `string/fill` option in brood). Narrowing edit-restriction is a bedit splice check (a non-undo std restriction would be cleaner). LSP pull refactor not run against a live rust-analyzer locally (CI's job passed).
- [ ] **corpus gaps reported, not fixed (2026-11-19).** From tests/corpus/known-gaps.blsp: std treesit indenter puts a line under an unclosed `{ ( [` a level short (~28 samples) and `case`/`default:` aren't electric; column-0 comment inside a block is a restart point in brace languages; Elixir/Ruby module `end` a cut point; Julia unindented module body; gitcommit restart reads body as summary; JSON5 lexer (unquoted keys, 'strings', block comments, 0x split); Lisp indent (clojure ->>, elisp if-let, CL loop/backquote, scheme cond list head, wos); Ruby rescue in def too deep; HEEx `<%= if do %>` blocks + embedded Elixir faces; docstring faces (elisp, CL, Rust ///); shell formats with shfmt tabs but indents 2 spaces; kernel emits zero-width spans for recovered nodes.
- [ ] **bedit-lang-zig on hive (2026-11-20).** Published 0.1.0 (local repo only, commit 85671ef, tag v0.1.0; no GitHub repo yet). User testing it. Left from the plan: the context menu, completion popup and tooltips still float as cards (not in the key panel).

- [ ] **ui-feel, next.** Done 2026-11-20 (77cd60e6): row extras/display settings/folds once a key, hook timing inline, cold string cache warmed from 200 lines (first edit 21-34 → 13-21 ms). Left: first edit still ~6-12 ms in the spans stage re-lexing the band; 43 post-step hooks each 4-30 µs to decide nothing; ed-current-buf ~34x a key; ed-long-lines-spec unmemoised (~20 µs). Brood buffer-markers now answers the stored map (3fa399e44); per-call overhead is the floor.
- [ ] **ui-feel: the per-key update, measured (2026-11-16, model.blsp 213x49, isolated).** fold 0.9 ms = dispatch 0.33 (self-insert itself 0.2) + ed-scroll 0.15-0.29 + ed-scroll-horizontal 0.1 + guards; ed-row-extras 0.05 ms run 4x a key (could be computed once per turn and handed on); ed-local-setting 57 calls a key; folds/hidden-lines 16 µs a call. spans stage: line-band 0.7-0.96 ms rebuilds every band line's absolute span vectors each key — tried keeping them in the line cache (brood), ~13% and within noise, reverted. Live every stage is ~2x these (machine, not code). The lever left is Brood per-call cost, not one bedit function.

- [ ] **follow-ups of the follow-ups round (2026-11-10).** Try kitty graphics for real: bedit -nw in kitty/Ghostty on an image or PDF (`BROOD_TERM_GRAPHICS=kitty` skips detection) — placement, scroll, resize, C-z/fg, nothing left after quit. Sixel not done (no image ids: resend on every change + palette reduction); no kitty graphics inside tmux/screen (Unicode placeholders would be the way) or the Windows console. /ssh: a root hop must be the last hop; `su -` cannot reach a nologin user; a root-hop side of a cross-host copy still goes through memory (200 MB cap). Package update-all: the 5-minute job timeout covers the whole batch. os/spawn-pipeline mixes every stage's stderr. macOS/Windows OS typing now `require`d — ~10 green runs confirm it. brood CI was red after the live session's std split (ADR-687): `(:use package)` shadows `update` (5 warnings) and image_writer_differential — theirs, not this round's. Still open from 2026-11-09: rust-analyzer sends no deltas with the tokens refresh advertised (server behaviour).

## Later
- [ ] **held-back crates (2026-11-23).** skrifa 0.50 waits for swash 0.2.11 (main allows <=0.50); num-bigint 0.5 waits for bigdecimal 0.5 + num-rational (PR #160); generic-array waits for wasmtime on sha2 0.11. mur, sqlite/native, zubr-relay/wasm Rust deps not upgraded.
- [ ] **check-modes through `nest run`.** `BEDIT=wrapper-running-nest-run tools/check-modes.sh` fails x.blsp only because `nest run -- x.blsp` runs the file as a script; a lazy-world mode check needs another way to pass a .blsp file.
- [ ] **brood: a record-typed contract costs ~20 µs a call (2026-11-17).** `datetime/hour`/`minute` under armed contracts: 2278 calls 94 ms vs 4 ms unarmed (bedit dired's date column, tests and `nest run`). A record argument should be one tag compare, not a structural walk. Measure in brood (on the other machine), then fix in the contract check.
- [ ] **review leftovers (2026-11-17).** brood: one shared walk of a text op for `bands::prepare_ops` and `paint::render_ops` (drift silently loses the threading); two types named `Painter` in gui backend; `defmemo`/`defmemo-by` share a skeleton; `term` WCAG luminance duplicates bedit theme `wcag-luminance` (make it public, use it); span-tree `end`/`no-spans?`/`span-count` only used by tests; vt `reported-modes` and `set-private-mode` encode the mode table twice; GUI `r`/`g` parameter names. bedit: `structural/ed-held-tree` returns the entry, not on `syntaxtree/held-tree-at`.
- [ ] **archive round 2026-11-11, Brood side.** confusables (a whole look-alike word in one script: unicode-security or a generated table — mixed-script is done, ADR-710); OSC 8 links in std ansi + the -nw display; touchpad pixel deltas + horizontal wheel dx from gui; advisory file/lock (another editor has the file); strike-through / overline face attrs; check native regex cannot backtrack catastrophically.
- [ ] **archive round 2026-11-11, editor side.** replace-regexp-as-diff; recursive minibuffer; semantic-linefeed fill; project-any-command; show-paren-context-when-offscreen; register preview + buffer/file registers; hs-cycle / toggle-all + outline show-children; backend-neutral refactor/code-action API; typewriter mode; diff word refinement skips unrelated blocks (bug#81375); dired-dwim-target; measure tree-sitter typing just under 250 KB on the other machine (bug#82146).

## Done

Detail is in the commits.

- [x] **RET before the project's file list lands (2026-12-20).** the prompt waits instead of closing on `no project file matching ""`
- [x] **dired says what is under version control (2026-12-20).** git / mur / untracked / ignored in a column, read off the loop (25b61d8a)
- [x] **brood main red, b2d's unpushed commits (checked 2026-12-20).** 26cd555f8 is in last-green; b2d is pushed
- [x] **hive deployed, clean-up, file/watch auto-revert + test --watch (2026-11-24).**
- [x] **shadow like other languages, named fn, CI failure annotations, brood v0.59.0 (2026-11-23).**
- [x] **checker shadow bug, alias removal, branch cleanup (2026-11-23).**
- [x] **live agent plan, watch any session, file/watch, the train (2026-11-23).**
- [x] **round 3 leftovers, ui-feel, trust, word syntax (2026-11-20).**
- [x] **released brood v0.55.0 + bedit v0.11.0 (2026-11-18).**
- [x] **full review, all aspects (2026-11-19/20).**
- [x] **languages, panels, indenter, review round (2026-11-19).**
- [x] **language layer + key panel landed (2026-11-19).**
- [x] **org TAB digs in + CI green on all platforms (2026-11-18).**
- [x] **easier changes, round 2 (2026-11-18).**
- [x] **a feature loads when first used (2026-11-18).**
- [x] **cleanup round (2026-11-18).**
- [x] **UX round 3 landed (2026-11-17).**
- [x] **UI feel like Ptyxis landed (2026-11-16/17).**
- [x] **Verify the 2026-11-17 release (2026-11-17).**
- [x] **font + chrome (2026-11-18).**
- [x] **2026-11-18: the leftovers.**
- [x] **2026-11-18: contexts, dired, three bug hunts.**
- [x] **2026-11-17 afternoon.**
- [x] **slight hinting + span tree (2026-11-16).**
- [x] **lexed_languages_test:554 flake (2026-11-16).**
- [x] **brood KI-395 (2026-11-16): std loaded from source lost bedit's faces.**
- [x] **-nw highlighting (2026-11-12).**
- [x] **bedit-agent + agentkit: follow brood ADR-716/717 BEFORE bedit is rebuilt on brood main.**
- [x] **follow-ups done (2026-11-12).**
- [x] **agents fully package-based (2026-11-12).**
- [x] **agent work committed, published, installed (2026-11-11).**
- [x] **making the next change easier (2026-11-11).**
- [x] **the archive round's next items (2026-11-11).**
- [x] **one path prompt + archive correctness (2026-11-11).**
- [x] **editability as mode state (2026-11-10).**
- [x] **wdired (2026-11-10).**
- [x] **follow-ups round (2026-11-10).**
- [x] **archive leftovers round (2026-11-10).**
- [x] **"make it perfect" round (2026-11-09).**
- [x] **archive audit, the rest (2026-11-08).**
- [x] **guest tabs, CJK wrap (2026-11-08).**
- [x] **round 4 (2026-11-08).**
- [x] **round 3 of "do all" (2026-11-08).**
- [x] **round 2 of "do all" (2026-11-08).**
- [x] **the "do all of them" round (2026-11-08).**
- [x] **project diagnostics, async LSP, session restore (2026-11-07).**
- [x] **code folding and project replace (2026-11-07).**
- [x] **refactor for cohesion, round 2 (2026-11-07).**
- [x] **everyday-correctness, the rest (2026-11-07).**
- [x] **electric indent; narrowed search count (2026-11-07).**
- [x] **bug reports (2026-11-06).**
- [x] **refactor for cohesion + follow-ups (2026-11-06).**
- [x] **v0.50.0 tagged (2026-11-06).**
- [x] **emergency save and atomic save (2026-11-06).**
- [x] **keywords apart from literals (2026-11-06).**
- [x] **UI follow-ups (2026-11-06).**
- [x] **UI design round (2026-11-05).**
- [x] **markdown editing jitter (2026-11-05).**
- [x] **markdown preview on the right (2026-11-05).**
- [x] **preview panes abstracted (2026-11-05).**
- [x] **review round 5 landed (2026-11-05).**
- [x] **CI per push cut (2026-11-05).**
- [x] **frame capture (2026-11-05).**
- [x] **subtle header line (2026-11-05).**
- [x] **no gap above the header line (2026-11-05).**
- [x] **review fixes + open known issues landed (2026-11-05).**
- [x] **tests never touch the real home (2026-11-05).**
- [x] **wrap a selection in a bracket (2026-11-04).**
- [x] **electric pairs as a toggle (2026-11-04).**
- [x] **shift windows around (2026-11-04).**
