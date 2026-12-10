# Asset naming and organization

Use clear, lowercase `snake_case` names with no spaces. Keep names descriptive
and consistent; avoid personal names, vague labels such as `final`, and
unexplained abbreviations.

## Suggested pattern

`setra_s315gt_<component>_<detail>_v001.<extension>`

Examples:

- `setra_s315gt_body_blockout_v001.blend`
- `setra_s315gt_dashboard_materials_v001.blend`
- `setra_s315gt_seat_fabric_basecolor_v001.png`
- `setra_s315gt_engine_idle_v001.wav`

Use a new version suffix for meaningful revisions to source assets. Do not
overwrite a useful source simply to label a file `final`; describe its stage
(`blockout`, `detail`, `test`) in the filename or project notes.

## Where files belong

- `models/blender/`: editable Blender source files.
- `models/exports/`: exported model files prepared for later integration.
- `textures/source/`: editable texture sources.
- `textures/exports/`: exported textures.
- `sounds/source/` and `sounds/exports/`: editable and exported original audio.
- `animations/`: animation source and related notes.
- `references/public/`: only material that is approved to share, with source
  and permission notes.
- `references/private/`: private, local-only reference material; Git ignores
  its contents by default.
- `ets2_mod/`: the evolving mod layout; keep source and exported content
  identifiable and document format decisions as they are confirmed.
- `tests/`: validation scripts or reproducible manual-test notes.
- `screenshots/`: project progress and test screenshots.

Keep editable sources separate from derived exports. Avoid duplicate copies of
large files unless a workflow requires them. Never use an asset unless its
creator, rights, and intended use are clear.
