# d25 — CI/CD Concepts: Build, Test, Deploy Automation

| | |
| --- | --- |
| Session | 25 of 48 |
| Month | Month 2 |
| Week | Week 7 — CI/CD Pipelines |
| Day | 1 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d24 Setting Up a Private Container Registry](../../week-06-docker-compose-and-registries/d24-private-container-registry/README.md) · [Next: d26 Building a Pipeline with GitHub Actions](../d26-github-actions-pipeline/README.md)

## Purpose

Continuous integration builds and tests every change. Continuous delivery means that artifact is always in a state you can release. Continuous deployment releases it without a separate human step. This hour separates those three words before you write a workflow.

## Outcomes

- Define CI, continuous delivery, and continuous deployment as three different policies.
- List the stages of a pipeline for this program: checkout, test, image, publish.
- Explain why a failed test must stop the pipeline.
- Name the artifact the pipeline produces and where it will be stored.

## Study

### CI

Every push runs the same build and tests. The point is a fast no. A change that only works on your laptop fails here, in public, on the commit.

### Delivery and deployment

Delivery produces a releasable artifact and waits for a decision. Deployment pushes that artifact to an environment on every green build. This program implements delivery first: the workflow builds an image and does not have to touch production.

### Gates

A gate is a step whose failure fails the job. Tests are a gate. A lint failure is a gate if you configured it as one. A warning that the job ignores is not a gate.

### Artifact

For the later sessions the artifact is a container image tagged with the git commit, or a built archive uploaded by the workflow. It is not a copy of the working tree on your laptop.

## This hour

1. Write the pipeline stages for the Python hello program as a numbered list.
2. Mark which stages are gates.
3. Decide, in one sentence, whether this program's lab pipeline deploys automatically or stops at a published image.
4. Answer the study checks.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does a CI run prove that a local `python3 app.py` does not?
2. Where does continuous delivery stop, compared with continuous deployment?
3. What is the artifact you will publish in week 7?
4. What should a failed unit test do to the rest of the job?

## Resources

- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
