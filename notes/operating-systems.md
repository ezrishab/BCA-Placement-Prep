# Operating Systems — Interview Notes

## Key ideas
- **Process vs thread:** a process has its own memory; threads share the process memory and are lighter.
- **Scheduling:** FCFS, SJF, Round Robin (time quantum), Priority scheduling.
- **Deadlock conditions:** mutual exclusion, hold and wait, no preemption, circular wait.
- **Paging:** memory split into fixed-size pages/frames; **virtual memory** lets programs use more memory than RAM.
- **Semaphore vs mutex:** a mutex locks for one thread; a semaphore counts available resources.

## Interview questions
1. What happens when you type a URL and press Enter? (DNS → TCP → HTTP request → response → rendering)
2. Difference between paging and segmentation?
   Paging: fixed-size blocks. Segmentation: variable-size logical segments (code, data, stack).
3. What is thrashing?
   The system spends more time swapping pages than executing processes.
