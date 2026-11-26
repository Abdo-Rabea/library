# Chapter 1: What Is Software Engineering?

> _Software Engineering at Google_, by Titus Winters

## The Big Idea

> **"Software engineering is programming integrated over time."**

Programming is _writing code_. Software engineering is everything needed to keep that code **useful, maintainable, and collaborative** for as long as it lives.

|               | Programming        | Software Engineering               |
| ------------- | ------------------ | ---------------------------------- |
| **Focus**     | Producing code     | Producing **and maintaining** code |
| **Lifespan**  | Minutes to days    | Years to decades                   |
| **People**    | Often one person   | A team (multiperson, multiversion) |
| **Decisions** | Simple, low stakes | Complex trade-offs, high stakes    |

Neither is "better". They are different problems with different best practices.

---

## Three Themes: Time, Scale, Trade-offs

### 1. Time and Change

- Code lifespans vary by a factor of **~100,000×** (minutes → decades).
- Short-lived code is unaffected by time. Long-lived code **must adapt** to new OSs, libraries, languages, and hardware.
- **Sustainability** = being _capable_ of reacting to valuable change (you may choose not to, but you must be able to).
- The first big upgrade is always the most painful (hidden assumptions, no experience, years of changes at once). Don't conclude "never again"; invest in making upgrades cheaper.

**Hyrum's Law**

> With enough users of an API, **all observable behaviors** of your system will be depended on by somebody, whatever the contract says.

- Example: hash iteration order. Experts say "don't rely on it", yet people do (some even use it as a random-number generator).
- Rule of thumb: _"It's programming if 'clever' is a compliment, but software engineering if 'clever' is an accusation."_

**Why not just aim for "nothing changes"?** Because change is forced on you by security bugs (Heartbleed, Spectre/Meltdown), language and library updates, and hardware shifts that make old optimizations less useful. Change isn't good for its own sake, but you need to be **able** to change.

### 2. Scale and Efficiency

- Anything your organization does **repeatedly** must scale **sublinearly (or at worst linearly)** with human effort.
- Watch for **boiled-frog problems**: build times, repo size, and test costs grow slowly until they become a crisis.
- Test it by imagining your org **10× or 100× bigger**: does each engineer's workload grow too?

**Policies that don't scale**

- **Deprecation by deadline** ("migrate by Aug 15"): pushes work onto every user.
- **Long-lived dev branches**: merge overhead grows with the number of branches.

**Policies that scale**

- **The Churn Rule**: infrastructure teams migrate their users, or update in place in a backward-compatible way. Experts do the work once instead of everyone learning it badly.
- **The Beyoncé Rule**: _"If you liked it, you should have put a CI test on it."_ If a change breaks something that isn't covered by shared CI tests, it isn't the infrastructure team's fault.
- **Shared forums and expertise**: knowledge spreads like a virus.

**Case study: the 2006 compiler upgrade**
Painful because it was the first in ~5 years and the code was full of Hyrum's Law dependencies. Google then focused on **automation, consistency, and expertise**. Result: upgrades became routine, and **the more often you change, the easier it gets**.

**Shifting Left**
Find problems **earlier** in the workflow (design → code → review → test → commit → production). The earlier a bug is caught, the cheaper it is to fix. Use defense in depth: no single tool needs to be perfect.

### 3. Trade-offs and Costs

- Every decision needs a reason. **"Because I said so" is a bad reason.**
- Decisions should come down to: _we must_ (legal/customer requirement) or _it's the best option we can see right now_.
- **"Cost" is more than money:** financial, resource (CPU), personnel, transaction, opportunity, and **societal** costs.
- Personnel cost is usually the limiting factor, so keeping engineers happy and focused can matter more than saving pennies (see the **whiteboard markers** example).

**Two kinds of inputs**

1. **Measurable** (CPU vs. RAM vs. engineer-time): build a _conversion table_ so anyone can run the numbers.
2. **Hard to measure** (API design quality, societal impact): rely on experience, precedent, and leadership, and treat them with _greater care_.

**Case study: distributed builds**
Saved huge amounts of engineer time but removed the incentive to keep dependencies small. The build graph became bloated (similar to **Jevons Paradox**: efficiency increases consumption). Lesson: even good trade-offs have unforeseen costs.

**Dependency vs. fork**
Forking gives control and isolation from change, but hurts scalability (a security fix means finding every fork). Short-lived projects can fork safely; avoid forking things that cross time or project boundaries (data formats, protocols).

**Revisit decisions.** Data changes, so decisions must be re-examined. Leaders who admit mistakes are **more** respected, not less.

---

## Key Takeaways (TL;DR)

1. Software engineering = programming + **time** + **people**.
2. Best practices differ hugely between short-lived and long-lived code.
3. **Sustainable** software can respond to change in dependencies, technology, and requirements.
4. **Hyrum's Law:** every observable behavior will be depended on.
5. Repeated tasks must scale **linearly or better** in human effort.
6. Beware slow-growing problems (**boiled frog**).
7. **Expertise + economies of scale** pay off.
8. **Shift left:** catch problems early.
9. Be **data-driven**, but combine data with evidence, precedent, and judgment.
10. Mistakes and changed plans are inevitable. Be willing to change direction.

---

## Quick Glossary

| Term               | Meaning                                                                  |
| ------------------ | ------------------------------------------------------------------------ |
| **Sustainability** | Ability to change what you need to, safely, for the life of the codebase |
| **Hyrum's Law**    | All observable behavior eventually becomes a dependency                  |
| **Beyoncé Rule**   | If it's not covered by shared CI tests, infra changes aren't to blame    |
| **Churn Rule**     | Infra teams do the migration work, not their users                       |
| **Shift Left**     | Detect problems earlier in the developer workflow                        |
| **Boiled Frog**    | Problems that worsen so slowly that no one notices until crisis          |
