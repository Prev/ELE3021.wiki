# Implementation Details of Project2

Some functions are added, and some functions are modified to improve scheduling. Most of the modifications were made in `proc.c`, and some other files were modified for user calls.

#### void scheduler(void)

On `scheduler` function, firstly find mininum pass value to run process as stride algorithm.

```c
double minpass = mlfqs.stride.pass;
int procnum = 0;
// Find minpass of all process usin stride
for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
  if(p->state != RUNNABLE)
    continue;
  ++procnum;
  if(p->schedmode == STRIDE_MODE && p->stride.pass < minpass){
    minpass = p->stride.pass;
    sp = p;
  }
}
```

And then run MLFQ or other process that has minimum pass. If MLFQ scheduler is selected, run `mlfq_scheduler` function to run as MLFQ mode.

```c
// If "sp == 0", it means selected client is MLFQ scheduler
// Else, run other process that runs in stride mode
// and has lowest pass (minpass)
if(sp == 0) {
  mlfq_scheduler();

  // If there is no process, reset pass of whole MLFQ to 0
  if(procnum == 0)
    mlfqs.stride.pass = 0;

}else if((p=sp)){
  // Switch to chosen process.  It is the process's job
  // to release ptable.lock and then reacquire it
  // before jumping back to us.
  c->proc = p;
  switchuvm(p);
  p->state = RUNNING;

  swtch(&(c->scheduler), p->context);
  switchkvm();

  p->stride.pass += p->stride.stride;
  c->proc = 0;
}
```
When switching back to the scheduler, go back to the loop and calculate the minimum pass again.

#### void mlfq_scheduler(void)

In `mlfq_scheudler` function, instrucutions for priority boosting is located firstly.

```c
// Run priority boosting if totaltick equals `MLFQ_BOOSTING_FREQUENCY`
if (mlfqs.totaltick == MLFQ_BOOSTING_FREQUENCY){
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->state != RUNNABLE)
      continue;
    p->mlfq.lev = MLFQ_0;
    p->mlfq.priority = 0;
    p->mlfq.ticknum = 0;
  }
  mlfqs.hpriority = 0;
  mlfqs.totaltick = 0;
}
```

And similar to scheduler function, instructions for choosing process is located below. Atrribute `level` is first criteria for selecting, and in same level, `priority` is used secondly.

```c
// Maximum level is 2.
enum mlfqlev cur_mlfqlev = MLFQ_2;
int minpri = 1000000;
// For saving process to run
struct proc *sp = 0;
// Choose process by RR
for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
  if(p->state != RUNNABLE || p->schedmode != MLFQ_MODE)  
    continue;
    
  // Choose lowest queue (means highest priority) in all proccess
  // To forbid choosing multiple process,
  // run process that has `mininum priority` among same level
  if(p->mlfq.lev < cur_mlfqlev){
    cur_mlfqlev = p->mlfq.lev;
    minpri = p->mlfq.priority;
    sp = p;
    
  }else if(p->mlfq.lev == cur_mlfqlev && p->mlfq.priority < minpri){
    minpri = p->mlfq.priority;
    sp = p;
  }
}
```

And then run selected process. After running process, checks `ticknum` with  `allotment` to downgrade level, or checks with `quantum` to move backward to queue. (It means when If one quantum is not in the past, order have been remained.)

```c
 // If there a process to run
  if((p = sp)) {
    c->proc = p;
    switchuvm(p);
    p->state = RUNNING;
    p->isyield = 0;
 
    swtch(&(c->scheduler), p->context);
    switchkvm();
  
    // Increase ticknum of process and totaltick of MLFQ
    p->mlfq.ticknum++;
    mlfqs.totaltick++;
    c->proc = 0;
    
    // If ticknum of process exceeds allotment,
    // reduce it's priority (downgrade level)
    // Else if ticknum is greater than quantum,
    // set mlfq.priority to highest-value to move backward in current level
    // (similar logic to push_back() of queue ADT)
    switch(p->mlfq.lev) {
      case MLFQ_0 :
        if(p->mlfq.ticknum >= MLFQ_0_ALLOTMENT){
          p->mlfq.lev++;
          p->mlfq.ticknum = 0;
        }else if (p->mlfq.ticknum % MLFQ_0_QUANTUM == 0){
           p->mlfq.priority = ++mlfqs.hpriority;
        }
        break;
      case MLFQ_1 :
        if(p->mlfq.ticknum >= MLFQ_1_ALLOTMENT){
          p->mlfq.lev++;
          p->mlfq.ticknum = 0;
        }else if (p->mlfq.ticknum % MLFQ_1_QUANTUM == 0){
          p->mlfq.priority = ++mlfqs.hpriority;
        }
        break;
      case MLFQ_2 :
        if (p->mlfq.ticknum >= MLFQ_2_QUANTUM){
          p->mlfq.priority = ++mlfqs.hpriority;
        }
        break;
    }
  }    
  // Increase pass of whole mlfq,
  // then go back to schedule function,
  // and compare stride again
  mlfqs.stride.pass += mlfqs.stride.pass += (double)(100l / (double)(100 - mlfqs.totalcpu));
}
```

#### int set_cpu_share(int cpu_share)

If process calls `set_cpu_share`, its mode is transmited to `Stride` mode if there is remaining cpu share.

```c
struct proc *p = myproc();
acquire(&ptable.lock);

if(mlfqs.totalcpu + cpu_share > 100){
  release(&ptable.lock);
  return -1;
}
mlfqs.totalcpu += cpu_share;
   
p->schedmode = STRIDE_MODE;
p->stride.cpushare = cpu_share;
p->stride.stride = 100l / (double)cpu_share;
  
// Reset `pass` of all process using stride
for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
  if(p->state != RUNNABLE || p->schedmode != STRIDE_MODE)
    continue;
  p->stride.pass = 0;
}
mlfqs.stride.pass = 0;
release(&ptable.lock);
return 0;
```

#### static struct proc* allocproc(void)

Data in `stride` and `mlfq` are initialized in `allocproc` function.

```c
  p->stride.cpushare = 0;
  p->stride.pass = 0;
  p->stride.stride = 0;
  p->mlfq.lev = 0;
  p->mlfq.priority = 0;
  p->mlfq.ticknum = 0;
```