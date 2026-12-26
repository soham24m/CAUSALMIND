# CAUSALMIND demo walkthrough

Project context for [HyperLearningTech Winter Hackathon ’26](https://hackathon.hyperlearningtech.in/). This repository keeps CAUSALMIND’s existing commit history, so it does not claim a fresh build history for the event.

Open the [hosted demo](https://soham24m.github.io/CAUSALMIND/) or serve `docs/` locally. The page uses simulated fixture data and makes no external telemetry calls.

## Database connection exhaustion

1. On Overview, select **Database connection exhaustion** and choose **Run investigation**.
2. In Investigation Center, review the fixture input and the completed or unavailable evidence workers. The metric, log, trace, dependency and change records have explicit fixture sources and timestamps.
3. Open Causal Graph. Follow the configured `orders-db → payment-api` dependency path. The path is evidence context, not proof by itself.
4. Open Evidence & Alternatives. Review supporting and contradicting observations and the competing release hypothesis.
5. Open Diagnosis Report. The result names `orders-db` as a probable upstream contributor with cited evidence. The support score is not a probability, and the report remains unverified because live sources and independent corroboration are not connected.
6. Download JSON or Markdown to inspect the exported report.

## Insufficient evidence

1. Select **Insufficient evidence** in the scenario control.
2. Run the investigation and inspect the Diagnosis Report.
3. Confirm that the report says the root cause could not be established and does not provide a cause.

## Scope

The browser app runs a deterministic model on editable demo or user-entered evidence. It does not connect to a live shop platform, Prometheus, Loki, Jaeger or OpenTelemetry. The local FastAPI API runs the same checked-in fixtures. Neither workflow changes infrastructure.
