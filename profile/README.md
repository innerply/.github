<a href="https://github.com/ply-3/ply"><img src="https://raw.githubusercontent.com/ply-3/.github/main/assets/ply3.svg" alt="Ply³" width="180"></a>

<a name="founding-principle"></a>**Ply³ should be as easy to adopt as an individual tool, as trustworthy as critical infrastructure, and as valuable as the collective knowledge of an organization.**

**Ply³** (Ply Cubed) ships the `ply` command.

Ply links Markdown to code. When a pull request changes a function, reviewers can see which sections of the docs to check. Coding agents can ask for the rules that apply to the files they’re editing.

[Try the walkthrough](https://ply3.dev/#demo) · [Read the docs](https://ply-3.github.io/ply/docs/) · [Install Ply](https://github.com/ply-3/ply#install)

[How our founding principle guides what we build](https://github.com/ply-3/.github/blob/main/README.md#how-we-apply-our-founding-principle)

## How it works

A doc cites code with an anchor in ordinary Markdown:

```markdown
---
id: inv/config-length
kind: invariant
status: active
---

# Config parsing

[[sym:parse_config]] returns the length of the input.
```

After someone changes the body of `parse_config`, `ply check --strict` fails and names the section to review:

```text
warning[W_BODY_DRIFT]: implementation of `parse_config` changed since it was acknowledged
  --> docs/config.md:9
  help: review section # Config parsing of `inv/config-length`, then run `ply ack`
```

To get the docs that govern a file, a coding agent runs `ply context --for src/config.rs`.

## Open source

[**ply-3/ply**](https://github.com/ply-3/ply) includes the Rust CLI, GitHub Action, MCP server, language server, and local browser. Your docs stay in Git. The software is licensed under [Apache 2.0](https://github.com/ply-3/ply/blob/main/LICENSE).

Maintained by [@drewjst](https://github.com/drewjst).
