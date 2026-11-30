# Karpenter

Read-only view of [Karpenter](https://karpenter.sh) (`karpenter.sh/v1`,
`karpenter.k8s.aws/v1`). Needs k8sman 0.2.17 or later.

- **NodePool**: Ready, Nodes, Limits, Consolidation, Weight and CPU used
  (percent of the CPU limit) columns. The panel has bars for CPU and memory
  against the limits, the node class (linked), the NodePool's NodeClaims,
  disruption settings and budgets, requirements, taints and conditions.
  Alerts for a NodePool that is not ready and for one at 90% or more of its
  CPU or memory limit. Two create templates: general purpose (on-demand and
  spot) and GPU with a taint.
- **NodeClaim**: Ready, Node, NodePool, instance type, capacity type and
  Expires columns. The panel has the launched / registered / initialized
  steps, Drifted and Consolidatable badges, the disruption state,
  capacity and allocatable resources, and conditions. Alerts for a NodeClaim
  that is not ready after 15 minutes, and an info alert for one that has
  been drifted for over an hour.
- **EC2NodeClass**: Ready, AMI and Role columns. The panel has the role or
  instance profile, AMI selection, resolved AMIs, subnets and security
  groups, tags and conditions. An alert for a node class that is not ready,
  and a create template.
- **Node**: a Karpenter section on nodes that Karpenter launched, with the
  NodePool, the NodeClaim (both linked), capacity type, instance type, zone,
  the do-not-disrupt annotation and whether the claim is drifted.

Permissions: reads NodePools, NodeClaims, EC2NodeClasses and Nodes. It
changes nothing and runs no commands.
