---
name: Cybernetic System Analysis
description: Apply feedback loops, requisite variety, VSM, and leverage points to diagnose and improve complex systems
when_to_use: when refactoring systems with cascading failures, oscillations, fragility, slow adaptation, bullwhip effects, or unclear system behavior; when investigating production incidents with systemic causes; before architectural changes to existing systems
version: 1.0.0
languages: all
dependencies: understanding of system boundaries, basic systems thinking
---

# Cybernetic System Analysis

## Overview

Apply cybernetic principles to understand and improve complex systems. Based on work by Norbert Wiener, Stafford Beer, W. Ross Ashby, and Donella Meadows.

**Core principle:** Model the system before intervening. Use feedback loops, requisite variety, VSM, and leverage points to find optimal intervention points.

**Announce at start:** "I'm using the Cybernetic System Analysis skill to understand this system."

## When to Use

**Use when you see these symptoms:**
- Cascading failures (one failure triggers others)
- Oscillations (system swings between extremes)
- Fragility (small changes cause big problems)
- Slow adaptation (system can't respond to changes)
- Bullwhip effect (small demand changes cause huge supply swings)
- Drift (system slowly degrades without correction)
- Local optimization hurting global performance

**Use for:**
- Refactoring existing systems
- Investigating production incidents with systemic causes
- Before major architectural changes
- Analyzing organizational or process problems
- Supply chain or information flow issues

**Don't use for:**
- Greenfield design (use architecture skills first)
- Simple bugs with clear local causes (use debugging skills)
- When you can't observe or change the system

## The Four-Phase Workflow

**MANDATORY: Follow phases in order. Don't skip to solutions.**

### Phase 1: System Modeling

**Purpose:** Map the system before analyzing. Avoid premature interventions.

**Red flag:** "I already know what to fix" - You don't. Model first.

**Steps:**

1. **Define System Boundary**
   - What's controllable vs environmental?
   - Where do inputs enter and outputs leave?
   - Example: Microservice boundary includes service code, configs, immediate dependencies; excludes cloud provider, upstream service internals

2. **Map Feedback Loops**
   Use notation: `[Action] → [Effect] → [Feedback to Action]`

   - **Reinforcing loops** (amplify changes):
     * Retry storms: `Timeout → Retry → More Load → More Timeouts`
     * Success breeds success: `Good UX → More Users → More Investment → Better UX`

   - **Balancing loops** (stabilize):
     * Circuit breakers: `Errors → Open Circuit → Reduced Load → Service Recovers`
     * Auto-scaling down: `Low CPU → Remove Pod → Higher CPU per Pod`

   - **Identify delays**: Time between action and effect
     * Deployment lag, metric propagation, pod startup time

3. **Identify Control Mechanisms**
   - Where does system self-regulate? (automatic vs manual)
   - What sensors provide information? (logs, metrics, alerts)
   - What actuators enable change? (configs, feature flags, scaling knobs)

4. **Map Information Flows**
   - Who/what needs to know what, when?
   - Where do delays or distortions occur?
   - Communication patterns: broadcast, hierarchical, peer-to-peer

**Output:** System map showing boundaries, loops, controls, flows.

**Red flags:**
- Skipping to solutions without mapping
- Boundary too narrow (miss external forces) or too wide (can't act)
- Missing feedback delays (leads to wrong intervention timing)

---

### Phase 2: Cybernetic Analysis

**Purpose:** Apply cybernetic frameworks to diagnose dysfunction.

**Red flag:** "This analysis is overkill" - It's not. Systematic analysis finds highest-leverage fixes.

**Four Analysis Lenses:**

#### 1. Viable Systems Model (VSM)

Apply Beer's 5-system model (see @vsm-guide.md for detailed diagnostic questions):

- **System 1 (Implementation):** Primary operations doing the work
- **System 2 (Coordination):** Conflict resolution between S1 units
- **System 3 (Control):** Resource allocation and optimization
- **System 4 (Intelligence):** Environmental sensing and adaptation
- **System 5 (Policy):** Identity, values, governance

**Ask:** Is each system present and functioning? Are information channels clear?

**Common dysfunction:** Missing System 4 (no monitoring) or weak System 2 (services fight for resources).

#### 2. Ashby's Law of Requisite Variety

**Principle:** "Only variety can absorb variety" - Controller must match disturbance complexity.

**Assessment:**
- What disturbances does system face? (traffic spikes, failures, bad data, attacks)
- What responses can system produce? (scale, retry, fallback, circuit break)
- **Variety gap?** Disturbances > Responses = fragile system

**Example:**
```
Disturbances: Flash sale, slow gateway, retry storm, bad input
Responses: Fixed timeout only
Variety gap: 4 disturbances, 1 response = FRAGILE
```

**Intervention directions:**
- **Attenuate variety** (reduce incoming disturbances): rate limiting, validation, normalization
- **Amplify variety** (increase response options): graceful degradation, multiple retry strategies, circuit breakers

#### 3. Homeostasis & Regulation

**Ask:**
- What set points should system maintain? (latency, error rate, throughput)
- How does it detect deviation? (metrics, thresholds, anomaly detection)
- What corrective actions restore equilibrium? (auto-scaling, circuit breakers, backoff)

**Warning signs:**
- No set points defined (drift without correction)
- Detection too slow (feedback delay)
- Correction too weak (under-damped) or too strong (over-damped, oscillation)

**Example:** Auto-scaler oscillation = over-damped system, needs stabilization window.

#### 4. Goal-Directed Behavior

**Ask:**
- Are goals explicit and measurable? (SLOs, business metrics)
- Does system have feedback on goal achievement?
- Can system adapt strategy when goals aren't met?

**Dysfunction patterns:**
- Local optimization without global goals (each service optimizes independently)
- Conflicting goals (minimize cost vs maximize reliability)
- Goals without feedback (can't tell if succeeding)

**Output:** Analysis document identifying strengths, weaknesses, and gaps in each framework.

---

### Phase 3: Leverage Point Identification

**Purpose:** Find where to intervene for maximum impact with minimum effort.

**Red flag:** "Let's fix everything at once" - No. Find highest leverage first.

**Framework: Donella Meadows' Leverage Points** (see @leverage-points.md for details)

Ordered from **lowest to highest leverage:**

**Parameters & Buffers (Low Leverage - Easy but Weak):**
12. Constants, parameters (timeout values, retry counts, buffer sizes)
11. Buffers (queue sizes, connection pools, cache sizes)

**Structure (Medium Leverage - Harder but Stronger):**
10. Stock-and-flow structures (service boundaries, database schema, API contracts)
9. Delays (deployment frequency, metric lag, feedback cycles)
8. Balancing feedback loops (circuit breakers, auto-scaling down, rate limiting)
7. Reinforcing feedback loops (caching benefits, success metrics driving investment)
6. **Information flows** (observability, metrics dashboards, alerting) **← START HERE**

**Rules & Goals (High Leverage - Transformative):**
5. Rules (architecture principles, code standards, deployment policies)
4. Self-organization (plugin architectures, evolutionary design)
3. Goals (purpose of the system)
2. Paradigms (mindset from which system arises)
1. Transcending paradigms (ability to change paradigms)

**Selection Strategy:**

1. **Start with information flows (#6)** - Often highest practical ROI
   - What's invisible that should be visible?
   - Where do people lack context to make good decisions?
   - Example: Adding latency metrics often reveals bottlenecks

2. **Look for feedback loop opportunities (#7-8)**
   - Can we add automatic correction?
   - Are there virtuous cycles to strengthen?
   - Example: Circuit breaker adds balancing feedback

3. **Consider structural changes (#9-10) only if:**
   - Information and feedback loops are already good
   - Problem is truly structural, not informational

4. **Question goals and paradigms (#2-3) when:**
   - System is "working as designed" but producing bad outcomes
   - All lower-level interventions have diminishing returns

**Output:** Prioritized list of intervention points with leverage level noted.

**Red flag:** Recommending parameter changes (#12) before trying information flows (#6).

---

### Phase 4: Intervention Design

**Purpose:** Translate analysis into concrete actions using proven patterns.

**Red flag:** "I'll just implement all the patterns" - No. Pick based on analysis.

**Pattern Library by Cybernetic Principle:**

#### Adding Feedback Loops

**Pattern: Visibility First**
- Make system state observable before attempting control
- Add metrics, logging, tracing at decision points
- Example: Request latency by endpoint → reveals bottlenecks

**Pattern: Negative Feedback (Balancing)**
```
Problem: Service overload
Cybernetic: Missing balancing feedback loop
Intervention:
  - Detect: Monitor queue depth, latency, error rate
  - Decide: Threshold-based triggers
  - Act: Circuit breaker, rate limiter, load shedding
```

**Pattern: Positive Feedback (Reinforcing)**
```
Problem: Slow adoption of new feature
Cybernetic: Weak reinforcing loop
Intervention:
  - Measure usage and value metrics
  - Broadcast successes (make visible)
  - Invest more in what works (amplify)
```

#### Increasing Requisite Variety

**Pattern: Variety Amplification**
```
Problem: System fragile to unexpected inputs
Cybernetic: Controller variety < disturbance variety
Intervention:
  - Add fallback strategies (graceful degradation)
  - Multiple retry policies (immediate, exponential, circuit break)
  - Feature flags for A/B testing responses
  - Chaos engineering to discover needed variety
```

**Pattern: Variety Attenuation**
```
Problem: Too many edge cases overwhelming system
Cybernetic: Input variety too high
Intervention:
  - Input validation and normalization
  - Rate limiting by client/endpoint
  - Grouping similar requests
  - Clear API contracts (reduce surprise)
```

#### Improving Information Flow

**Pattern: Reduce Delay**
```
Problem: Slow response to issues
Cybernetic: Feedback delay too long
Intervention:
  - Real-time dashboards vs daily reports
  - Streaming metrics vs batch aggregation
  - Automated alerts vs manual checking
```

**Pattern: Reduce Distortion (Bullwhip Effect)**
```
Problem: Small demand change causes huge supply swings
Cybernetic: Information amplifies through levels
Intervention:
  - Share actual demand data across levels
  - Reduce batch sizes (more frequent smaller updates)
  - Coordinate between stages
  - Add transparency (eliminate information hiding)
```

**Pattern: Complete Information Channels**
```
VSM Analysis: System 4 can't scan environment
Intervention:
  - Add external monitoring (competitor analysis, user research)
  - Create experimentation framework
  - Regular retrospectives and learning reviews
```

#### Establishing Homeostasis

**Pattern: Define Set Points**
```
Problem: System drifts without correction
Cybernetic: No target state defined
Intervention:
  - Establish SLOs (latency, availability, error rate)
  - Document acceptable ranges
  - Create baseline metrics
```

**Pattern: Automatic Regulation**
```
Problem: Manual intervention required for stability
Cybernetic: Missing automatic control
Intervention:
  - Auto-scaling based on load
  - Self-healing mechanisms
  - Automated rollback on errors
```

#### Clarifying Goals

**Pattern: Goal Alignment**
```
Problem: Local optimizations harm global performance
Cybernetic: Conflicting or unclear goals
Intervention:
  - Define system-level goals (not just component goals)
  - Make trade-offs explicit
  - Shared metrics across teams
  - Example: "Optimize for user value" not "maximize uptime"
```

**Output:** Concrete intervention plan with patterns selected based on Phase 2 analysis.

---

## Quick Reference: Symptom → Intervention

Use this table for fast pattern lookup (but still do full analysis when possible):

| Symptom | Cybernetic Cause | First Intervention | Leverage Point |
|---------|------------------|-------------------|----------------|
| Cascading failures | Missing negative feedback | Circuit breakers, bulkheads | #8 (feedback loop) |
| Oscillations (thrashing) | Over-strong feedback or delays | Damping (stabilization window), reduce gain | #9 (delays) + #8 |
| Slow adaptation | Feedback delay too long | Reduce metric lag, increase deployment frequency | #9 (delays) |
| Fragility | Insufficient variety | Graceful degradation, multiple strategies | Variety amplification |
| Bullwhip effect | Information hiding/distortion | Share actual demand, reduce batch sizes | #6 (information flows) |
| Drift from goals | No feedback on achievement | Goal metrics, regular review | #3 (goals) |
| Can't scale | Structural bottleneck | Redesign (queues, async, caching) | #10 (structure) |
| Team confusion | Missing information | Documentation, dashboards, alerts | #6 (information flows) |
| Manual toil | No automatic regulation | Auto-scaling, self-healing | #8 (feedback loop) |

---

## Red Flags - STOP and Model the System

These phrases mean you're skipping analysis:

- "I already know what to fix"
- "This analysis is overkill for this simple problem"
- "Let's just try this and see"
- "We'll adjust the timeout and see if it helps"
- "Obviously we need to..."

**All of these mean: Go back to Phase 1, model the system.**

Jumping to solutions without cybernetic analysis usually means:
- Fixing symptoms, not causes
- Intervening at wrong leverage point
- Missing better solutions
- Making problem worse

---

## Common Mistakes

### ❌ Skipping System Modeling
**Symptom:** Jumping directly to solutions without mapping loops
**Why bad:** Miss root causes, intervene at wrong points
**Fix:** Force yourself through Phase 1 first

### ❌ Tweaking Parameters Without Framework
**Symptom:** "Let's increase the timeout to 10 seconds"
**Why bad:** Parameters (#12) are lowest leverage
**Fix:** Use leverage point framework, try information flows (#6) or feedback loops (#8) first

### ❌ Adding Features Without Variety Analysis
**Symptom:** "We need caching and retries and circuit breakers and..."
**Why bad:** Random feature accumulation, no systematic approach
**Fix:** Assess requisite variety gap, pick interventions to close it

### ❌ Ignoring Feedback Delays
**Symptom:** "Auto-scaler should work, I don't understand why it oscillates"
**Why bad:** Delays cause instability in control systems
**Fix:** Map delays explicitly, add damping mechanisms

### ❌ Treating Symptoms
**Symptom:** "Users are complaining, let's increase capacity"
**Why bad:** Capacity is a parameter (#12), doesn't fix underlying issue
**Fix:** Model the system, find the feedback loop causing overload

---

## Related Skills

**Before applying cybernetics:**
- `systematic-debugging` - Find root causes before systemic analysis
- `root-cause-tracing` - Trace bugs deep in execution
- `tracing-knowledge-lineages` - Understand why system exists as-is

**When using cybernetics:**
- `preserving-productive-tensions` - When trade-offs have no "right" answer
- VSM, leverage points, requisite variety → This skill

**After cybernetic analysis:**
- Architecture skills - For structural redesigns
- `test-driven-development` - Implement interventions with tests

---

## Remember

- **Model before intervening** - Phase 1 is mandatory
- **Use leverage points** - Start with information flows (#6)
- **Assess requisite variety** - Controller must match disturbances
- **Map feedback loops** - Understand dynamics before changing them
- **Define set points** - Systems need targets for regulation
- **Announce skill usage** - "I'm using Cybernetic System Analysis to understand this system"

## Further Reading

- Donella Meadows: "Thinking in Systems" and "Leverage Points"
- Stafford Beer: "Brain of the Firm" (VSM)
- W. Ross Ashby: "An Introduction to Cybernetics" (requisite variety)
- Norbert Wiener: "Cybernetics: Or Control and Communication"
- Santa Fe Institute: Research on complex adaptive systems
