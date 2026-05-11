# Vibe

A standalone agent kit (`kind: agent`) for the
[`Mistral Vibe`](https://console.mistral.ai/codestral/cli)
CLI — a minimal terminal coding agent with extensible tools, skills, and
TUI. The kit installs `Vibe` via python at sandbox creation time and runs
it as the entrypoint when you attach.

## Usage

```console
$ sbx run --kit "git+https://github.com/savoisn/sbx-kit-vibe" vibe 
```

Or with a local clone of this repo:

```console
$ sbx run --kit ./sbx-kit-vibe/ vibe
```

The first launch installs the agent via `bash-shell`. Subsequent
launches reuse the sandbox.


