# Vertical Pod Autoscaler

Update mode, recommendations and alerts for VerticalPodAutoscalers
(`autoscaling.k8s.io/v1`), with each recommendation compared with the target
workload's current requests. VerticalPodAutoscalerCheckpoints are shown
read-only. It needs the VPA CRDs, installed by the
[VPA](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)
add-on.

- **Columns**: Target (kind/name), Mode (the update mode, `Auto` when unset),
  Provided (whether a recommendation exists, or why not) and Recommended
  (CPU / memory of the first container, or the number of containers). The
  CRD's own CPU and Mem columns give way to Recommended.
- **Panel**:
  - the target, linked, with the update mode and notes for a missing target,
    low confidence, an unsupported configuration, or a HorizontalPodAutoscaler
    on the same workload that scales on CPU or memory (both react to the same
    signal; skipped when the mode is Off);
  - **Recommendations**: lower bound, target, upper bound and uncapped target
    per container and resource, next to the container's current request in
    the target Deployment, StatefulSet or DaemonSet, with a line such as
    `requests 100m → recommends 250m` (amber when the target is more than 1.5
    times or less than half the request);
  - **Resource policy**: per container mode (Off is shown quietly), min and
    max allowed, controlled resources and values;
  - **Update policy**: minimum replicas and eviction requirements;
  - Conditions.
- **Alerts** (Overview, Workloads): no recommendation after 10 minutes,
  `LowConfidence`, a configuration problem (`ConfigUnsupported` or
  `NoPodsMatched`) and `FetchingHistory` (info).
- **Status line**: VPAs, without recommendations, low confidence,
  misconfigured, and recommend-only (Off).
- **Templates**: recommend-only, and Auto with min and max bounds.
- **Checkpoints**: VPA, container, sample count and last update, with a note
  when the VPA is gone.

## Actions

- **Set update mode…**: Off, Initial, Recreate, InPlaceOrRecreate or Auto,
  with a dry run and a confirmation. Recreate and Auto may evict running
  Pods. Not offered on read-only contexts.

Permissions: reads VerticalPodAutoscalers, their checkpoints, Deployments,
StatefulSets, DaemonSets and HorizontalPodAutoscalers; patches
VerticalPodAutoscalers only. It runs no commands.

Needs k8sman 0.2.17 or later.
