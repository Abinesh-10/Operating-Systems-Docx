# Operating Systems Lab (CSA0411)

C programs from the Operating Systems for Network Devices course at Saveetha University. Each `Exp N.txt` file holds one experiment.

## Topics

- Processes, threads and shared memory
- CPU scheduling
- Synchronisation: semaphores, mutexes, producer-consumer, readers-writers and dining philosophers
- Deadlock handling
- Memory allocation and page replacement
- File operations and file allocation methods
- Disk scheduling

## Running a program

Copy the code into a `.c` file and compile it:

```bash
gcc program.c -o program -pthread
./program
```

Most programs target Linux. Experiments 9 and 10 use the Windows API.
