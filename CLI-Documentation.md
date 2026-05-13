> [!IMPORTANT]  
> The driver code for the Python-side CLI has moved to [its own repo](https://github.com/jesdev-io/jescorecli) and is no longer in the main repo.

# About
`jescore` is a CLI native system, even though it is run on an embedded system. The CLI is on a client machine to which the controller is connected to, for example during development. During that time, It makes a lot of sense to interact with the controller over the very same machine that flashed it. Using this CLI is not a must; but it helps during development, for cross-platform unit testing and stable UI design. The paradigm is simple: 
>**Register a job under a name and that name will be CLI callable, executing the function when evoked.** 

Extra arguments can of course be specified. These will be passed as-is to the job that will be executed and can be retrieved with `jes_job_get_args()`. The delimiting character for job name and subsequent arguments is a whitespace.

## How does `jescore` know my MCU?
Usually, your device has many physical or virtual serial connections. Yet somehow `jescore` recognizes your MCU like the ESP32. This is because the `jescore-cli` looks for registered **vendor IDs** and **product IDs**, identifiers for USB connections. `jescore-cli` does not actually know all MCUs, just the ones manually added to `KNOWN_HOSTS` in [`common.py`](https://github.com/jesdev-io/jescorecli/blob/main/jescorecli/common.py). This list will be expanded as `jescore` grows.

# Setup
The CLI requires a client machine (your PC or any machine that can run either python or a serial terminal emulator) and your MCU to be connected via the serial line. For most dev-boards, this is integrated into the normal USB connection used for power and flashing. If you have an off-the-shelf dev-board connected to your PC right now, there is a 90% chance that your hardware setup is ready for `jescore`.
## Option #1: `jescorecli`
Check out the repo [`jescorecli`](https://github.com/jesdev-io/jescorecli), which houses python wrappers for serial communications. It can be installed as a python package.

### `venv` installation
Create a virtual python environment and install the CLI there.
```bash
python -m venv .venv
source .venv/bin/activate
pip install git+https://github.com/jesdev-io/jescorecli.git
```
You can now call `jescore -h` for help on the client side or `jescore help` for help on the MCU side if it runs a program that contains `jes_init()`.

The `python` side of the CLI only has 6 arguments:
|-h|-p|-b|-d|-l|--inline|
|-|-|-|-|-|-|
|Standard `-h` output of `argparse`|Followed by port such as `COM5` or `/dev/ttyACM0`|Followed by baudrate (needs to match MCU)|Discover `jescore` compatible devices and their port|Open a UART stream and print continuous MCU output|Extra flag for `-l` flag to print received output into the same line|

### Global installation
I use `jescore` for many projects and therefore want it globally. This way I can just run `jescore` from any terminal on my machine. You can achieve the same with `pipx` or a forced `pip` installation (not recommended). Install `pipx` and run `pipx install git+https://github.com/jesdev-io/jescorecli.git`. The CLI can now be accessed from any terminal. The CLI only depends on one installable package, which is `pyserial`. For this reason, I deem it to be ok to install it globally.

## Option #2: Inline UART comms
In the end, all the `jescore` CLI uses is a UART TX and RX line. This means that you can omit the [python based CLI](#option-1-jescore-cli) if you know what you are doing. For example, you can use the terminal emulator **PuTTY** to open the serial stream directly. `jescore` will still respond if you configure your terminal emulator to send **and** receive messages and do such in a manner that it behaves like a local terminal (e.g., messages are sent on `enter`, not after every keystroke). You could even hook up another MCU to control the other. All it takes is the UART line and some string parsing. The python wrapper is evoked by writing `jescore <cmd>`, which does not apply to the version with the direct UART connection. Here, you just send `<cmd>`, which is the name of a job you registered in the MCU code. To reiterate, this is two different pairs of shoes: a direct connection is a "stream", meaning that new prints from the MCU will show up in real time on the emulator. This is not the same as the python wrapper calling for a response, which of course will only happen if a command is sent first. If you need a UART stream but would also like the python CLI, refer to [program interaction](#interact-with-your-program). 

# Usage
> Expected command shapes:  
> `jescore <job_name> [args]` (with `jescore-cli`)  
> `<job_name> [args]` (with direct UART comms)

### Built-in jobs:
|Name|Args|Purpose|
|-|-|-|
|`help`||Print all callable jobs|
|`stats`|`-a`, `-aa`|Show specs of jobs such as memory, priority and state. `-a` sets the hierarchy level (user-base-core)|
|`echo`||Reprint anything after echo (may not exceed `MAX_JOB_ARGS_BYTE`)|
|`logp`||If `JES_LOG_LEN` is left unmodified or greater than 0, this command will list a log of `JES_LOG_LEN` runtime core interactions in chronological order with system time. The log includes job registrations, launches, finishes, and faults.|
|`bench`|`<job>`|Prints the roundtrip time of a job in ms, useful for benchmarking. **Attention!** It only does so for jobs that **a.** are not loops and **b.** have been called at least once before by the API or CLI. To set timing marks in a user loop, use `__job_set_timing_begin()` and `__job_set_timing_end()` from the backend `job_driver.h`!|

These jobs can be found in `base_jobs.h` and `core.h`. They are part of `jescore` and always present. The `clisrv` job (CLI server) handles incoming CLI commands. Calling `stats -aa` lists even more jobs, but these are part of the core and you should not interact with them. Refer to the [backend documentation](Backend-Documentation.md).

# Example Workflow (`jescorecli`)
## Discover the device
You flashed a project with `jescore` and registered the jobs `job1` and `job2`. Let's assume that `job1` is a loop that does not take arguments but prints a status every second and `job2` is a worker that can take arguments. You can now run `jescore -d` in your terminal to discover the port that the MCU is connected to. If only one is found, the CLI will always select that one. To view the discovery process, you can run `jescore -d -v` which will enable verbose output of the scanning process. 
```bash
# example output for a connected STM32 Nucleo Board
$ jescore -d
ST LINK V3(VID:PID=0483:374E) on port ttyACM0
```

## Check health of `jescore`
Now that you know your devices port, you can check if `jescore` is running properly. If you run `jescore -p <myport> stats` you will get
```bash
[jescore]:
name        handle      memory  prio    loop    instances   error
job1        <addr>      <mem>   <prio>  1       1           0
job2        0           <mem>   <prio>  0       0           0
```
This tells you that `jescore` is running and your application as well. As expected, `job1` is a loop with an active instance. `job2` is not a loop and will only receive an instance when activated. Both of these jobs will be printed in green; this means that they are yours, or more generally, **user** jobs.

## Interact with your program
As stated, `job1` is a loop that prints every second. How can we observe this output? To view everything the MCU prints, use `jescore -l`, which listens on the given or detected port and prints everything that it receives. You should see a new message from your controller every second. Use `Ctrl+C` to exit this stream.

You can also interact with `job2` by giving it a command that [you implemented](API-Documentation.md#jes_err_t-jes_register_jobconst-char-name-uint32_t-mem_size-uint8_t-priority-void-functionvoid-p-uint8_t-is_loop-uint8_t-is_singleton). If you now write `jescore job2 update`, `job2` will receive the argument `update`, which can be handled accordingly. If you defined a print statement in that job, you will then see it on screen as response, for example `Updated job2!`.

## See the log of your program
`jescore` saves an amount of core interactions as runtime log that you can observe. Write `jescore logp` to print the current log. It will yield this output:

```bash
[jescore]:
	systime (ms) type	     name		instances	error	args
	(0000000000) rgistr:	 logp		0	    0
	(0000000000) rgistr:	 clisrv 	 0	    0
	(0000000000) rgistr:	 echo		0	    0
	(0000000000) rgistr:	 help		0	    0
	(0000000000) rgistr:	 stats		0	    0
	(0000000000) rgistr:	 job1		0	    0
	(0000000000) rgistr:	 job2		0	    0
	(0000000001) launch:	 job1		1	    0
	(000000002170) launch:	 job2		1	    0	    update
	(000000004150) launch:	 logp		0	    0
```

In this log you can see the chronological order of job registrations and launches. In this case, `job1` was launched at boot and `job2` was launched after 2.1 seconds of runtime with the argument `update`. Finally, the log print was evoked after 4.1 seconds.

## Benchmark your jobs
When you run a job that is not a loop, its execution time is logged. With this, you can now check how long it takes for your job to compute. For example, the `job2` job can be benchmarked with `jescore bench job2`:
```bash
[jescore]:
Roundtrip time (job2) = [ 6 ] ms
```

# Extras

## Overwrite the `jescore` name call
If you installed `jescore-cli`, you can of course treat it like every other desktop program. This also means that you can create an alias for it if it suits your needs. On Linux, append `alias mycoolproject='jescore'` to the bottom of your `~/.bashrc` file. You can now call your registered jobs with `mycoolproject stats` and receive stats. *Having complete name rewrite to suit user's needs is planned but not implemented.*

## Change the baudrate of the firmware
You can change the baudrate of the MCU side by defining the macro `CLI_BAUDRATE` with a desired baudrate. Be sure that your call with the python side CLI or a serial terminal then matches that baudrate. Default is 115200.
