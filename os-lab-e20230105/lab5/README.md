# Lab 5 — Threads and Completion: individual report

Copy this template to `lab5/README.md` in your own course repository. Follow [the instructions](lab5-instruction.md). Your prediction, debrief and checkpoint answers are already saved by `oslab`; do not copy them here. The marks come from those records and your evidence files; this report is your own record of the lab.

- Student name/ID: SUN SOVISAL, e20230105
- Ubuntu username and environment: gic-sun-sovisal, shared Ubuntu course server (`gcc -Wall -Wextra -pthread`)
- My values (`oslab values lab5`): id_a = 3, id_b = 6, steps_a = 2, steps_b = 2
- Files: `two_workers.c`, `evidence/normal.txt`, `evidence/changed.txt`

## What I Did

| Step | My line or command | What it printed |
|---|---|---|
| The program before I added any join | `gcc -Wall -Wextra -pthread threads/two_workers.c -o threads/two_workers && timeout 5 ./threads/two_workers` | Only `main finishing`. Main returned before the workers finished, so the `worker ... finished` lines were missing and there was no result line |
| The join of worker A and the test of its return code | `rc = pthread_join(ta, NULL);` then `if (rc) { fprintf(stderr, "join A: %s\n", strerror(rc)); return 1; }` (lines 31–32) | Nothing by itself (rc = 0); main waits until `worker 3 finished` has printed |
| The join of worker B and the test of its return code | `rc = pthread_join(tb, NULL);` then `if (rc) { fprintf(stderr, "join B: %s\n", strerror(rc)); return 1; }` (lines 33–34) | Nothing by itself (rc = 0); main waits until `worker 6 finished` has printed |
| The report line, and where it is in the program | `printf("A result=%d B result=%d\n", a.result, b.result);` at line 35, after both joins and before `puts("main finishing");` | `A result=6 B result=12` (3 × 2 = 6, 6 × 2 = 12), then `main finishing`, `exit=0` |
| The changed case (A 0 steps, B 1 step): my prediction and the result | In `threads/changed.c`: `struct job a = {3, 0, 0}, b = {6, 1, 0};` Prediction: A = 3 × 0 = 0, B = 6 × 1 = 6 | `A result=0 B result=6`, `main finishing`, `exit=0`. Worker A with zero steps still printed `worker 3 finished` and still needed its join |

## Explanation

Main can safely read `a.result` after `pthread_join(ta, ...)` returns 0. The join only returns after worker A has finished, and the join also guarantees that main sees every write the worker made before it ended. Threads share the address space of the process, so `a.result` in main is the same memory the worker wrote to. After a `fork` it would be a private copy. The 20 ms `nanosleep` is not a lock and not a wait. It only makes the workers slower, so the missing join is easier to see. It does not guarantee any order or give any thread exclusive access. The two workers do not conflict because each one writes only to its own `struct job`. If both updated one shared field, joins would not be enough. `threads/trace.csv` shows two workers that each read the shared value 0, add 1, and write it back. Both read 0 before either writes, so the second write overwrites the first and the final value is 1, not 2 (a lost update). That needs mutual exclusion, such as a `pthread_mutex_t` around the read-modify-write, or an atomic increment.

## What My Tests Do Not Prove

Passing three times only shows that those runs happened to work. A missing join or a data race can still produce the right numbers when the scheduler happens to run the threads in a lucky order, so a test that passes cannot prove the program has no race.

## Plus / Challenge (only if you did them)

Not done.

## AI Note (optional)

An AI tool helped me write up this report from my saved code and evidence. I checked the numbers against `evidence/normal.txt` (`A result=6 B result=12`, `exit=0`) and `evidence/changed.txt` (`A result=0 B result=6`, `exit=0`). My prediction and checkpoint answers were done without AI.
