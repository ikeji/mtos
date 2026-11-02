# 作業ルール

- タスクの区切りで git コミットする (一時停止やユーザー確認は不要)。
- `make test` の実行時間は 1 分以内を維持する。新規テストを追加するときは
  既存テストの合計時間と合わせてこの上限を超えないか確認する。

---

# 現在のフェーズ

`docs/roadmap.md` 参照。**DOOM Shareware TITLEPIC が pico2 実機の
ILI9488 LCD に表示 (K22、2026-06-18)**: doomgeneric ベースの DOOM
port (`userland/gcc-bin/gcc_doom/`、`gcc_doom_pico2.bin` ~374 KB)
が `/sd/doom1.wad` を読み、`D_DoomMain` 全 init (Z_Init / W_Init /
R_Init / P_Init / S_Init / D_CheckNetGame / HU_Init / ST_Init /
I_InitGraphics) を完走、`DG_DrawFrame` から `/dev/fb` mode=0
band-blit 経由で LCD に DOOM ロゴ + Doomguy を表示するまで到達。

**最近の改善 (tn20k / K21 / K22)**:
- 2026-11-01: **vi に単文節かな漢字変換** (`docs/task/vi_kanji_conv.md`)。
  TUT モード中の Ctrl-J でカーソル直前のひらがな列 (最大 8 文字) を
  長い接尾辞から順に辞書引きし、第 1 候補でその場置換。Ctrl-J / Space
  で次候補 (短い読みの候補 → 元の読み、と循環)、
  Backspace で読みに戻す、Enter は確定だけ (改行しない)、他のキーで
  確定、`u` で丸ごと undo。TUT を
  抜けるのは ESC のみ (従来 Ctrl-J も抜けていた)。辞書は
  `userland/scripts/genvidict.py` が SKK-JISYO.M (送りなし 6.4k +
  送りあり 1.4k 見出し、GPL なので `tmp/` 置き、`make -C userland
  fetch-dict`) を u16 コードポイントの 131 KB バイナリ (先頭かな 96
  バケット + 線形走査、全フィールド 2 B 境界) にし、`vidict_inc.s` で
  vi の .rodata に埋める (vi.bin 251 KiB、XIP 環境では RAM 不要、loader
  の 256 KiB しきい値まで残り約 5 KB)。辞書ファイルが無ければ空辞書で vi
  をビルドし test_os の変換チェックは SKIP。候補文字は JIS X 0208 に
  絞り LCD で豆腐にならない。**送りあり** (Phase 3、同日): 読みを
  語幹 + 送り仮名に分割し、送り仮名先頭かなの SKK 子音字 (`よむ` →
  `よm`、っ = t、ん = n、genvidict が c/j/f → t/z/h に正規化) で
  okuri-ari 見出しを引き、漢字 + 打った送り仮名で置換 (読む / 高い /
  感じる / 送った)。status 行は TUT の打ちかけ 1 打目も出す
  (`INSERT TUT k` / `kl` / `tlt`、Backspace は打ちかけを先に 1 打戻す)。
  記号は本家どおり「文字キー + Space」(t␣「 y␣」 d␣、 f␣。 e␣ー o␣・
  など uim tutcode-rule の 30 字、`g_tut_sym`)、素の Space は空白。
  **カタカナは TUT カタカナモード** (本家 tc2 と同じ `'` で入り、Ctrl-J
  か `'` でひらがなに戻る、status `INSERT TUT KATA`、同じ打鍵で
  カタカナ、カタカナ中は変換しない)。以前の「カタカナを変換候補に
  足す」方式は廃止。確定時には候補各文字の TUT 打鍵を status
  行に出す (`字=no 事=uf`、濁音 `sli`、記号 `t_`、表に無い字は `?`)。
- 2026-10-31: **`date` コマンド** (`userland/bin/date/`)。引数なしで
  `/dev/rtc` を表示、`date YYYY-MM-DD HH:MM:SS` で設定して読み戻す。
  kernel の `rtc_parse_set` は範囲チェックが緩く devfs_close が結果を
  捨てるので、フィールド数 / 月 / 月末 (閏年込) / 時分秒 / 年 1970..2105
  の検証とエラーメッセージは date 側で書き込み前に行う。副産物: web の
  `soc.js` に **goldfish-rtc (0x0010_1000)** を追加 — kernel_tn20k.tc の
  `/dev/rtc` backend は qemu virt と同じ番地を叩くが、web (と hw/ の
  soc.v) では 0x0010 ページ全体が exit デバイスだったので、`/dev/rtc` へ
  の write がエミュレータを halt させていた。web はホスト wall clock +
  settable offset で解決、**hw/ 実機は未解決** (write が exit_code に
  当たる、read は 0 = 1970)。同日: sh の TAB 補完がコマンド位置で builtin
  (`quit setenv unsetenv getenv env`) も候補にする (`/bin` の readdir
  結果に名前を追記、builtin はディレクトリ probe をスキップ)。
  同日: **sh に行編集** (`read_line`)。カーソルを行末と分離し ← → /
  Home End (`ESC[H` `ESC[F` `ESC[1~` `ESC[4~`、Ctrl-A/E) / Delete
  (`ESC[3~`) / Ctrl-U / Ctrl-K、途中挿入と削除はコードポイント単位で
  表示幅 (CJK = 2 桁) を数えて `ESC[nC` / `ESC[nD` / `ESC[K` だけで
  再描画 (xterm.js と LCD console の両方が実装している CSI)。途中挿入の
  多バイト文字は揃ってから再描画 (UTF-8 の途中に CSI を挟まない)。TAB
  補完はカーソルが行末のときだけ。**注意**: test_os は qemu
  `-serial mon:stdio` なので Ctrl-A (0x01) は qemu が食う → テストでは
  `ESC[H` を使う。
  同日: **console のカーソルが下のグリフを削っていた**のを修正。下線
  カーソル (セル下 4 px) の消去が黒 fill だったので、行編集でカーソルが
  文字の上を通る (+ 250 ms blink) とグリフの下部が消えた。`erase_cursor`
  はセルの codepoint グリッド `g_grid` からグリフを再描画する方式に
  (全角は左セルから)。グリッドは hw スクロール (portrait) でも持つように
  なり (`grid_shift_up`、blank_cells / ED も更新)。virt の `/dev/fb`
  dump が mode 4/5 (1-bpp グリフ) の payload も `data=` で出し、
  `fb_render.py` が展開するので console.bmp に文字が描かれる。test_os
  `console_cursor` は「素直に打った画面」と「カーソルを往復させた画面」
  の BMP を cmp で一致確認 (portrait は時計 chrome が無く決定的)。
- 2026-10-30: **環境変数を `/proc/self/env/<KEY>` として導入**
  (`docs/task/proc_env.md`)。spawn ABI は不変。kernel が task ram block
  内に env 表 (256 B) を持ち、spawn で親→子にコピー、exec で保持。
  procfs は唯一の書き込み可能パスとして `/proc/self/env/<KEY>` を受け
  (write を close で commit、unlink で unset)、`/proc/self/cmdline` も
  追加。`self` は open 時の呼び出し task で解決するので
  `echo 15 > /proc/self/env/ROWS` は sh の env に入る (が `rm` は別 task
  なので sh の変数は消えない → sh builtin `setenv / unsetenv / getenv /
  env`)。libtc に `env_get / env_set / env_unset / parse_dec`。console が
  COLS / ROWS / TERM=lcd を export し vi / sl が読む (`/etc/term.conf`
  廃止)。これで同じディスクの UART sh の vi は 80x24、LCD は 56x15。
  同日: マトリクスキーボードの Enter を LF→CR に (vi insert モードで
  LF は Ctrl+J = TUT 切替だったため改行できなかった、commit 044aa3f)。
- 2026-10-30 (夜): **マトリクスキーボードに modifier レイヤ** (web GUI の
  console で Shift / Ctrl / 矢印が効かなかった)。`keyboard_matrix.tc`
  (pico2 / tn20k 同一) が CTL / SFT / FN キーを同一スキャンの他キーの
  decode に使う: SFT = 大文字 / `!@#$%^&*()` / `" < > ? ;`、CTL = Ctrl+A..Z、
  FN+h/j/k/l = ←↓↑→ (`ESC [ D/B/A/C`)、FN+u/i/o/p/'/n = `- = [ ] \ \``。
  decode 結果は 32 B リング経由 (1 byte 読みでも矢印 3 byte が落ちない)、
  キーは 2 スキャン連続で確定 (チョードがスキャン途中で閉じても modifier
  を取りこぼさない)。web 側 (`gpio.js` chordOf / arrowChord、main.js)
  はブラウザのキーを「modifier scancode + キー scancode」のチョードで
  送り、`node_run.js --kbd` も大文字 / `\e[A` / `\^j` を打てる。vi は
  stdin を `do_read` で最大 8 byte まとめ読みして `ESC [ A-D` を矢印と
  して扱う (insert / normal でカーソル移動)。**落とし穴**: runtime の
  `sys_read(fd, buf, len)` は len バイト揃うまで繰り返すので、キー入力の
  バッチ読みには使えない (生の `do_read` を前方宣言して使う)。
- 2026-08-28: **Tang Nano 20K + 自作 RV32IM コアで MTOS が sh まで起動**
  (`docs/task/tang_nano_20k.md` Phase 0〜4)。新サブプロジェクト `hw/`
  (yosys + nextpnr-himbaechel + apicula、`~/opt/oss-cad-suite`):
  マルチサイクル RV32IM + Zicsr コア (riscv-tests 48/48)、virt 互換
  SoC (UART / CLINT / exit @ virt と同アドレス)、自作 SDRAM
  コントローラ (8 MB)、BSRAM ブート ROM + UART ローダ。kernel 側は
  `kernel_tn20k.tc` + `platform/tn20k/`、`make -C kernel tn20k` /
  `run-tn20k`。`make -C hw test` (~10 s) が sim 一式、実機は
  `hw/tests/test_{blink,soc_hw,kernel_hw}.sh`。**SPI flash ブート済**
  (`hw/tools/flash_kernel.sh` + `make -C hw flash-rom` で電源投入のみで
  `sh$`、14 s)。microSD (HW SPI) で `/sd` 読み書き OK、**コンパイラ
  pipeline を実機で完走 (hw.tc → Hello, World!)**、8 KB データキャッシュ
  + 40.5 MHz + **命令キャッシュ (ストア無効化コヒーレンシ、fence.i 不要)
  で ~1.9x (pipeline 304→161 s、起動 kernel 部 1.1→0.48 s)**。副産物: mkfs.tc の末尾切り落としバグ修正 (solved.md
  #48)。GPIO (SIO 互換) + LCD/キーボードドライバ移植済で配線待ち。
  次: 配線 → LCD console、コア高速化 → self-replicate
**最近の改善 (K21 / K22 / 2026-07-05〜08)**:
- 2026-07-08 (夕): **リファクタ 6 連 (A〜D) 完走**
  (`docs/task/refactor_candidates.md`)。①S 式リーダ + classify_kind /
  emit_kind を ast_node.tc に一本化 + NK_ 番号不整合解消 (副産物:
  bcrun の連結 .bc string table 衝突を発見・修正 — `docs/solved.md`
  #43)、②compile-gen3.sh を compile-gen2.sh への委譲ラッパ化 (180 行
  の乖離コピー廃止)、③死にコード ~230 行削除 + fd table 満杯 7 箇所
  loud 化 + arg_eq/err を strlib 集約、④virtio-blk ドライバ 2 本を
  統合、⑤pico2 実機スクリプト 10 本の flash/UF2/UART ブロックを
  `integration/lib/pico2_hw.sh` に集約 (副産物: build.sh の console
  jpfont link 欠落ほか stale 参照 3 件修正)、⑥fatfs ディレクトリ走査
  5 関数を DirIter 化 (既存 limitation `docs/problem.md` #45 発見)。
  **実機 self-replicate byte-exact MATCH 再確認済** (kernel.bin md5
  5af1c5bb…、uf2 cb918de4…、end-to-end ~55 min)
- 2026-07-08: **fs ディスパッチを関数ポインタ vtable 化**
  (`docs/task/function_pointers.md`)。言語・コンパイラ無改造の
  ライブラリ方式: trap_common.s の callN (間接呼び出しトランポリン) +
  fs_ops_init (la で vtable を埋める、mangled 名はここ 1 箇所) +
  vfs.tc の typed ラッパ。read/write/size/close の if チェーンを置換、
  self-replicate byte-exact 実機再確認済。負テストで asm_pass3 の
  未定義 reloc silent skip を発見し hard error 化 (`docs/solved.md`
  #42)、失敗ビルドの部分出力対策に 3 Makefile へ .DELETE_ON_ERROR
- 2026-07-05〜06: `const` 導入 (下記「言語仕様」参照) + 既存の定数
  ぽい var 578 個を const 化、SD を CMD25 バースト + inline xfer で
  ~1.45× 高速化、tmpfs_unlink 追加、#36 修正。その後
  `pico2_self_replicate.sh` で **byte-exact self-replicate 維持を
  実機再確認** (kernel.bin/uf2 とも host と MATCH、~57 min)。
  途中で touch_xpt2046 の manifest 未追従 (K20 型) を検出・修正し、
  import closure ガードを fixtures-check に追加 (`docs/solved.md`
  #40)。self_replicate 時の disk-extra は DROP_TASKS で slim 化が
  必要 (gcc_doom_pico2 4.5 MB が 4 MiB flash に入らないため、同 #40)
- K21 (2026-05-30): `dump_mtfs_to_sd` を boot から削除 (~6 秒短縮)。
  orchestrator が `mr -a` で /sd/dx.img と /sd/wrap.s を upload
  する経路に切り替え。`mr -a` は ACK + sum32 checksum + NAK retry
  プロトコル (frame: `[len:u16][data][sum:u32]`、ACK `.` / NAK `!`)
  で K11 を回避しつつ UART bit error も検出/再送 (`docs/solved.md`
  K21、commits fbf75b6 / d24ac4d / 7f22244)。
- K22 (2026-06-18): DOOM port の Phase 6 (DG_DrawFrame end-to-end
  + TITLEPIC) を完走。R_Init の PU_STATIC を 30+ KB 分 .bss に逃がし
  (COLORMAP / TEXTURE1 / lumphash)、demo / wipe / D_PageDrawer の
  zone 食いを no-op 化、`__gcc_sram` 448 KB + 16 KB stack を ld
  script で末尾固定、ILI9488 を mode=3 で landscape (MADCTL 0x28)
  に切り替え、TITLEPIC は column-by-column streaming で peak ~5.5 KB
  に抑える。`struct _dg_color` のバイト順を `{ b, g, r, a }` に直し
  CMAP256 palette を正しく lookup。詳細は `docs/solved.md` K22、
  `memory/pico2_lcd_madctl.md`、commits cd848b7 / 212ce25 /
  87a544c / 0d90716 / 9cd5f09 / 3d97af4 / b5bd104。
- K20 (2026-05-27): K18 以降に kernel_pico2.tc が 11 → 16 module
  (rtc, devfs, rtc_ds3231, display_ili9488, keyboard_matrix を追加
  した) ことに self_replicate orchestrator + device fixture が
  追従していなかった byte-exact regression を解消
  (`docs/solved.md` K20)。
- K20 follow-up (2026-05-28): `integration/scripts/
  self_replicate_modules.sh` manifest を single source of truth 化、
  `integration/scripts/gen_self_replicate_fixtures.sh` で
  pico2_self_step{1,2} + pico2_compile_kern{,2} を生成、
  `make self-replicate-fixtures-check` で drift を検出。
  kernel boot trace 用に `kputs_t` (kernel_pico2.tc) /
  `eputs_t` (console.tc) も追加。

完了済の前段マイルストーン: **boot < 1 秒 + byte-exact self-replicate
維持 (K21、2026-05-30)** — pico2 実機が host wall clock で
`KERN: starting → sh spawned` を 61 ms (openocd reset 込みでも
423 ms) でこなしつつ、`CLEAN_SD=1 REFRESH_KERN_MODS=1 NORESET=1
./integration/pico2_self_replicate.sh` が end-to-end ~50 min で
kernel.bin/uf2 を host build と byte-exact 一致で再生成。

完了済の前段マイルストーン (K13 〜 K18):
- **K18 (2026-05-14)**: 全 8 コンパイラ binary (parse / sigscan
  / tcheck / codegen / bc2asm / asm_pass1 / asm_pass2 / asm_pass3)
  を host build と byte-exact 一致で再生成。
- **K13 〜 K17 (2026-05-06 〜 2026-05-13)**: kernel.bin/uf2 の
  self-replicate を 1 boot で完走可能に。K15 再帰仕上げ、K16
  kernel arena fragmentation 解消、K17 tcheck fd_t leak 解消
  + byte-exact 1 boot 完走 (commit 66386cb、~22 min 計測時点)。
- **Hello World end-to-end** も 1 boot で **13.78 sec** に短縮
  (K7 era 127 sec → 9.2× speedup、`docs/scaling.md` Q1)。

これでコンパイラ + カーネル全ソースが pico2 でセルフホストし、ホスト
PC は触媒として一度ソースを置いた後は更新時にしか登場しない。詳細は
`docs/solved.md` の K13 / K15 / K16 / K17 / K18 / K20 / K21
エントリ、`docs/roadmap.md` 2026-05-06 milestone。

完了した過去マイルストーン — フェーズ 7 完走 (K7 解決、2026-04-29、qemu
virt + pico2 実機で `parse → sigscan → tcheck → codegen → bc2asm →
asm_pass1 → asm_pass2` 完走、"Hello, World!" 出力)、パイプライン 100
KB 計画 Phase 1+2+3 (sigscan/tcheck 分割 + asm 分割 + in-place shrinks)、
Gen2 toolchain migration、K3 タスクサイズ宣言、Make ベース incremental
build、UART 多重化 + msh、coreutils (ls/wc/head/cp/du/grep/rm/cat
/mkdir/rmdir エラー処理)、procfs + neofetch + sh タブ補完 + ヒストリ、vi (undo +
縦スクロール)、kern.conf 駆動 init、非ブロッキング UART stdin、パイプ
syscall (`sys_pipe` + `sys_spawn_fds` で concurrent pipeline)、U8Array-
as-String 片付け (`path: String` syscall ABI)、フェーズ 8 部分着手
(`kernel/tools-src/{bin2uf2,mkfs}.tc` + `kernel/platform/*/platform_*.tc` TC port、
`.incbin SIZE "path"` + asm_pass1 incbin-defer で kernel build
6.9× speedup) — 詳細は `docs/roadmap.md` の各 milestone と
`docs/solved.md` の K* / 数字 entry を参照。

**次の候補** (どれも独立):

- **Tang Nano 20K に自作 RV32IM コア + SoC を作って OS を載せる**:
  最終形は ILI9488 + マトリクスキーボードで PC から独立したスタンドアロン機。
  計画は `docs/task/tang_nano_20k.md` (2026-08-28、未着手)
- **Web ブラウザで MTOS を動かす**: tn20k 版 kernel を JS 製 RV32IM
  エミュレータ (`web/`、4 つ目のサブプロジェクト) で動かす。
  **Phase 0〜5 完了 (2026-10-16)**: `make -C web serve` →
  `http://localhost:8000/web/` で xterm.js 上の sh と対話でき、SD
  (FAT32 イメージ、`web/tools/fatimg.py` で作成) を `/sd` に読み書き、
  書き込みは IndexedDB に自動保存。`tn20k_kernel_extra.bin` で 15 段
  コンパイラ pipeline が **3.4 s** (pico2 13.8 s、tn20k 実機 161 s)。
  console kernel 4 種 (`tn20k_kernel_console{,_land,_vram,_text}.bin`)
  は ILI9488 LCD (lcd_spi / vram_lcd / text_lcd) を canvas に描き、
  canvas をクリックして打鍵するとマトリクスキーボード (GPIO 走査) で
  `/bin/console` の sh に届く。Worker 内 ~113 MIPS。`make -C web test`
  (~17 s) = riscv-tests 49/49 + headless boot + SD 往復 + pipeline +
  console 4 種 (LCD を OCR で読み戻し) + Worker コア + playwright の
  headless Chromium smoke。**GitHub Pages で公開中:
  https://ikeji.github.io/mtos/** (`make -C web deploy-pages` が
  `kernel/build/tn20k_kernel*.bin` 込みの静的サイトを gh-pages に
  orphan 1 commit で force-push、kernel 更新時は再実行)。残りは Phase 6
  (wasm、wall-clock mtime、self-replicate)。計画は
  `docs/task/web_emulator.md`
- **K22 続編 (DOOM 実プレイ)**: TITLEPIC まで来たので autostart E1M1
  を狙う。`P_SetupLevel` が ~24 KB の PU_LEVEL を要求 (blockmap 17 KB
  ほか) するので zone 112 KB 不足。blockmap など大物を .bss に固定
  するか zone をさらに拡張する必要 (`docs/solved.md` K22 残課題)
- **フェーズ 8 残り**: 手書き asm は `platform_*.s` の boot/CSR 部分、
  `trap_common.s`, `crt0_*_data.s`, `task_crt0.s` のみ
- **K11 (mr UART upload hang) を本格解決**: 実用上は `mr -a` の ACK
  gate で回避できているが、PL011 RX FIFO overflow during SD writes
  という本質は残っている。PL011 RX IRQ + nested trap (`trap_common.s`
  改修) が本筋 (`docs/problem.md` K11、`docs/solved.md` K21)
- **echo / spawn baseline ではなく pipeline 内の処理時間**: msh-driven
  `echo BENCH_DONE` は ~10 ms と無視可。残るのは個別 task の本体実行
  + SD I/O (`docs/scaling.md` Q1, Q6)。self_replicate ~50 min の支配項
  は asm_pass3 link (~10 min) + bin2uf2 (~9 min) + dx.img upload
  (~6 min) で、どれも SPI 6 MHz + fatfs FAT cache の SD 書き込み時間
- **bcrun.tc::vm_run の vartab=128 制限**: 現在の tcheck では bcrun.tc
  自身が vartab overflow で compile 不可。pipeline の現実的 worst case
  は bc2asm.tc (nc=1656) に格下げ済 (`docs/scaling.md` Q5)

問題詳細は `docs/problem.md`、self-replicate 全体像は `docs/roadmap.md`
2026-05-06 milestone + `docs/solved.md` K13 / K14、phase 7 実装記録は
`docs/task/phase7_compiler_on_os.md`、pipeline メモリ削減計画は
`docs/task/pipeline_100kb.md`、.lab 中間フォーマットは
`docs/lab_format.md`、スケーリング分析は `docs/scaling.md`。

---

# プロジェクト チートシート

## ディレクトリ構成

3 サブプロジェクト + 共有インフラ。詳細ファイル一覧は `docs/sources.md`、
分割設計は `docs/task/subproject_split.md` を参照。

```
compiler/   サブプロジェクト 1: TinyC コンパイラ
  bootstrap/   Gen1: C 製コンパイラ (x86 native) — parse, codegen, bc2asm 等
  src/         Gen2/3: TC 製コンパイラ — parse.tc, sigscan.tc, tcheck.tc,
               codegen.tc, bc2asm.tc, asm_pass{1,2,3}.tc, ast_node.tc,
               string_buffer.tc, source_reader.tc, strlib.tc, runtime.tc,
               bcrun.tc, asm_common.tc + lib/dead_strip
  runtime/
    linux/     compile-gen2/3.sh が使う crt0 (Linux ELF + qemu-riscv32)
    mtos/      task_crt0.s, task_data.s (MTOS bin 用、userland 共用)
  scripts/     compile-gen{1,2,3}.sh + collect_imports.sh + tc_deps_to_d.sh
  tests/       compiler 単体テスト (test_unit, test_pipeline, test_consistency,
               test_golden_examples, test_gen3, test_import, test_asm) +
               golden/ + 入力 .tc (hello, hello2, fib, fizzbuzz, calc, ...) +
               import/ + virt_crt0.s + update_golden.sh + bench_pipeline.sh
  Makefile     `make -C compiler test` で 140 tests scoped 実行

userland/   サブプロジェクト 2: MTOS ユーザータスク
  lib/libtc/   共通ユーザライブラリ (puts/eputs/print/syscall stub forward decl)
  bin/<task>/  TC タスク (45 個) + task.mk (GUEST_TASKS / EXTRA_GUEST_TASKS 宣言)
    sh, msh, ls, cat, echo, wc, head, cp, du, find, grep, rm, mkdir, rmdir,
    md5sum, ps, free, uptime, date, df, reboot, vi, neofetch, console, fbtest, count, seq,
    mx, mr, muxon, muxoff, sdprobe, kbdump, bin2uf2, launcher, hello, hello2,
    catfile, tmpdemo
    parse/, sigscan/, tcheck/, codegen/, bc2asm/, asm_pass{1,2,3}/
      → compiler/src/<name>.tc への symlink (compiler-on-MTOS)。
        EXTRA_GUEST_TASKS なので default ビルドには含まれない
  gcc-bin/<task>/ picolibc-linked GCC タスク (TC ではなく C で書いたもの)
    gcc_hello/   smoke test: "hello from gcc"
    gcc_doom/    doomgeneric ベース DOOM port (K22)。qemu virt 用 = gcc_doom、
                 pico2 実機用 = gcc_doom_pico2 (~374 KB、GUEST_TASKS)。
                 /sd/doom1.wad を読み TITLEPIC を ILI9488 LCD に描画
  scripts/     bin2s{,_incbin}.sh + genjpfont.py (jpfont.dat 生成)
  Makefile     `make -C userland test` で全タスク build smoke

kernel/     サブプロジェクト 3: OS カーネル (virt + pico2)
  src/         kernel core (両 platform 共通)
    kernel.tc, kernel_pico2.tc, kernel_common.tc — main + scheduler
    vfs.tc, tmpfs.tc, procfs.tc, mtfs.tc, fatfs.tc, devfs.tc, loader.tc,
    rtc.tc, trap_common.s
  platform/
    virt/       platform_virt.{s,tc}, crt0_data.s, block_virtio.tc,
                block_fat_virtio.tc, block_fat_stub.tc, dev_backend_virt.tc
    pico2/      platform_pico2.{s,tc}, crt0_pico2_data.s, block_flash.tc,
                block_sd.tc, display_ili9488.tc, keyboard_matrix.tc,
                rtc_ds3231.tc
  scripts/     build.sh + run_pico2{,_interactive}.sh + stage-fs.sh
  tools-src/   TC で書かれた kernel build 用 host ツール
    mkfs.tc    mtfs ディスクイメージ生成 (qemu-riscv32 で実行)
    bin2uf2.tc raw bin → UF2 コンバータ
  tests/       kernel 単体テスト
    test_os.sh, test_pico2*.sh, fb_render.py
    fixtures/  kern_demo.conf, kern_console{,_land}.conf, msh_smoke.sh,
               msh_abort.sh
  Makefile     `make -C kernel test` で 8 tests scoped 実行

integration/  3 サブプロジェクトをまたぐテスト (`make full-test` で実行)
  test_phase7.sh, pico2_self_replicate.sh, pico2_verify.sh,
  pico2_test_compile_parse.sh, phase3_verify.py, qemu_mr_scale.py,
  pico2_{drive,hw_driver,k11_reproduce,pipeline_drive,tty,upload}.py,
  uart_demux.py
  inputs/      phase7_hello{,_world,_min}.tc
  fixtures/    pico2_*.sh (実機 fixture: self_step1-4, dumper test, 各
               compile_* fixture 等) + calib.sh

docs/       仕様・設計ドキュメント (詳細は ls docs/)
  task/subproject_split.md  サブプロジェクト分割設計 (このリファクタの根拠)

build/      生成物 (gitignored)
  gen1/      Gen1 バイナリ (x86)
  gen2/      Gen2 バイナリ (RV32 ELF + qemu-riscv32 経由)
  gen3/      Gen3 (Gen2 == Gen3 byte-exact 検証用)
  kernel/    kernel.bin, disk*.img, tasks/*.bin
  intermediate/ asm pipeline 中間ファイル (.idx, .lab 等)
```

## ビルド＆実行

### サブプロジェクト別 (主目的: テストスコープを編集箇所に限定)

| 編集対象 | コマンド | 内容 |
|---|---|---|
| `compiler/src/*.tc` | `make -C compiler test` | compiler 140 tests (~60s) |
| `userland/bin/<task>/*.tc` | `make -C userland test` | 45 タスク build smoke (~0.07s warm) |
| `kernel/src/*.tc`, `kernel/platform/*` | `make -C kernel test` | test_os 8 tests (~10s) |
| integration | `make full-test` | 上記 + test_phase7 等 |
| 全部統合 | `make test` (root) | 148 tests (~50s warm) |

### サブプロジェクト Makefile (ユーザー向け API)

ユーザー向けターゲットは各サブ Makefile が所有 (decision 6 で旧 root alias は撤去済)。

```bash
# 全体
make                              # Gen1 (build/gen1/) のみ build
make test                         # 148 tests 集約レポート (test_all.sh 経由)
make full-test                    # + integration + FULL_TEST=1 (kmalloc/kernel1)
make self-replicate-fixtures-check  # manifest と device fixture の sync 検証 (K20)
make isolation-check              # 各サブの test が範囲外 file を開いてないか strace 検査
make clean                        # Gen1 + build/ 全消去

# compiler サブプロジェクト
make -C compiler gen1             # Gen1 (C) — build/gen1/
make -C compiler gen2             # Gen2 (TC, RV32 ELF) — build/gen2/
make -C compiler gen3             # Gen3 (Gen2 == Gen3 検証) — build/gen3/
make -C compiler test             # 140 tests
make -C compiler test-warm        # 高速版 (golden/gen3/consistency 抜き)
make -C compiler test-asm-bins    # build/test/asm/*.bin プリビルド
make -C compiler update-golden    # compiler/tests/golden/ 再生成

# kernel サブプロジェクト
make -C kernel virt               # kernel/build/virt_kernel.bin
make -C kernel pico2              # kernel/build/pico2_kernel.uf2
make -C kernel pico2-extra        # + EXTRA_GUEST_TASKS 込み
make -C kernel pico2-demo         # + disk-demo.img (kern_demo.conf 駆動 init)
make -C kernel pico2-console      # + LCD console
make -C kernel pico2-console-land # + LCD console (landscape)
make -C kernel test               # test_os 8 tests
make -C kernel run                # virt kernel を対話起動 (qemu stdio serial)
make -C kernel run-extra          # 同上 + EXTRA_GUEST_TASKS
make -C kernel run-pico2          # pico2 kernel → flash → 対話 UART
make -C kernel run-pico2-extra    # 同上 + EXTRA_GUEST_TASKS
make -C kernel run-pico2-console{,-land}  # console 起動
make -C kernel flash              # 既存 UF2 を再 flash (build 無し)

# userland サブプロジェクト
make -C userland                  # 全 45 タスク build
make -C userland test             # smoke (build OK 確認)
make -C userland test-quick       # GUEST_TASKS のみ (compiler symlink 除外)

# DROP_TASKS="vi neofetch" 等で除外可。pico2 4 MiB flash に収める用
#
# ディスクイメージ 4 種 (kernel build が自動生成):
#   kernel/build/disk.img           標準 (kern.conf 省略 → seed = sh only)
#   kernel/build/disk-extra.img     + EXTRA_GUEST_TASKS (parse/sigscan/...)
#   kernel/build/disk-demo.img      + kernel/tests/fixtures/kern_demo.conf
#                                   (test_os.sh が使用)
#   kernel/build/disk-console.img   + console 起動
#   kernel/build/disk-console-land.img  + console (landscape)
```

`make -C kernel run` は `qemu-system-riscv32 -machine virt` に標準入出力を
繋いで sh と対話できる。Ctrl-a x で抜ける。Ctrl-a c で qemu モニタ。

`make -C kernel run-pico2` は Debug Probe 経由で pico2 をフラッシュし、
`integration/pico2_tty.py` による双方向 UART コンソールを開く。
Ctrl-a x で終了 (qemu と同じ escape)。
`OPENOCD` / `UART_PORT` 環境変数で上書き可。

`make test` は時間短縮のため一部テストをスキップする (FULL_TEST=1 で有効化)。
詳細は (削除済 — root Makefile が直接 sub-Makefile に委譲) 参照。

## Pico 2 (RP2350 RISC-V) ビルド

カーネルを Pico 2 向けにビルドするには `kernel/scripts/build.sh --target pico2`
を使う。「カーネル / 統一ビルド」節 (後述) を参照。
`kernel/tools-src/bin2uf2.tc` (フェーズ 8 で TC port、2026-05-06) が raw
bin → UF2 (family_id=0xe48bff5a) 変換を担当し、`build/gen2/bin2uf2`
(RV32 ELF) を `qemu-riscv32` 経由でカーネルビルドが呼ぶ。

bring-up 当初は `pico2/hello.tc` というカーネル抜きの standalone hello
world と専用の `compile-pico2.sh` / `pico2/crt0_pico2.s` を持っていたが、
カーネルが Pico 2 で動くようになって以降は使われなくなったので削除済み
(履歴は `git log -- pico2/`)。

## 世代の定義

- **Gen1**: `compiler/bootstrap/` の C コードを GCC で x86_64 にコンパイルしたもの
- **Gen2**: `compiler/src/` の TC コードを Gen1 でコンパイルし RV32 ELF にしたもの (`compile-gen1.sh`)
- **Gen3**: `compiler/src/` の TC コードを Gen2 でコンパイルし RV32 ELF にしたもの (`compile-gen2.sh`)

## コンパイルスクリプト

スクリプトは `compiler/scripts/` に集約済。

```bash
# Gen1 ツール (C 版) で .tc → RV32 ELF (Gen2 ツールの生成に使う)
./compiler/scripts/compile-gen1.sh -o output file.tc

# Gen2 ツール (qemu 経由) で .tc → RV32 ELF (Gen3 ツールの生成に使う)
GEN2_DIR=/path/to/gen2 ./compiler/scripts/compile-gen2.sh -o output file.tc

# Gen3 ツール (qemu 経由) で .tc → RV32 ELF (Gen2==Gen3 の確認に使う)
GEN3_DIR=/path/to/gen3 ./compiler/scripts/compile-gen3.sh -o output file.tc
```

compile-gen1.sh パイプライン:
1. import 先の .tc を再帰的に収集
2. 各 .tc を個別にコンパイル → .s
3. 全 .s を GCC でリンク (compiler/bootstrap/crt0.s + runtime_syscall.c)

compile-gen2/gen3.sh パイプライン:
1. import 先の .tc を再帰的に収集
2. Gen1 parse + extract-sigs で import 先の .th（tc header、exports のみ）を生成
3. 各 .tc について parse → sigscan で extended .th を作り、
   `(imports)(self)(program)` でラップして tcheck へ渡す
4. tcheck → codegen → bc2asm で .s を emit
5. ASM_PROLOGUE (`; raw` 等) / 各 CRT0 ファイル / runtime.s / 各 .s /
   各 CRT0_DATA ファイルを **個別に** asm_pass1 にかけ (prelude を
   cat で 1 本に結合する処理は廃止)、asm_pass2 が全 .idx を `--add`
   して .lab、asm_pass3 が ELF 出力（GCC 不要）

## 中間ファイル拡張子

| ステージ | 出力 | 拡張子 |
|---|---|---|
| parse | AST（S式） | `.ast` |
| sigscan / extract-sigs | 拡張/export シグネチャ | `.th` (tc header) |
| tcheck | 型付きAST | `.tast` |
| codegen | バイトコード | `.bc` |
| bc2asm | アセンブリ | `.s` |
| asm_pass1 | ラベルテーブル | `.lab` |

詳細は `docs/ast_format.md`、`docs/bc_format.md`、`docs/lab_format.md` を参照。

## コンパイルパイプライン

### Gen1（C版、codegen が内部で parse+typecheck+codegen を一体実行）
```
source.tc → ./codegen source.tc → .bc → ./bc2asm → .s
```
codegen 内部の typecheck が import 先ファイルを読んでシグネチャを収集する。

### Gen2/Gen3（各ツール分離、stdin ストリーミング）
```
source.tc → parse → .ast → sigscan → .th
                ↘                ↘
                  (imports) + (self .th) + (program .ast) → tcheck → .tast
                                                              ↓
                                         codegen → .bc → bc2asm → .s
```
imports (他モジュール) の .th は Gen1 `extract-sigs` が生成し、self (自モジュール)
の .th は `sigscan` が拡張 .th として生成する。

```bash
./parse source.tc > source.ast
./sigscan < source.ast > source.th
{ cat imports.th; printf '(self\n'; cat source.th; printf ')\n'; cat source.ast; } \
    | ./tcheck | ./codegen | ./bc2asm > source.s
```

## .tcファイルの実行方法

```bash
./compiler/scripts/tc_run.sh interp    foo.tc          # ASTインタープリタで直接実行（速い）
./compiler/scripts/tc_run.sh bcrun     foo.tc          # Cコード生成→バイトコード実行
./compiler/scripts/tc_run.sh rv32      foo.tc          # Cコード生成→RISC-V→qemu実行
./compiler/scripts/tc_run.sh pipeline  foo.tc          # 自己ホスト版(parse.tc+sigscan.tc+tcheck.tc+codegen.tc on bcrun)
./compiler/scripts/tc_run.sh bc2asm_tc foo.tc          # 自己ホスト版bc2asm→RISC-V→qemu実行
# stdinを渡す場合
./compiler/scripts/tc_run.sh bcrun     calc.tc "1 + 2"
./compiler/scripts/tc_run.sh bcrun     calc.tc @input.txt
```

## 複数ファイルのコンパイル

```bash
./compiler/scripts/tc_build.sh -o prog main.tc lib.tc  # 複数 .tc ファイルをコンパイル＋リンク
```

`import "lib.tc";` で他ファイルの `export fn` を呼べる。struct は**型名として**
使えるが、自動生成関数（コンストラクタ、getter/setter、delete）は
**デフォルトでは** import 先から呼べない (private field の代替機構)。
必要なら `export fn` のラッパーを定義するか、ライブラリ側で合成 fn と
同じシグネチャの `export fn` 前方宣言を書いて opt-in で export 化する
(`compiler/src/ast_node.tc` 参照)。詳細は `docs/design_decisions.md` #1 と
`docs/task/multi_file.md`。

## テスト構造

Phase 3 で 3 サブプロジェクトに物理分離済。各 Makefile が test target を
持ち、編集箇所に応じて scoped 実行する。詳細は `docs/task/subproject_split.md`。

### compiler test (`compiler/tests/`, `make -C compiler test`)
- `test_unit.sh` — Gen1 単体 (parse/typecheck/codegen/interp/bcrun/rv32)
- `test_pipeline.sh` — Gen2 パイプライン (qemu rv32 native)
- `test_consistency.sh` — tc_run_all 全 5 メソッド一致
- `test_golden_examples.sh` — サンプル .tc の golden 比較
- `test_gen3.sh` — Gen1 vs golden、Gen2 AST vs Gen1 AST、Gen2==Gen3 BC
- `test_import.sh` — 複数ファイル import/export
- `test_asm.sh` — hello2.tc / test_timer.tc を `; raw` で compile-gen2.sh
  にかけ、qemu-system-riscv32 -M virt で実行 (CSR / タイマ割り込み検証含む)
- `update_golden.sh` / `bench_pipeline.sh` / `qemu_bin2uf2_test.py` — ツール
- `golden/`, `import/`, `*.tc` (hello, fib, fizzbuzz, calc, struct_*, ...)
- `virt_crt0.s` — qemu virt 用 crt0 (test_asm 専用)

### kernel test (`kernel/tests/`, `make -C kernel test`)
- `test_os.sh` — OS コンポーネントテスト。`kernel/build/disk-demo.img`
  (= `kernel/tests/fixtures/kern_demo.conf` で init=/bin/hello + hello2
  + sh を seed) でブートし、kern.conf 駆動 init (A/B preempt 可視化) +
  tmpfs 書き戻し (tmpdemo) + catfile argv + `>` リダイレクト +
  spawn/wait leak canary (`KERN: live=...`) を同時に検証。`FULL_TEST=1`
  で kmalloc と kernel1 協調タスク (compiler/tests/test_kmalloc.tc /
  test_kernel1.tc を入力に使う) も追加
- `test_pico2*.sh` — Pico 2 実機テスト (`make test` 非同梱)。Debug Probe
  + openocd-rpi が接続された状態で `GEN2_DIR=/tmp/gen2 kernel/tests/test_pico2.sh`
  と起動すると、pico2 カーネルをビルドして SWD フラッシュ、/dev/ttyACM0
  の UART から `BLOCK: flash backend ready / MTFS: mounted / CAT:hello,
  mtfs / all tasks done` を grep 検証
- `fb_render.py` — /dev/fb framed-blit dump を BMP に変換 (test_os が使用)
- `fixtures/` — kern_*.conf + msh_*.sh

### userland test (`userland/Makefile`, `make -C userland test`)
全 45 タスクの build smoke のみ (タスクごとの単体テストは未整備)。

### integration test (`integration/`, `make full-test` または手動)
- `test_phase7.sh` — phase 7 自己ホスト実行テスト。`make full-test` から
  起動される。`EXTRA_GUEST_TASKS` 込みでカーネルをビルドし、2 ステージを
  qemu virt で検証する: stage 1 は `parse → sigscan → cat wrap → tcheck
  → codegen → bc2asm` パイプラインで `.s` を生成、stage 2 は prelude を
  cat して asm_pass1/2/3 に通して `/tmp/hw` を作り、sh の絶対パス実行で
  "Hello, World!" が UART に出ることを確認する
- `inputs/phase7_hello.tc` / `phase7_min.tc` / `phase7_hello_world.tc` —
  phase 7 入力。それぞれ kernel/scripts/build.sh が `/phase7.tc` /
  `/phase7_min.tc` / `/hw.tc` として mtfs に staging する
- `pico2_self_replicate.sh` — Pico 2 self-replicate orchestrator (実機必要)。
  9 ステップで kernel + 全コンパイラを実機再生成し host gen2 と md5 一致
  検証 (~30 min REFRESH 込み)。`PRELUDE_NAME=p` / `INPUT_NAMES="kc pp bf
  bs ff mf tf pf vf ld kp pt"` を `compile-gen2.sh` に渡して host/device
  中間ファイル名を揃える
- `pico2_verify.sh` / `pico2_test_compile_parse.sh` — pico2 実機 byte-exact
  検証
- `phase3_verify.py` — virt 上で 9 段全部走らせて byte-exact 検証
- `qemu_mr_scale.py` — K11 (mr UART upload hang) qemu 再現 (`-serial stdio`
  + `-monitor null`、`-serial mon:stdio` だと qemu モニタが Ctrl-A 吸収)
- `pico2_*.py` — pico2 UART driver / utility
- `fixtures/pico2_*.sh` — pico2 実機 fixture (self_step{1-4}, compile_* 等)

### 共有 (`tests/`)
- `test_all.sh` — 全 suite を順に呼ぶ集約スクリプト (`make test` のバック)
- `test_common.sh` — 共通ヘルパ (paths, counters, build_gen2_tool 等)

### Gen2 ツールのビルド
- `build_gen2_tool` は `compile-gen1.sh` を使用 (GCC リンカ + runtime_syscall.c)
- `ensure_gen2_tools` は qemu-riscv32 + riscv-gcc が必要。parse / sigscan /
  tcheck / codegen / bc2asm / bcrun / asm_pass1 / asm_pass2 / asm_pass3 を
  Gen2 として一式ビルドする
- `compiler/tests/test_asm.sh` は追加で qemu-system-riscv32 が必要 (無ければ SKIP)

### テスト内容
- Gen1 出力 vs golden ファイル（AST, BC, ASM）
- Gen2 AST vs Gen1 AST（コメント除去・空白正規化後の構造比較）
- Gen2 BC/ASM vs golden（import なしファイルのみ）
- Gen2 == Gen3 BC（自己ホスト確認、import なしファイルのみ）
- 実行結果テスト（Gen2 rv32 via qemu）

## bc2asm の注意点
- 条件分岐は `bnez/beqz 0f; j target; 0:` パターンを使用
  （B-type ±4KB 制限を回避、J-type ±1MB で十分、数字ラベルでファイル間衝突なし）
- 関数内ジャンプラベルは `.L_FNAME_pcN` 形式（関数マングル名でグローバル一意）
- セクション出力順: .text → .data → .rodata（asm_pass1/pass2 がフラット配置するため）
- eval stack の最大深さを計算し frame_size に含める

## asm_pass1 / asm_pass2 の注意点
- asm_pass1 + asm_pass2 はこのツールチェーンの「アセンブラ兼リンカ」。
  入力 `.s` を per-section cursor で集計し、出力では text → rodata → data
  → bss の順に物理的に並べ替える。asm_pass1 が label table を `.lab` 中間
  ファイルに吐き、asm_pass2 が `.lab` + `.s` を読んでエンコードする
  (docs/lab_format.md 参照)。
- 共通ロジックは `compiler/src/asm_common.tc` にあり、pass1/pass2 の両方が import
  する。
- ラベルアドレスは常にコード先頭からのオフセット（PIC）。`la`/`jal`/分岐は
  PC 相対で unchanged、`.word symbol` はオフセット値を埋め込む。
- data/bss セクションのラベルへの `la` は常に gp 相対 (`auipc rd, 0` +
  `addi rd, gp, offset`) に展開される。12-bit signed 範囲外の場合は自動的に
  PC 相対 (`auipc + addi`) にフォールバック。text と data/bss が同じ LOAD
  segment に入る環境 (Linux/virt) ではフォールバックが通常動作する。
- `__global_pointer$` は pass 1 終了後に `data_base + 0x800` を自動定義する。
  Linux/virt 用 `crt0_tc.s` は `la gp, __global_pointer$` で runtime gp を
  初期化する (PC 相対 la なので gp 未初期化でも動作)。Pico 2 用 crt0 は
  同じラベルを参照するか、または SRAM の絶対値で `li gp, 0x20000800`
  のようにセットする。
- 各セクションのサイズは 16 バイトにアラインされる。これは `.align 4`
  (RISC-V GNU as で 2^4 = 16 バイトアラインメント) を pass 1 (intra 0 から
  始まる) と pass 2 (section_base から始まる) で整合させるため。
- ELF 出力: p_offset=0、ヘッダ(84B)+コードを 1 つの LOAD セグメントで出力。
  `g_code_end` までを filesz、`mem_size` を memsz として書き出すので、
  末尾の `.space`（`__arena` 等）は filesz に含まれず memsz だけ広がる。
- 数字ラベル（0:-9:）対応、パス1で定義収集、パス2で参照解決 (text セクション
  前提で section_base の fixup は行わない)
- g_code は .lab のセクションサイズ合計 (text + rodata + data) で
  asm_pass2 起動時に動的確保。旧 MAX_CODE=4 MB 固定は廃止済。
  数字ラベル最大1024個/digit
- CSR 命令: `csrrw`, `csrrs`, `csrrc`, `csrr` (疑似), `csrw` (疑似), `mret`
- `jalr rd, rs1, imm` (I-type 間接ジャンプ)
- `.byte val[,val...]` (1行4バイトまで)、`.rodata` (短縮形)
- `.incbin SIZE "path"` — リンク時にファイルから `SIZE` バイトを読み
  current section に埋め込む。section 先頭 (intra_off == 0) の場合は
  asm_pass1 が自動 defer して idx に `incbin <sec> <intra> <size>
  <path>` を記録、asm_pass3 が link 時に memcpy する (kernel build で
  `_mtfs_image_*` を full.s に直接連結せず `.incbin` で参照する経路と、
  self-replicate の /sd/wrap.s から /sd/dx.img を埋める経路が同
  フォーマット)
- 先頭ディレクティブ:
  - `; raw` — ELF ヘッダを出さず、code 部分だけを raw bin として出力
  - `; load_base 0xHHHHHHHH` — ELF 出力時の `e_entry`/`p_vaddr`/`p_paddr` を
    この値ベースに設定（デフォルト 0x10000）

## compile-gen2.sh の環境変数
デフォルトは Linux ELF 用の crt0 だが、以下を設定すると別ターゲット
（qemu virt, Pico 2 等）向けにビルドできる:
- `CRT0` — `.s` ファイルパスの **空白区切りリスト**。各ファイルが
  個別に asm_pass1 にかかる。デフォルト `compiler/runtime/linux/crt0_tc.s`
- `CRT0_DATA` — `.s` ファイルパスの空白区切りリスト (末尾 data
  セクション)。デフォルト `compiler/runtime/linux/crt0_tc_data.s`
- `ASM_PROLOGUE` — asm 入力先頭の 1 行（例 `; raw`）。`PRELUDE_NAME.s`
  に書き出され単独 input になる (raw_mode を input[0] から拾うため)
- `GEN2_DIR` — Gen2 ツール (parse/sigscan/tcheck/codegen/bc2asm/asm_pass1/asm_pass2)
  の置き場所

## カーネルビルド

統一ビルドスクリプト (virt と Pico 2 共通):

```bash
# Gen2 ツールを事前にビルドしてから:
GEN2_DIR=/path/to/gen2 ./kernel/scripts/build.sh --target virt  -o kernel.bin
GEN2_DIR=/path/to/gen2 ./kernel/scripts/build.sh --target pico2 -o kernel.uf2
```

ビルドフロー (両ターゲット共通):
1. Step 0: `compiler/src/runtime.tc` と `userland/lib/libtc/libtc.tc` を 1 度
   だけコンパイルし `CACHED_S_DIR` 経由で各タスクビルドで共有 (phase 7 で
   導入、-8.8 s)
2. ゲストタスク (`userland/bin/*/task.mk` が GUEST_TASKS に積む: hello,
   hello2, catfile, sh, msh, tmpdemo, echo, cat, ls, wc, head, cp, du, find,
   grep, rm, mkdir, rmdir, neofetch, vi, console, fbtest, launcher,
   count, seq, mx, mr, muxon, muxoff, sdprobe, kbdump, md5sum, ps,
   free, uptime, date, df, reboot, bin2uf2) を raw バイナリにコンパイル。各タスクには
   `task_arena_size()` / `task_stack_size()` の値を `.word` 2 本の
   header として prepend する (K3 案C)。`EXTRA_TASKS="parse sigscan
   tcheck codegen bc2asm asm_pass1 asm_pass2 asm_pass3 cat"` を渡すと
   phase 7 のコンパイラタスク群を追加できる。起動時 seed task は現在
   sh のみ (hello/hello2 を足したいときは kern.conf 経由)
3. `kernel/tools-src/mkfs.tc` (`build/gen2/mkfs` を qemu-riscv32) で
   `/bin/<task>` + `/hello.txt` + phase 7 の test 入力
   (`/phase7.tc` / `/hw.tc`) + OS 側 linker 用 `/prelude.s` (= `; raw` +
   `.word 32768; .word 8192` + task_crt0.s + cached runtime.s) +
   `/prelude_tail.s` (= task_data.s) を含む mtfs イメージを生成
4. virt は `--disk-out` でイメージを出力し、qemu の `-drive` から読む。
   pico2 は `bin2s.sh _mtfs_image` で .rodata に埋め込み、XIP 経由で読む
5. platform_*.s + trap_common.s + crt0_*_data.s + kernel*.tc (+pico2 は mtfs
   image) を各々個別に asm_pass1 にかけ asm_pass2/pass3 でリンク
   (CRT0 = "platform.s trap_common.s"、CRT0_DATA = "crt0_data.s
   [mtfs_image.s]" を空白区切りで compile-gen2.sh に渡す)
6. 起動時にカーネルの `loader.tc` (`load_task`) が `/bin/*` を VFS で開き、
   先頭 8 バイトの K3 header (`arena_size / stack_size`) を読んで
   `make_task(entry+8, arena, stack)` を呼ぶ。XIP 可能なら flash 上の
   アドレスを直接 entry にし、そうでなければ RAM にコピーする。pico2
   でも dynamic spawn/exec は動く (K7 part 1/2 完了、残件は part 3 の
   phase 7 コンパイラ完走 — `docs/problem.md` 参照)

qemu virt で実行:
```bash
qemu-system-riscv32 -smp 1 -nographic -serial mon:stdio --no-reboot -m 128 \
    -machine virt,aclint=on -bios none \
    -device "loader,file=kernel.bin,addr=0x80000000" \
    -device "loader,addr=0x80000000,cpu-num=0"
```

Pico 2 実機で実行 (Debug Probe + openocd-rpi):
```bash
./kernel/scripts/run_pico2.sh kernel/build/pico2_kernel.uf2
# → openocd で SWD 経由フラッシュ → /dev/ttyACM0 で UART キャプチャ
```

タスクは ecall で syscall を発行 (Linux 互換 ABI: a7=34 mkdir,
a7=40 rmdir, a7=56 openat, a7=57 close, a7=63 read, a7=64 write,
a7=87 unlink, a7=89 readdir, a7=93 exit, a7=101 nanosleep,
a7=219 spawn_fds, a7=220 clone/spawn, a7=221 execve, a7=222 pipe,
a7=250 mux_enable, a7=260 wait4)。mkdir / rmdir は path 1 引数のみ
(`/sd/` 専用、kernel/src/fatfs.tc)。
**path 引数は NUL 終端 C-string ではなく String layout (4 バイト count
+ bytes) を直接渡す**: `do_openat(dirfd, path: String, flags)` のように
`task_crt0.s` の stub は String / StringLiteral 2 種の mangled name を
同一本体に alias、kernel vfs_open は `peek32(addr)` で長さを読む。
read/write のバッファは従来どおり `(buf: U8Array, len)` ペア。
カーネルの ecall handler (trap_common.s) がアセンブリでディスパッチし、
read/write/openat/close は `kernel/src/vfs.tc` 経由で mtfs / UART に振り分け、
exec は `kernel/src/loader.tc` の `sys_exec_handler` が呼び出し元の
スケジューラスロットを新バイナリに置き換える。
タイマ割り込みで TC の trap_handler (kernel/src/kernel_common.tc) がラウンドロビン
スケジューリングを実行。詳細は `docs/task/kernel_design.md`、
`docs/task/kernel_platform_split.md`、`docs/task/phase6_userland.md`、
`docs/filesystem.md` を参照。

### Pico 2 デバッグ環境

`~/opt/openocd-rpi/bin/openocd` (Raspberry Pi fork、RP2350 RISC-V 対応) を
使って SWD 経由で実機デバッグできる。Debug Probe (CMSIS-DAP) が必要。

```bash
# 接続テスト
~/opt/openocd-rpi/bin/openocd -s ~/opt/openocd-rpi/share/openocd/scripts \
    -f interface/cmsis-dap.cfg -f target/rp2350-riscv.cfg \
    -c "init; halt; mdw 0xd0000000 4; exit"
```

UART は Debug Probe の CDC-ACM 経由で `/dev/ttyACM0` (115200 8N1)。

## 言語仕様

- 整数リテラル: 10進数、hex (`0xFF`)、binary (`0b1010`)、サフィックス (`u32`, `i8` 等)
- 本体なし関数宣言: `fn name(args) -> ret;` (セミコロンで終わる、シグネチャのみ)
  → アセンブリ関数や別モジュールの関数を呼ぶときに使う。リンカが解決
- 配列コンストラクタのサイズ型は `u32`。リテラルは `U8Array(256u32)`、
  変数は `U8Array(n as u32)`。`len/get/set` の idx と戻り値は `i32` のまま
- `struct Xxx` を宣言すると、`XxxArray` 型と `XxxArray(u32) / len / get /
  set / delete` が自動生成される（parser が synthetic fn として emit、
  U32Array builtin に委譲される）
- trailing comma を struct フィールド / 関数パラメータ / 関数呼び出し引数
  で許容
- `>>` は u32 では論理右シフト (`srl`)、i32 / i8 / i16 では算術右シフト
  (`sra`)。バイトコードでは `shr` (signed) と `shr_u` (unsigned) を区別
- `const NAME: T = <literal>;` — トップレベル定数 (2026-07-05)。
  リテラル初期化必須・再代入はコンパイルエラー・値は使用箇所に
  インライン展開 (int/bool → push_int、文字列 → push_str)。
  **グローバル var の文字列リテラル初期化はコンパイルエラー**
  (const を使う)。宣言は使用より前に書く
- `docs/language.md` — TinyC言語仕様
- `docs/bc_format.md` — バイトコード形式仕様
- `docs/ast_format.md` — AST ファイルフォーマット（.ast/.tast/.th）
- `docs/filesystem.md` — VFS / MyTinyFS 設計
- `docs/design_decisions.md` — 意図的に残している設計判断 (直す前に読む)
- `docs/problem.md` — 未解決の問題 / refactor TODO
- `docs/sources.md` — ソースファイル一覧と説明
- `docs/tinyc_cheatsheet.md` — TinyC構文チートシート
