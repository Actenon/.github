# Actenon

Finds the AI-agent tools in your code that can move money, delete data, run shell commands or
send data out with no authorization check on the path. Then runs the agent so that only approved
external calls leave it, with credentials held outside the agent.

```bash
export ACTENON_SCAN="actenon-scan[all] @ git+https://github.com/Actenon/actenon-scan@9e65facabf80b26f12afbff2ce5d3af0bdda53d5"
uvx --from "$ACTENON_SCAN" actenon-scan scan .
```

Run that in a repository that contains agent code. It parses Python, TypeScript and Go locally and
uploads nothing. `uvx` comes with [uv](https://docs.astral.sh/uv/).

## How it fits together

| Layer | Component | What it does |
|---|---|---|
| **Threat:** unbounded agent sinks and silent PR drift | Your agent code | A tool the model can call reaches `stripe.Refund.create`, `subprocess.run`, a SQL write or an outbound send with no guard. A later pull request adds another one and nobody reviews it as a permission change. |
| **Proof:** [`actenon-scan`](https://github.com/Actenon/actenon-scan) | Free CLI, step 1 | `scan` lists each unguarded path with file and line. `chains` flags dangerous combinations. `abom` writes an inventory. `lock --check` fails CI when a pull request adds a capability. Measured run times: 0.25 s on the bundled fixtures, 3.6 s on `modelcontextprotocol/servers`, 46 s on `openai-agents-python`. |
| **Out-of-band enforcement:** [`actenon-airlock`](https://github.com/Actenon/actenon-airlock) Protected Mode | Runtime, step 2 | Runs the agent in a container with no network. A supervisor on the host holds the credentials, allows only approved calls, and writes Ed25519-signed, hash-chained receipts for its decisions. |

## Step 1: `actenon-scan`

On the vulnerable fixtures in the scan repository:

```bash
git clone https://github.com/Actenon/actenon-scan && cd actenon-scan
uvx --from "$ACTENON_SCAN" actenon-scan scan tests/fixtures/vulnerable
```

```text
YOUR AGENT'S BLAST RADIUS

Consequential capabilities: 9
  Review required:           9

Your agent can reach 9 consequential actions without a dominating authorization check.

  MONEY            1   create
  DATA LOSS        4   remove, unlink, execute
  EXECUTION        2   run
  FILE             2   rmtree

Most exposed: delete_files_os.py:14  remove()
  Reachable by:              tool_decorator
  Consequence:               DATA LOSS
  Guard evidence:            none found on the analysed path
  Model-controlled inputs:   file_path
  Rule:                      DATA-DELETE-OS
  Severity:                  high (sink match: high)

9 findings in 6 files (0.25s)
```

The command exits 1 when it finds something. `chains`, `abom` and `lock` are shown with their
output in the [scan README](https://github.com/Actenon/actenon-scan#readme). A finding is a path
with no recognised guard, not a confirmed vulnerability; a clean scan does not prove the code is safe.

## Step 2: `actenon-airlock` Protected Mode

```bash
python3 -m venv .venv && . .venv/bin/activate
python -m pip install "git+https://github.com/Actenon/actenon-airlock.git@eedf4928c46953dec1d1ac404ad6526ffb3b205e"
airlock doctor
```

Airlock has two modes, and only Protected Mode is a security boundary:

- **Protected Mode** (`airlock run --protected`): the agent runs in a Docker container with no
  network, a read-only root and no Linux capabilities. Its only route out is a socket to a
  supervisor on the host. The supervisor keeps the credentials and allows text inference to an
  approved model and reviewed GitHub file creation. All other outbound HTTP is denied.
- **Local Mode** (`airlock run`): Python hooks inside the agent's own process. Use it for development
  and for reviewing approvals. It does not stop a compromised or deceptive model, because code in the
  same interpreter can bypass the hooks.

Walkthrough with real output: [Airlock README](https://github.com/Actenon/actenon-airlock#readme).

## Status

- `actenon-scan` 1.6.0 is on `main`. PyPI has 1.5.0, which has `scan` but not `chains`, `abom` or `lock`.
- `actenon-airlock` is a development candidate (0.1.0.dev0). It is not on PyPI and has no tagged release.
- Airlock discovers powers in Python only.

<details>
<summary><strong>Internal Architecture & Protocol Specs</strong></summary>

<br>

These repositories are layers that Airlock uses. You do not need them to run step 1 or step 2.

| Repository | Role |
|---|---|
| [`actenon-permit`](https://github.com/Actenon/actenon-permit) | Grant, policy and credential-broker library. Airlock turns approved powers into Permit grants and asks Permit for each decision. |
| [`actenon-kernel`](https://github.com/Actenon/actenon-kernel) | Verifies, before a side effect, that the proof presented matches the exact action, target and parameters, and that it has not been used before. |
| [`actenon-protocol`](https://github.com/Actenon/actenon-protocol) | Wire formats for proofs, receipts and refusals, with conformance vectors in [`conformance/`](https://github.com/Actenon/actenon-protocol/tree/main/conformance). |
| [`sdk-go`](https://github.com/Actenon/sdk-go), [`sdk-rust`](https://github.com/Actenon/sdk-rust) | Proof verification for protected endpoints written in Go or Rust. |

Request path in Protected Mode:

```text
agent (container, no network)
  -> supervisor (host): is this exact call an approved power?   [Scan manifest]
  -> Permit: grant, budget, approval rules                      [ALLOW / DENY]
  -> Kernel: does the proof match this exact action?            [verify, single use]
  -> credential attached outside the agent -> external API
  -> signed receipt
```

</details>

## License

Apache-2.0 unless a repository states otherwise.
