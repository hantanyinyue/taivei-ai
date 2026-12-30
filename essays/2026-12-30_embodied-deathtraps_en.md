# Six Death Traps: Bringing an Embodied-Simulation Environment Up on a Machine Without a Discrete GPU

Short version: **once you get in, what stops you is not the algorithm but the environment. Six traps, each of which disguises itself as "not an error."**

This is the second half of our earlier entry write-up: the eligibility list is read, the image is pulled, the container is up — and then what. We are self-funded, part-time, with one desktop (no discrete GPU, 8 cores / 16 threads) and one cloud box (2 cores, 3 GB). We write this for one purpose: when you hit the same error, you can match the original text.

Baseline first: everything below is a **local, single-machine reproduction**. We have **not** verified it in the official evaluation environment and did not get it working. This is not a solution, and we promise no result; the official image and rules govern.

---

## 1. The six traps, in the order we hit them

| # | Error text (verbatim) | How to tell | How we got past it | How to verify |
|---|---|---|---|---|
| 1 | `nodelet_manager has died` — yet the exit code was 0 | The real failure was swallowed by a trailing `\| tee` in the launcher: the pipeline exit code is tee's, not the nodelet's | Drop the pipe; redirect straight to a log file | The exit code finally becomes 1 |
| 2 | `ERROR: could not initialize GLFW` | The simulator wants an X display; a headless container has none | Install xvfb and start a virtual display | `pgrep -x Xvfb` shows a process |
| 3 | `boost: mutex lock failed` | Container shared memory is only 64 MB; a cross-process lock does not fit | Run the container with `--ipc host` to use the host's shared memory | `df -h /dev/shm` no longer stuck at 64 MB |
| 4 | a controller node exits with code 127 | The dependency is installed but absent from the dynamic linker cache — the system cannot find it | Add one path file under `/etc/ld.so.conf.d/` and run `ldconfig` | `ldconfig -p \| grep -c <lib>` returns hundreds of hits |
| 5 | `RosbagNodelet` drags the manager down the moment it loads | The nodelet's bond breaks and takes the manager with it | Remove the rosbag include; load nodelets with `--no-bond` | Load nodelets one at a time and see which dies first |
| 6 | "a simulation entry is already running or building" | The previous run did not exit cleanly: a lock file and stray processes are still there | Clear leftover processes, delete the stale lock; check `ps` before a run | No more rebooting the machine to recover |

---

## 2. Trap 1 deserves its own section: the error was eaten

This is the most expensive of the six, because it does not report an error at all.

Our launcher ended with `| tee xxx.log`. That looks helpful — the log goes to both the file and the screen. But the pipeline's exit status comes from `tee`, not from the nodelet. So the process died, the line `nodelet_manager has died` was printed, and the script still exited 0. Everything outside it — an `&&` chain, container orchestration, your own check script — treated that as success.

Our rule: **if the screen says "died" but the exit code is 0, suspect the pipe first.** Drop the pipe, redirect instead, and the exit code immediately reads 1 — only then do the other five traps get a chance to be seen.

We changed one habit afterwards: **logs are logs, exit codes are exit codes.** To see both, redirect; do not pipe.

---

## 3. Traps 4 and 5 are two different kinds of "installed but not in effect"

Trap 4: the library is installed, the package manager agrees — but the runtime linker cache does not know it, so it is not found and the node exits 127. The rule is to check the cache before reinstalling: reinstalling a hundred times still does not populate it. Write a path file, refresh the cache, then count hits with `ldconfig -p`.

Trap 5: this is not about missing packages but about load order and dependency binding. The rosbag nodelet establishes an "I'm still alive" bond with the manager; when the nodelet's side breaks, the manager is taken down with it. The symptom is "load one node, the whole manager process disappears." The fix is to take it out of the include list and load nodelets one by one with `--no-bond`, watching which dies first.

One sentence for both: **exit 127 means "cannot find it"; a manager dying alongside means "bound too tight." Do not tune them together.**

---

## 4. After it runs, the score can still be zero

With all six cleared, the first run behaves like this: the key topics come up, the evaluation returns a result — and that result is zero. **That is a separate line of work.** The zero has four layers, each overturning the one before it, and it shares no judging rule with these six environment traps. One reminder only, so you do not mistake "environment works" for "task works":

> The environment working only proves the channel is alive. Why the score is low is another question, asked after you have a score.

---

## 5. What we keep for every trap

Not a log for every one — three things for every one:

1. **The error text copied verbatim** — not rewritten, not beautified. A rewritten error cannot be searched by anyone else.
2. **One verification command**, so "fixed or not" is decided by output, not by feel.
3. **A rollback point** — back up the original before touching a config, so you can return to any step for A/B.

All three present, the trap is closed; missing any one, it stays on the list, uncrossed.

---

Beyond the six traps runs another long line: the zero, the jitter, and containers that collapse after a few consecutive runs. We write them down one at a time and publish them one at a time, never packaged as "lessons from success" — it is not success yet.

If you are stuck at the same point, bring the error text and let us compare. Where it does not match, it is usually a different machine and a different image, not a wrong method.

---

*Local single-machine reproduction, not verified in the official evaluation environment; we did not get it working. This is not a solution and promises no result.*
*Hantan Yinyue / Crane Covenant*
