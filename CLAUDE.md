# homebrew-withings

Homebrew tap for [withings](https://github.com/withingscli/withings).
`Casks/withings.rb` is generated and pushed by GoReleaser on every tagged
release of the CLI repo.

## Rules

- Never hand-edit `Casks/withings.rb`. Change the `homebrew_casks` block in
  the CLI repo's `.goreleaser.yaml` and cut a release.
- **No comments in code.** Do not write comments in any hand-written file in
  this repo (Ruby, YAML, shell, JSON). If something needs explaining, put it
  in `README.md`. Writing docs is allowed. The header GoReleaser stamps on
  the generated cask is the only exception, because a tool writes it.
- **Test-driven development.** This repo holds no Go code. Anything
  executable added here (a script, a workflow check) gets its test written
  first, seen failing, then made to pass.
- Every commit is GPG signed. Never commit unsigned.
- Keep `README.md` install instructions matching what the cask supports.
