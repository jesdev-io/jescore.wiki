> [!IMPORTANT]  
> The Python-side CLI documentation has moved to the [`jescorecli` wiki](https://github.com/jesdev-io/jescorecli/wiki). This page only documents the embedded-side `jescore` CLI contract and the bare-minimum commands needed to verify firmware behavior.

# CLI contract
`jescore` gives embedded jobs a native command-line interface. A job registered under a name can be launched through that name, either through the Python wrapper or through direct UART communication.

Expected command shapes:

```text
jescore <job_name> [args]   # with the Python-side jescorecli wrapper
<job_name> [args]           # with direct UART comms
```

Everything after the first whitespace is passed to the job as its argument string and can be read inside the job with `jes_job_get_args()` or parsed with `jes_job_arg_next()`.

For installation, device discovery, port selection, listen mode, filters, inline output, and client-side examples, see the [`jescorecli` wiki](https://github.com/jesdev-io/jescorecli/wiki).

# Firmware-side built-in jobs
These jobs are registered by `jescore` when the firmware CLI is enabled.

| Name | Args | Purpose |
|-|-|-|
| `help` | | Print callable user and base jobs |
| `stats` | `-a`, `-aa` | Show job memory, priority, loop status, instance count and error state. With no flag, it prints user jobs. `-a` prints user and base jobs. `-aa` prints all jobs, including core jobs. |
| `echo` | `<text>` | Reprint text after `echo` (bounded by `MAX_JOB_ARGS_LEN_BYTE`) |
| `logp` | | Print the runtime core log when `JES_LOG_LEN` is greater than 0 |
| `bench` | `<job>` | Report logged roundtrip timing for a job. It does not execute the job itself; non-loop jobs must have run at least once. |

Most of these are implemented in `base_jobs.h` / `base_jobs.c`; `logp` is provided by the core logging code. The core job `clisrv` handles incoming CLI commands and should not be called directly.

# Minimal firmware check
After flashing firmware that calls `jes_init()`, run one command from the host-side wrapper:

```bash
jescore -p <port> stats
```

A healthy firmware responds with a table like this:

```text
[jescore]:
name        handle      memory  prio  loop  instances  error
job1        <addr>      <mem>   <prio> 1     1/1        0
job2        <addr>      <mem>   <prio> 0     0/1        0
```

This verifies that the firmware CLI path is alive and that registered user jobs are visible. For full client-side workflows, including discovering `<port>` automatically with `jescore -d`, see [the Python CLI usage docs](https://github.com/jesdev-io/jescorecli/wiki/Usage).

# Direct UART usage
You do not have to use the Python wrapper. Any serial terminal can send the same command body directly over UART:

```text
stats
```

When using direct UART, omit the host-side `jescore` executable name. Configure the terminal to send complete lines, typically on `Enter`, and use a baudrate matching the firmware-side `CLI_BAUDRATE` macro. The default is `115200`.
