# DeskboxTools

The tools an [Enclave](https://github.com/RALaBarge/enclave) agent can call. Each runs on the sandbox box, one job at a
time, in bubblewrap, and is reached only through a [DeskBox](https://github.com/RALaBarge/deskbox) contract on the
trusted core. Enclave pins a commit of this repo as its `tools/` submodule.

```
tools.list          the one place tool names live: name, timeout, flags (net, work, keep); see its header
<name>/run          the tool: one JSON document on stdin, one on stdout; runs on the sandbox box
<name>/tcs.yaml     its contract (name <name>-sbx): input and output schemas, timeout; enforced by the desk
```

| Tool | Flags | What it does |
|---|---|---|
| greet | | Smoke test: says hello. |
| netcheck | net | DNS/TCP/HTTP reachability of one host from the box. |
| page, fetch | net | A page or a GET through Ryan's browser via browserbox's gate (job sites only). |
| bash | work | `bash -c` in the workspace, no network; the box is reset after it. |
| read, write, edit | work keep | Text files in the workspace, DSH's argument names. |
| glob, grep | work keep | Find files and search them in the workspace. |

`work` tools see the box's persistent workspace at `/deskbox/work` and nothing else writable; paths outside it are
refused. `keep` (no reboot after the call) is only for tools that run no code they are handed. A `net` tool never gets
`work`, and a tool that runs handed code never gets `net`.

Tests run from Enclave, against its `sbx-run` sandbox layout: `python3 -B sbx/test_tools.py`.
