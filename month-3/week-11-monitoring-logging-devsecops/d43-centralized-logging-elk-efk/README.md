# d43 — Centralized Logging with the ELK/EFK Stack

| | |
| --- | --- |
| Session | 43 of 48 |
| Month | Month 3 |
| Week | Week 11 — Monitoring, Logging & DevSecOps |
| Day | 3 of 4 |
| Length | 1 hour |
| Video channel | freeCodeCamp.org |
| Study checks | 4 |

[Course plan](../../../README.md) · [Previous: d42 Visualization with Grafana](../d42-grafana/README.md) · [Next: d44 Security Fundamentals & Introduction to DevSecOps](../d44-devsecops-fundamentals/README.md)

## Purpose

A log line on one host is not a log system. This hour ships a log off the application container or unit into a store you can query. ELK is Elasticsearch, Logstash, and Kibana. EFK swaps in Fluent Bit or Fluentd. You need the shape, not a production cluster.

## Outcomes

- Name the agent, the store, and the UI in the stack you run.
- Ship one application log line into the store.
- Query it by a field, not only by a free-text scroll.
- Say why a structured line is easier to query than a paragraph.

## Study

### Parts

The agent tails a file or reads container stdout. The store indexes documents. The UI searches them. Kibana is the usual UI for Elasticsearch. Grafana can also query a log store; the job is the query, not the brand.

### Which stack

Pick one path and finish it: Fluent Bit to Elasticsearch, or Filebeat to Elasticsearch. Logstash is optional in the middle when you need to parse. Do not start all five and finish none.

### Structure

A line with `level=error service=hello` can be filtered. A line that only a human can read cannot be alerted on. The Lab 01 status file, with INFO, ERROR, and SUCCESS, is the example of fields you already have.

### Retention and noise

A lab stack with no retention will fill the disk you learned to check in week 2. Bound the volume or delete the stack at the end of the hour.

## This hour

1. Run the store and the UI, or document the blocker if the machine cannot.
2. Ship the lines of a small demo app, including one error line.
3. Query the error line back in the UI.
4. Tear the stack down or record the disk it is using.

## Study checks

Answer these from the lesson, without the headings in front of you.

1. What does the agent do that the store does not?
2. Why is a field more useful than a blob of text?
3. Which Lab 01 file already looks like structured events?
4. What happens to the host if the log volume is unbounded?

## Resources

- [Elastic Stack docs](https://www.elastic.co/docs)
- [Fluent Bit](https://docs.fluentbit.io/manual)
- Channel: freeCodeCamp.org

## Exercise

The exercise for this lesson is [TASKS.md](TASKS.md).
