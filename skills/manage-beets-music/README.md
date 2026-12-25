# Manage Beets Music

## Overview

Find songs in a local folder, import only the requested tracks, verify or correct metadata, and optionally make Apple Lossless copies for Apple Music or iTunes. The workflow retains source files and keeps converted copies in the existing Beets album folder.

## Use Cases

- Import a few track numbers from an album without adding the whole release.
- Fix a genre, release title, or other tag while keeping the database and indexed file in sync.
- Make an iTunes-compatible `.m4a`, embed a local cover, or remove a specific song and its converted copy.

## Prerequisites

Use an existing Beets library and local files you can access. Set up the Beets `convert` plugin and FFmpeg for conversion and verification. Embedding cover art in an unindexed `.m4a` requires a Python environment with Mutagen.

## Usage

Ask your agent to use `manage-beets-music` and provide the source path, track numbers or titles, and any requested tag, conversion, or artwork changes. For example:

> Import tracks 2 and 5 from this local release folder. Fill in the genre only if missing. Make Apple Lossless copies in the Beets album folder, embed the supplied cover, and show me the paths.

See [SKILL.md](./SKILL.md) for the runbook.

## What Gets Configured

| Request | What changes |
| --- | --- |
| Import | Copies the selected tracks and adds Beets entries. |
| Fix tags | Updates the affected Beets entries and their indexed files. |
| Convert | Adds `.m4a` files beside the originals without indexing the copies. |
| Embed cover | Writes the local image into the requested file or indexed album. |
| Remove | Removes the matched entry; deletes library files only as requested. |

## Security Considerations

⚠️ Work only with authorized local files. The skill does not change your Beets configuration or app library. Verify exact IDs and paths before changing tags, replacing art, or deleting a file.

## Expected Results

- ✅ Only the requested tracks are imported or changed; source files remain untouched.
- ✅ New or changed files are verified and reported by exact path.

## Troubleshooting

If Beets or the source folder is unavailable, run the workflow on the host that has both or grant access to the specific resource. If conversion skips an existing copy, inspect it before deciding whether to replace it. If Music does not show the cover, check whether it imported the `.m4a` before the image was embedded.

## Technical Details

The workflow reads the configured Beets library directory, previews conversions, and uses the installed ALAC preset unless another verified preset is requested. It keeps original track numbering for partial releases. Album-mode tag edits affect all indexed tracks in that release; sidecars are handled separately.

## License

[MITNC-1.1](./LICENSE)
