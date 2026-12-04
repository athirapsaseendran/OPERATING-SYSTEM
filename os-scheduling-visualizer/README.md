# OS Scheduling Visualizer

An offline, single-file web app that animates **disk scheduling** (FCFS, SSTF, SCAN, C-SCAN, LOOK) and **CPU scheduling** (FCFS, SJF, SRTF, Priority, Round Robin). Built as an open learning aid (SDG 4, SDG 9).

## Setup
No install or internet needed. Download `index.html` and open it in any browser.
To host it free: push to GitHub, then Settings > Pages > deploy from `main`.

## Features
- Disk: seek graph (cylinder vs request order), service sequence, total head movement, bar chart comparing all 5 algorithms on the same input
- CPU: animated Gantt chart, completion / turnaround / waiting time per process, averages
- Next / Prev step mode, Play / Pause auto-play, speed control, Reset
- Input validation (head outside disk range, non-integer or out-of-range requests, duplicate process IDs, burst < 1, bad quantum)
- Light and dark mode

## Sample inputs
**Disk:** size 200, head 50, queue `82, 170, 43, 140, 24, 16, 190`, direction up

| Algorithm | Total head movement |
|-----------|--------------------|
| FCFS | 642 |
| SSTF | 208 |
| SCAN | 332 |
| C-SCAN | 391 (192 if the return jump is not counted) |
| LOOK | 314 |

**CPU** (`ID arrival burst priority`):
```
P1 0 5 2
P2 1 3 1
P3 2 8 4
P4 3 6 3
```
Round Robin with quantum 2 completes P1..P4 at 14, 11, 22, 20.

## Conventions
- SCAN and C-SCAN travel to the disk edge; LOOK only goes to the last request.
- C-SCAN's return jump is counted by default (toggle it off in the UI).
- Priority: a lower number means higher priority.
- Ties break by arrival time, then input order. In Round Robin, a process arriving at the same moment a quantum expires joins the queue before the preempted one.

## Screenshots
Add screenshots here (seek graph, comparison chart, Gantt chart).

## Files
- `index.html` - the whole app (HTML, CSS, JavaScript). The scheduling logic sits between the `ALGO-START` and `ALGO-END` markers.
