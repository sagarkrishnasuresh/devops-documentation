# d15 — SDLC Models & Where DevOps Fits In

| | |
| --- | --- |
| Session | 15 of 48 |
| Month | Month 1 |
| Week | Week 4 — Scripting & Agile |
| Day | 3 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d14 Introduction to Python for Automation](../d14-python-for-automation/README.md) · [Next: d16 Agile & Scrum: Ceremonies, Sprints & Backlogs](../d16-agile-and-scrum/README.md)

## Purpose

The software development life cycle is the sequence a change goes through. This hour names the stages and shows where the practices from d01 sit inside them.

## Outcomes

- List the stages from a requested change to a retired one.
- Contrast a single late release with a short cycle that deploys often.
- Point at the stage a pipeline automates, and the stage monitoring belongs to.
- Write a definition of done for a lab change that includes running, not only committed.

## Study

### Stages

A practical list for this program: request, implement, review, build and test, deploy, operate, retire. Names vary. The order is what you need, and the fact that operate is part of the cycle, not a different department's problem.

### Models

A waterfall plan finishes each stage for the whole project before the next starts. An iterative model runs the whole list on a small change. DevOps work in this program is iterative: one lab outcome, reviewed, then the next session.

### Where the tools land

Git is implement and review. GitHub Actions, in week 7, is build and test. Ansible, Helm, and Terraform are deploy. Prometheus and logs are operate. None of them replace the decision of what 'done' means.

### Definition of done

For any later lab, done includes the expected outcome in that TASKS.md, the command you would rerun to prove it, and the thing you must not leave behind (a `777` mode, a tester account, a secret in git).

## This hour

1. Write the seven stages above and under each one put the week of this program that trains it, or 'not a tool week' where that is true.
2. Take Lab 01's expected outcome for the tester account and rewrite it as a definition of done.
3. Name one stage that still needs a human decision after automation exists.
4. Answer the study checks.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Which stage is a pull request in?
2. What does an iterative cycle repeat that a one-shot plan does once?
3. Name the week that trains the operate stage.
4. What extra sentence turns 'I ran the commands' into done?

## Resources

- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
