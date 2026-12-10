# planir

Official Python SDK for [planir.io](https://planir.io) — hosted, hardware-isolated
microVM runtimes with a stable public URL per runtime. Sync and async clients.

## Install

```sh
pip install planir
```

## Versioning

Pre-1.0: a minor release (0.N to 0.N+1) may break the API. Pin `planir~=0.N.0` to take patches
only.

## Usage

```python
import os
from planir import PlanirClient
from planir.runtime_url import runtime_url

client = PlanirClient(token=os.environ["PLANIR_TOKEN"])

# List runtimes (one page; pass cursor=page.next_cursor for the next one)
page = client.runtimes.list()
for runtime in page.runtimes:
    print(runtime.id)

# Create a runtime
runtime = client.runtimes.create(image="ghcr.io/acme/agent:latest")
print(runtime_url(runtime.id, 3000))
```

Create fields are typed keyword arguments; older betas used `request={...}`.

## Commands and terminals

```python
import sys

# Run exact argv. Planir does not add a shell.
box = client.runtimes.runtime(runtime.id)
result = box.commands.run(["git", "status", "--short"])
print(result.stdout)

# Keep a process running and control it through one handle.
command = box.commands.start(
    ["python", "worker.py"], tag="worker",
    timeout_ms=10 * 60_000, request_timeout_ms=11 * 60_000,
)
command.send_input("work\n")
command.close_stdin()
completed = command.wait(on_stdout=sys.stdout.buffer.write)

# Open a PTY when the program needs a terminal.
terminal = box.pty.create(["/bin/sh"], cols=120, rows=30)
terminal.send_input("pwd\n")
terminal.resize(160, 40)
```

`run()` and `wait()` raise `CommandExitError` or `PtyExitError` on a non-zero
exit; the error's `result` retains the exit code and captured output.

Commands and PTYs have a **60-second execution timeout** by default, including
`commands.start()`. Expiry kills the process. Set `timeout_ms` to a longer duration
in milliseconds, or `0` to disable it. `request_timeout_ms` separately limits the
HTTP stream; let it outlast the command when waiting for completion. It inherits
the client's `timeout` (60 seconds by default) when omitted. Runtime lifetime
(`timeout` on create, in seconds) is separate.

The client defaults to `https://api.planir.io`; pass `base_url` to point elsewhere
(e.g. a mock server in tests). An async client is available as `AsyncPlanirClient`.
Its Process methods use the same names and are awaitable. `commands.connect(pid_or_tag)`
and `pty.connect(pid_or_tag)` reconnect to future output; output produced while
disconnected is not replayed. `disconnect()` closes only the attachment; discard that
handle and call `connect()` again to reattach. Use
`capture=False` with an output callback for streams that must not be buffered in
SDK memory. Sync callbacks run during `run()` or `wait()`; async callbacks start
with the handle. A custom `httpx_client` also requires `process_http_client`, because
Process calls use Connect's native Pyqwest client.

## License

Apache-2.0
