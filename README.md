# proto.entpkg

Symmetric Typed-Field World Reflection (`__world__/*`), Typed Creation Protocol Request Contract (`to protocol`), Stage Router (`to stage`), and 24-op Autocomplete Engine for Entelechy.

> **Host is the world. Kernel is the law. Graph is the structure. AI is the creator.**

## Architecture

`proto.entpkg` is a **pure zero-UI capability package** (depends only on built-in `text.entpkg`). Any self-hosted Shell, HUD, profiler, or Studio Chassis (such as [`entelechy_studio`](https://github.com/Fynn-3D/entelechy_studio)) imports `proto.entpkg` for world reflection and typed Creation Protocol commands while keeping all concrete UI panels, themes, and renderers in its own application layer:

- `kernels/world.ent` — Canonical 9-table `__world__/*` reflection schemas (`StatusRow` with `time`, `cpu_ms`, `gpu_ms`, `wait_ms`, `present_ms`; `ParamRow` with `@handle` reflection `handle`/`handle_anchor`; `RawNodeRow`; `EdgeRow`; `PortRow`; `TimingRow` with `on_gpu`; `KernelRow`; `SwatchRow`; `ProtoLogRow`) and pure-`.ent` queries (`param_ui_range`, `node_live_ms`, `kernel_display_cat`, `kernel_out_is_image`, `same_type24`).
- `kernels/cmd.ent` — Typed `ProtoCmd` request row for `to protocol` (zero JSON templates for `param`, `pause`/`seek`/`step`, `write` port overrides, `snapshot`/`restore` slots, `compose`, `preview`, `thumbs`, `prove`, `trace`), canonical op table (`proto_op_name`), builders (`proto_cmd_*`), and 1-word `.esn` snippet formatters (`vec2`/`vec3`/`vec4`, wire, node, param).
- `kernels/stage.ent` — 7-slot `StageRoute` helper (`proto_route_slot`) for `to stage` input, viewport, and cursor routing.
- `kernels/complete.ent` — Pure-JIT 24-op Creation Protocol autocomplete engine (case-insensitive prefix matching, inline ghost suffix, smart `Tab` JSON template expansion auto-filling active node/kernel context).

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
