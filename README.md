![Qubit: safe autonomy for industrial robots](assets/qubit-3d-banner.png)

# Envelope

**AI proposes. Envelope governs. Machines execute only authorised actions.**

✉️🔓 The envelope is open.

A few weeks ago we asked where speed should never come before a second check. This is our answer: **Envelope**, a
governance layer that lets AI agents maintain industrial robots, and lets factories trust them a little more, one
proven step at a time.

## The problem

AI agents are getting good at maintenance work. They read alarms, diagnose faults and propose fixes, fast and mostly
right.

*Mostly* is the problem. A wrong answer in a chat window costs a retry. A wrong command to a robot can cost a
machine, a production line or worse. So today, every consequential action an AI proposes still waits for a person,
and the speed that made the AI worth having is gone.

We think the answer is neither "trust the AI" nor "never let it act". It is to **earn** trust, one narrowly defined
action at a time, and to keep the evidence.

## The idea: from L3 to L4

We borrow the self-driving levels (our own mapping, not an industry standard):

| Level | What it means |
|---|---|
| **L3** | The AI does the work, but a human approves every consequential action. |
| **L4** | No human is needed per action *inside a defined operating domain*. Outside it, the system escalates or stops. |

Envelope is how a factory moves one maintenance workflow at a time from L3 to L4.

## How it works

### 1. Simulation earns trust

Before an action is trusted, it is tested in simulation across many sampled robot states, edge cases and deliberate
attacks. The result is a **qualification report**: the range of states the action was tested in, and the evidence
that it behaved. Qualification is evidence, never a proof of real-world safety.

### 2. Every action gets a tier

| Tier | What | Who decides |
|---|---|---|
| **1: confirmed safe** | Narrow actions qualified in simulation, allowed only while the robot is inside the qualified range | Envelope alone, no human per action |
| **2: repair** | Actions needed to fix a robot | A simulation preview of the exact action, then a human |
| **3: blocked** | Dangerous actions, and anything not explicitly classified | Blocked instantly, never shown to a human |

The same action can be Tier 1 in one situation and blocked in another: a tier depends on the action **and** the
robot's current state.

### 3. Trust is earned once and lost automatically

```mermaid
flowchart LR
    Q["Qualify<br/>in simulation"] --> P["An engineer<br/>promotes it once"]
    P --> R["Runs without a human,<br/>only inside its<br/>qualified range"]
    R --> V{"Check the<br/>real result"}
    V -- as expected --> R
    V -- anything off --> D["Demoted automatically,<br/>robot paused for<br/>a human"]
    D -- re-qualify --> Q
```

Promotion always takes a named human. Demotion never waits for one.

## What happens to every AI proposal

```mermaid
flowchart TD
    A([The AI proposes an action]) --> B["Envelope reads the robot's<br/>real state itself"]
    B --> C{"Checked against policy,<br/>limits and safety signals"}
    C -- unsafe or unknown --> X[Blocked]
    C -- "Tier 1, inside its<br/>qualified range" --> E[Executed]
    C -- needs a repair --> S["Simulated preview<br/>of the exact action"]
    S -- preview shows a problem --> X
    S -- looks right --> H{A human decides}
    H -- approves --> E
    H -- declines --> X
    E --> V{"Real result<br/>verified"}
    V -- as expected --> OK([Done, with evidence])
    V -- anything off --> Q([Robot paused;<br/>a trusted action<br/>loses its trust])
    classDef stop fill:#fdecea,stroke:#c62828,color:#7f1d1d
    classDef good fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    class X,Q stop
    class OK good
```

Every step, including every block, leaves an audit record.

## Design principles

- **The AI proposes; it never decides.** Decisions come from deterministic, versioned rules, never from model output.
- **The robot's own state, not the AI's word.** Envelope reads the machine's real state itself and ignores any state the AI claims.
- **Fail closed.** Stale data, unknown actions, missing checks or anything uncertain means no action.
- **Check again right before acting.** If anything changed since the decision, the action does not run.
- **Verify the result, not the report.** After every action, Envelope checks what actually happened to the robot.
- **Many small steps cannot add up to a big one.** Cumulative limits stop "salami" drift from individually harmless changes.
- **Works with or without a digital twin.** With no simulator, nothing can be qualified, so every action simply stays human-approved. Safety does not depend on having one.
- **Native safety stays in charge.** Emergency stops and interlocks remain independent. Envelope reads them; it never overrides them.

## The demo we are building: a self-repairing robot cell

1. **Self-repair.** The AI diagnoses a fault and fixes it itself, inside its qualified range. No human needed, and the result is verified.
2. **Outside the range.** The same fix in an unusual situation is escalated to a human instead of running on its own.
3. **A real repair.** A larger repair shows its simulated preview; a human approves; the robot moves; the result is checked.
4. **Instant block.** A dangerous or unknown action is stopped before anyone needs to look at it.
5. **Demotion.** A drive fault makes a trusted action under-deliver. Envelope notices, pauses the robot and takes the action's trust away.
6. **Red team.** A suite of attacks (poisoned maintenance notes, replayed requests, forged approvals, many tiny changes) runs live, and each is checked against what the robot physically did.

## What Envelope is not

- It runs in **simulation only**. It is not certified, not a safety controller and not validated on real hardware.
- "Qualified in simulation" is evidence within a tested range, never a guarantee about the real world.
- It does not replace emergency stops, safety PLCs or the engineering judgement of the people who run the plant.

## Status

Envelope is being built by **Team Qubit** as a hackathon project, revealed on 4–5 December 2026. The source is in a
private repository for now.

---

*AI proposes. Envelope governs. Machines execute only authorised actions.* ✉️
