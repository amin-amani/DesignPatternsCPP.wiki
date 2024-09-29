
cat /proc/$(pidof app)/maps


break system call creates heap

mmap command 

you can use catch in gdb to put break point on specific system call

```
catch brk mmap
```

```
gdb> p _mp
gdb> call malloc_stats()
x/64xw memory
x/64xw mp_
```

