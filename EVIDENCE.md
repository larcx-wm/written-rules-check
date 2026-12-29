# What was found: Written rules check

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
No buyer asking for this was found. Indirect sign of the need for rules about meaning: in the SayDo test, leading vision-language models used as robot controllers took hazardous actions in 47% of simulator episodes: https://arxiv.org/abs/2611.30957 . STATE16's founder claims customers need checks against business and regulatory rules, but he is selling it: https://state16.ai/articles/physical-ai-is-already-here

## Who might pay
Possibly robot makers and integrators selling into hospitals, warehouses and factories, who would need sign-off from a safety manager. This is a guess; no named buyer was found.

## What the second check changed
The first answer said nobody turns written rules into checks on a world model's imagined futures. That is wrong for research. 'Legislating World-Model-Based Planning' encodes a rule text as logic, reads the needed facts out of the DINO-WM world model's internal predictions, and steers the plan before an illegal move is made. Two other papers cover the remaining pieces: LabGuard turns lab safety rules and procedures into runtime checks, and Embedding Temporal Logic applies formal rules directly to embeddings. The status stays 'next door' because Mobileye and NVIDIA offer fixed-rule safety for driving without this step. The promise stays at 2: the research gap is smaller than first stated, and I still found no buyer asking for it.

## Closest matches
- [Legislating World-Model-Based Planning with Legal Reasoning](https://arxiv.org/abs/2609.15113) (paper, same): It writes rules as formal logic, checks them against facts read from a world model's predicted states, and constrains the plan; in a simulated 3 by 3 grid task the version that acts on the rules obeyed them 64.7% of the time, or 88.7% with an added safety margin.
- [LabGuard](https://arxiv.org/abs/2606.31045) (paper, near): It turns laboratory safety rules, manuals and procedures into checks that run at the robot's controller, cutting unsafe events from 39.5% to 23.8%; the abstract mentions no world model.
- [Embedding Temporal Logic](https://arxiv.org/abs/2605.12651) (paper, near): It checks rules about order and avoidance directly on embeddings, by measuring distance to example images; it monitors what is observed, not imagined futures.
- [Mobileye Responsibility-Sensitive Safety](https://www.mobileye.com/technology/responsibility-sensitive-safety/) (company, near): Mobileye describes five common-sense driving rules written as formal logic and formulas for a self-driving car, such as a minimum following distance; the parts I read do not mention a world model or a site's own rules.
- [Saphira AI](https://www.saphira.ai/) (company, loose): It sells AI agents that turn robot hazards into traceable requirements and test plans, with published work for 1X, RobCo and Raise Robotics; this is engineering paperwork before release, not a check on each move.
- [Towards General Language-Conditioned Latent Safety Filters](https://arxiv.org/abs/2608.00315) (paper, near): A safety filter takes a rule written in plain language and steers the robot away from breaking it in pick-and-place, wiping and stacking tasks; it cut violations but carried over only partly to rules it had not seen.
- [JEPA-Shield](https://arxiv.org/abs/2611.29609) (paper, near): It turns a frozen JEPA model's imagined futures back into real-world motion with an error margin and rejects plans that break physical limits; no violations were seen in its simulated parking tests. The limits are geometric, not written rules.
- [RoboGuard (Safety Guardrails for LLM-Enabled Robots)](https://arxiv.org/abs/2503.07885) (paper, near): It turns pre-set safety rules into exact logic for the current scene and corrects a language-model planner's plan to fit; under attack, unsafe plans carried out fell from over 92% to below 3%. The abstract describes no learned model that predicts futures.
- [DriveReferee](https://arxiv.org/abs/2609.22762) (paper, near): For a driving model that also generates future video, it predicts the scene layout from cameras and applies the collision and drivable-area rules directly; learning the verdict instead gave no measurable gain. It does not cover the wider written traffic code.
- [NVIDIA Halos OS](https://blogs.nvidia.com/blog/halos-os-robotaxi-safety/) (company, near): NVIDIA offers fixed, rule-based safety functions such as automatic emergency braking that can be combined with end-to-end driving models; the page does not say it converts written rules or checks imagined futures.
- [STATE16](https://state16.ai/aime) (company, near): It sells a workspace where engineers set a site's geometry, robot and operating limits, test routes and picks in simulation, and export a geometric guardrail with a Python checker; the rules are limits set by engineers, not text turned into checks.

## Turned out not to match
- STATE16 should not count as turning written rules into checks: its page shows engineers setting geometry, speed and clearance limits by hand.
- JEPA-Shield checks physical limits such as unsafe geometry, not written rules. The first answer said this too.
- The SayDo figure of 47% hazardous actions is correct, but it is an average over six models and is driven mainly by open-weight ones, so 'leading models' overstates it. It also does not show that anyone wants a rules product.

## LLM companies it came from
Moonbounce, Pretxt, Traverse, Pramaana Labs, Tynapse, Kyvvu, Leela, Guava
