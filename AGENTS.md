# Project contribution guide

## Project scope

Project Setra is an independent, early-stage effort to create an original Setra
S315 GT bus modification for Euro Truck Simulator 2. This repository currently
provides project organization and guidance only; do not describe the mod or any
feature as implemented unless working assets and tests support that claim.

The project founder is learning Blender. Keep instructions approachable,
explain unfamiliar steps, and prefer small, reviewable milestones.

## Asset and rights rules

- Create project models, textures, sounds, animations, and documentation
  specifically for this project.
- Do not add third-party game assets, vehicle scans, sounds, logos, or other
  material unless its use and redistribution are explicitly authorized.
- Record the source, creator, permissions, and any restrictions for reference
  material that is approved for repository use.
- Keep private reference photographs in `references/private/`; that directory
  is ignored by Git by default. Do not force-add private material.
- No project license has been selected. Do not add a license without approval.

## Organization and naming

Follow [docs/ASSET_NAMING.md](docs/ASSET_NAMING.md) when adding project files.
Keep editable source files separate from exports, and use the established
top-level directories rather than introducing a parallel asset tree.

## Git and large files

Read [docs/GIT_LFS.md](docs/GIT_LFS.md) before proposing large-file tracking.
Git LFS is not enabled by this scaffold. Do not add paid services, enable LFS
filters, or commit generated archives without project-owner approval.

## Changes and validation

- Keep changes focused and preserve existing work, including `README.md`.
- Do not claim unimplemented features are functional.
- There are no mod implementation tests yet. Validate changes against their
  stated purpose and document any manual checks needed.
- Do not push changes or select a license without explicit approval.
