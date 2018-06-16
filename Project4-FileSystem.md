## Goal

Expand the maximum size of file.

Currently `xv6` only supports direct block and single indirect block, so I need to implement double & triple indirect blocks to increase the capacity of the file.

## Design

On `xv6`, there are **13** data address blocks, 12 are direct blocks, and one is single indirect block. I need to support at least 64 Mbytes, so triple indirect block is needed. I will remove 2 blocks of direct blocks and make one double address block, and one triple address block.



## Data Structure & Definitions

#### fs.h

Reduce `NDIRECT` from 12 to 10, for adding one double address block and one triple address block. `NDINDIRECT` means size of *double* indirect block, and `NTINDIRECT` means size of *triple* indirect block.

```c
#define NDIRECT 10
#define NINDIRECT (BSIZE / sizeof(uint))
#define NDINDIRECT (NINDIRECT * NINDIRECT)
#define NTINDIRECT (NDINDIRECT * NINDIRECT)
#define MAXFILE (NDIRECT + NINDIRECT + NDINDIRECT + NTINDIRECT)

// On-disk inode structure
struct dinode {
  short type;           // File type
  short major;          // Major device number (T_DEV only)
  short minor;          // Minor device number (T_DEV only)
  short nlink;          // Number of links to inode in file system
  uint size;            // Size of file (bytes)
  uint addrs[NDIRECT+3];   // Data block addresses
};
```

#### file.h

Likewise, `addrs` attribute of `inode` in `file.h` should reflect the change of const `NDIRECT`.

```c
struct inode {
  (...)
  uint addrs[NDIRECT+3];
};

```

#### param.h

And `FSSIZE` on param.h should be changed as specified in requirements.

```c
13. #define FSSIZE       40000  // size of file system in blocks
```



## System Modification

#### fs.c

Firstly, `bmap` is modified to support double & triple indirect blocks. They are implemented similar to indirect block. Cause I set a policy that single indirect blocks use `addrs[NDIRECT]`, double indirect block uses `addr[NDIRECT+1]`, and triple indirect block uses `addr[NDIRECT+2]`, address is assigned in the corresponding index in each mode.

The special point is that in the case of *double* indirection, I need is to divide the address into two parts, the first part of address as the first block and the second part as the second block,  and I handle it with the share(`/`) and rest(`%`) operations. In case of *triple*, I uses 3 indexes, `bn / NDINDIRECT`, `(bn % NDINDIRECT) / NINDIRECT`, `bn % NINDIRECT` to separate address.

```c
static uint
bmap(struct inode *ip, uint bn)
{
    (...)
	if(bn < NDINDIRECT){
		// Load double indirect block, allocating if necessary.
		if((addr = ip->addrs[NDIRECT+1]) == 0)
			ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);
		bp = bread(ip->dev, addr);
		a = (uint*)bp->data;
		if((addr = a[bn / NINDIRECT]) == 0){
			a[bn / NINDIRECT] = addr = balloc(ip->dev);
			log_write(bp);
		}
		brelse(bp);

		bp = bread(ip->dev, addr);
		a = (uint*)bp->data;
		if((addr = a[bn % NINDIRECT]) == 0){
			a[bn % NINDIRECT] = addr = balloc(ip->dev);
			log_write(bp);
		}
		brelse(bp);
		return addr;
	}

	if(bn < NTINDIRECT){
		// Load triple indirect block, allocating if necessary.
		if((addr = ip->addrs[NDIRECT+2]) == 0)
			ip->addrs[NDIRECT+2] = addr = balloc(ip->dev);

		bp = bread(ip->dev, addr);
		a = (uint*)bp->data;
		if((addr = a[bn / NDINDIRECT]) == 0){
			a[bn / NDINDIRECT] = addr = balloc(ip->dev);
			log_write(bp);
		}
		brelse(bp);

		bp = bread(ip->dev, addr);
		a = (uint*)bp->data;
		if((addr = a[(bn % NDINDIRECT) / NINDIRECT]) == 0){
			a[(bn % NDINDIRECT) / NINDIRECT] = addr = balloc(ip->dev);
			log_write(bp);
		}
		brelse(bp);

		bp = bread(ip->dev, addr);
		a = (uint*)bp->data;
		if((addr = a[bn % NINDIRECT]) == 0){
			a[bn % NINDIRECT] = addr = balloc(ip->dev);
			log_write(bp);
		}
		brelse(bp);
		return addr;
	}
	panic("bmap: out of range");
}
```



Next issue is to truncate blocks. On indirect blocks, it was necessary to get along the block and remove all the blocks inside it. I was able to truncate blocks by *interation* on *single* indirect, but in double or triple, the codes are going so dirty, so I decided to do it by a recursive method.

```c
static void
itrunc(struct inode *ip)
{
    int i;
	for(i = 0; i < NDIRECT; i++){
		if(ip->addrs[i]){
			bfree(ip->dev, ip->addrs[i]);
			ip->addrs[i] = 0;
		}
	}
	
	// Single indirect blocks
	if(ip->addrs[NDIRECT])
		itrunc_recur(ip, ip->addrs[NDIRECT], 1, 1);
 
	// Double indirect blocks
	if(ip->addrs[NDIRECT+1])
		itrunc_recur(ip, ip->addrs[NDIRECT+1], 1, 2);
	
	// Triple indirect blocks
	if(ip->addrs[NDIRECT+2])
		itrunc_recur(ip, ip->addrs[NDIRECT+2], 1, 3);
	
	ip->size = 0;
	iupdate(ip);
}
```

The above function performs iteration like *original single indirect code*. But the difference is if the indirection level is remain, executes the recursive function again, and otherwise, just free block of `a[i]`.

```c
static void
itrunc_recur(struct inode *ip, uint addr, int curlev, int maxlev)
{
	int i;
	struct buf *bp;
	uint *a;

	bp = bread(ip->dev, addr);
	a = (uint*)bp->data;

	for(i = 0; i < NINDIRECT; i++){
		if(a[i]){
			if(curlev==maxlev)
				bfree(ip->dev, a[i]);
			else
				itrunc_recur(ip, a[i], curlev+1, maxlev);
		}
	}

	brelse(bp);
	bfree(ip->dev, addr);
}
```

