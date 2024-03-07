# `jes-core`
Welcome to the wiki for:  
**J's Embedded Systems Core: a convenient, dynamic and portable wrapper for FreeRTOS running on embedded systems with a central core unit that makes adding, debugging and abstracting new features easy.**

# About
Want an **RTOS-driven**, **self-aware**, **dynamic**, **system daemon-like** and **user-centric** core with **native CLI support** for your embedded system? `jes-core` does that: Run multiple jobs concurrently, check and control your system via CLI just like a big-boy OS and test your code like a pro by talking to your MCU directly.

## Check the stats of your program
![jescore_stats](https://github.com/jake-is-ESD-protected/jes-core/assets/78532991/ebbf0edd-6bfb-4a9f-9cb8-d39c4d4d8dee)

## Run the `help` command
![jescore_help](https://github.com/jake-is-ESD-protected/jes-core/assets/78532991/9ffd0c6d-1602-4fec-a5a4-06a32a48a361)

## Activate hardware
![jescore_blink](https://github.com/jake-is-ESD-protected/jes-core/assets/78532991/34d7dd16-9aee-44f9-be31-dd20fc3fbec2)


# Why?
Many times I find myself needing the same type of overarching architecture for embedded systems projects. This includes things like multitasking, interrupts, sampling tasks and user input tasks. As of now, every project consists of me setting up this architecture manually for every project, always slightly different with new knowledge added. At one point I stopped and thought, why not outsource this specific framework into its own project, software, module... Something that is always at the center of my projects: **jes-core**.

The great thing about this name is that it can stand for "**J**'s **e**mbedded **s**ystems **core**" but it can also be an homage to the legacy YouTube name "**J's e-shack**", which inspired this core system in the first place.

# Disclaimer
The software shown here is how **I like to structure my projects**. You might disagree with the way the code is structured. If you would like to try this code out as well, and you are not happy with certain features, you are very welcome to contribute. I keep this core updated to always reflect my current coding style for embedded systems.