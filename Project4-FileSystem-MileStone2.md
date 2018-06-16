## Goal

Implement the `pread`, `pwrite` system call (Positional read & write).

`pread` and `pwrite` system call additionally gets the offset parameter to indicate the data offset of the file. 

- int pwrite(int fd, void* addr, int n, int **off**); 
- int pread(int fd, void* addr, int n, int **off**); 



## Implementation

#### sysfile.c

Firstly, new system calls are added to `sysfile.c`. `sys_pread` function gets 4 arguments(fd, addr, n, off) and and wraps `pfileread` function in file.c. Similarily, `sys_pwrite` function also gets 4 arguments and wraps `pfilewrite` function.

```c
int
sys_pread(void)
{
  struct file *f;
  int n;
  char *p;
  int off;

  if(argfd(0, 0, &f) < 0 || argint(2, &n) < 0 || argint(3, &off) < 0 || argptr(1, &p, n) < 0)
    return -1;
  return pfileread(f, p, n, off);
}

int
sys_pwrite(void)
{
  struct file *f;
  int n;
  char *p;
  int off;

  if(argfd(0, 0, &f) < 0 || argint(2, &n) < 0 || argint(3, &off) < 0 || argptr(1, &p, n) < 0)
    return -1;
  return pfilewrite(f, p, n, off);
}
```



#### file.c

`pfileread` function is similar with `fileread` function, but it gets additional `off` argument. Instead of using `p->off`, means file struct's offset value, it rather uses `off` given by parameter on calling `readi()`. And it also do NOT update offset in file struct after reading value. The line `off += r;` would be ignored after return the function.

```c
// Read from file f with given offset.
// The file offset is not changed.
int
pfileread(struct file *f, char *addr, int n, int off)
{
  int r;

  if(f->readable == 0)
    return -1;
  if(f->type == FD_PIPE)
    return piperead(f->pipe, addr, n);
  if(f->type == FD_INODE){
    ilock(f->ip);
    if((r = readi(f->ip, addr, off, n)) > 0)
      off += r;
    iunlock(f->ip);
    return r;
  }
  panic("fileread");
}
```

`pfilewrite` is similar with `filewrite` function, and also uses `off` argument instead of `p->off`. One more difference between `filewrite` is to call `writei` function, `pfilewrite` calls `writei2` instead of it.

```c
// Write to file f with given offset
// The file offset is not changed.
int
pfilewrite(struct file *f, char *addr, int n, int off)
{
  int r;

  if(f->writable == 0)
    return -1;
  if(f->type == FD_PIPE)
    return pipewrite(f->pipe, addr, n);
  if(f->type == FD_INODE){
    int max = ((MAXOPBLOCKS-1-1-2) / 2) * 512;
    int i = 0;
    while(i < n){
      int n1 = n - i;
      if(n1 > max)
        n1 = max;

      begin_op();
      ilock(f->ip);
      // Use 'writei2' for tolerant-wrting
      if ((r = writei2(f->ip, addr + i, off, n1)) > 0)
        off += r;
      iunlock(f->ip);
      end_op();

      if(r < 0)
        break;
      if(r != n1)
        panic("short filewrite");
      i += r;
    }
    return i == n ? n : -1;
  }
  panic("filewrite");
}
```



#### fs.c

`filewrite` calls `writei` to write data on block. But there is a problem when calling `writei` on `pfilewrite`, because threre is no guarantee that `pwrite` is called by correct order. Parameter `off` can be given greater than current `size` of file, and that throws a error. So `pfilewrite` calls another function `writei2`, instead of  `writei`, to be tolerant from error that offset is greater than size of file.

It grows file's size if offset is over than sz. Now the file can be writen by given offset, and parallel writing can be done correctly if offset-setting is right.

```c
// Write data to inode with auto scaling (tolerant from offset over than sz)
// Caller must hold ip->lock.
int
writei2(struct inode *ip, char *src, uint off, uint n)
{
  uint tot, m;
  struct buf *bp;

  if(ip->type == T_DEV){
    if(ip->major < 0 || ip->major >= NDEV || !devsw[ip->major].write)
      return -1;
    return devsw[ip->major].write(ip, src, n);
  }

  if(off + n < off)
    return -1;
  if(off + n > MAXFILE*BSIZE)
    return -1;

  // Pre-update inode
  if(off + n > ip->size){
    ip->size = off + n;
    iupdate(ip);
  }

  for(tot=0; tot<n; tot+=m, off+=m, src+=m){
    bp = bread(ip->dev, bmap(ip, off/BSIZE));
    m = min(n - tot, BSIZE - off%BSIZE);
    memmove(bp->data + off%BSIZE, src, m);
    log_write(bp);
    brelse(bp);
  }
  return n;
}
```



## Test codes for pwrite & pread

I write simple code for testing `pwrite` and `pread` working by 10 threads with 1.6MB file. Each thread has unique range of starting & ending offset, and do writing & reading in parallel.

Also I uploaded this code to piazza, to let others use this test file.

```c
#include "types.h"
#include "stat.h"
#include "user.h"
#include "fs.h"
#include "fcntl.h"

#define NUM_THREAD       10
#define FILESIZE         (1600*1024)  // 1.6 MB
#define BUFSIZE          512
#define FSIZE_PER_THREAD ((FILESIZE) / (NUM_THREAD))

char *filepath = "myfile";
int fd; // Shared among threads

void pwritetest();
void preadtest();

int
main(int argc, char *argv[])
{
  // pwrite test
  printf(1, "1. Start pwrite test\n");
  pwritetest();
  printf(1, "Finished\n");
  
  // pread test
  printf(1, "2. Start pread test\n");
  preadtest();
  printf(1, "Finished\n");

  exit();
}


void
pwritetestmain(void *arg)
{
  int tid = (int) arg;
  int r, i, off;
  char data[BUFSIZE];

  int start = FSIZE_PER_THREAD * tid;
  int end = start + FSIZE_PER_THREAD;

  for(i = 0; i < BUFSIZE; i++)
    data[i] = (tid + i) % 128;

  printf(1, "Thread #%d is writing (%d ~ %d)\n", tid, start, end);
  
  for(off = start; off < end; off+=BUFSIZE){
    if ((off / BUFSIZE) % 300 == 0){
      printf(1, "Thread %d: %d bytes written\n", tid, off - start);
    }
    if ((r = pwrite(fd, data, sizeof(data), off)) != sizeof(data)){
      printf(1, "pwrite returned %d : failed\n", r);
      exit();
    }
  }

  printf(1, "Thread %d: writing finished\n", tid);
  thread_exit((void *)0);
}

void
pwritetest()
{
  thread_t threads[NUM_THREAD];
  int i;
  void* retval;
  
  // Open file (file is shared among thread)
  fd = open(filepath, O_CREATE | O_RDWR);

  for(i = 0; i < NUM_THREAD; i++){
    if(thread_create(&threads[i], pwritetestmain, (void*)i) != 0){
      printf(1, "panic at thread_create\n");
      close(fd);
      return;
    }
  }

  for (i = 0; i < NUM_THREAD; i++){
    if (thread_join(threads[i], &retval) != 0){
      printf(1, "panic at thread_join\n");
      close(fd);
      return; 
    }
  }
  close(fd);
}

void
preadtestmain(void *arg)
{
  int tid = (int) arg;
  int r, off, i;
  char buf[BUFSIZE];
  
  int start = FSIZE_PER_THREAD * tid;
  int end = start + FSIZE_PER_THREAD;

  printf(1, "Thread #%d is reading (%d ~ %d)\n", tid, start, end);
  
  for(off = start; off < end; off+=BUFSIZE){
    if ((r = pread(fd, buf, sizeof(buf), off)) != sizeof(buf)){
      printf(1, "pread returned %d : failed\n", r);
      exit();
    }
    for (i = 0; i < BUFSIZE; i++) {
      if (buf[i] != (tid + i) % 128) {
        printf(1, "data inconsistency detected\n");
        exit();
      }
    }
  }
  thread_exit((void *)0);
}

void
preadtest()
{
  thread_t threads[NUM_THREAD];
  int i;
  void* retval;
  
  // Open file (file is shared among thread)
  fd = open(filepath, O_RDONLY);

  for(i = 0; i < NUM_THREAD; i++){
    if(thread_create(&threads[i], preadtestmain, (void*)i) != 0){
      printf(1, "panic at thread_create\n");
      close(fd);
      return;
    }
  }

  for (i = 0; i < NUM_THREAD; i++){
    if (thread_join(threads[i], &retval) != 0){
      printf(1, "panic at thread_join\n");
      close(fd);
      return; 
    }
  }
  close(fd);
}
```

