## Goal

Design a new scheduler with MLFQ and Stride on the abstraction level.


## Requirements

- First step: MLFQ
     - 3-level feedback queue
     - Each level of queue adopts Round Robin policy with different time quantum.
     - Each queue has different time allotment.
     - To prevent starvation, priority boost is required
- Second step: Combine the stride scheduling algorithm with MLFQ
     - Make a system call (i.e. cpu_share) that requests the portion of CPU and guarantees the calling process to be allocated that CPU time.
     - Total stride processes are able to get at most 80% of CPU time. Exception handling is needed for exceeding request.
     - The rest 20% of CPU time should run for the MLFQ scheduling which is the default scheduling in this project

## Main Concept

It is possible to create a logic that divides MLFQ and stride in the same hierarchy and distributes them, but I would put MLFQ as client in **stride scheduler** because it is easy to implement the minimum value of `cpu_share` that MLFQ must have (20%) when using the stride algorithm.

Stride would has `queue` that contains `client`, and MLFQ has 3 queues named `Q0`, `Q1`, and `Q2`.

![ds](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2015004857/uploads/3bb0fa49b177d7974296d9217b50767e/ds.png)

## Flow of algorithm
So, flow would be like below.

![flow](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2015004857/uploads/7ed78746b2b515b485f2a2c156ff3c7e/flow.png)

## Data Structures
Instead of making individual data structure to implement MLFQ and stride, I decided to **customize existing** `proc` struct and `ptable` variable in `xv6`.

There are many functions using `proc` and `ptable` like init, kill, fork, and other features in default xv6 system. So if I change the ptable-based system to custom one, it requires to spend so much time and efforts. Although custom data structure like FIFO-queue for `MLFQ` or priority-queue and client struct for `stride` has better time complexity, `xv6` only supports 64 processes in maximum, so there are few merits changing proc system considering lot of works.

#### proc.h

I put additional atrributes to existing `proc` struct to improve scheduler.

```c
struct proc {
  /* (..default member variables of xv6..) */
  
  enum schedmode schedmode;    // Scheduling mode (Default: MLFQ)
  struct mlfqdata mlfq;        // MLFQ data structure to run as MLFQ mode
  struct stridedata stride;    // Stride data structure to run as stride mode
  int isyield;                 // When process call `yield()` to give up it's CPU, is variable set to 1
};
```
Information for `MLFQ` and for `Stride` is separated to individual data structure. If `schedmode` in `proc` is `MLFQ_MODE`, scheduler uses `mlfqdata` struct, and on `STRIDE_MODE`, it uses `stridedata` struct to run as stride scheduling.

```c
// Mode of scheduling per each process (MLFQ or STRIDE)
enum schedmode { MLFQ_MODE, STRIDE_MODE };

// Priority of process when using MLFQ scheduling
enum mlfqlev { MLFQ_0, MLFQ_1, MLFQ_2 };

// Data of `proc` when using MLFQ scheduling
struct mlfqdata {
  enum mlfqlev lev;          // Level of MLFQ (Default: Q0)
  int priority;              // Priority of process in MLFQ
                             // (Process that has lower priority will be excuted in same level)
  int ticknum;               // Ticknum of MLFQ to calculate quantum and allotment
};

// Data of process when using Stride scheduling
struct stridedata {
  double pass;               // Pass of stride algorithm
  double stride;             // Stride of stride algorithm
  int cpushare;              // Allocated percentate of cpu (set by cpu_share function)
};
```

Struct `mlfqdata` has `level` (0, 1, or 2) of queue, `priority` and `ticknum`. Attribute `priority` is used as a basis for determining which process to run first on the same level. Instead of implementing FIFO queue, scheduler finds process which has highest `priority`, and set `priority` to lowest after running the process. So each queue in `MLFQ` satisfies `Round Robin` policy. `Ticknum` used to calculate quantum and allotment of each process.

Struct `stridedata` has `pass` and  `stride` variables to implement it's algorithm. Attribute `cpushare` is the percentate of cpu allocated by the process, and it's used to handle the total cpu usage.

#### proc.c

Cause I put `MLFQ` scheduler inside of `Stride` scheduler, this struct has `stridedata` attribute to be treated as stride client. Attribute `totalcpu` is used to handle maximum value (100), `hpriority` is used to set value of `priority` of `struct proc`, and `totaltick` is used on priority boosting.

```c
struct {
  struct stridedata stride;  // MLFQ is processed like client in stride, and this struct includes information of it.
  int totalcpu;              // Total percentage of CPU (0~100)
  int hpriority;             // Highest prioirty on MLFQ to implement queues
  int totaltick;             // Total ticknum of MLFQ to exec priority boostring
} mlfqs;
```



## Implementation

Separated to [different page](./project2-scheduling-implementations)

## Result

You can see that it is executed as much as the allocated share.

![Result](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2015004857/uploads/36dd9d9669f696c56aed0ed70f9831f2/Result.png)

(Above is captured value of calling count (not the workload))
