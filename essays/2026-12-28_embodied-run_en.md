# What we got to in an embodied simulation contest — on a desktop with no discrete GPU

Up front: we did not get this working. What follows is a record of the dead ends we hit, the places we got stuck, and the cost along the way. It is not a recipe that solves a real problem. What can stand on its own is the observations and the reproducible paths; anything beyond that we do not claim.

## Boundaries first

We joined a public embodied manipulation simulation contest. The winter season is simulation-only: the arm picks and places, carries boxes, sorts small parts inside the scene.

Hardware, said first: one home desktop with no discrete GPU, 8 cores / 16 threads, a little over 3k RMB as a whole machine; plus a cloud machine, 2 cores 3G. The official evaluation box is in the i9 + RTX 4090 class; we cannot match that on our end.

So everything below was reproduced locally on our machines and has **not been verified in the official evaluation environment**. Local scores are for debugging only. They do not say what the official evaluation will or will not produce. On a stronger machine some of these may be masked by compute; whether the underlying mechanism is the same is something we have not checked against a high-end box, and we leave that marked as open.

## 1. Getting in: read the rules before touching the model

The first day we did not tune the model. We read through the contest rules, the submission artifact, and the hardware requirements one by one.

- The winter season is simulation only; real-robot evaluation is next season. Each task is scored out of 100, with 3 valid submissions per task per day; invalid submissions do not count.
- The artifact is a ZIP holding a Docker image tar plus a `run_with_gpu.sh`; the image and container names in the script must be renamed per task.
- The official hardware recommendation is Ubuntu 22.04/24.04, an NVIDIA GPU, 30GB+ disk, 16GB+ RAM, and an X11 display to bring the model entry up. We did not match this on our end — most of the environmental pain that follows starts here.

We ran the online simulation only; we did not go to the in-person open day.

## 2. The environment: six dead ends in the order we hit them

Code pulled, the whole episode would not start. The first six failures were all in the environment and startup layer, nothing to do with the algorithm. We cleared them one by one.

| # | Error (verbatim) | Judgment | Fix |
|---|---|---|---|
| 1 | `nodelet_manager has died`, but exit code was 0 | The real error was swallowed by the trailing `\| tee` in the startup script | Remove the pipe, redirect directly; exit code went from 0 to 1 and the real error surfaced |
| 2 | `ERROR: could not initialize GLFW` | MuJoCo needs an X display; the container had none | Install xvfb, start `Xvfb :99` |
| 3 | `boost: mutex lock failed` | Container `/dev/shm` was only 64M | Rebuild container with `--ipc host` |
| 4 | `mobile_manipulator_sqp_mpc_node` exit code 127 | The drake library was not in the ld cache | Add `/etc/ld.so.conf.d/drake.conf` and run `ldconfig`; afterward `ldconfig -p \| grep -c drake` returned 351 |
| 5 | `RosbagNodelet` taking the manager down on load | rosbag nodelet's bond broke and dragged down the manager | Drop the rosbag include, add `--no-bond` to nodelet load |
| 6 | "A simulation entry is already running or building" | The previous run did not shut down cleanly; locks and residual processes remained | Clear residual processes, delete `/tmp/kuavo-openlet-simulation-*.lock` |

After it finally came up, the first result: key topics took 64.7s to be ready (episode budget 215s), score 0.0.

## 3. A zero score, four layers — each one overturned the last

Where the zero score actually came from, we worked through four layers, and each layer overturned the previous call.

1. **We first thought the part had been knocked away.** A positioning patch measured it: spawn at `(0.5754, -0.2978, 0.685)`, settled at `(0.5755, -0.2978, 0.686)`, displacement under 1mm. The part never moved.
2. **We then thought an IK branch switch aborted the task.** The log reported `IK path changes joint branch at 1`, elbow jumping from -1.5619 to -0.6971. It did abort — but the abort was a symptom, not the cause.
3. **We then suspected the joint limits were too tight.** We wrote an offline tool sweeping the elbow lower bound from the loosest to the tightest setting; all six gave the identical result. The branch switch was unrelated to the limits.
4. **The last layer: the command never reached the controller.** Planned end-effector z=0.897, measured stop at 0.534; `joint_q` on `/joint_cmd` was all zero, and `/kuavo_arm_traj` stayed at the same unchanged string of small numbers. The arm received an empty command.

The key correction here: the main task example never switches to external arm-control mode, while the official small arm-control example switches before every control action. Once we added that step, read it back to confirm the mode took effect, and turned off the topic-grabbing demo, the setup-phase reach error dropped from 0.52m to 0.09m. That was the first real step forward.

## 4. Where we got stuck: it can reach, but cannot hold, cannot place

After that first step, the bottleneck was no longer how we fed commands; it sat further upstream.

- Across five local runs of task one, most scored 0. The best round only reached and grasped the part; placement and lever never completed, and it took a timeout penalty.
- The closed loop would not converge: holding the same target still, sampling the end-effector ground truth every 0.5s, the end swung between 0.5 and 2.0m, the gap moving from 0.36 to 1.08; eight samples, not a single convergence, and the mode stayed external control the whole time — it had not been switched away.
- Our read: three sets of joint limits disagree with each other — the XML range, the bounds the model computes, and the real limits the underlying SDK enforces are three different numbers. The solutions we compute exceed the SDK's enforced limits and get silently clipped frame by frame; a single episode produced eighteen hundred to two thousand limit-clipping warnings. Feeding a whole segment of 400 frames, every frame was clipped; the end could not reach the planned point, the closed loop corrected again, and it oscillated.
- The other thing: after three to four consecutive runs the container always died, key topics not ready for 180s; restarting the container recovered it, independent of any code change.

## 5. Three observations we raised with the official team (local rough numbers)

At this point we pulled together three observations and posted them to the official repo issue and the Q&A group, for other teams to use as reference. All numbers below are single-machine local measurements.

**1. Self-excited oscillation in the idle controller**
With the external arm reference off and the command held at zero, the controller's own closed loop still produced joint velocity bursts: typically ±1~5 rad/s, occasionally 30–90 rad/s, with joint limit violations and torque driven to saturation. We had ruled out: the task script command chain, the upper-layer takeover logic, reference bandwidth, message slicing order, IK posture, and channel mapping mismatch.
Question: with no external force reference, is this WBC/MPC closed-loop self-oscillation and torque saturation more a controller/model-layer issue, or induced by control-loop timing frame drops? Does the reference implementation or other teams have any handling experience?

**2. Offline IK accurate, online pose cannot track the IK reference**
Offline IK: position error about 0.02–0.09mm, pose about 2.5°. Online, the pose drifted to 34–50°, the end could not follow the IK reference arm shape, and J5/J6 repeatedly hit limits.
Question: offline reachable, online tracking drifts — what stable tuning experience exists in the tracking layer (WBC arm task weights, feedforward, torque dispatch)?

**3. Solve-time bottleneck**
WBC single step about 34.5ms, of which the LQ rollout plus CppAD takes about 66%; MPC single step on the order of 850ms; after trimming, the loop ran about 18Hz; dropping the force estimator barely lowered WBC cost (35.24 → 34.51ms).
Question: LQ rollout / CppAD is heavy on CPU — are there common cost-reduction or parallelization practices?

## 6. Five knobs that would not turn (so others do not repeat them)

We tried these directions; they would not turn. Listed so others do not step on the same nails:

- Raise the gain → oscillation and stalling;
- Raise the IK posture weight → position gives way;
- Move the grasp height out → lateral deviation went up instead;
- Switching the IK seed only changes the local optimum, not the limit boundary;
- Pushing SQP iterations or horizon down further hurts convergence.

## 7. The evidence we left behind (check it yourselves, don't take our word)

Every judgment has something replayable behind it, not a verbal conclusion:

- Per-episode logs archived by episode number, not overwritten;
- Two-channel record: what the command sent and what the controller received, saved to jsonl;
- Offline check tool: verify IK feasibility without running ROS, instead of spending three and a half minutes per episode on trial and error;
- A rollback backup per change, so any historical state can be revisited for A/B comparison.

Five entry points to check for yourselves:

1. Once running, `rostopic info /kuavo_arm_traj` and count publishers. More than one — fix that first, do not tune parameters.
2. Trust the end-effector ground truth, not the joint readback: use the FK end pose as the "reached" criterion; the joint readback has produced values beyond the model limits.
3. Hold the arm on one target for ten seconds, sample only. Convergence means the execution chain is sound; no convergence, stop changing the trajectory shape and look at limits and feeding first.
4. For the same segment, compare single-point resend versus a whole time-annotated segment, and read the end trajectory smoothness.
5. Line up the three limit sets (XML range, model bounds, SDK enforced limits) and compare them.

## 8. Boundaries and current status

- Local CPU only, cloud machine 2 cores 3G; ROS dependencies and the MuJoCo simulation do not run locally. These observations are a local debugging reference only, not verified in the official evaluation environment.
- Tasks two and three we have not gotten through; no score estimate. Whether there is a valid online submission or any score, we did not verify on the site, so it does not count.
- What we changed is the simulation and startup layer (launch, example scripts, container parameters); we did not touch the scoring logic, and did not relax criteria to fish for a score.
- We may have misread the official design intent. If any of this is an intentional bottleneck for safety, point out the reason and we will follow the reason, not our guess.

---

Hantan Yinyue · Crane Covenant
2026-12-28
