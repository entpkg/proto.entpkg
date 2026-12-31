# proto.entpkg

Symmetric Typed-Field World Reflection (`__world__/*`), Creation Protocol Request Contract (`to protocol`), Stage Router (`to stage`), and Pluggable Creation Protocol Console Panel (`panel.ent`) for Entelechy.

> **Host is the world. Kernel is the law. Graph is the structure. AI is the creator.**

## Architecture

`proto.entpkg` is a **pure capability package** — it carries **zero** duplicated fonts, blur passes, or standalone Shell chrome. Any Pluggable Studio Chassis (such as [`entelechy_studio`](https://github.com/Fynn-3D/entelechy_studio) full `scene.esn` or lightweight `proto.esn`) provides the shared 4-edge docking workspace, frosted glass, font atlas, and single-pass [`ui_ecs.entpkg`](https://github.com/entpkg/ui_ecs.entpkg) GPU tile compositor, then mounts `proto.entpkg` directly:

- `kernels/world.ent` — Canonical 9-table `__world__/*` reflection schemas (`StatusRow` with `cpu_ms`/`gpu_ms`/`wait_ms`/`present_ms`, `ParamRow`, `RawNodeRow`, `EdgeRow`, `PortRow`, `TimingRow` with `on_gpu`, `KernelRow`, `SwatchRow`, `ProtoLogRow`) and pure-`.ent` queries (`param_ui_range`, `node_live_ms`, `kernel_display_cat`, `kernel_out_is_image`, `same_type24`).
- `kernels/cmd.ent` — Typed `ProtoCmd` request row for `to protocol` (`domain = 1`, zero JSON template glue), canonical op table (`proto_op_name`), builders (`proto_cmd_*`, `proto_cmd_pause_step`, `proto_cmd_resume`, smart `play`/`step` raw expansion), and 1-word `.esn` snippet formatters.
- `kernels/stage.ent` — 7-slot `StageRoute` helper (`proto_route_slot`) for `to stage` input, viewport, and cursor routing.
- `kernels/complete.ent` — Pure-JIT 24-op Creation Protocol autocomplete engine (case-insensitive prefix matching, inline ghost suffix, smart `Tab` JSON template expansion auto-filling active node/kernel context).
- `kernels/panel.ent` — Theme-agnostic pluggable minimalist Human + AI Creation Protocol Bus (`ProtoPanelState`, `ProtoPanelTheme`, `proto_panel_init`, `proto_panel_step`, `proto_panel_cmd`, `proto_panel_emit_slot`): top `ALL | AI | UI | FS` bus bar + clickable `#seq` unpin, live co-creation stream, draggable horizontal optical split sash, unified `TX / RX` inspector with strict `"error":` detection, and bottom terminal REPL with live `Tab` / ghost autocomplete (`slots 0..159`).

## Quick Verification

Point `ENTELECHY_PACKAGES` at both Entelechy's built-in atom packages and your `entpkg` shelf:

**PowerShell (Windows):**
```powershell
$env:ENTELECHY_PACKAGES = "<path-to-entelechy>/packages;<path-to-entpkg-shelf>"
entelechy check tests/proto.esn
entelechy replay tests/proto.replay --backend gpu
entelechy replay tests/proto.replay --backend jit
```

**Bash / Zsh (macOS / Linux):**
```sh
export ENTELECHY_PACKAGES="<path-to-entelechy>/packages:<path-to-entpkg-shelf>"
entelechy check tests/proto.esn
entelechy replay tests/proto.replay --backend gpu
entelechy replay tests/proto.replay --backend jit
```

## License

Dual-licensed under MIT or Apache-2.0 (`LICENSE`).
