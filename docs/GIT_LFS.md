# Git LFS and large-file guidance

Git LFS is **not configured or required** by this initial scaffold. The
`.gitattributes` file marks binary files so Git does not show misleading text
diffs; it does not store them with Git LFS.

## When to consider LFS

Blender projects, high-resolution source textures, and source audio can grow
quickly. Before tracking any of them with LFS:

1. Check the current storage and download/bandwidth quotas for the chosen Git
   host and account. Quotas and included amounts can change.
2. Confirm that collaborators can install and use Git LFS.
3. Keep only necessary working sources and exports; avoid committing caches,
   temporary renders, duplicate files, or generated archives.
4. Ask the project owner before changing `.gitattributes` or migrating existing
   files to LFS.

Git hosting commonly applies finite LFS storage and transfer quotas. Exceeding
an included quota can block transfers or require paid capacity depending on
the provider and plan. This project does not assume or authorize a paid plan;
verify current terms before relying on LFS. No paid service is necessary to use
this repository as currently configured.

For now, keep assets reasonably sized and review large files before committing.
Do not add LFS tracking patterns or run a history migration without approval.
