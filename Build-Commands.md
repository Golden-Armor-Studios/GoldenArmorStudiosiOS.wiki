# Build Commands

Ran the build via bash instead of zsh, and it completed cleanly with no Homebrew `ps` warning:

- Command: `bash -lc 'xcodebuild -scheme "Golden Armor Studio" -configuration Debug -sdk iphonesimulator build'`
- Output logged to `/tmp/golden_build_bash.log`.
- Tail of the log confirms `** BUILD SUCCEEDED **`; codesign/validate ran without issues and no `/usr/local/Homebrew/.../ps: Operation not permitted` lines appeared.

So switching shells sidesteps the Homebrew shim entirely.

