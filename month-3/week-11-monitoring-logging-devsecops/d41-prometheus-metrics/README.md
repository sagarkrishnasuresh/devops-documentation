# d41 — Metrics Collection with Prometheus

| | |
| --- | --- |
| Session | 41 of 48 |
| Month | Month 3 |
| Week | Week 11 — Monitoring, Logging & DevSecOps |
| Day | 1 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d40 Provisioning Real Infrastructure with Terraform](../../week-10-kubernetes-and-terraform/d40-provisioning-with-terraform/README.md) · [Next: d42 Visualization with Grafana](../d42-grafana/README.md)

## Purpose

A metric is a number over time. Prometheus scrapes HTTP endpoints and stores samples. This hour runs Prometheus and scrapes one target that you can break on purpose.

## Outcomes

- Explain a counter and a gauge.
- Add a scrape target and show it as UP.
- Evaluate `up` and a `rate()` on a counter.
- Stop the target and show the scrape failing.

## Study

### Model

Prometheus pulls. A target exposes `/metrics`. A scrape interval decides how fresh the data is. If nothing exposes metrics, there is nothing to graph later.

### Types

A counter only goes up, and `rate()` is how you read it. A gauge moves up and down, such as memory. Using `rate()` on a gauge is a wrong question.

### up

The `up` metric is Prometheus's own record of the scrape. `up == 0` means the target was not scraped. It does not mean the application is logically healthy. That needs an application metric.

### Lab shape

Run Prometheus in Docker or on the host, scrape itself first, then scrape a second process. Keep the retention short. This is not the production deployment of Prometheus.

## This hour

1. Start Prometheus with a config that scrapes itself.
2. Open the expression browser and evaluate `up`.
3. Add a second target, confirm `up == 1`, stop that process, and show `up == 0`.
4. Write one counter query and one gauge query you understand, even if both come from Prometheus itself.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Does Prometheus push or pull?
2. What does `up` actually measure?
3. When do you use `rate()`?
4. What will Grafana need from this hour?

## Resources

- [Prometheus overview](https://prometheus.io/docs/introduction/overview/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
