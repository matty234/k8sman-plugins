# KEDA

[KEDA](https://keda.sh) (`keda.sh/v1alpha1`): ScaledObjects, ScaledJobs and
trigger authentications, with pause and resume actions.

- **ScaledObject**: Ready (or Paused), Target, Min, Max, Triggers, Active and
  Fallback columns. The panel shows a callout when it is not ready, in
  fallback or paused, the target (linked), replica range, polling and
  cooldown, current and desired replicas from its HPA, the triggers (with the
  linked authentication and the metadata), scaler health, the fallback
  settings, the HPA behavior and conditions. Alerts for a ScaledObject that
  is not ready, one in fallback, and one with failing scalers. Four
  templates (CPU, Prometheus, Cron, RabbitMQ with a TriggerAuthentication).
- **ScaledJob**: Ready, Min, Max, Strategy, Triggers and Paused columns, the
  Jobs it created (newest first), triggers and conditions; an alert when it
  is not ready; one template.
- **TriggerAuthentication** and **ClusterTriggerAuthentication**: a Sources
  column, the Secret, ConfigMap and environment parameters (names and keys
  only), the vault and secret-manager settings, and the ScaledObjects and
  ScaledJobs that use it. One template each.
- **HorizontalPodAutoscaler**: an info note at the top of the panel when
  KEDA owns it, with a link to the ScaledObject.
- **Deployment** and **StatefulSet**: a KEDA section after Status when a
  ScaledObject scales it.

Actions (ScaledObject): Pause, Pause at replicas…, Resume and Set replica
range…. ScaledJob has Pause and Resume. Each shows a dry run first and is
hidden on read-only contexts.

The status line counts ScaledObjects and ScaledJobs that are not ready, in
fallback or paused.

Permissions: reads ScaledObjects, ScaledJobs, TriggerAuthentications,
ClusterTriggerAuthentications, HorizontalPodAutoscalers, Deployments,
StatefulSets and Jobs. Patches ScaledObjects and ScaledJobs (the
`autoscaling.keda.sh/paused` and `paused-replicas` annotations, and
`minReplicaCount` and `maxReplicaCount`). It never reads Secrets and runs no
commands.
