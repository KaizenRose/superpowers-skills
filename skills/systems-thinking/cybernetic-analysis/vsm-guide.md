# Viable Systems Model (VSM) Diagnostic Guide

**Source:** Stafford Beer's "Brain of the Firm" and "The Heart of Enterprise"

**Core principle:** Every viable (self-sustaining) system has 5 subsystems that work together. Missing or dysfunctional subsystems cause predictable problems.

---

## The 5 Systems

```
┌─────────────────────────────────────────────────────┐
│              System 5: Policy                       │
│              (Identity, Values, Governance)         │
└─────────────────────────────────────────────────────┘
                        ↕
┌─────────────────────────────────────────────────────┐
│         System 4: Intelligence                      │
│         (Environmental Scanning, Adaptation)        │
└─────────────────────────────────────────────────────┘
                        ↕
┌─────────────────────────────────────────────────────┐
│      System 3: Control                              │
│      (Resource Allocation, Optimization)            │
└─────────────────────────────────────────────────────┘
              ↕                 ↕
┌──────────────────────┐  ┌─────────────────────────┐
│   System 2:          │  │   System 3*:            │
│   Coordination       │  │   Audit                 │
│   (Conflict          │←→│   (Spot Checks,         │
│    Resolution)       │  │    Sporadic Monitoring) │
└──────────────────────┘  └─────────────────────────┘
              ↕
┌─────────────────────────────────────────────────────┐
│  System 1: Implementation (Primary Operations)      │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐            │
│  │ Unit A  │  │ Unit B  │  │ Unit C  │            │
│  └─────────┘  └─────────┘  └─────────┘            │
└─────────────────────────────────────────────────────┘
```

---

## System 1: Implementation (Primary Operations)

**What:** The operational units doing the actual work. These are the "doers" creating value.

**Software examples:**
- Individual microservices (payment, order, inventory)
- Development teams building features
- Database instances handling queries
- Worker processes executing jobs

**Characteristics:**
- Autonomous within constraints
- Produce direct value (serve requests, process data)
- Interact with environment (users, external systems)
- Have local feedback loops

### Diagnostic Questions

✅ **Is System 1 present and functioning?**
- [ ] Are operational units clearly defined?
- [ ] Do they have sufficient autonomy?
- [ ] Can they respond to local conditions without central approval?
- [ ] Are they producing value?

❌ **Common dysfunctions:**
- **Over-centralized:** Units can't make local decisions, everything escalates
- **Under-resourced:** Units can't do their job effectively
- **Unclear boundaries:** Units step on each other's toes
- **No local feedback:** Units don't know if they're succeeding

**Example:**
```
Healthy: Each microservice handles its domain autonomously
Dysfunctional: All requests require central approval service
```

---

## System 2: Coordination (Conflict Resolution)

**What:** Prevents System 1 units from interfering with each other. Coordinates without centralizing.

**Software examples:**
- Load balancers (distribute traffic to prevent overload)
- Message queues (coordinate async work between services)
- Service mesh (manage service-to-service communication)
- Rate limiters (prevent one client from starving others)
- Resource quotas (prevent one service from consuming all memory)
- Deployment orchestration (prevent simultaneous deploys)

**Characteristics:**
- Dampens oscillations
- Resolves resource conflicts
- Enables smooth cooperation
- Works automatically (not manual escalation)

### Diagnostic Questions

✅ **Is System 2 present and functioning?**
- [ ] Is there automatic coordination between operational units?
- [ ] Are resource conflicts resolved without escalation?
- [ ] Do units operate smoothly together?
- [ ] Are there mechanisms to prevent oscillation or thrashing?

❌ **Common dysfunctions:**
- **Missing:** Units fight for resources, constant conflicts
- **Weak:** Conflicts resolved manually or slowly
- **Over-strong:** Units are over-constrained, can't operate autonomously

**Example:**
```
Healthy: Load balancer prevents any service instance from overloading
Dysfunctional: Services compete for database connections, causing timeouts
```

---

## System 3: Control (Resource Allocation & Optimization)

**What:** Allocates resources to System 1 units, optimizes current operations, maintains stability.

**Software examples:**
- Capacity planning (allocate infrastructure budget)
- Auto-scaling rules (allocate compute based on load)
- Resource limits (CPU, memory quotas per service)
- Budget allocation (engineering time per project)
- SRE team (maintains production stability)
- Incident response (restores system to working state)

**Characteristics:**
- Focus on **now** (not future)
- Inside focus (optimize what we have)
- Commands and controls System 1
- Works with System 2 to maintain stability

### System 3* (Audit)

Special subsystem: Sporadic, direct checks on System 1 bypassing normal reporting.

**Software examples:**
- Chaos engineering (test actual resilience, not reported resilience)
- Penetration testing (test actual security)
- Manual spot-checks of production data
- Direct customer feedback (bypass metrics dashboards)

### Diagnostic Questions

✅ **Is System 3 present and functioning?**
- [ ] Is there resource allocation process?
- [ ] Can system optimize current operations?
- [ ] Is someone responsible for stability?
- [ ] Are resources matched to demand?

✅ **Is System 3* (Audit) present?**
- [ ] Are there spot checks bypassing normal reporting?
- [ ] Do you test what's actually happening vs what's reported?
- [ ] Can you detect gaming of metrics?

❌ **Common dysfunctions:**
- **Missing:** No capacity planning, reactive resource allocation only
- **Too strong:** Micro-management, units can't operate autonomously
- **No audit:** Only see filtered reports, miss ground truth
- **Conflicting priorities:** System 3 and System 5 disagree on goals

**Example:**
```
Healthy: SRE team monitors SLOs, allocates resources to maintain reliability
Dysfunctional: No capacity planning, constantly running out of resources
```

---

## System 4: Intelligence (Environmental Scanning & Adaptation)

**What:** Scans external environment, plans for future, models alternatives, proposes adaptations.

**Software examples:**
- Monitoring and alerting (detect problems before users do)
- A/B testing and experimentation (learn what works)
- Competitor analysis (understand market)
- User research (understand needs)
- Technology radar (track emerging tools)
- Post-mortems and retrospectives (learn from incidents)
- Threat modeling (anticipate security risks)
- Architecture review (evaluate future scalability)

**Characteristics:**
- Focus on **future** (not now)
- Outside focus (environment, not internal)
- Proposes adaptations to System 3/5
- Scans for opportunities and threats

### Diagnostic Questions

✅ **Is System 4 present and functioning?**
- [ ] Does system scan environment for changes?
- [ ] Is there process for learning and adaptation?
- [ ] Can system anticipate problems before they occur?
- [ ] Are experiments and alternatives explored?
- [ ] Is competitive/market intelligence gathered?

❌ **Common dysfunctions:**
- **Missing:** Purely reactive, blindsided by changes
- **Weak:** Learns slowly, adapts late
- **Disconnected:** Intelligence gathered but not acted on
- **Overwhelmed:** So much data, no synthesis

**Example:**
```
Healthy: Monitoring detects degradation, team adapts before outage
Dysfunctional: Users report outages, team surprised every time
```

---

## System 5: Policy (Identity, Values, Governance)

**What:** Defines purpose, identity, values, ultimate goals. Balances System 3 (internal focus) and System 4 (external focus).

**Software examples:**
- Architecture principles ("Stateless services", "Event-driven")
- Engineering values ("Move fast", "Reliability over features")
- Company mission and vision
- Governance model (who decides what)
- Strategic direction (what we're building toward)
- Trade-off resolution (when 3 and 4 disagree)
- Culture and norms

**Characteristics:**
- Defines "What are we?"
- Sets ultimate goals
- Resolves conflicts between inside (System 3) and outside (System 4)
- Rarely changes (identity is stable)

### Diagnostic Questions

✅ **Is System 5 present and functioning?**
- [ ] Is system purpose clear and communicated?
- [ ] Are values explicit?
- [ ] Is there governance for strategic decisions?
- [ ] Can conflicts between stability (S3) and adaptation (S4) be resolved?

❌ **Common dysfunctions:**
- **Missing:** No clear identity, purpose drift
- **Vague:** Values stated but not practiced
- **Conflicting:** Different teams have different understanding of purpose
- **Too rigid:** Can't adapt identity to changing environment
- **Too flexible:** Identity changes constantly, no stability

**Example:**
```
Healthy: "We value reliability over features" guides all trade-off decisions
Dysfunctional: Team constantly argues over priorities, no shared values
```

---

## Information Channels Between Systems

VSM requires information to flow between systems. Blocked channels cause dysfunction.

### Critical Channels

**System 1 ↔ System 2:**
- S1 sends: Status, resource usage, conflicts
- S2 sends: Coordination signals, constraints

**System 1 ↔ System 3:**
- S1 sends: Performance metrics, resource needs
- S3 sends: Resource allocations, commands

**System 3 ↔ System 4:**
- S3 sends: Current state, capabilities, constraints
- S4 sends: Environmental changes, adaptation proposals

**System 4 ↔ System 5:**
- S4 sends: Opportunities, threats, proposals
- S5 sends: Strategic direction, values

**System 3 ↔ System 5:**
- S3 sends: Operational constraints, immediate needs
- S5 sends: Goals, priorities, resource authority

### Diagnostic Questions

✅ **Are information channels clear and functioning?**
- [ ] Does each system receive the information it needs?
- [ ] Is information flow timely (not delayed)?
- [ ] Is information accurate (not distorted)?
- [ ] Can systems communicate directly (not only through hierarchy)?

❌ **Common dysfunctions:**
- **Blocked:** Information doesn't reach where it's needed
- **Delayed:** By time information arrives, it's stale
- **Distorted:** Information filtered or modified in transit
- **Overloaded:** Too much information, signal lost in noise

---

## VSM Analysis Workflow

Use this checklist when applying VSM:

### Step 1: Identify the Systems

- [ ] **System 1:** What are the operational units?
- [ ] **System 2:** What coordinates them?
- [ ] **System 3:** Who allocates resources and maintains stability?
- [ ] **System 3*:** What audit mechanisms exist?
- [ ] **System 4:** How does system scan environment and learn?
- [ ] **System 5:** What defines identity and purpose?

### Step 2: Check Each System

For each system, ask:
- [ ] Is it present?
- [ ] Is it functioning?
- [ ] Is it too strong or too weak?
- [ ] Does it have what it needs?

### Step 3: Check Information Channels

- [ ] S1 ↔ S2: Operations and coordination communicate?
- [ ] S1 ↔ S3: Operations and control communicate?
- [ ] S3 ↔ S4: Present and future perspectives communicate?
- [ ] S4 ↔ S5: Intelligence and policy communicate?
- [ ] S3 ↔ S5: Control and policy communicate?

### Step 4: Identify Dysfunctions

Common patterns:
- **Missing System 4:** Reactive, never anticipates problems
- **Weak System 2:** Constant conflicts, manual coordination
- **Over-strong System 3:** Micro-management kills autonomy
- **Vague System 5:** No shared understanding of purpose
- **Blocked S3-S4 channel:** Strategy disconnected from operations

---

## Software System VSM Examples

### Example 1: E-Commerce Platform

**System 1:** Product, Cart, Checkout, Payment, Fulfillment services
**System 2:** API gateway (rate limiting), service mesh (circuit breakers), message queues
**System 3:** SRE team, capacity planning, incident response, auto-scaling
**System 3*:** Chaos engineering, penetration testing, manual DB spot-checks
**System 4:** Monitoring/alerts, A/B testing, user research, post-mortems, tech radar
**System 5:** Architecture principles ("Event-driven", "API-first"), company mission

**Dysfunction:** Missing System 4 intelligence → Team blindsided by competitor features

### Example 2: Startup Engineering Team

**System 1:** Engineers building features
**System 2:** Code review, CI/CD pipeline, shared Slack channels
**System 3:** Engineering manager (resource allocation), on-call rotation
**System 3*:** Founder talking directly to customers, skip-level 1:1s
**System 4:** Retrospectives, customer feedback, error monitoring
**System 5:** Company values, product vision

**Dysfunction:** Weak System 2 → Engineers blocked on each other, thrashing

---

## VSM Intervention Patterns

### Missing System Interventions

**If System 1 missing:**
- Define operational units with clear boundaries
- Give units autonomy and resources

**If System 2 missing:**
- Add coordination mechanisms (load balancer, message queue, rate limiter)
- Don't solve with System 3 control - that's micro-management

**If System 3 missing:**
- Create resource allocation process
- Assign ownership for stability

**If System 3* missing:**
- Add audit mechanisms (chaos testing, spot-checks)
- Bypass normal reporting channels

**If System 4 missing:**
- Add monitoring, alerting, experimentation
- Create learning process (retrospectives)

**If System 5 missing:**
- Define purpose, values, principles
- Create governance model

### Channel-Clearing Interventions

**If S3-S4 channel blocked:**
- Create regular sync meetings
- Shared dashboards visible to both
- Rotate people between roles

**If S1-S3 channel blocked:**
- Add metrics and dashboards
- Reduce reporting overhead
- Give S1 direct access to S3

---

## Common Mistakes

### ❌ System 3 Doing System 2's Job
**Symptom:** Managers manually resolving every conflict between teams
**Problem:** Should be automatic coordination (S2), not manual control (S3)
**Fix:** Add coordination mechanisms (queues, rate limiters, load balancers)

### ❌ No System 4
**Symptom:** Always reactive, blindsided by problems
**Problem:** No environmental scanning or learning
**Fix:** Add monitoring, post-mortems, experimentation

### ❌ System 5 Too Vague
**Symptom:** Teams constantly argue over priorities
**Problem:** No shared understanding of purpose and values
**Fix:** Explicitly define and communicate identity

### ❌ Over-Strong System 3
**Symptom:** Micro-management, every decision escalates
**Problem:** System 1 lacks autonomy, System 3 doing their job
**Fix:** Push decisions down, give S1 more authority

---

## Summary

**The 5 Systems:**
1. **Implementation** - Operational units doing the work
2. **Coordination** - Automatic conflict resolution
3. **Control** - Resource allocation, stability (+ 3* Audit)
4. **Intelligence** - Environmental scanning, learning, adaptation
5. **Policy** - Identity, values, purpose

**Viable systems need all 5.**

**Common patterns:**
- Missing S4 → Reactive, surprised by problems
- Weak S2 → Constant conflicts
- Over-strong S3 → Micro-management
- Vague S5 → No shared purpose
- Blocked channels → Dysfunction spreads

**Use VSM to:** Diagnose systemic problems that aren't about specific components but about missing functions or blocked information flows.
