## Goal

Create `LWP` similar to pthread for xv6


## What are process and thread

A `process` is an instance of a program that is being executed. It contains the program code and its current activity.
A `thread` is an instance that executes a program like a process, but is dependent on the `process`, and a process has multiple threads. All threads of a process share its virtual address space and system resources.

## What is POSIX thread

The POSIX thread (aka. Pthread) is a generic library of all standard Unix-like POSIX systems. In other words, it is a standard API that implements threads.

We can use pthreads by built-in functions in linux system like below.

- int pthread_create(pthread_t * thread, const pthread_attr_t * attr, void * (*start_routine)(void *), void *arg);
- int pthread_join(pthread_t th, void **thread_return);

- void pthread_exit(void *retval);


## Basic design of LWP Operations for xv6

#### Understanding for milestone2

LWP is used when a process wants to execute job simultaneously. It differs from multi-process method that shares memory. Until this project, there were only one program's execution unit (:process), but in now there are two execution units(thread and process). A thread must be abstracted similar to a process, and operating system must decide what information to store and keep when switching to other thread or process.

The `thread` struct should be located in the kernel area, and since threads are process-dependent, their struct must be located in the `process` struct. A process can have multiple threads, so a `proc struct` would need to have an additional array of `thread struct`. And to let threads <u>share the same memory</u> space between sibling, a register pointing to the <u>base address</u> have to be located in the process struct, and the rest of the information would be located into struct of each thread.

Three functions related to thread creation/deletion can be implemented in the following manner. On `Create` function, thread would be attached to the process that is passed as an argument by the user, and associated data would be initialized. In the `Exit` function, free the thread and detach it from the thread. One implement method for the `Join` function is to yield process until the thread terminates and then run the process again when they terminate.

Specifically, the policies would be all different when a thread calls system calls. Some `call` operate with per-thread, and some calls work with per-process.

- System call operating with per-**thread** : `fork`, `sleep`
- System call operating with per-**process**: `exit`,` exec`, `sbrk`, `kill`, `pipe`, `set_cpu_share`

I should decide whether to affect per-process (all threads on process), or only that thread, and implement accordingly.

#### Rough design for Milestone2

On actual implementation, there is one big problem that we need to implement two execution units (process and thread) on this system. To ease this problem, it would be better making policy that a **process has at least one thread** rather than dividing execution unit to thread and process.

So when user creates a new process, a <u>default</u> thread is created together and attached to that process. Using this policy, the **execution unit** can be **migrated** from the process to the **thread**. 

The scheduling related code also needs to be fixed. There was code using a single-loop based on `ptable` before, and fixed code would be run on double-loop (ptable + thread array).

Probably the `proc struct` will look like below.

```c
struct threadt {
  struct trapframe *tf;        // Trap frame for current syscall
  struct context *context;     // swtch() here to run process
  
  struct mlfqdata mlfq;        // MLFQ data structure to run as MLFQ mode
  struct stridedata stride;    // Stride data structure to run as stride mode
  int isyield;                 // When process call `yield()` to give up it's CPU, is variable set to 1
}
// Per-process state
struct proc {
  uint sz;                     // Size of process memory (bytes)
  pde_t* pgdir;                // Page table
  char *kstack;                // Bottom of kernel stack for this process
  enum procstate state;        // Process state
  int pid;                     // Process ID
  struct proc *parent;         // Parent process
  
  void *chan;                  // If non-zero, sleeping on chan
  int killed;                  // If non-zero, have been killed
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)

  enum schedmode schedmode;    // Scheduling mode (Default: MLFQ)
  struct threadt threads[THREADNUM];
};
```

Because the scheduling method is shared among threads, it is suitable to locate `mode` to `proc`, and `pass` and `ticknum` would be located to `thread` for fair execution.

In addition to this, the thread `id` and a variable that can store the return value can be added to the thread structure.


<br>

## Implementation

Separated to [different page](./Project3-LWP-implementations)

<br>

## Result
Currently passed all test in `threadtest.c`

![result1](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2015004857/uploads/9d789d8196908c762bebe92f185e24c5/result1.png)

![result2](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2015004857/uploads/b9c04a0e4b9f58964b2e3b481a4c2abf/result2.png)

![result3](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2015004857/uploads/2fd650c41ab6d98ecefac569e031c4c1/result3.png)