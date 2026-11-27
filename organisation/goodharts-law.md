# Goodhart's Law

**Source:** [Goodhart's Law](https://lawsofsoftwareengineering.com/laws/goodharts-law/) - Laws of Software Engineering

## Summary

**"When a measure becomes a target, it ceases to be a good measure."** A metric is a **proxy** for something you value, such as productivity or quality. When the metric becomes the goal, people work to move the number, even when that works against what the number was meant to show. The metric goes up, but it no longer tracks real success.

The law comes from economics, and it applies directly to software teams. Velocity, code coverage, bug counts and lines of code are all often turned into targets. Experienced leaders use metrics as **indicators, not targets**. They read them in context and weigh them against qualitative judgment.

## How Targets Distort Behaviour

- **Tickets closed.** Suppose the target is "close 100 bug tickets this month." Developers under pressure close tickets that aren't really resolved, or split one bug into several tickets. The count rises while quality may not.
- **Lines of code.** A team rewarded for lines written produces verbose code and copy-pastes code into several places, which breaks DRY. The software gets bloated while the metric looks great.
- **Test cases executed.** A QA team measured on this number ran many easy tests instead of testing properly. They met their objectives but missed critical bugs.
- **Code coverage percentage.** As a primary target, coverage leads to trivial unit tests that **don't assert meaningful behaviour**, while the integration tests the system needs get skipped.
- **Tokenmaxxing.** A recent variant: measuring the AI tokens each engineer consumes and treating more as better. Token counts can even become goals people must hit for their performance reviews.

The examples are credited to Itamar Gilad. Each one follows the same pattern: the number is easy to move without moving the thing it stood for.

## Origins

- The law is named after economist **Charles Goodhart**, who first described the effect in the context of monetary policy metrics.
- Anthropologist **Marilyn Strathern** later gave it the phrasing most people quote: "When a measure becomes a target, it ceases to be a good measure."
- It has been discussed widely in education and in business KPIs, as well as in software engineering metrics.

## The Cobra Effect

The **Cobra Effect** is a related idea: a solution that makes the original problem worse.

- During British colonial rule in India, a bounty was paid for dead cobras. People began breeding cobras to collect the bounty.
- When the programme was cancelled, the breeders released their snakes, and the cobra population grew.
- Badly designed metrics can work the same way. They create **perverse incentives** that make the original problem worse, not just fail to fix it.

## Using Metrics Well

- **Use metrics for insight, not as goals.** A metric is useful for spotting a trend or a question to look into.
- **Read them in context**, together with qualitative judgment about what is really happening.
- **Combine several metrics** so no single number becomes the focus and can be gamed on its own.
- **Remember what the metric stands for.** If a number improves but the outcome it represents doesn't, the metric has stopped working.

## Further Reading

- *Goodhart's Law: How Measuring The Wrong Things Drive Immoral Behaviour*: a deep dive into the law and what it means for organisations
- [Goodhart's Law - Wikipedia](https://en.wikipedia.org/wiki/Goodhart%27s_law): its origins and applications
- *The Tyranny of Metrics* by Jerry Muller: the unintended consequences of fixating on metrics
- [Enshittification - Wikipedia](https://en.wikipedia.org/wiki/Enshittification): how platforms decline once metrics replace user value as the goal

## Core Insight

A metric only works while nobody is aiming at it. Once it becomes a target, people improve the number rather than the outcome, and it no longer tells you about the outcome. Use metrics to ask questions, never as targets. Keep several in view and judge them in context, and be wary of any incentive that can be gamed. In the worst case, like the cobra bounty, the incentive makes the problem worse.
