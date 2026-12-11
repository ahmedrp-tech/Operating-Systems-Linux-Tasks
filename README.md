# Operating systems coursework: a POSIX file manager and a preemptive scheduler

Two assignments from an Operating Systems course, both built and run on Linux. One is a C program that manages files and directories through POSIX calls with three user roles; the other is a Python simulator for preemptive priority scheduling that reports waiting, turnaround and response times.

Both were group assignments; contributor names are kept in the source comments (`C OS.c` role sections, `PROJECT.py` task headers).

## 1. `C OS.c`: role-based file manager

A console program with three roles, each allowed a different set of operations:

| Role | Allowed operations |
| --- | --- |
| Admin | create and delete files and folders, copy, move, create symbolic links, change permissions |
| Moderator | search inside a file for a keyword, read a file |
| Player | append data to a file |

The implementation is plain POSIX: `fopen`/`fclose` for content, `remove` for deletion, `mkdir`/`rmdir`, `symlink`, `chmod`, `rename`, and a byte loop for copying. Each operation prints its own success or failure line, so a failed `chmod` or a missing source file is visible instead of silent.

```bash
gcc "C OS.c" -o os_tasks
./os_tasks
```

## 2. `PROJECT.py`: preemptive priority scheduling

Takes a list of processes with arrival time, burst time and priority (lower number means higher priority), simulates preemptive priority scheduling, and prints a Gantt-style table plus the averages.

- Input validation loop, so a bad entry does not end the run.
- Per-process waiting time, turnaround time and response time, then the three averages.
- Optional save of the results to a text file.
- Tables are rendered with `tabulate`.

```bash
pip install tabulate
python3 PROJECT.py
```

## Files

| File | Contents |
| --- | --- |
| `C OS.c` | File manager, role menu, POSIX calls |
| `PROJECT.py` | Preemptive priority scheduler with result tables |

## Limits

- `C OS.c` has no real authentication: the role is picked from a menu, so it demonstrates a permission model rather than enforcing one.
- `PROJECT.py` models a single CPU with no I/O bursts and no context-switch cost.
- Both are course-sized programs, not libraries, and neither has tests.
