# Jobs
Many names are given to digital procedures that occur on a system in the context of multitasking. FreeRTOS calls them "tasks", POSIX calls them "threads" and so on. To not confuse a FreeRTOS task with the processes that happen in `jescore`, they are called "**jobs**". These jobs are connected to one or more FreeRTOS tasks, but they are more than just wrappers. A job exists as a `struct`, being nothing more than a static variable holding descriptions of what to do in case of invocation. Below is such a job `struct`:
```c
typedef struct job_struct_t{
    char name[__MAX_JOB_NAME_LEN_BYTE] = {0};
    TaskHandle_t handle = NULL;
    uint32_t mem_size = 0;
    uint8_t priority = 0;
    void (*function) (void* p) = NULL;
    char args[__MAX_JOB_ARGS_LEN_BYTE] = {0};
    uint8_t is_loop = 0;
    uint8_t instances = 0;
    e_role_t role = e_role_core;
    origin_t caller = e_origin_undefined;
    void* optional = NULL;
    jes_err_t error = e_err_no_err;
    struct job_struct_t* pn = NULL;
}job_struct_t;
```

#### Parameters
#####  `name`
Notice the emphasis on a dedicated string buffer. Not only does FreeRTOS require each task to have a name for debugging and tracing, but `jescore` gives it a second purpose. If desired, the job can be launched via the mentioned CLI by this exact name, making CLI integration **native**.
##### `handle`
This is the same handle you would expect from FreeRTOS. It has exactly that same usage.
##### `mem_size`
Allocated dynamic memory for the job in bytes. Is used by FreeRTOS.
##### `priority`
Priority of the task. Be careful to give tasks that are always active the same priority, otherwise they won't be executed in parallel! This is also used by FreeRTOS.
##### `function`
##### `args`
##### `is_l0op`
##### `instances`
##### `role`
##### `caller`
##### `optional`
##### `error`
##### `pn`
Now for the coolest thing: Job-structs themselves are arranged in a **linked list**. As soon as you register them, they become a member of the list which gives `jescore` the ability to create a **journal** of the specified jobs. You can search through this journal and get every job, status, resource... Whatever you wish to get. If this reminds you somewhat of system-daemons on Linux, then I have reached my goal!

# Journal-esque capabilities

# FreeRTOS integration

# Board support