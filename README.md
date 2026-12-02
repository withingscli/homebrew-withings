# withingscli Homebrew tap

Homebrew tap for [`wcli`](https://github.com/withingscli/withings), an
agent-first CLI and MCP server for the Withings API. Project site:
<https://withingscli.com>.

```sh
brew install withingscli/withings/wcli
```

or, equivalently:

```sh
brew tap withingscli/withings
brew install --cask wcli
```

Upgrade with `brew upgrade wcli`; remove with `brew uninstall wcli`
and `brew untap withingscli/withings`.

## What gets installed

`Casks/wcli.rb` is a Homebrew **cask** that downloads the prebuilt binary
for your platform from the
[GitHub release](https://github.com/withingscli/withings/releases) and links
`wcli` into Homebrew's `bin`. It is generated and pushed by
[GoReleaser](https://github.com/withingscli/withings/blob/main/.goreleaser.yaml)
on every tagged release; do not edit it by hand. The cask was named
`withings` in v0.1.0; `cask_renames.json` moves that install to `wcli`.

### macOS

Apple Silicon and Intel. The binary is not signed with an Apple Developer ID
or notarized, so the cask removes the `com.apple.quarantine` attribute after
install; otherwise Gatekeeper would refuse to run it.

### Linux

Supported: the cask has `on_linux` blocks for x86_64 and arm64, and Homebrew
on Linux installs casks that only contain a `binary` artifact, so the same
`brew install withingscli/withings/wcli` works there. The quarantine step
is macOS-only and is skipped.

### Requirements

A current Homebrew (run `brew update` first). The cask uses the
`postflight_steps` stanza, which older Homebrew releases do not understand.

Not using Homebrew? Download an archive from the releases page, or
`go install github.com/withingscli/withings/cmd/wcli@latest`.

> Unofficial project. Not affiliated with, endorsed by, or sponsored by
> Withings. "Withings" is a trademark of its owner and is used here only to
> describe interoperability with the Withings API.
