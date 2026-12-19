# 1. LoganOS ships as a single file

- Status: accepted
- Date: 2026-12-19

## Context

LoganOS is installed and updated as one Python file (`loganos.py`), using only the standard library. The source is kept in parts (server, page, styles, translations) and a build step joins them into that file. The question was whether shipping several files, so that an update replaces only the part that changed, would be better.

## Decision

Keep shipping a single file.

## Why

- **An update is all or nothing.** The new file replaces the old one in one atomic step. There is never half a version installed, with a new part talking to an old one. With many files, a power or network cut in the middle of an update leaves exactly that state, and it is the hardest kind of bug to find.
- **Verification is simple.** An update checks one SHA-256 and one minisign signature published with the release. With several parts it would need a manifest with a hash for each file: more to get wrong and more room for someone to swap a single part.
- **Going back is trivial.** Keeping the previous file is enough. Updating from the page keeps it and returns to it by itself if the new version does not start; `--voltar-versao` returns to it by hand.
- **Updating only one part saves almost nothing.** The file is about 2 MB, which downloads in seconds, and any change restarts the whole Python process anyway.

## Consequences

- Developers edit the parts and run the build; the generated file is never edited by hand.
- If a heavy or risky task ever needs to be isolated so it cannot take the rest down, it runs as a separate process started from the same file with its own command line option. That gives isolation without giving up the one-piece update.

## Alternatives considered

- **One file per module, updated separately:** rejected for the partial-update risk and the more complex verification above.
- **A package from PyPI:** rejected because LoganOS has no dependencies and installs with a single copy, without pip.
