# Horizontal Pod Autoscalers

Health columns, alerts, a status line, actions and create templates for
HorizontalPodAutoscalers (`autoscaling/v2`). It adds to the app's own HPA
support: the panel (status, metrics, behavior, conditions) and the
Reference, Min, Max and Replicas columns stay as they are.

- **Columns**: Status (Active, At max, At min, No metrics, Unable, Disabled),
  Desired replicas, and Targets: current/target for each metric, such as
  `cpu 45%/70%` or `queue_depth 12/30`, with `<unknown>` when the HPA has no
  value yet.
- **Alerts** (Overview, Workloads): an HPA at its max replicas, an HPA that
  can't get its metrics, and an HPA that can't scale its target (for
  example when the target is missing).
- **Status line**: HPAs, at max, no metrics, unable to scale.
- **Templates**: CPU utilization, CPU and memory with a slow scale-down,
  a Pods metric, and an External metric.

## Actions

Each one shows a dry run and asks first. None is offered on read-only
contexts.

- **Set replica range…**: change minReplicas and maxReplicas.
- **Set CPU target…**: change the target utilization of the CPU metric.
  Offered when the HPA has a CPU Utilization metric; other metrics are kept.
- **Pause scale-down** / **Resume scale-down**: set
  `behavior.scaleDown.selectPolicy` to `Disabled`, or remove it. The HPA can
  still scale up while paused.

Permissions: reads and patches HorizontalPodAutoscalers only. It runs no
commands.
