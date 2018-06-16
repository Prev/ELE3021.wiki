# Designs

### proc 구조체의 범용적 이용

본래 `proc` 구조체 아래에 `thread` 구조체의 배열을 두어, 하나의 프로세스가 여러 개의 쓰레드를 소유하는 형식으로 개발하고자 하였으나, 프로세스 기반으로 이루어진 기존 `xv6`를 쓰레드 기반으로 바꾸기에는 상당한 문제가 있을 것으로 간주되어, **결국 `proc` 구조체를 그대로 두고 인스턴스마다 `flag`를 두어 일반 프로세스인지 LWP(쓰레드)인지를 구분하기로 하였다.**

이 시스템에서 일반 프로세스는 `master`라고 부르며, 프로세스가 아닌 pthread는 `slave`라고 부른다. `master`는 `slave`를 0개 이상 소유한다. 이 문서에서는 쓰레드를 보다 정확히 표현하기 위해 slave 쓰레드, 혹은 slave라고 부를 것이다.

모든 `proc` 인스턴스가 `proc` 구조체의 모든 데이터를 사용하지는 않는다. 쓰레드가 아닌 프로세스 단위로 가져야 하는 데이터는 master만 가지고 있고, 종속 관계를 표현하기 위한 데이터는 slave만 가지고 있다.



### master의 역할

`master` 없이 프로세스 단위로 가져야 하는 경우에, 그저 같은 pid를 갖는 모든 `proc` 인스턴스를 찾아 업데이트 해주어도 구현이 가능하기는 하다. 하지만 `master`를 따로 두어 데이터가 수정되었을 때, 같은 `pid`를 갖는 모든 쓰레드의 값을 수정 하지 않도록 구현하였다. 이를 통해 프로세스 단위로 가져야 하는 데이터는 `master`만 소유하며, `slave`는 가지지 않는다.

또한 기존 프로세스 구조에서 `parent`의 역할 중 일부를 master가 대신하기도 한다. 대표적인 예시가 리소스를 clean-up 하는 작업이다. 기존 프로세스 기반의 시스템에서는 parent가 자식을 wait하고, 자식이 종료되면 자식이 가지고 있던 리소스를 parent가 정리하는 구조를 가졌었다. 부모가 먼저 죽은 경우에는 `initproc`을 parent로 설정해 initproc이 해당 자식 프로세스를 정리 하는 방식으로 항상 부모가 자식을 정리한다. 쓰레드도 `proc` struct를 이용하므로 부모 프로세스와 유사한 누군가가 자원을 정리해주어야 했는데, 해당 시스템에서는 `master`가 그 역할을 수행한다.

위 같은 방법을 쓰지 않고 쓰레드의 리소스를 정리하는 책임을 기존의 부모(pid=1)에게 이행 할 경우 문제가 발생할 수 있는데, 기본적으로 부모 프로세스(pid=1)는 자식이 하나일 경우를 가정해서 wait을 한 번만 호출 할 것이다. 그러므로 pid=2인 프로세스는 여러 개인 반면에 정리되는 프로세스/쓰레드는 오직 하나인 상황이 발생할 수 있다. 

![hierarchy1](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2015004857/uploads/8e745d569a1f4e9aa8c7157778c936e3/hierarchy1.png)

그러므로 쓰레드의 자원을 정리하는 책임은 부모(pid=1)가 아닌 `master`에게 두도록 하였다. `master`는 zombie가 되기 전에 항상 `slave`에 대한 자원 정리를 먼저 끝낸다. 이후 모든 slave 정리가 끝난 뒤에야 자신을 정리하고 부모 프로세스(pid=1)를 깨우게 된다. 


![hierarchy2](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2015004857/uploads/513f55de16c48152e3dc81b2d3cb8b2d/hierarchy2.png)


### 메모리 구조

xv6에서는 메모리 가상화가 구현되어 있으며, 메모리를 할당받거나 반납하는 등의 작업을 위해 `vm.c`에 작성된 함수를 사용하게 된다. 메모리 주소는 프로세스마다 가상화되는데, xv6에서는 단순하게 0번 주소부터 `sz`까지 메모리를 사용한다. 새로운 heap 영역을 할당받기 위해서는 `growproc` 함수를 통해 sz를 키우고, 그 주소를 쓰는 방식으로 구현되어 있다.

문제는 쓰레드를 추가하면서 발생하는데, 쓰레드는 각각 별개의 stack 영역을 가져야 한다. 현재 xv6에서는 메모리 내에 stack, heap, data 등의 영역이 완전하게 구분되어 있지는 않기고, 각각 영역에 새로운 메모리 주소를 할당 받는 함수가 일절 없기에 결국 `vm.c` 와 `kalloc.c`에 존재하는 함수로 쓰레드를 위한 메모리 영역을 제공하여야 했다.

결국 자체적으로 메모리 주소를 공용 heap부분과 쓰레드를 위한 stack 영역으로 나누거나, 혹은 메모리 영역별로 해당 영역이 어디서 사용되고 있어야 하는지를 저장해야 했는데, 후자를 택했다.


![mem1](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2015004857/uploads/5a153426a0ff4a7c30df39a810cb09ec/mem1.png)



현재 구조는 위 사진처럼 heap과 stack의 구분 없이 계속 영역을 확장해내가며 커지는 구조이다. 추가적인 메모리를 할당만 받는다면 이런식으로 무한정 `sz`를 증가되지만, 쓰레드가 종료되어 메모리 영역이 반납 될 경우 더 효율적으로 동작한게끔 처리를 하였다. 아래 사진과 같다.

![mem2](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2015004857/uploads/0b7c4cb11e4725941162239c971e4783/mem2.png)

현 시스템에선 새로운 쓰레드가 생성되었을 때 **빈 공간**이 있다면 그 공간을 사용하고, 빈 공간이 없을 때에만 `sz`를 증가시킨다. 그러므로 쓰레드 생성/삭제가 반복하여 동작하는 경우에도 효율적으로 동작하게 된다. 단, heap의 추가적인 할당은 항상 위로만 추가되는데, 이는 할당받는 크기가 thread stack과 달리 고정되어 있지 않기 때문이다.

다만 지금과 같은 구조에서는 heap을 줄이는 작업은 정상적으로 동작하지 않을 수 있다. (Thread Stack 영역을 지워버릴 수 있다) 이 문제를 해결하기 위해서는 Stack 영역과 Heap영역을 양 끝에서 서로 증가하게끔 나누어 해결 할 수 있을 것으로 보이나, 이를 구현하기 위해서는 vm.c 의 함수 상당수를 수정하거나 삭제하여야 했음에 반해 시간이 부족하여 구현하지 못하였다.



### 쓰레드 종료와 자원 정리

항상 쓰레드가 먼저 종료하고, 이후에 master가 `exit()`을 호출하면 문제가 발생하지는 않는다. 다만 모든 slave가 종료되기 전에 master가 종료되면 문제가 발생할 수 있다.

또 System call의 상당수가 `exit`과 연관되어 있는데 (exit, kill, fork, exec 등), `xv6`에서는 어떤 프로세스가 다른 프로세스를 직접 죽이는 방법 대신, `killed`라는 flag를 두어 이 변수가 1이면 그 프로세스에 차례가 넘어왔을 때 자신이 `exit`을 호출해서 ZOMBIE가 되고, 이후 parent가 이 프로세스의 리소스를 정리하는 방식으로 동작한다.

문제는 쓰레드를 지원하면서인데, 하나의 LWP가 `exit()`을 실행하거나 `kill() ` 함수에 의해서 죽어야 하는 상황이 놓였을 때, 하나의 프로세스만 죽는 것이 아닌, 같은 pid를 가진 모든 쓰레드가 죽어야 했다. 하지만 어떤 프로세스에서 다른 프로세스를 함부로 죽이기 어려웠고, 자원 정리 같은 문제도 있었다. 즉, 누군가가 반드시 쓰레드를 죽여주거나, 자원을 정리해주어야 했다. 그래서 <u>"무조건 master는 모든 slave가 정리 된 이후에만 ZOMBIE가 된다"</u>라는 정책을 세웠고, 그 이전까지는 `master`가 slave를 기다리게 하여 어떤 상황에도 자원이 올바르게 정리되게끔 하도록 강제하였다.

어떤 slave가 exit()을 호출 (killed=1이 되면) 아래와 같은 순서로 LWP가 정리되게 된다.

![exit_flow](https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2015004857/uploads/4de54b213f6c300979a404578eb61af6/exit_flow.png)

구체적으로는 아래와 같은 순서로 작동한다. 

1. Slave가 exit()을 호출하면 자원을 정리하고 ZOMBIE가 된다. Master에게 killed=1로 설정을 하고, 깨운다.
2. Master의 차례가 되었을 때 slave들을 조사하는데, slave가 이미 ZOMBIE라면 자원을 정리한다. 그렇지 않으면 killed=1로 설정해준다.
3. 또 다른 slave의 차례가 왔을 때 자원을 정리하고 ZOMBIE가 된다. master에게 killed=1로 설정을 하고(이미 killed=1이긴 한 상태), 깨운다.
4. 다시 master의 차례가 왔을 때 slave들을 조사하는데, slave가 이미 ZOMBIE라면 자원을 정리한다. 모든 slave가 정리되었다면 자신의 자원을 정리하고 ZOMBIE가 된다.

이를 정리하자면 다음과 같다.

- **Slave의 경우**: 자원을 정리하고 ZOMBIE가 된다. Master의 killed을 1로 바꾸고, 깨운다.
- **Master의 경우**: 자신의 Slave들을 본다. Slave가 이미 ZOMBIE라면 자원을 정리한다. 그렇지 않으면 killed=1로 설정해준다. 모든 slave가 정리되었다면 그제서야 자신의 자원을 정리하고 ZOMBIE가 된다.



<br><br>
# Data Structure & Definitions

### proc.h

```c
struct proc{
  (...)
        
  int tid;                     // Thread id (0 if this is not slave thread)
  struct proc *master;         // Master thread of this process
  void* tmp_retval;            // Temporally saved return-value of thread
    
  uint vabase;                 // Base of virtual address (Base of normal process is 0, but slave thread has special base addr)
  struct blankvm blankvm;      // Currently blanks of memory space of "master" thread's (slave do NOT use this)
}


// When thread is cleaned up, its memeory spaces is saved to blankvm of master's
// so that new thread could use memory space in blankvm, not by growing sz of master
struct blankvm {
  uint data[NPROC];
  int size;
};
```

`proc ` 구조체에 몇 가지 속성이 추가되었다. `tid`는 쓰레드 ID로, pid와 비슷한 역할을 한다. 기본 값은 `0`이며, 0은 쓰레드가 아닌 일반 프로세스(master)를 의미한다. 한 프로세스에서 생성된 쓰레드들은 같은 `pid`를 갖기에 pid는 더 이상 고유 값이 아니며, tid와 함께 찾아야 한다. 단, `tid` 프로세스마다 맨 처음 생겨난 쓰레드가 1의 tid를 갖는 것은 아니다. nexttid는 글로벌로 관리된다.

`master` 속성은 현재 `proc` 인스턴스가 slave 쓰레드일 경우에만 사용되며, 자신을 소유하고 있는 master를 가르킨다. `tmp_retval`는 `thread_exit()`에서 반환하려는 결과 값을 임시적으로 저장할 때 쓰는 변수이다. `master`가 `thread_join()`을 호출 할 때 이 값을 넘겨준다.

`vabase` 속성은 slave 쓰레드의 stack address의 base를 의미한다. 이후에 해당 slave 쓰레드가 종료되었을 때, 사용했던 stack 영역을 deallocate하기 위해서 저장해둔다. [메모리 구조](#메모리-구조)에서 설명했던 <u>메모리의 어떤 부분이 어떻게 사용되고 있는가</u>를 저장하는 변수가 이 부분이다

`blankvm`은 master에서만 사용하며, "0 ~ sz"까지의 메모리 영역 중 비어있는 공간을 나타낸다. 메모리 구조에서 설명했던 빈 공간을 의미하는 변수이며, queue처럼 사용되나, stack으로 구현되어 있다. 쓰레드를 생성할 때 만약 해당 큐가 비어있다면 sz를 늘리고 늘린 영역만큼 쓰레드에게 할당하며, 큐가 비어있지 않다면 하나를 pop하여 그 영역을 할당해준다. 쓰레드의 자원이 회수 될 때에는 반대로 큐에 기존 쓰레드가 사용하던 영역을 추가해준다.

```python
# on thread_create
if que is empty:
    thread_stack.vabase <- allocate(sz ~ sz+PGSIZE)
    sz += PGSIZE
else:
    idx <- pop(que)
    thread_stack.vabase <- allocate(idx ~ idx_PGSIZE)
    
# on thread_cleanup
que.push(thread_stack.vabase)
```





### types.h

```c
typedef uint thread_t;
```

thread_t는 양수의 값을 가지므로 unit로 정의하였다.



### defs.h

```c
int             thread_create(thread_t* thread, void* (*start_routine)(void*), void* arg);           
void            thread_exit(void* retval);
int             thread_join(thread_t thread, void** retval);
void            kill_except(int, struct proc*);
void            wakeup_except(int, struct proc*);
```

5개의 함수가 추가되었다. `thread_create`, `thread_exit`, `thread_join`는 각각 명세서대로 쓰레드를 생성하고, 종료하고, 기다리는 기능을 한다. `kill_except`와 `wakeup_except`는 exec에서 사용되는 특수한 함수이다. 이후 exec 부분에서 더 자세히 설명 할 것이다.



<br><br><br><br>
# Implementation Details

대부분의 코드는 `proc.c`에 추가 작성되었다.

```c
28. int nexttid = 1;
```

nextpid와 비슷하게 nexttid가 추가되었다. 고유한 `tid` 값을 만들기 위해 사용된다.



### pinit

```c
p->tid = 0;
p->master = 0;
...
memset(&p->blankvm, 0, sizeof p->blankvm);
```

Thread와 관련된 변수들을 초기화해준다.



### thread_create

`fork()` 함수와 매우 유사하게 구현되었다. 다만 차이는 `proc` 구조체를 설정해줌에 있어서 쓰레드에 맞춰서 해준다는 점과, 메모리를 공유한다는데 있다.

```c
834. --nextpid;

837. np->master = master;
838. np->pid = master->pid;
839. np->tid = nexttid++;
```

LWP끼리는 `pid`를 공유한다. 대신에 `tid`를 갖는다.

```c
844.
// If there is blank memory on process, use it.
// Else, grow vm and give new thread memory located at the top
if(master->blankvm.size){
  vabase = master->blankvm.data[--master->blankvm.size]; // Pop on stack

}else{
  vabase = master->sz;
  master->sz += 2*PGSIZE;
}

// Allocate two pages for current thread.
// Make the first inaccessible. Use the second as the user stack for new thread
if((sz = allocuvm(pgdir, vabase, vabase + 2*PGSIZE)) == 0){
  np->state = UNUSED;  
  return -1;
}
```

[proc.h](#proch) 에서 설명했던 부분이다. 어떤 영역에서 메모리를 할당할지를 정하고, 그 영역만큼 새로 vm을 할당받는다.

```c
np->schedmode = master->schedmode;

if(np->schedmode == STRIDE_MODE){
  np->stride.cpu_share = master->stride.cpu_share;
  reset_strides();
}
```

스케줄링 방식 또한 master에게 승계받아야 한다. 만약 `stride` 스케줄링을 사용하고 있었다면, stride를 사용하는 모든 프로세스의 값을 초기화해주어야 한다. (reset_strides)



```c

sp = sz - 4;
*((uint*)sp) = (uint)arg; // argument
sp -= 4;
*((uint*)sp) = 0xffffffff; // fake return PC

np->pgdir = pgdir;
np->vabase = vabase;
np->sz = sz;
np->tf->eip = (uint)start_routine; // entry point of this thread
np->tf->esp = sp; // set stack pointer
```

`fork()`와 유사하게 argument와 return PC를 지정해준 후, 메모리 관련 변수와 `tf`를 설정해준다. 이 때 `tf->eip`는 인자로 지정해준 `start_routine`로 설정해주어야 쓰레드가 해당 함수에서 시작할 수 있다. 마찬가지로 `tf->eip`는 열심히 만들어주었던 쓰레드 전용 stack 영역을 가르키는 포인터로 설정해준다.



### thread_exit

`exit()` 함수와 매우 유사하게 동작한다. 다만 `parent`를 깨우는 것이 아니라, `master`를 깨운다.

```c
// Terminate the thread
// Return value will be passed when calling thread_join by master process
// Similar logic to `exit()` function 
void 
thread_exit(void* retval)
{
  struct proc *curproc = myproc();
  int fd;

  // Close all open files.
  for(fd = 0; fd < NOFILE; fd++){
    if(curproc->ofile[fd]){
      fileclose(curproc->ofile[fd]);
      curproc->ofile[fd] = 0;
    }
  }

  begin_op();
  iput(curproc->cwd);
  end_op();
  curproc->cwd = 0;

  acquire(&ptable.lock);
  
  // Save retval temporarily
  curproc->tmp_retval = retval;

  // Master process might be sleeping in wait().
  wakeup1(curproc->master);

  // Jump into the scheduler, never to return.
  curproc->state = ZOMBIE;
  sched();
  panic("zombie exit");
}
```



### thread_join

`wait()` 함수와 마찬가지로 유사하다. 자식 프로세스를 기다리는 대신 slave 쓰레드를 기다린다는 것 정도의 차이가 있다. Slave 쓰레드의 리소스를 정리하는 함수는 이 함수 이외에서도 사용되므로 `cleanup_thread()`로 분리되어있다.

```c

// Wait for the thread to exit. If that thread
// has already terminated, then returns immediately.
// Also cleaning up the resources allocated to the thread
// such as a page table, allocated memories and stacks.
int
thread_join(thread_t thread, void** retval)
{
  struct proc *p;
  struct proc *curproc = myproc();
  
  // Slave thread cannot call thread_join
  if(curproc->master != 0){
    return -1;
  }

  acquire(&ptable.lock);
  for(;;){
    // Scan through table looking for exited slave threads.
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->tid != thread)
        continue;
      
      // Only master of the slave thread can call thread_join
      if(p->master != curproc){
        release(&ptable.lock);
        return -1;
      }

      if(p->state == ZOMBIE){
        // Found one.
        *retval = p->tmp_retval;
        cleanup_thread(p);

        release(&ptable.lock);
        return 0;
      }
    }

    if(curproc->killed){
      release(&ptable.lock);
      return -1;
    }
    // Wait for slave thread to exit.  (See wakeup1 call in proc_exit.)
    sleep(curproc, &ptable.lock);  //DOC: wait-sleep
  }
}
```

### cleanup_thread

```c
// Clean up resources of the thread.
// Announce to master that area used by this thread
// is currently blank so other could use it.
// The ptable lock must be held.
void
cleanup_thread(struct proc *p)
{
  kfree(p->kstack);
  p->kstack = 0;

  p->master->blankvm.data[p->master->blankvm.size++] = p->vabase;

  p->pid = 0;
  p->parent = 0;
  p->master = 0;
  p->name[0] = 0;
  p->killed = 0;
  p->state = UNUSED;

  // Deallocate memory area of this thread
  deallocuvm(p->pgdir, p->sz, p->vabase);
}
```

쓰레드가 사용하고 있던 메모리를 정리하고, 변수를 초기화 해준다. 또 master에게 자신이 사용하고 있던 공간을 알려준다. (`blankvm`에 추가)



---

### exit

[쓰레드 종료와 자원 정리](#쓰레드-종료와-자원-정리) 부분에서 정리했던 내용이 구현되어 있다. 파일을 닫는 등 일부 자원을 종료하기에 앞서서, master의 경우 slave가 모두 정리되었는지에 대한 확인이 필요하다.

```c
279:
// If curproc is master process and there is slave alive,
// wait until all slaves are killed
if(curproc->tid == 0){
  acquire(&ptable.lock);

  for(;;){
    slavecnt = 0;
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->master == curproc){
        // If slave thread is already zombie, clean-up it
        // Else, kill slave and wait for it
        if(p->state == ZOMBIE){
          cleanup_thread(p);

        }else{
          slavecnt++;
          p->killed = 1;
          wakeup1(p);
        }
      }
    }
    if(slavecnt == 0){
      release(&ptable.lock);
      break;
    }
    // Wait for slaves to exit.  (See wakeup1 call in proc_exit.)
    sleep(curproc, &ptable.lock);
  }
}
```

`slavecnt`가 현재 몇 개의 slave가 남아있는지를 보는 변수로, 0이면 무한 루프를 빠져나오고, 그렇지 않으면 `sleep`을 통해 slave가 정리되기를 기다리게 된다.

```c
322:
if(curproc->tid == 0){
  // Parent might be sleeping in wait().
  wakeup1(curproc->parent);
 
  // Reset data of stride on exit only proc is master
  mlfqs.totalcpu -= curproc->stride.cpu_share;

}else{
  // If master is alive
  if(curproc->master != 0){
    curproc->master->killed = 1;
    wakeup1(curproc->master);
  }
}

// Pass abandoned children to init.
for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
  if(p->parent == curproc){
    p->parent = initproc;
    if(p->state == ZOMBIE)
      wakeup1(initproc);
  }
}
```

이후 파일 등 일부 자원을 정리하고 ZOMBIE가 되기 전 위 코드가 추가되는데, master 프로세스(tid==0)일 경우 기존처럼 `parent`를 깨우고 zombie를 initproc에게 넘겨준다. Slave일 경우 master에게 killed 처리를 하고 깨워서 다시 master로 하여금 모든 slave가 정리되었는지를 확인하게 한다.

### kill

현재 구조는 같은 pid 중 어떤 프로세스가 killed=1 처리가 되어도 이에 연결된 모든 쓰레드가 같이 죽도록 `exit()`함수 내부에서 구현되어있다. 그러므로 `kill` 함수에서는 master 프로세스만 killed flag를 주어 이후 연쇄적으로 다른 LWP가 정리되게 된다.

```c
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid && p->tid == 0){
      p->killed = 1;
      // Wake process from sleep if necessary.
      if(p->state == SLEEPING)
        p->state = RUNNABLE;
      release(&ptable.lock);
      return 0;
    }
  }
```





---

### exec (exec.c)

`exec()` 도 `exit`와 연루되어있다. 한 LWP가 exit을 실행하면 다른 모든 LWP가 정리되어야 하는데, 이 때 `exec()`를 호출한 LWP만 살아남고 같은 pid를 가진 다른 쓰레드/프로세스는 종료되어야 한다.

```c
23:
  // If curproc is slave thread, inherit parent and promote to master
  if(curproc->master){
    curproc->parent = curproc->master->parent;
    curproc->master = 0;
    oldtid = curproc->tid;
    curproc->tid = 0;
  }
  kill_except(curproc->pid, curproc);


115:  
  if(oldtid == 0)
    freevm(oldpgdir);

  wakeup_except(curproc->pid, curproc);
  return 0;
```

위는 exec.c의 코드로,  새로운 프로그램을 로드하기 전에 같은 pid를 가진 다른 proc들을 죽이는 코드(`kill_except`)가 추가되었다. 단, 이를 깨우는 과정 (`wakeup_except`)은 로드가 완료되고 나서 진행되는데, 이는 `exec`가 끝나기 전에 이 프로세스가 가지고 있던 자원이 해제되는 등의 문제를 방지하기 위함이다.

현재 프로세스가 slave라면, 우선 master의 부모를 상속받아야 하며, 더 이상 slave처럼 동작하지 않고 master처럼 동작하기 위해서 이와 관련된 변수를 재설정 해주어야 한다.



##### kill_except (proc.c)

pid를 가진 다른 proc들을 죽이는 함수가 이 함수이며, 정확히는 killed flag만 1로 설정해주고 우선 재운다.

```c
// Called by `exec()` function.
// Search process with given pid, set killed 1 to
// all processes(and threads) that's pid is given pid,
// except for one process.
void
kill_except(int pid, struct proc* except)
{
  struct proc *p;

  acquire(&ptable.lock);

  if(myproc()->killed){
    release(&ptable.lock);
    return;
  }
  
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if (p->pid == pid && p != except){
      p->killed = 1;
      p->chan = 0;
      p->state = SLEEPING;
    }
  }
  release(&ptable.lock);
}
```

##### wakeup_except (proc.c)

exec 실행이 모두 끝난 후 위에서 flag를 줬던 쓰레드를 모두 깨워서 자원이 정리되게끔 한다. 이 때 정리하는 쓰레드/프로세스 중에 master가 있을 수 있는데, 원래 master는 parent 프로세스가 정리하지만 exec를 호출한 slave(`except` 인자)가 부모를 상속 받아 버리기에, master는 부모를 잃어버리는 상태가 된다. 이를 방지하고자 master의 parent는 이 exec를 실행하는 slave(`except` 인자)로 새로 설정하고, 그 쓰레드가 이 master를 처리하도록 한다.

```c
/// Called by `exec()` function.
// Search process with given pid, and wake up
// all processes(and threads) that's pid is given pid,
// except for one process. They might call exit() this time
void
wakeup_except(int pid, struct proc* except)
{
  struct proc *p;
  int havekids;

  acquire(&ptable.lock);
  havekids = 0;

  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if (p->pid == pid && p != except){
      p->state = RUNNABLE;

      // Process `except` inherits original process,
      // so collector of this process should be `except` proc
      if(p->parent){
        p->parent = except;
        havekids = 1;
      }
    }
  }
  release(&ptable.lock);

  if(havekids)
    wait();
}
```

이 때 exec를 호출 한 쓰레드가 `exit()` 함수에서 같이 제거되지 않냐는 의구심을 가질 수 있는데, exit함수에서는 pid를 바탕으로 제거하지 않고 `master` 포인터를 바탕으로 master-slave 관계로 엮인 쓰레드들을 연쇄적으로 제거한다. `except`으로 넘어온 proc은 master 포인터가 지워졌으므로 정리되지 않는다.



---

### fork

쓰레드도 `proc` 구조체를 쓰고 별개의 프로세스처럼 취급되기에 `fork`는 간단하게 구현된다. 또한 모든 쓰레드(slave)를 포함한 가 `exit()`함수를 거쳐가며 orphan(고아)처리도 해주기에, 부가적으로 작성해야 할 코드는 거의 없다. 다만 메모리 복사 시, slave는 `master`의 `sz`에 의존함으로 이에 대한 분기 처리는 필요하다.

```c
227:
  // Cause memory spaces is managed on master thread,
  // use master's sz on slave's thread
  if(curproc->tid > 0){
    np->pgdir = copyuvm(curproc->pgdir, curproc->master->sz);
  }else{
    np->pgdir = copyuvm(curproc->pgdir, curproc->sz);
  }
```



### growproc

[메모리 구조](#메모리-구조)에서 설명했듯 heap에 대한 정보는 `master`만이 갖고있다. 이에 대한 처리가 추가되었으며, 기존에는 성공시 0을 반환하던 것과는 달리 race condition 처리를 위해 성공 시 기존의 `sz`를 반환한다 (`oldsz`).

```c
// Grow current process's memory by n bytes.
// Return old size on success, -1 on failure.
int
growproc(int n)
{
  uint sz, oldsz;
  struct proc *curproc = myproc();
  struct proc *p;

  acquire(&ptable.lock);

  // Grow up master's size if current process is thread
  p = (curproc->master) ? curproc->master : curproc;

  sz = p->sz;
  oldsz = sz;
  if(n > 0){
    if((sz = allocuvm(curproc->pgdir, sz, sz + n)) == 0)
      goto bad;
  } else if(n < 0){
    if((sz = deallocuvm(curproc->pgdir, sz, sz + n)) == 0)
      goto bad;
  }
  p->sz = sz;
  release(&ptable.lock);

  switchuvm(curproc);
  return oldsz;

bad:
  release(&ptable.lock);
  return -1;
}
```



### sbrk (sysproc.c)

이에 따라 system call도 수정되었다.

```c
int
sys_sbrk(void)
{
  int addr;
  int n;

  if(argint(0, &n) < 0)
    return -1;
  //addr = myproc()->sz;
  if((addr = growproc(n)) < 0)
    return -1;
  return addr;
}
```



---

다음으로는 스케줄링에 대한 호환성이다. 쓰레드 생성시  `master`의 설정을 복사하기에 이제 변경시의 처리만 진행하면 된다.

### set_cpu_share

먼저 `stride`로의 전환을 해주는 함수인 `set_cpu_share()`에서 해당 프로세스만 수정해주던 것을 같은 pid를 가진 모든 쓰레드의 데이터를 변경해주도록 수정하였다.

```c
// Inquires to obtain cpu share (%)
int
set_cpu_share(int cpu_share)
{
  struct proc *curproc = myproc();
  struct proc *p;

  acquire(&ptable.lock);

  if(mlfqs.totalcpu + cpu_share > 100 - MLFQ_MIN_PORTION){
    release(&ptable.lock);
    return -1;
  }

  mlfqs.totalcpu += cpu_share;

  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == curproc->pid){
      p->schedmode = STRIDE_MODE;
      p->stride.cpu_share = cpu_share;
      // stride.stride is not set in here.
      // It is calculated in `getstride` function every time when it is used.
    }
  }
  reset_strides();

  release(&ptable.lock);
  return 0;
}
```

다만 `stride` 자체는 여기서 설정되지 않는데, 왜냐면 쓰레드의 개수가 stride에 영향을 끼치기 때문이다.



### getstride

고로 stride를 계산하는 함수가 별개로 빠지게 되었으며 아래와 같이 동작하게 된다.

```c
// Get current stride of given process.
// The ptable lock must be held.
double
getstride(struct proc* sp)
{
  struct proc *p;
  int numthreads = 0;

  if(sp->schedmode != STRIDE_MODE)
    panic("getstride");

  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == sp->pid)
      numthreads++;
  }

  return 100l / (double)sp->stride.cpu_share / numthreads;
}
```



### scheduler

쓰레드도 `proc` 구조체 기반으로 동작함으로 큰 수정이 필요하지 않으며, 기존에 stride를 변수로 더하던 것을 함수로 더하는 방식으로만 수정하면 된다.

```c
575:
      swtch(&(c->scheduler), p->context);
      switchkvm();
      
      p->stride.pass += getstride(p);
      c->proc = 0;
```

