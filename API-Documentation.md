# Imports
`jes-core` is a **C/C++** library built on top of **FreeRTOS**. It is developed in the **PlatformIO** development environment and can be easily integrated into other projects based on that framework:

```ini
; platformio.ini:
[env:my_board]
...
lib_deps = 
    https://github.com/jake-is-ESD-protected/jes-core
```

Right now, `jes-core` supports any board which is compatible with the Arduino FW ports of other FWs. Up until now, it has only been actually tested on a few ESP32s:
- ESP32-WROOM
- ESP32-C3
- ESP32-S3

You can now import `jes-core`:

```c++
// your_project/src/main.cpp

...
#include <jescore.h>

void setup(){
}

void loop(){
}
```

For other IDEs, you can clone the repo with `git clone https://github.com/jake-is-ESD-protected/jes-core` and append the libraries to your Makefile like you would with any other source files.

# Functions

#### `void your_function(void* p)`
`jes-core` is all about the user, but you still have to adhere to its rules if you want to use it. For this reason, all functions you intend to run with it have to have the mentioned signature. No return, a single `void*` as parameter, similar to FreeRTOS (you can guess why). However, this parameter `p` is always loaded with the handle to the job which belongs to the function, as it may be useful from within the function. You can get it with a cast, like this:
```c
void my_func(void* p){
   job_struct_t* pj= (job_struct_t*)p;
   ...
}
```
Why is this useful? Keep reading.

***

#### `jes_err_t jes_init()`
> **Brief:** Start the core and all of its abilities.  
**Returns:** Status. Returns `e_no_err` in case of successful launch.

Use `jes_init()` in your `setup()` or any other initialization code. `jes-core` needs dynamic memory and will tell you if not enough is available. Be sure to **always** check the return value of `jes_err_t`! The error types are explained in [`jes_err_t`](#jes_err_t).

***

#### `jes_err_t register_job(const char* name, uint32_t mem_size, uint8_t priority, void (*function)(void* p), bool is_loop)`
> **Brief:** Add a job (function block) to the list of all known jobs.  
`name`: Name of job. Can't be longer than `MAX_JOB_NAME_LEN_BYTE`.  
`mem_size`: Dynamic memory size for job.  
`priority`: Priority of the job (1 is highest).  
`function`: Function to run when the job is called. Has to be of signature `void my_func(void* p)`.  
`is_loop`: Flag which describes the lifetime of the job.  
**Returns:** Status. Returns `e_no_err` in case of successful registration.

Use `register_job()` to make one of your functions known to `jes-core`. By registering it, you append it to the core's list of known jobs and it gets passed to the task scheduler of FreeRTOS. You can give your function a name, which can later be called by the CLI, see [CLI documentation](https://github.com/jake-is-ESD-protected/jes-core/wiki/CLI-Documentation), if you want that. Be sure that your name does not contain whitespaces, because `jes-core` uses those to determine additional arguments in your CLI calls. It also should not be longer than [`MAX_JOB_NAME_LEN_BYTE`](#max_job_name_len_byte). Start with a generous memory size, as FreeRTOS keeps a limited stack for each of your registered functions. The size is determined by the amount of local or static variables in your function and the depth of its calls, so estimating a good memory size is quite hard. Start larger than you might initially think, and then lower it over time if everything runs as expected. You also have to specify whether your function has an infinite loop or ends at some point. Be sure to set this truthfully, as it may mess with the CLI, if you use that.

***

#### `jes_err_t launch_job(const char* name)`
> **Brief:** Start a registered job.  
`name`: String name of job as set in `register_job()`.  
**Returns:** Status. Returns `e_no_err` in case of successful launch.

To launch a job, use `launch_job()` and give it the name of the job you previously registered. If you find this step redundant, see [`register_and_launch_job()`](#jes_err_t-register_and_launch_jobconst-char-name-uint32_t-mem_size-uint8_t-priority-void-functionvoid-p-bool-is_loop).

***

#### `jes_err_t register_and_launch_job(const char* name, uint32_t mem_size, uint8_t priority, void (*function)(void* p), bool is_loop)`
> **Brief:** Add a job (function block) to the list of all known jobs and launch it. 
`name`: Name of job. Can't be longer than `MAX_JOB_NAME_LEN_BYTE`.  
`mem_size`: Dynamic memory size for job.  
`priority`: Priority of the job (1 is highest).  
`function`: Function to run when the job is called. has to be of signature `void my_func(void* p)`.  
`is_loop`: flag which describes the lifetime of the job.  
**Returns:** Status. Returns `e_no_err` in case of successful launch.

Use this function to combine the two above. This makes sense for all jobs which get started during the boot process of your project.

***

#### `jes_err_t jesprint(const char* s)`
> **Brief:** Send string to printing job.  
`s`: String to print.  
**Returns:** Status. Returns `e_no_err` if OK.

If you want to print stuff to terminal and also to stay in line with `jes-core`, use this function. I can't stop you from using `Serial.print()`, but it will **definitely mess with the CLI** if you are using it! Supported for in-place formatted strings is coming soon. Until then, please use `sprintf()` to format strings and then pass the result to `jesprint()`.

***

#### `jes_err_t set_args(char* s, job_struct_t* pj)` 
> **Brief:** Set the field `args` of the job.  
`s`: String to insert into `args` field.  
`pj`: Pointer to job.  
**Returns:** status, `e_no_err` if OK.

Each job contains a field of fixed memory size, called [`args`](https://github.com/jake-is-ESD-protected/jes-core/wiki/Backend-Documentation#jobs). Its size depends on [`MAX_JOB_ARGS_LEN_BYTE`](#max_job_args_len_byte). It is normally used to store the CLI arguments passed to that particular job, but there might be cases in which this array may be loaded by a program snippet rather than a user handling the CLI. Use this function to put an arbitrary C-string into that buffer. If the string is too long, the error return will tell you that.

***

#### `char* get_args(job_struct_t* pj)`
> **Brief:** Get the field `args` of the job.  
`pj`: Pointer to job.  
**Returns:** Pointer to `args` field of the job.

This function returns a pointer to the `args` buffer of the job struct. Since this function is intended to be called from within a job, the memory of the job struct persists, which makes a copy of the arg string redundant. If, however, something goes wrong, this function will return NULL. Use this function to retrieve anything that has been put into the `args` buffer by either [`set_args()`](#jes_err_t-set_argschar-s-job_struct_t-pj) or the CLI.

***

#### `jes_err_t set_param(void* p, job_struct_t* pj)`
> **Brief:** Set the field `optional` of the job.  
`p`: Arbitrary reference to parameter.  
`pj`: Pointer to job.   
**Returns:** status, `e_no_err` if OK.

For any arbitrary argument you might pass to a job, the field `optional` can be used. It is declared as `void*`, so you can pass anything to it. Keep in mind that you  
1. need to have persistent storage for the content of the pointer, because `jes-core` does not copy it
2. make sure that you cast it back into the original type correctly.  
In most use-cases, you might pass the reference to a struct to this parameter, because a struct has addressable fields as opposed to an "arbitrary" array length, which means that a single pointer is sufficient to describe it completely.

***

#### `void* get_param(job_struct_t* pj)`
> **Brief:** Get the field `optional` of the job.  
`pj`: Pointer to job.  
**Returns:** Pointer to `optional` field of the job.  

Use this function to retrieve whatever you put into the `optional` field in your job with [`set_param()`](#jes_err_t-set_paramvoid-p-job_struct_t-pj). Be careful, this value might be `NULL` in any of these 2 cases:  
1. `pj` is `NULL`
2. you never called `set_param()` with anything other than `NULL`.

# Types

### `job_struct_t`

### `jes_err_t`

# Macros

### `MAX_JOB_NAME_LEN_BYTE`

### `MAX_JOB_ARGS_LEN_BYTE`

# Tips & Tricks