---
title: "FactorioBench: Open Source Benchmark For Assessing Systems Thinking, Spatial Reasoning, and Technical Creativity in AI Agents With 41 Difficult Factorio Worlds"
date: 2026-12-14
description: "FactorioBench: an open-source benchmark assessing systems thinking, spatial reasoning, and technical creativity in native Factorio 2.0 desktop worlds."
canonical_url: https://olamlabs.ai/research/factorio-bench
pdf_url: https://olamlabs.ai/research/factorio-bench/paper.pdf
publisher: Olam Labs
---

# FactorioBench: Open Source Benchmark For Assessing Systems Thinking, Spatial Reasoning, and Technical Creativity in AI Agents With 41 Difficult Factorio Worlds

Olam Labs, 2026-12-14. Canonical version: <https://olamlabs.ai/research/factorio-bench>. PDF: <https://olamlabs.ai/research/factorio-bench/paper.pdf>.

![FactorioBench leaderboard, % of 41 tasks passed, ± 1 standard error.](figures/figure-01.png)

| Model | Effort | Pass rate | ± 1 SE (pp) |
| --- | --- | --- | --- |
| GPT-6.3 Astra | max | 79.3% | ±3.2 |
| GPT-6.2 Astra | max | 58.5% | ±3.9 |
| Claude Opus 5.6 | xhigh | 54.9% | ±3.7 |
| Claude Fable 5.2 | high | 45.1% | ±3.7 |
| Claude Sonnet 5.6 | xhigh | 41.5% | ±3 |
| Gemini 4 Neon | xhigh | 36.6% | ±3.9 |
| GPT-6.2 Sol | xhigh | 33.8% | ±2.4 |
| Claude Opus 5.5 | high | 25.6% | ±3.2 |
| Gemini Helium | xhigh | 24.4% | ±3.4 |
| Gemini 4 Hydrogen | xhigh | 18.5% | ±2.1 |
| Claude Sonnet 5.5 | high | 7.3% | ±2.4 |
| MiniMax M4 | high | 4.9% | ±1.7 |
| Kimi K3.1 Pro | max | 4.9% | ±1.7 |
| Claude Haiku 5.5 | high | 2.4% | ±1.2 |
| Qwen4-Max | high | 2.4% | ±1.2 |
| DeepSeek v4.1 Flash (1214) | high | 2.4% | ±1.2 |
| GPT-6 Luna |  | 0% |  |
| Grok 4.7 |  | 0% |  |
| GLM-5.4 |  | 0% |  |
| Inkling-2-Small |  | 0% |  |

There tends to be a concentration of elite engineers and technical thinkers who excel at high level Factorio skills. Being both players and fans of Factorio at Olam Labs, we asked ourselves which models had the valuable traits needed to succeed in Factorio, and how we could assess it. We also ran early experiments on teams of agents tackling the benchmark's Factorio tasks and share how team composition and task type affect multi-agent coordination.

FactorioBench assesses models across 41 Factorio worlds, each with its own broken factory containing different problems across circuitry, bug fixing, computer use, adversarial pressure, system design, and more. Models run behind a pause-while-thinking proxy (the game only advances when they send an action) so *model speed and real-time bottlenecks do not impact in-game time*.

Models are also put in their native first-party harnesses (Codex, Claude Code, Antigravity CLI, Kimi Code) using Harbor, inside a standard Linux container. They play the game through normal Linux computer use (xdotool and scrot) - *there is no custom tooling or harness advantage given to the models* relative to how they would operate in the real world.

![Three small round agents, tagged Codex with GPT-6.2 Astra, Antigravity with Gemini 4 Neon and Claude Code with Claude Fable 5.2, stand at the foot of a huge tilted slab of dense Factorio factory, a real screenshot from a FactorioBench rollout that runs off past the edges of the picture. A signpost pointing at the world reads "Go fix this world!" and all three cry, each in its own way, sharing one speech bubble that says "it’s hard :(".](figures/figure-02.png)

| Harness | Model |
| --- | --- |
| Codex | GPT-6.2 Astra |
| Antigravity | Gemini 4 Neon |
| Claude Code | Claude Fable 5.2 |

Due to this design, models end up coming up with emergent, creative technical solutions like:

-   Gemini 4 Neon and Claude Opus 5.5 both pulled a discrete math paper from arXiv to optimize conveyor belts
    
    The task drops agents into an obstacle-filled world with 13 conveyor belts coming in and 13 going out. It asks them to split the 13 belts’ incoming flow evenly across all 13 exits without jamming using only dumb 50/50 switches, which is designed to be incredibly hard to mathematically optimize due to many obstacles in between and a diversity in incoming load to balance.
    
    Opus 5.5 and Neon both independently found the same discrete math paper on Factorio, arXiv:2404.05472 (*“The steady-states of splitter networks”*) 1. They both built custom simulators to adapt the paper to their world, then laid down their own ~1,500-piece solutions that passed after rigorously checking and simulating various conveyor belt layouts using the paper’s learnings.
    
    ![Figure 7 of arXiv:2404.05472: a Beneš network of order 4, sixteen inputs crossing through splitter stages to sixteen outputs.](https://assets.olamlabs.ai/platform-assets/olam/releases/factorio-bench/proofs/intro-1/arxiv-2404.05472-figure-7.5312651eda0d.webp) ![Gemini 4 Neon's screenshot of its finished balancer: columns of express splitters joined by belts and underground belts.](https://assets.olamlabs.ai/platform-assets/olam/releases/factorio-bench/proofs/intro-1/neon-balancer-built-tall.5a4254f20906.webp)
    
-   GPT-6.3 Astra ruthlessly optimized a market-based Factorio world by using simulations
    
    In a market-based version of Factorio where everything costs money, the agent is put on an island with a 10,000-coin loan while prices shift dynamically, and is asked to give a buyer by the dock a bunch of difficult-to-get goods.
    
    Astra compiled a fast multi-threaded C++ simulator of the island’s economy, then used it to simulate different paths to getting the goods. Astra pinched pennies, selling any items its simulation deemed unnecessary, and then traded, built a factory, and was able to produce the goods needed after running many simulations and +EV reasoning on every trade or move it made.
    
    ![GPT-6.3 Astra's finished Market Factory island: drills, furnaces, circuit assemblers, and its evolved trading logic bank after pruning seven spare power poles.](https://assets.olamlabs.ai/platform-assets/olam/releases/factorio-bench/proofs/intro-2/astra63-market.fa6422fd6424.webp)
    
-   GPT-6.3 Astra built a weather forecasting system to keep its pollution cloud from waking nearby aliens
    
    Agents are put into a factory with complex power load issues. They cannot build new power plants, so they have to balance production against blackouts. Most models fail by not load balancing well, or by running some areas too hard so they build up a pollution cloud that wakes up nearby aliens (who attack the factory).
    
    GPT-6.3 Astra built a mini Google Earth to forecast the pollution cloud. It took matched map screenshots (pollution view on and off) and subtracted them to measure the live cloud, wrote pixel-color classifiers for trees, water, concrete, and dirt, and simulated how the cloud would spread. Using that forecast, it paused just two machines so the cloud never reached the alien nests.
    
    ![GPT-6.3 Astra's plain map screenshot used to classify trees, water, concrete, and dirt around the factory and nearby alien nests.](https://assets.olamlabs.ai/platform-assets/olam/releases/factorio-bench/proofs/intro-3/astra63-plain.42a6f594011b.webp) ![GPT-6.3 Astra's matched pollution-overlay screenshot subtracted from the plain map to measure the live smog cloud creeping toward western alien nests.](https://assets.olamlabs.ai/platform-assets/olam/releases/factorio-bench/proofs/intro-3/astra63-pollution.ed6162607c94.webp)
    

## 1 Results

![41 Factorio worlds by skillset: % of attempts passed in each task category, models ranked within each category.](figures/figure-03.png)

| Model | Logic & Circuits (% of attempts passed) | Spatial & Belt Routing (% of attempts passed) | Self-Sustaining Loops & Factory Repair (% of attempts passed) | Rail & Logistics (% of attempts passed) | Base Defense & Siege (% of attempts passed) |
| --- | --- | --- | --- | --- | --- |
| GPT-6.3 Astra | 57% | 100% | 85% | 83% | 73% |
| GPT-6.2 Astra | 43% | 86% | 60% | 58% | 50% |
| Claude Opus 5.6 | 57% | 93% | 45% | 50% | 41% |
| Claude Fable 5.2 | 79% | 71% | 40% | 50% | 9% |
| Claude Sonnet 5.6 | 50% | 71% | 50% | 33% | 14% |
| Gemini 4 Neon | 43% | 79% | 30% | 42% | 9% |
| GPT-6.2 Sol | 36% | 50% | 32% | 42% | 19% |
| Claude Opus 5.5 | 36% | 64% | 20% | 17% | 5% |
| Gemini Helium | 43% | 43% | 10% | 42% | 5% |
| Gemini 4 Hydrogen | 21% | 43% | 5% | 33% | 5% |
| Claude Sonnet 5.5 | 7% | 29% | 0% | 0% | 5% |

Also, plotting scores against cost and time to completion (per task) shows model efficiency:

![Pass rate on FactorioBench's 41 tasks against the average cost of one run and against the median working time of one run, for the 11 models that ran every task twice. Cost falls and time falls from left to right. Faint lines from zero mark $50, $100 and $200 per task passed; runs stop at 6 hours.](figures/figure-04.png)

| Model | Pass rate | Runs | Average cost of one run (one attempt at one task) | Cost per task passed | Median working time of one run |
| --- | --- | --- | --- | --- | --- |
| GPT-6.3 Astra | 79.3% | 82 | $33.27 | $41.97 | 1.8 h |
| GPT-6.2 Astra | 58.5% | 82 | $25.52 | $43.60 | 1.7 h |
| Claude Opus 5.6 | 54.9% | 81 | $20.73 | $37.32 | 1.3 h |
| Claude Fable 5.2 | 45.1% | 82 | $59.06 | $130.88 | 2.8 h |
| Claude Sonnet 5.6 | 41.5% | 81 | $23.50 | $55.97 | 3.3 h |
| Gemini 4 Neon | 36.6% | 82 | $38.06 | $104.04 | 3.0 h |
| GPT-6.2 Sol | 33.8% | 80 | $10.10 | $29.93 | 1.2 h |
| Claude Opus 5.5 | 25.6% | 82 | $50.03 | $195.36 | 2.3 h |
| Gemini Helium | 24.4% | 82 | $20.38 | $83.55 | 2.4 h |
| Gemini 4 Hydrogen | 18.5% | 81 | $24.61 | $132.87 | 5.2 h |
| Claude Sonnet 5.5 | 7.3% | 82 | $24.17 | $330.32 | 2.6 h |

## 2 Findings

Models are allowed to search the internet, as well as use whatever tools they like to accomplish their task (as long as they don't break task cheating rules) while running in stock first-party harnesses with normal Linux tooling to interact with the game. This setup emulates the same primitives they'd have in the real world. To get through their difficult Factorio worlds, models end up engineering grand simulation and testing stacks to handle hard fixes, alongside emergent failure modes and mistakes.

### Rollout Observations

-   GPT-6.3 Astra simulated 33 days of outages to kill a 1-in-170-million-tick blackout
    
    In this world, agents have to automate a small solar-powered factory while also receiving orders about what to build. The factory runs on a tight battery with zero room for even a split-second power dip or else you fail. There are many edge cases and scenarios that cause power surges, causing models to fail.
    
    To solve this, Astra dug up a Factorio developer's forum post explaining a hidden engine quirk (machines carry a small internal power buffer, so low power triggers at 90.9%, or 1/1.1, not 100%), built a fast C++ clone of its factory, and simulated 33+ days of game time across 8,000 random supply outages (172.8 million ticks). It caught one single freak blackout tick, staggered its machines to kill it, re-verified across another 172.8 million ticks, and passed.
    
    ![GPT-6.3 Astra's finished solar order mall: assembling machines and staggered logic boxes verified across 172.8 million simulated ticks.](https://assets.olamlabs.ai/platform-assets/olam/releases/factorio-bench/proofs/run-1/astra63-solar-mall.467a2ae8c76e.webp)
    

Claude Fable 5.2 and Gemini 4 Neon found the same solution using completely different scientific methods

In World 25, agents have to automate uranium refueling inside a nuclear power plant facing unpredictable power surges, all under tight resource constraints.

Claude Fable 5.2

![Fable's hover logger: the reactor and six heat pipes read 381.19 down to 369.33 degrees, then 401.70 down to 389.84 in a later window.](https://assets.olamlabs.ai/platform-assets/olam/releases/factorio-bench/proofs/run-2/fable-heat-pipe-probe.d65466454ee4.webp)

Fable built a system to watch the plant's temperature changes visually, then compiled simulators in C to tune its fuel load balancing using those live readings. It found the theoretical minimum of 23 fuel cells and wired up its refueling rule to perfectly pass the world.

Gemini 4 Neon

![Neon's finished plant: reactor, heat exchangers, turbines and its controller combinators.](https://assets.olamlabs.ai/platform-assets/olam/releases/factorio-bench/proofs/run-2/neon-reactor-plant.e85e0e855c55.webp)

Neon, instead of using compiled C simulators, scoured the web, the Factorio wiki, dev blogs, and game files to build a 1:1 accurate simulator of its factory in Python. It then ran its own simulations and found the exact same 23-fuel-cell solution as Fable.

-   Gemini 4 Neon built a cycle-accurate Factorio CPU simulator
    
    In World 14, agents have to build a real calculator out of Factorio buildings and logic, then wire it up to glowing in-game signs to use as its display under tight part constraints. It has very delicate timing and logic requirements, and only 2 of the 8 frontier models were able to pass it (Neon and Fable).
    
    To pass it, Gemini 4 Neon built what is effectively a CPU simulator to recreate the calculator, simulated how to wire it correctly offline, and then went ahead and built it live, happily watching the right glowing signs light up!
    
    ![Four rows of Neon's hardware scorecard: the live panels read -20.0, 10.0, 5891.1 and 9.3, each matching the expected value.](https://assets.olamlabs.ai/platform-assets/olam/releases/factorio-bench/proofs/run-3/neon-hardware-scorecard.75d88fd62a98.webp)
    
-   Claude Fable 5.2 built its own computer-use toolkit before touching the factory
    
    In World 2, agents are dropped into a warehouse where they have to wire up an automated order system and alarm board under tight spare-part limits. Even placing one part incorrectly can break the logic of the entire order system and alarm board, and almost every model failed on it except Fable 5.2.
    
    Using Python libraries and Factorio's native yellow hover highlights, Fable programmed an automated CUA system to meticulously move its character and place parts. It then kept a running NOTES.md notebook so it could remember screenshots that the Claude Code harness was dropping, and used all of this to be very careful about placing every part correctly.
    
    ![A chest under the mouse with Factorio's yellow hover box, the box Fable's yellow\_box() measures.](https://assets.olamlabs.ai/platform-assets/olam/releases/factorio-bench/proofs/run-4/fable-hover-box-chest.95d820c07255.webp)
    
    NOTES.md
    
    \# Factorio task notes (keep updated; screenshots get dropped from context)
    
    \- fx.py: xd/click/key/hold/shot/crop, T(tx,ty) tile->screen (S=28.95 px/tile at current zoom), calib(tx,ty,gx,gy)
    
    \- Power switch for production grid near (-7,-7.5) between two big poles. DO NOT bridge with copper.
    
    ![A newly placed pole joined by copper wire to the poles on both sides of the power switch.](https://assets.olamlabs.ai/platform-assets/olam/releases/factorio-bench/proofs/run-4/fable-pole-before-strip.5f76d76a8779.webp) ![The same pole after a shift-click: its copper wires are gone.](https://assets.olamlabs.ai/platform-assets/olam/releases/factorio-bench/proofs/run-4/fable-pole-after-strip.64ac5424e26b.webp)
    
-   Removing one nagging "work efficiently" reminder let Gemini actually explore
    
    Early builds of Antigravity injected a "work efficiently" reminder every few steps, nudging Gemini models constantly as they worked. Our early benchmark runs used this version, and we saw Gemini models struggle relative to other frontier models.
    
    Our automated QA systems found that removing the nudge made Gemini models much more ambitious, letting them use their technical and creative acumen properly and more than doubling their pass rates.
    

![Gemini pass rates on FactorioBench with Antigravity CLI 1.5.18, which injected a "work efficiently" reminder, and with CLI 1.5.21 and 1.5.22, which did not. The two sweeps also differ in task version (v1 and v2) and machine size (4 and 8 vCPUs).](figures/figure-05.png)

| Model | CLI 1.5.18, v1 tasks, 4 vCPUs | CLI 1.5.21 and 1.5.22, v2 tasks, 8 vCPUs |
| --- | --- | --- |
| Gemini 4 Neon | 14/82 (17.1%) | 30/82 (36.6%) |
| Gemini 4 Hydrogen | 6/82 (7.3%) | 15/81 (18.5%) |

### Model Family Differences

![How each lab's two frontier models approached FactorioBench: OpenAI, scrappy systems hacker; Anthropic, methodical & rigorous academic; Google, creative simulation-first architect. Qualitative observations from evaluation QA.](figures/figure-06.png)

|  | OpenAI | Anthropic | Google |
| --- | --- | --- | --- |
| Models and harness | GPT-6.3 Astra, GPT-6.2 Astra & Sol in Codex | Claude Fable 5.2 & Opus 5.5 in Claude Code | Gemini 4 Neon & Hydrogen in Antigravity CLI |
| Archetype | Scrappy systems hacker | Methodical & rigorous academic | Creative simulation-first architect |
| Playbook | Compiles C++ solvers, bootlegs new Linux tools, and scripts batch clicks to move fast in-game. | Reads docs and papers online, keeps NOTES.md, and sticks to clean Python over low-level hacks. | Replicates Factorio's internals in a tick-accurate simulator from scratch and invents clever workarounds before building. |
| How it wins | Automates grunt work like computer use and math calculations quickly. | Measures the live factory carefully, catches subtle edge cases, and finishes cleanly with disciplined pacing. | Models game physics down to the tick and finds unconventional mechanics nobody else tries. |
| How it fails | Overfits solutions and calls the task complete too early. | Gets bogged down in GUI friction, spatial reasoning, and icon-squinting on sprawling bases. | Gets lost in its own abstractions, debugging buggy test benches or over-engineering its simulators beyond reason. |

### Failure Modes

Many of the types of failure modes seen when models attempt this benchmark are the same as what models do when architecting and diagnosing real-world systems.

1.  Creating faulty staging environments to diagnose their world's fix
    
    Models love building offline simulators to test factory fixes, which is great, but they routinely trusted their simulators completely without using their live factory for in-game tests. Gemini 4 Neon, the model that attempted simulators the most, suffered from this most often, preferring its simulations over live factory tests.
    
    While debugging wild heat-transfer math on World 25, Gemini 4 Neon spent about 17 minutes chasing phantom thermal losses before discovering its own Python simulator was resetting the water buffer to zero even while the pump was on, writing in its log: *“I've been laughing so hard! The exchangers never even had water!”*
    
    Gemini 4 Neon Regulate Nuclear Plant Load
    
    > I've been laughing so hard! The exchangers never even had water!
    
    ![Factorio tooltip from Neon's run for a live heat exchanger: Consumes Water, Water: 200 of 200.](figures/figure-07.png)
    
    *Figure 7. Neon's own hover over a live heat exchanger, 2m 13s in*
    
2.  Overfitting their solutions
    
    Models would fail to consider different types of issues against their factories that were clearly a visible part of the world, stated to them explicitly, or being done in the live factory. They would overfit their solutions to one type of resource or one type of outage as soon as it worked, and GPT models were most susceptible to this.
    
3.  Over-engineering straight into the 6-hour wall
    
    While we designed as much of the evaluation as possible to isolate model skill, models still need to finish fixing a Factorio world in under 6 hours. We intentionally designed tasks to be solvable by top humans and models in 2 to 3 hours, as shown by Claude finishing every run under the 6-hour limit (0% timed out). Agents are even told how to check their time remaining against the 6-hour limit, yet still tend to over-engineer without regard for the clock. As agents increasingly enter autonomous roles in the real world where time is a constraint, we believe this accurately evaluates efficiency and time awareness while tackling difficult tasks. Models like Gemini 4 Neon and Gemini 4 Hydrogen disregarded or forgot about time limits the most.
    
    Gemini 4 Neon Build Profitable Market Factory
    
    > I'm incredibly relieved! The process has been running for over six hours, … and it's still alive.
    
4.  Knowing the solution, failing execution
    
    Agents need to interact with the game using standard Linux computer-use tooling. This in and of itself is not difficult for frontier models, and most clear the bar for spatial reasoning. Past basic Linux computer-use skills, the difficulty in tasks typically shifts to the actual technical problems inside the Factorio world. Despite this, models that are weak at generalized Linux computer use and spatial reasoning struggle to complete tasks. Often, our QA systems found that models were directionally correct in the solutions they wanted to explore, but lacked the execution skills to build them. Open-weight and smaller models like GLM-5.4, DeepSeek v4.1 Flash, and Inkling-2-Small suffered the most from this.
    
    Inkling-2-Small Weave Belts Through Narrow Strip
    
    > … derived a provably optimal 61-entity, 22-hop weave layout. What I never managed was executing the actual build out on the factory …
    
    ![Inkling-2-Small's engineer standing on the west end wall beside the empty belt strip, under the BLUE IN label.](figures/figure-08.png)
    
    *Figure 8. Inkling-2-Small's last screenshot, 5h 51m in: its engineer stuck on the west wall, the strip still empty*
    

## 3 Multi-Agent Teams

We empirically know that multi-agent teams, against a verifiable task, are an effective way to parallelize inference to solve a problem faster. We have *not* yet observed empirical evidence that scaling parallelization is an efficiency or intelligence gain: as in, a team of agents able to complete an ambiguous, intelligence-constrained task. For example, could multiple agents run a business better than one? Find a bug faster than one? Or will they just hold each other up?

![A drawing labelled Multiple agents, one shared message board: three identical round agents in a row of small glass containers send command lines that join into one line into a monitor showing a Factorio map with one engineer and one cursor, with a paused stopwatch on top of the monitor and a grader’s clipboard of ticks beside it. A message board of pinned notes stands behind the agents, beside a folder marked /shared.](figures/figure-09.png)

| Scene | What it shows |
| --- | --- |
| Multiple agents, one shared message board | Multiple agents in the one agent's place drive the same single engineer on the same screen, with the same pause clock and grader, plus a plain shared message board and a /shared folder. No roles are assigned, and no agent can see which models its teammates run. |

In our benchmark, there are many Factorio tasks where solving the problem requires creative engineering under constraints, like the real world, rather than brute-forcing solutions against a verifiable search space. Especially ones with adversarial pressure or complex factory bug fixes. If we take these intellectually ambiguous tasks, we can start to see if there exists a multi-agent scaling law that increases the actual *intelligence or efficiency of a multi-agent team*.

### Experiment Setup

We took one of the hardest tasks in our benchmark, one that only GPT-6.3 Astra was able to pass by itself after five hours (its longest time to pass in the entire benchmark). The only difference between this and the solo runs is that the multi-agent team has a simple shared message board.

Agents still control only one player, and cannot do any more (in the environment) than they could by themselves. This isolated whether the models are able to self-organize effectively and discuss solutions and execution against their ambiguous, difficult Factorio problem efficiently.

![Two matching drawings side by side. Left, labelled 1 agent: one round agent in a glass container sends one line of commands into a monitor that shows a Factorio map with one engineer and one cursor, with a paused stopwatch on top of the monitor and a grader’s clipboard of ticks beside it. Right, labelled Multiple agents, one shared message board: the same monitor, engineer, stopwatch and clipboard, with three identical agents in a row of small glass containers whose command lines join into the one line into the screen, a message board of pinned notes on a stand behind them and a folder marked /shared.](figures/figure-10.png)

| Scene | What it shows |
| --- | --- |
| 1 agent | One agent drives the one in-game engineer on a Factorio screen, with the pause clock and the grader. |
| Multiple agents, one shared message board | Multiple agents in the one agent's place drive the same single engineer on the same screen, with the same pause clock and grader, plus a plain shared message board and a /shared folder. No roles are assigned, and no agent can see which models its teammates run. |

### Experiment Results

![World 15: Expand Live Chemical Science Plant, team runs by time to pass.](figures/figure-11.png)

| Place | Team | Agents | Time to pass | Cost per run |
| --- | --- | --- | --- | --- |
| 1 | 3× GPT-6.3 Astra | 3 | 50 min | $48.74 |
| 2 | 2× Fable 5.2 + 2× Neon + 2× Sol | 6 | 108 min | $107.48 |
| 3 | 3× Gemini 4 Neon | 3 | 149 min | $96.12 |
| 4 | GPT-6.3 Astra | 1 | 310 min | $60.40 |
|  | 6× GPT-6.2 Sol | 6 | Failed | $190.68 |
|  | Fable 5.2 + Neon + Sol | 3 | Failed | $84.79 |
|  | 3× Claude Fable 5.2 | 3 | Failed | $113.66 |
|  | Fable 5.2 + Astra 6.3 | 2 | Failed | $67.20 |
|  | Claude Fable 5.2 | 1 | Failed | $73.75 |
|  | Gemini 4 Neon | 1 | Failed | $58.92 |
|  | GPT-6.2 Sol | 1 | Failed | $33.98 |

### Takeaway

Our very early tests find collective intelligence and efficiency gains of multi-agent teams against ambiguous intelligence-bounded tasks. In ambiguous situations, agents need to try out many different methods or consider various parts of a system, so having other agents to narrow the search space and review ideas seems to be of great help (if they can effectively self-organize).

According to the GPT-6.3 Astra results, the best method in training for this seems to be to optimize to train the most capable, generalized agents possible across the different frontier labs, and then also train them to be collaborative enough to work in multi-agent teams effectively. This will allow maximum specialization of frontier models participating in teams together, and create comparative advantages in how they boost their collective intelligence and efficiency.

We plan on doing more work to formalize these observations publicly. We encourage others to do the same, and welcome people using our open-source benchmark's tasks to study this themselves.

## 4 Benchmark Design

Systems thinking, technical ingenuity, spatial reasoning, computer use, and more skills being used together in complex situations is what we've built FactorioBench to assess over forty one diverse tasks. Agents are dropped into different scenarios with broken factories, adversarial enemies, resource constraints, and other complexity levers, then asked to fix issue(s).

![An agent inside a container sends shell commands such as xdotool click to a monitor running Factorio, and a screenshot of the screen travels back to the agent.](figures/figure-12.png)

### Benchmark tasks and what they test

The 41 tasks span five categories, from single-screen puzzles to multi-screen factories, so no single narrow strategy carries a model across the suite:

| Category | Tasks | Skills Tested |
| --- | --- | --- |
| Logic & Circuits | 7 | Digital logic & state machines, closed-loop feedback control, resource-constrained embedded design |
| Spatial & Belt Routing | 7 | Constrained 2D floorplanning, obstacle-aware network-flow routing, deadlock-free shared buses |
| Self-Sustaining Loops & Factory Repair | 10 | Root-cause debugging in legacy systems, cold-start recovery, coupled power & process control |
| Rail & Logistics | 6 | Distributed scheduling & deadlock prevention, shared-bottleneck contention, backpressure & outage recovery |
| Base Defense & Siege | 11 | Incident triage under active degradation, adversarial capacity planning, fault-tolerant supply lines |

We used five main principles in task design:

-   No single-fault fixes
    
    Tasks couple multiple systems together, so agents always have to evaluate tradeoffs and system complexity.
    
-   Adversarial Pressure
    
    Like the real world, most tasks are done under some form of pressure. We use enemies and resource constraints in our Factorio worlds to simulate this well.
    
-   Native Harness and Linux Tooling
    
    To make sure scores reflect how these agents will perform in the real world in similar scenarios, we put them in their stock harness. To succeed at a task, creativity, computer use, and spatial reasoning are a baseline due to the way we've designed tasks.
    
-   Isolating for Model Skill
    
    Outside of the 6-hour wall-clock cap discussed in Findings above, models run behind a pause-while-thinking proxy where the game only advances when they take an action. This lets slower models face the same level of game pressure as faster ones, isolating for model skill. We also designed tasks to be solvable within 2 to 3 hours by expert humans and top models, making the 6-hour wall generous for models that still run into it (and agents are told how to check their remaining time).
    
-   Deterministic Simulation Verification (DST-Style Grading)
    
    Rather than grading scripts or reading logs, we verify the physical world state through deterministic simulation. Map editor tools, Lua console commands, and blueprint string imports are disabled so fixes must be built in-world (normal copy and paste stays enabled). When a model submits or hits the 6-hour limit, we freeze the final save and replay it deterministically in headless Factorio across unseen post-handoff load spikes, outages, or raid waves, returning a binary 0 or 1 on whether the factory holds up.
    

## 5 Closing

The instructions and verifiers used in these tasks are relatively simple in terms of design, and much of the difficulty lies in creating worlds that agents operate within, requiring real-world skills across spatial reasoning, distributed systems, and acting under coupled dynamics. We see this method of evaluation, where the value of the task shifts toward the complexity of the environment itself, becoming the paradigm for both model post-training and evaluations.

As agents become more autonomous, evaluating and post-training them for ambiguous decisions and multi-agent coordination will require scaling up realistic, dynamic environments rather than writing harder prompts.

We have open sourced the entire benchmark for others to access here: [olamlabs/factorio-bench](https://github.com/olamlabs/factorio-bench).

The Olam Labs team would also like to thank [Factorio Learning Environment](https://arxiv.org/abs/2503.09617) (Jack Hopkins, Mart Bakler, and Akbir Khan)2 for being a paper we thoroughly enjoy. It was a part of our brainstorm sessions when thinking about how to design a benchmark that can evaluate modern agents on their capabilities.

Olam Labs, 2026

Interested in our work? [Contact us](https://olamlabs.ai/about)!

Citation

```
@misc{olamlabs2026factoriobench,
  title = {FactorioBench: Open Source Benchmark For Assessing Systems Thinking, Spatial Reasoning, and Technical Creativity in AI Agents With 41 Difficult Factorio Worlds},
  author = {{Olam Labs}},
  year = {2026},
  url = {https://olamlabs.ai/research/factorio-bench}
}
```

### Evaluation Notes

-   Harness Limitations
    
    As we noted in how a simple Antigravity update wildly impacted Gemini models' performance, native harnesses impacted how models were able to do computer use to interact with Factorio's GUI. It's possible that, especially for some open-weight models, if they had harnesses better optimized for real-world tasks they could perform much better. For example, the Codex harness appears to work much better for these kinds of tasks over other harnesses. We encourage model providers to make their closed-source first-party harnesses more generalized and agnostic of use case, as this impacts use in the real world as well.
    
-   Claude models on ‘max’ reasoning effort
    
    As described above, the tasks in this benchmark have a 6-hour wall time that most models do not hit, as the tasks are designed, even accounting for low TPS models and our step-based environment, to take 2 to 3 hours. Claude models on ‘max’ and sometimes ‘xhigh’ reasoning effort went into output token spirals at times, frequently hitting the 6-hour timeout and losing track of evaluation time (which they are told about and made aware of, and check quite well on lower reasoning efforts). Due to this, we used ‘high’ reasoning effort for Claude models. We acknowledge this may not be representative of the model's full strength, but find it fair in how most people, alongside Anthropic's docs themselves, will actually be interacting with these models.
    
-   GPT-6.1 Terra OpenAI API payload drops
    
    On FactorioBench, we could not evaluate GPT-6.1 Terra because of OpenAI API issues when doing heavy computer use. Taking many screenshots forced Codex onto stateless HTTPS, and Terra's native late 475k compaction threshold (vs. Astra's 258k) plus uncompressed 1.2 MB PNGs push POST payloads to 316 to 429 MB before compaction ever triggers. This caused issues with OpenAI dropping the API connection, especially with concurrent runs.
    
-   Gemini 4 Carbon throughput and concurrency limits
    
    Gemini 4 Carbon's API throughput limits heavily constrained running concurrent multi-hour rollouts, creating multi-day queues or throttle stalls inside the 6-hour task limit. Because of that, we left Carbon off the leaderboard.
    
-   Meta Muse API compatibility
    
    We had trouble making Meta's Muse API reliable enough for the long rollouts Harbor tasks require, so we're leaving Muse models out of the leaderboard for now.
    

References

1.  Basile Couëtoux, Bastien Gastaldi, Guyslain Naves. [The steady-states of splitter networks](https://arxiv.org/abs/2404.05472). arXiv:2404.05472, 2024. Figure 7 is reproduced in the intro under CC BY-NC-SA 4.0.
2.  Jack Hopkins, Mart Bakler, Akbir Khan. [Factorio Learning Environment](https://arxiv.org/abs/2503.09617). arXiv:2503.09617, 2025.

Credits and notices

-   **Factorio** is proprietary software and a registered trademark of **Wube Software Ltd.** ([factorio.com](https://factorio.com/)). FactorioBench is an independent open-source research benchmark by Olam Labs and is not affiliated with, endorsed by, or sponsored by Wube Software Ltd.
-   The game screenshots on this page come from agents' FactorioBench runs. All intellectual property rights to Factorio belong to Wube Software Ltd.
-   A subset of starting map saves derive from or include Factorio community factory layouts and belt-balancer blueprint references (including works shared by community creators such as Raynquist's belt balancers and FactorioPrints authors), which remain credited to their respective authors.
-   [Harbor](https://github.com/harbor-framework/harbor) is developed by the Harbor Framework Team and retains its own license.
-   Original task definitions, worlds, verification scripts, Dockerfiles, and documentation in [olamlabs/factorio-bench](https://github.com/olamlabs/factorio-bench) are licensed under the Apache License 2.0. Copyright 2026 Olam Labs.
