# Learn Docker

A **24-hour hands-on workshop** (net study time) built on the official **[Docker Learn guides](https://docs.docker.com/learn/content/)**. Theory notes plus hands-on labs.

## Method

- **Pomodoro 50/10**: 50 min of focused work and a 10 min break.
- **29 pomodoros = 24 h net** (29 × 50 min = 24 h 10 min).
- **3 to 5 pomodoros per day**, depending on free time.
- Every pomodoro follows the same split: ≤10 min of theory, 35–40 min of practice, 5 min to log.
- At the end of each module there's a **checkpoint**: a challenge with no hints.

## How this repo works

- **Notes**: one file per pomodoro (`modules/NN-*/notes/`), written in my own words.
- **Labs**: one per pomodoro (`modules/NN-*/labs/pNN-*/`). Each lab has a `setup.sh` that resets its workspace in `/tmp/learn-docker/`. Every container, image, volume and network a lab creates is labeled `learn-docker`, so cleanup never touches anything else.
- **[CHEATSHEET.md](CHEATSHEET.md)**: every command learned, one line each.

### Lab format

| Step | Purpose |
|---|---|
| Warm-up | Recall earlier material from memory |
| Concept | Minimum theory, ≤5 sentences |
| Predict | What I expect to happen, before running anything |
| Tasks | Graded tasks, each with a **Check** to self-verify |
| Break it / Fix it | Cause a problem on purpose, then recover |
| Explain it | Teach the concept in plain words |
| Review | Mistakes made and what corrected them |

## Progress

**0 / 29 pomodoros · 0 / 24 h**

| # | Module | Pomodoro | Source guide | Status |
|---|---|---|---|---|
| P01 | [1 Fundamentals](modules/01-fundamentals/) | What is a container? | What is a container? | ⬜ |
| P02 | 1 | Run your first container | Run your first container | ⬜ |
| P03 | 1 | Inspect, logs, exec, env vars | Run your first container | ⬜ |
| P04 | 1 | Write your first Dockerfile | Write your first Dockerfile | ⬜ |
| P05 | 1 | Build context, `.dockerignore`, CMD vs ENTRYPOINT + **checkpoint** | Write your first Dockerfile | ⬜ |
| P06 | [2 Images](modules/02-images/) | Image layers | How image layers and the build cache work | ⬜ |
| P07 | 2 | Optimize the build cache | How image layers and the build cache work | ⬜ |
| P08 | 2 | Multi-stage builds | Shrink your image with multi-stage builds | ⬜ |
| P09 | 2 | Measure and compare image size | Shrink your image with multi-stage builds | ⬜ |
| P10 | 2 | Tag and push to Docker Hub + **checkpoint** | Share your image on Docker Hub | ⬜ |
| P11 | [3 Data & Compose](modules/03-data-and-compose/) | Named volumes | Keep data with volumes and bind mounts | ⬜ |
| P12 | 3 | Bind mounts, choosing between them | Keep data with volumes and bind mounts | ⬜ |
| P13 | 3 | Multi-container by hand on a network | Run a multi-container app with Compose | ⬜ |
| P14 | 3 | The same app in `compose.yaml` | Run a multi-container app with Compose | ⬜ |
| P15 | 3 | Compose in practice + **checkpoint** | Run a multi-container app with Compose | ⬜ |
| P16 | [4 Security](modules/04-security-supply-chain/) | Scan and fix vulnerabilities | Find and fix vulnerabilities before you ship | ⬜ |
| P17 | 4 | VEX for unreachable CVEs | Document vulnerabilities that don't affect your application | ⬜ |
| P18 | 4 | Hardened base images | Build your application on a trusted foundation | ⬜ |
| P19 | 4 | Sign and verify by digest | Prove where your container image came from | ⬜ |
| P20 | 4 | Build and image policies | Enforce your organization's container standards | ⬜ |
| P21 | 4 | Delivery pipeline I: build + attestations | Build a trusted container delivery pipeline | ⬜ |
| P22 | 4 | Delivery pipeline II: gate, sign, release + **checkpoint** | Build a trusted container delivery pipeline | ⬜ |
| P23 | [5 Sandboxes](modules/05-sandboxes-ai-agents/) | What is a sandbox? Run an agent safely | What is a sandbox? · Run an agent safely in a Docker Sandbox | ⬜ |
| P24 | 5 | First agent in a sandbox, secrets | Run your first AI agent in a Docker Sandbox · Working with secrets | ⬜ |
| P25 | 5 | Kits and `sbxenv.yaml` | Customize your sandbox with kits · Define and share your sandbox environment | ⬜ |
| P26 | 5 | Build your first kit + **checkpoint** | Build your first Docker Sandbox kit | ⬜ |
| P27 | [6 Final project](modules/06-final-project/) | Containerize my own app (multi-stage) | All | ⬜ |
| P28 | 6 | Compose + volumes + scan | All | ⬜ |
| P29 | 6 | CI publish + sign + final review | All | ⬜ |

⬜ not started · 🟨 in progress · ✅ done
