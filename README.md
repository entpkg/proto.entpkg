# proto.entpkg

Symmetric Typed-Field World Reflection (`__world__/*`), Creation Protocol Request Contract (`to protocol`), Stage Router (`to stage`), and Pluggable Creation Protocol Console Panel (`panel.ent`) for Entelechy.

> **Host is the world. Kernel is the law. Graph is the structure. AI is the creator.**

## Architecture

`proto.entpkg` is a **pure capability package** — it carries **zero** duplicated fonts, blur passes, or standalone Shell chrome. Any Pluggable Studio Chassis (such as [`entelechy_studio`](https://github.com/Fynn-3D/entelechy_studio) full `scene.esn` or lightweight `proto.esn`) provides the shared 4-edge docking workspace, frosted glass, font atlas, and single-pass [`ui_ecs.entpkg`](https://github.com/entpkg/ui_ecs.entpkg) GPU tile compositor, then mounts `proto.entpkg` directly:

- `kernels/world.ent` — Canonical 9-table `__world__/*` reflection schemas (`StatusRow`, `ParamRow`, `RawNodeRow`, `EdgeRow`, `PortRow`, `TimingRow`, `KernelRow`, `SwatchRow`, `ProtoLogRow`) and pure-`.ent` queries (`param_ui_range`, `node_live_ms`, `kernel_display_cat`, `kernel_out_is_image`, `same_type24`).
- `kernels/cmd.ent` — Typed `ProtoCmd` request row for `to protocol` (`domain = 1`, zero JSON template glue), canonical op table (`proto_op_name`), builders (`proto_cmd_*`), and 1-word `.esn` snippet formatters.
- `kernels/stage.ent` — 7-slot `StageRoute` helper (`proto_route_slot`) for `to stage` input, viewport, and cursor routing.
- `kernels/panel.ent` — Theme-agnostic pluggable Creation Protocol Console (`ProtoPanelState`, `ProtoPanelTheme`, `proto_panel_init`, `proto_panel_step`, `proto_panel_cmd`, `proto_panel_emit_slot`) emitting pure-JIT `Rows<UiPrim>` (`slots 0..159`) directly into a host Studio's `ui_ecs` tile pipeline.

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
