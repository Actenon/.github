# Actenon

**[`airlockd`](https://github.com/Actenon/actenon-airlock)** is an out-of-band MCP and HTTP authority proxy, credential
broker, Ed25519-signed receipt log and external safety brake for AI agents, in one Rust binary.

Put it between an agent and its tools. First it shows which powers the agent has and which it uses.
Then it enforces only those.

**[Install `airlockd`](https://github.com/Actenon/actenon-airlock#install)** for macOS (Apple silicon) or Linux (x86-64, ARM64).

## See what your agent can do

Shadow mode passes every byte through unchanged and blocks nothing. This puts it between Claude Code
and the official filesystem MCP server:

```sh
claude mcp add --scope project --transport stdio files -- \
  airlockd shadow mcp-stdio --state-dir ./.airlock --name files -- \
  npx -y @modelcontextprotocol/server-filesystem ./project

# use the agent, then:
airlockd report --state-dir ./.airlock
```

From the report of [a real Claude Code session](https://github.com/Actenon/actenon-airlock/tree/main/docs/demo):

```text
EXCESS STANDING AUTHORITY
  15 of 18 tools unused (83.3% excess surface)
  Unused, write or destructive (7):
    append_file, copy_file, create_directory, delete_directory, delete_file,
    edit_file, move_file
  Generated airlock.toml: 18 -> 3 tools (83.3% smaller tool surface)
```

Then `airlockd enforce` allows only those tools and signs a receipt for each decision, `airlockd brake pull` stops
everything, and `airlockd verify-log` checks the signed log.
[Full quickstart](https://github.com/Actenon/actenon-airlock#see-what-your-agent-can-do-in-60-seconds).

## What it does not protect against

`airlockd` contains an agent only if the agent runs as another user, with no direct network access and no raw
credentials. In shadow mode, or run as the same user as the agent, it does not stop a hostile one.
Read [the architecture and threat model](https://github.com/Actenon/actenon-airlock/blob/main/daemon/ARCHITECTURE_THREAT_MODEL.md)
before relying on it.

---

<details>
<summary>Archived / Supporting Components</summary>

<br>

You do not need any of these to run `airlockd`.

| Repository | Role |
|---|---|
| [`actenon-scan`](https://github.com/Actenon/actenon-scan) | Static scanner for Python, TypeScript and Go. Finds agent tools that reach a payment, delete, shell command or outbound send with no authorization check on the analysed path. |
| [`actenon-permit`](https://github.com/Actenon/actenon-permit) | Grant, policy and credential-broker library used by the legacy Python package. |
| [`actenon-kernel`](https://github.com/Actenon/actenon-kernel) | Verifies, before a side effect, that a proof matches the exact action, target and parameters. |
| [`actenon-protocol`](https://github.com/Actenon/actenon-protocol) | Wire formats for proofs, receipts and refusals, with conformance vectors. |
| [`sdk-go`](https://github.com/Actenon/sdk-go), [`sdk-rust`](https://github.com/Actenon/sdk-rust) | Proof verification for protected endpoints written in Go or Rust. |
| [Python `airlock` package](https://github.com/Actenon/actenon-airlock#python-package-legacy) | Legacy. The earlier Python implementation, in the same repository as `airlockd`. |

</details>

Apache-2.0 unless a repository states otherwise.
