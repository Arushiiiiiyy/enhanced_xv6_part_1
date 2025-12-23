Implemented different scheduling policies in the existing XV6 codebase
1) CFS
2) FCFS
3) Round Robin
the patch file can be applied to the XV6 repository (MIT) directly

Also implemented a system call that tracks and returns the total number of <br>
bytes read by the read() system call across all processes since boot.
