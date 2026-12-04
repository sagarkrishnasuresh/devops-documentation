# d42 — Visualization with Grafana

| | |
| --- | --- |
| Session | 42 of 48 |
| Month | Month 3 |
| Week | Week 11 — Monitoring, Logging & DevSecOps |
| Day | 2 of 4 |
| Length | 1 hour |
| Video channel | TechWorld with Nana |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d41 Metrics Collection with Prometheus](../d41-prometheus-metrics/README.md) · [Next: d43 Centralized Logging with the ELK/EFK Stack](../d43-centralized-logging-elk-efk/README.md)

## Purpose

Grafana reads Prometheus and draws panels. This hour adds one dashboard with a single question: is the target up, and what is one rate doing.

## Outcomes

- Add Prometheus as a Grafana datasource.
- Build a panel for `up` and a panel for a rate.
- Set the time range so the panel matches the scrape you just broke.
- Save the dashboard JSON in your lab folder.

## Study

### Datasource

Grafana does not store the samples. Prometheus does. The datasource is the URL Grafana uses to query. If the URL is wrong, every panel is wrong and the metrics are still fine.

### Panels

One panel, one question. A stat or time series of `up` answers reachability of the scrape. A time series of `rate(some_counter[5m])` answers how fast something is happening. A dashboard of twenty panels is out of scope.

### Time

The range and the scrape interval have to overlap. A five-second experiment invisible on a six-hour graph is a time-range mistake, not missing data.

### As code

Export the dashboard JSON into the lab repository so the dashboard is not trapped in the Grafana volume. A later capstone can load it again.

## This hour

1. Run Grafana and point it at the Prometheus from d41.
2. Create the two panels.
3. Stop the target, refresh, and see `up` drop. Start it and see the recovery.
4. Export the dashboard and confirm the JSON is in `~/labs` and not only in the container.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. Where are the samples stored?
2. What question does the `up` panel answer?
3. Why would a real outage be invisible on the graph?
4. What do you commit so the dashboard can be rebuilt?

## Resources

- [Grafana fundamentals](https://grafana.com/docs/grafana/latest/fundamentals/)
- Channel: TechWorld with Nana

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
