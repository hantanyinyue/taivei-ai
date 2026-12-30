# Getting In: The Bar to Enter an Embodied Simulation Contest, and the Machine We Have

Bottom line first: **what stops most people at the door of a contest is usually not the technology — it is not having read the requirement list carefully enough.**

This is a record of how we entered an embodied manipulation simulation challenge. We are self-funded, amateur, working with one home desktop that has no discrete GPU and one 2-core, 3G cloud machine, starting from zero. We write it for one reason: if you are about to enter too, these few points can save you two or three days.

The boundary, up front: everything below is phenomenon reproduced locally on our own machines; we have **not verified it in the official evaluation environment**; we did not get this working; this is not a plan, and we promise no results.

---

## 1. Reading the rules down to one sentence

The contest is split into two stages: **the winter season is simulation only, and real-robot evaluation waits for the next season**. That means people with no robot arm, no lab, no site schedule can still enter — and that is the first reason this contest was reachable for a setup like ours.

Evaluation is online and automatic: **3 valid submissions per task per day; invalid submissions do not count against the quota.**

This one line decides your debugging rhythm. You cannot brute-force it by submitting more; you have to pin the problem down locally until you know why this build beats the last one before you submit at all. In the other direction, it also protects amateurs: three a day is enough — what it does not tolerate is waste.

---

## 2. What the submission actually looks like

The official requirements are written in fine detail — so fine that you can mistake them for paperwork instead of a technical problem. The real shape is two files:

One **ZIP**, holding **a Docker image tar** and a **`run_with_gpu.sh`**.

Three things must be changed; get any one wrong and the evaluator simply cannot run it:

1. Both the tar and the ZIP are named `<team or personal name>_task{i}`;
2. The `IMAGE_NAME` and `CONTAINER_NAME` inside the script must be renamed to match;
3. Before packaging, change the config: evaluation episodes fixed at 100, and per-episode steps must not exceed the ceiling the organizer gives (two machine types, three tasks, one number each).

The script must carry three items: `--gpus all`, `--net=host`, and the ROS master pointed at the local host. The evaluation environment has no TTY, so the container has to be started in a keep-alive, background form — **otherwise the container comes up and exits immediately, and what the evaluator sees is "service unavailable", not a bug in your code**.

Two traps sit outside the technical part:

- **A ZIP over 5G fails to upload.** The baseline image alone runs two to three GB, plus your policy artifacts, and it easily touches the limit; splitting the archive or trimming the image is routine work.
- **Confirm you are already on a team before you submit.** Changing teams or joining after a score is produced voids the score outright. This is written on the official page, but not in a prominent place.

---

## 3. The requirement list, checked against the machine we actually have

What the organizer lists as the minimum is roughly: Ubuntu 22.04/24.04 on x86_64, an NVIDIA GPU with a working driver, 30GB+ disk recommended, 16GB+ RAM, with build peaks around 7G, plus an X11 display to bring the model entry up.

What we have:

- one home desktop, 8 cores / 16 threads — **there is a card physically in the slot, but this stack neither supports nor activates it, so functionally it is no discrete GPU**;
- one cloud machine, 2 cores 3G.

Read against the list, we fail both rows.

But here is the counter-intuitive point, worth stating on its own: **the submission itself does not depend on your own GPU.** The evaluation runs on the organizer's machines; what you hand over is an image and a script, not your hardware. So "no GPU" limits the depth of local verification, not your eligibility.

That splits the work clearly: locally we can only verify the flow in CPU and headless mode — whether the image loads, whether the script starts, whether topics come up, whether the policy artifacts sit where they should. Real performance is produced on their machine after you submit.

That is also where all our later pain came from: **locally we could verify "does it run", never "does it run well".** And in this contest the score lives entirely in "well".

The 2-core, 3G cloud machine is even simpler: a full ROS stack plus simulation does not finish building on it, let alone debug. It is a mover, not a debugging box.

---

## 4. The two small things that actually block you on day one

One is mundane: **the sign-up entry is a QR code, and a desktop machine cannot scan it.** In the Q&A group we were in, the open-day sign-up form was posted only as an image. To fill it in on a PC, you first have to ask someone for the text link. The time that costs you is worse than the time spent installing the environment.

The other is about "offline": the organizer ran an open day where you touch a real arm on site, with engineers guiding and beginners welcome. We did not go — **online only**. This is not regret, it is a choice: the first move of entering is not to grab everything available, it is to judge where your resource boundary is and then put all your effort on the one line you can sustain.

---

## 5. Where we stand right now

Stating the position is more useful than stating the method.

We got the simulation line running: the image pulled, the container up, the first evaluation round through, a score produced. The score is low, low enough that it is not worth writing down here — **just enough to prove the channel is alive**.

Beyond that it is all hard bone: six pitfalls the environment makes you hit, a zero score with four layers of cause where each layer overturns the previous one, a controller that self-oscillates while the robot sits idle, online attitude that cannot follow a solution the offline solver produced, and a container that dies after a few rounds. We record them one by one and write them out one by one, not packaged as "lessons from success" — because up to now there is no success to speak of.

If you are entering too, or stuck at the same spot, you are welcome to compare error text with us. Where it does not line up, it is most likely that our machines differ — not that either method is wrong.

---

*Local, single-machine reproduction record; not verified in the official evaluation environment; we did not get this working. This is not a plan, and we promise no results.*
*Hantan Yinyue · Crane Covenant*
*2026-12-28*
