---
name: manage-beets-music
description: Manage user-provided local music in Beets by importing selected tracks, fixing tags, converting to Apple Lossless for Music or iTunes, embedding cover art, or removing tracks.
---

# Manage Beets Music

## Purpose

Keep Beets as the source of truth. Copy only the requested tracks, verify tags in the database and on disk, and put optional Apple Lossless copies beside the indexed originals. Return exact paths.

## Prerequisites

- An existing Beets installation (`beet`), access to its configured library, and read access to the user's authorized source directory.
- `ffprobe` to inspect tags and streams. Conversion needs the Beets `convert` plugin and a working encoder (typically `ffmpeg`). The cover-art example needs `ffmpeg` and a Python interpreter with Mutagen installed in an existing environment.
- If access is blocked, report the specific path or command that failed. Ask for the needed access or a user-supplied path. Do not disable sandboxing or change Beets configuration yourself.

## When to Use This Skill

Use it to add a local song or selected release tracks, clean up tags, prepare a copy for Music/iTunes in the normal Beets folder, embed existing cover art, or remove a specific library item. Perform only the steps requested.

## Customization Variables

Set `source_dir` to the authorized local folder, `library_root` to the configured Beets music directory (not the database path), and `item_id` and `album_id` to verified Beets IDs. Set `format` to `alac` or a verified requested preset. For artwork, set `m4a_path` and `cover_path` to the exact target and image paths, and `mutagen_python` to the interpreter with Mutagen. Quote all paths, including paths containing spaces, apostrophes, or brackets. Commands assume a Bash-compatible shell.

## Steps

### 1. Find the files and check for duplicates

Check availability, print only the relevant Beets config keys, and list files in the requested folder. For a misspelling or track-number request, use filenames to find candidates and embedded tags to verify identity. If two versions match and the request does not distinguish them, ask which to use.

```bash
command -v beet && beet version
beet config | grep -E '^(directory|library):'
find "$source_dir" -type f -print
```

Inspect each candidate (`source_file` is its exact path) and query Beets by the actual artist and title. Replace the sample queries with those values. Compare album, track number, and path before deciding whether an entry is a duplicate; a track can legitimately appear on more than one release.

```bash
ffprobe -v error -show_entries format_tags -of json "$source_file"
beet ls -f '$id | $album_id | $artist | $album | $track | $title | $path' \
  'artist:Example Artist' 'title:Example Song'
```

### 2. Import only the selected tracks

Keep release tracks together, even if the user requests only one. Use singleton mode (`-s`) only for a track that should have no album association. If the source folder includes extras, put independent copies of only the verified files in a temporary directory, one release per directory. Never pass the full source directory in that case. In the example, `selected_files` is a Bash array of exact source paths with distinct basenames. Verify the staging list before importing.

```bash
stage=$(mktemp -d) && cp -n "${selected_files[@]}" "$stage/" && \
  beet import -A -P -I --pretend "$stage"
```

Review `beet import --help` and active importer/plugin settings first. Stop if the available flags or active settings would move/link files, auto-convert them, or otherwise defeat a copy-only import. Import as-is with verified tags (`-A`), copy into the configured library (`-c -M`), defer tag writes (`-W`), and disable resume and incremental skipping (`-P -I`). Use the same mode for preview and import; if using `-s`, add it to both. Review any duplicate prompt rather than replacing an entry blindly.

```bash
beet import -A -c -M -W -P -I "$stage"
beet ls -f '$id | $album_id | $track/$tracktotal | $title | $album | $path' \
  'artist:Example Artist' 'album:Example Release'
```

Use the reviewed source folder instead of `stage` if every file in it is intended. For a singleton, verify by artist/title instead of album. Check the exact paths, count, and original track numbers. Remove only the staging copies and the now-empty staging directory after confirming Beets indexes real copies in its library, not paths or symlinks into staging. If the track is already filed as a singleton but belongs to an album, verify the new album entry and file before removing the old entry as in step 6.

### 3. Correct and verify metadata

Compare database fields and file tags. Fix only incorrect fields or fields the user asks to change. Treat blank and placeholder values like `...` as missing; keep a valid existing genre if asked only to fill gaps. Prefer the user's genre choice. For release facts, match the exact edition against the source tags and trusted release metadata (such as MusicBrainz or the label); do not swap a reissue date for the recording's original year or renumber a partial album. If a genre is inferred, say so.

```bash
beet ls -f '$id | $album_id | $artist | $albumartist | $album | $title | $track/$tracktotal | $disc/$disctotal | $year-$month-$day | $original_year | $genres | $label | $path' "id:$item_id"
beet fields
beet ls -p "id:$item_id"
```

Confirm the query and path before writing. Use `genres` on versions that expose it; otherwise check the local field name. Use item mode for one song and album mode only when the change should apply to the release and all its indexed tracks. These examples are alternatives. `-w` writes tags to disk; `-M` keeps paths fixed. For an intentional rename, preview the path with `beet move --pretend` after updating tags, then move only the verified items and reconcile any unindexed sidecars separately.

```bash
beet modify -M -w "id:$item_id" 'genres=Pop'
```

```bash
beet ls -f '$id | $title | $path' "album_id:$album_id"
beet modify -a -M -w "id:$album_id" 'genres=Pop'
```

Re-run `beet ls` and `ffprobe -show_entries format_tags` on each changed indexed file. Tag changes to indexed files do not update previously converted, unindexed copies. If those copies also need updating, handle them explicitly and preserve their artwork.

### 4. Convert to Music/iTunes format in place, alongside the original

Use Beets conversion, not an export directory. Use Apple Lossless (`alac`, `.m4a`) when the installed preset preserves the source sample rate and bit depth. `alac-down` is a custom preset: inspect its command and use it only if requested or needed for a known compatibility limit. Check `beet convert --help` and the effective `convert` settings: format/extension, path overrides, and whether `keep_new` or refresh behavior is enabled. Leave keep-new, refresh, link, and hardlink behavior off. Do not transcode an existing compatible copy unnecessarily.

```bash
beet ls -f '$id | $title | $samplerate | $bitdepth | $path' "id:$item_id"
beet convert --pretend --format "$format" --dest "$library_root" "id:$item_id"
```

Check that every output is a new `.m4a` beside its indexed original, with no collision or export folder. If a target exists or the preview differs, stop and resolve the conflict; do not overwrite or invent a new folder. Use `album_id:$album_id` instead of `id:$item_id` only if every matching track should be converted. Use the same query and options for preview and execution.

```bash
beet convert --format "$format" --dest "$library_root" "id:$item_id"
ffprobe -v error -select_streams a:0 \
  -show_entries stream=codec_name,sample_rate,bits_per_raw_sample:format_tags \
  -of json "$m4a_path"
beet ls -p "id:$item_id"
```

Verify `codec_name` is `alac`, the sample rate and bit depth match the expected preset, and the original is still indexed and present. Report the `.m4a` path; do not import it into Beets or the Music app unless asked.

### 5. Embed cover art in the requested file

Use the local JPEG or PNG from the matching release, or an image the user supplied. Check for existing attached art first; keep it if it already matches, and do not replace different art unless requested. For an indexed album, `beet embedart -f "$cover_path" "id:$album_id"` targets all its indexed tracks, so use it only if that scope is intended. For an unindexed `.m4a`, edit that exact file with Mutagen, not the indexed FLAC. Check the image and target with `file` and `ffprobe`. Keep a recoverable copy until verification completes, especially if the target already has art or unique tags.

This example compares encoded audio packet hashes without re-encoding and checks that all pre-existing non-art MP4 tags survive the edit. The variable `m4a_path` must refer to the verified converted file, not to the source file in Downloads.

```bash
audio_hash() {
  ffmpeg -v error -i "$1" -map 0:a:0 -c:a copy -f hash -hash sha256 -
}

before=$(audio_hash "$m4a_path") && \
  "$mutagen_python" - "$m4a_path" "$cover_path" <<'PY' && \
  after=$(audio_hash "$m4a_path") && test "$before" = "$after"
from pathlib import Path
import sys
from mutagen.mp4 import MP4, MP4Cover

path, image_path = map(Path, sys.argv[1:])
image = image_path.read_bytes()
if image.startswith(b"\xff\xd8\xff"):
    kind = MP4Cover.FORMAT_JPEG
elif image.startswith(b"\x89PNG\r\n\x1a\n"):
    kind = MP4Cover.FORMAT_PNG
else:
    raise SystemExit("Expected a JPEG or PNG cover")

audio = MP4(path)
if audio.tags is None:
    audio.add_tags()
other_tags = {key: value for key, value in audio.tags.items() if key != "covr"}
audio.tags["covr"] = [MP4Cover(image, imageformat=kind)]
audio.save()
tags = MP4(path).tags
covers = tags.get("covr", [])
if len(covers) != 1 or bytes(covers[0]) != image or covers[0].imageformat != kind:
    raise SystemExit("Cover verification failed")
if {key: value for key, value in tags.items() if key != "covr"} != other_tags:
    raise SystemExit("Non-art tags changed")
PY
```

If verification fails, stop and restore from the recoverable copy. Otherwise report the exact file updated.

### 6. Remove only the requested item

Resolve the exact item ID, indexed path, and any unindexed sidecar by inspecting the real folder. Check that the release and version match. Use `beet remove` for database-only removal; add `-d` only if the user wants the indexed library file deleted. Do not use album mode for one track. If the user wants all library copies gone, remove each verified sidecar by exact path, never a wildcard. Leave Downloads alone.

```bash
beet ls -f '$id | $album | $title | $path' "id:$item_id"
beet remove -d "id:$item_id"
beet ls -p "id:$item_id"
```

Keep Beets' confirmation prompt. Verify the query is empty afterward, and if deleting files, verify the exact paths are absent and neighboring tracks remain. A deleted library file can be recovered by reimporting the untouched source; recreate a deleted sidecar only if requested.

## Expected Results

- ✓ Only the requested local tracks are indexed, with the correct release and track numbers. Source files are unchanged.
- ✓ Requested tag edits agree between Beets and the indexed files.
- ✓ Any requested ALAC copies and embedded art are verified in the existing album folder.
- ✓ Any removal affects only the confirmed library entry and requested file copies.

## Security Notes

- ⚠️ Operate only on media the user provided or authorized through local or connected storage. Do not fetch protected audio. Metadata lookup does not require downloading audio.
- ⚠️ `modify -w`, cover embedding, and `remove -d` change library files. Scope actions to verified IDs and exact paths. Do not write to the source, expose credential-bearing Beets configuration, or change global settings without approval.

## Troubleshooting

- **No `beet` or no Downloads access:** Report what is blocked and ask for the correct host, path, or permission. Do not install tools broadly or bypass controls.
- **No imports or unexpected matches:** Check embedded tags, duplicate entries, importer filters and plugins, and the exact preview. Avoid broadening the import automatically.
- **Conversion skipped or wrong destination:** Check preset command, path overrides, existing files, and Beets' copy/skip behavior. Verify the codec rather than trusting the extension.
- **Artwork missing in Music:** Check the cover is embedded in the `.m4a`, not just in the indexed FLAC or a folder image. If the app already imported a copy, verify which file it references before advising reimport.

## References

- [Beets command-line reference](https://beets.readthedocs.io/en/stable/reference/cli.html)
- [Beets Convert plugin](https://beets.readthedocs.io/en/stable/plugins/convert.html)
- [Beets EmbedArt plugin](https://beets.readthedocs.io/en/stable/plugins/embedart.html)
- [Mutagen MP4 API](https://mutagen.readthedocs.io/en/latest/api/mp4.html)
