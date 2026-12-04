# d28 — Pipeline-as-Code & Artifact Management

| | |
| --- | --- |
| Session | 28 of 48 |
| Month | Month 2 |
| Week | Week 7 — CI/CD Pipelines |
| Day | 4 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d27 Automated Testing Gates & Deployment Triggers](../d27-testing-gates-and-deploy-triggers/README.md) · [Next: d29 Configuration Management Principles & Idempotency](../../week-08-configuration-management-ansible/d29-configuration-management-and-idempotency/README.md)

## Purpose

The pipeline is the YAML in git, and the artifact is the file or image that YAML publishes. This hour uploads an artifact from one job and records the image tag that matches the commit.

## Outcomes

- Point at the commit that contains both the source and the workflow that built it.
- Upload a build artifact with a retention you chose on purpose.
- Tag an image with the commit SHA and push it only from the release trigger.
- Show that a teammate can rerun the same workflow on that SHA.

## Study

### Pipeline as code

If the workflow is not in the commit, you cannot rebuild that commit's artifact. Review workflow changes in the same pull request as the code they build.

### Artifacts

`actions/upload-artifact` stores a file from the job for later download. It is not a container registry. Use it for a test report or a built archive. Set `retention-days` so logs do not live forever by accident.

### Image tags

The registry from week 6 stores the image. The tag is `${{ github.sha }}` or the short SHA. The workflow logs the full name. A running environment should record that name so you can answer 'what is deployed?'.

### Repeatability

A second run on the same commit should run the same steps. Anything that depended on your laptop is a bug in the workflow. Pin image versions the workflow pulls.

## This hour

1. Upload the test output as an artifact and download it from the run page.
2. Extend the release job so it prints the image name it would push, including the SHA.
3. If you have the registry from d24 or a Docker Hub account, push that tag from the workflow using a stored secret.
4. Clone the repo to a clean directory and confirm the workflow file is what Actions ran.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Why is the workflow in the same commit as the source?
2. When do you use a workflow artifact instead of a container registry?
3. What tag lets you connect a running image to a git commit?
4. What does a secret in the repository history cost you?

## Resources

- [Upload artifact](https://docs.github.com/en/actions/tutorials/store-and-share-data)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
