# Rook Ceph

Health, capacity, pools, filesystems, object stores and bucket claims for
[Rook](https://rook.io) Ceph clusters (`ceph.rook.io/v1`, and
`objectbucket.io/v1alpha1` for ObjectBucketClaims). It needs the Rook
operator's CRDs. It is read-only: no actions, nothing is patched, no commands
run.

- **CephCluster**
  - Columns: Phase, Health (`HEALTH_OK`, `HEALTH_WARN` or `HEALTH_ERR`), Used
    (percent), Used bytes, Capacity, Ceph version, Mons and OSDs. The CRD's
    DataDirHostPath, MonCount and FSID columns are dropped.
  - Panel: health with every check from `status.ceph.details` (errors first,
    severity and message), a note while daemons run different Ceph versions, a
    raw-capacity bar and the last-checked/changed times; daemons (mons, mgrs
    and OSDs against the wanted count, OSD stores, device classes, versions
    per daemon type); the Pods of the cluster (label `rook_cluster`) that are
    not ready; storage (use-all-nodes, device filter, device sets, nodes);
    configuration (dashboard, monitoring, network, crash collector, cleanup
    policy); conditions.
  - **Prometheus** section when the Ceph mgr metrics are scraped:
    `ceph_health_status`, OSDs up and in, raw capacity, and the fullest
    pools (`ceph_pool_percent_used` joined with `ceph_pool_metadata`). The
    queries are scoped with the `namespace` label that the Rook mgr
    ServiceMonitor adds, so several Ceph clusters in one Prometheus stay
    apart. Everything else works without Prometheus.
- **CephBlockPool**: phase, replication or erasure coding, failure domain,
  device class, mirroring and compression; mirroring health; quotas; the
  StorageClasses (RBD provisioner, `parameters.pool` or `dataPool`, and
  `clusterID` equal to the namespace) and RADOS namespaces that use it; pool
  usage from Prometheus. A template for a replicated pool.
- **CephFilesystem**: phase, active MDS count, standby-replay, metadata and
  data pools (replicated or erasure coded), the MDS Pods (labels
  `app=rook-ceph-mds`, `rook_file_system`) against the number expected,
  StorageClasses (`parameters.fsName`) and subvolume groups.
- **CephObjectStore**: phase, endpoints (secure and insecure), gateway
  instances against running gateway Pods (`app=rook-ceph-rgw`,
  `rook_object_store`), ports, pools, bucket StorageClasses
  (`parameters.objectStoreName`) and users.
- **ObjectBucketClaim**: phase, bucket name, StorageClass and the object
  store behind it, limits, and the names and keys (never values) of the
  ConfigMap and Secret the provisioner generates.
- **CephObjectStoreUser, CephClient, CephFilesystemSubVolumeGroup,
  CephBlockPoolRadosNamespace and CephNFS**: phase and the key settings
  (store and quotas, caps, filesystem and pool, NFS servers and their Pods).
- **CephObjectRealm, CephObjectZoneGroup, CephObjectZone and
  csi.ceph.io CephConnection**: phase and key settings (the zone's zone group
  and endpoints, the connection's monitors).
- **Alerts** (Overview, Storage): `HEALTH_ERR` (critical) and `HEALTH_WARN`
  (warning), each with its most severe check; raw capacity over 75%
  (warning) and 85% (critical); a cluster not Ready for 15 minutes; failing
  block pools, filesystems and object stores; replicated pools of size 1;
  ObjectBucketClaims that failed or stay Pending for 10 minutes.
- **Status line**: Ceph clusters, in HEALTH_ERR, in HEALTH_WARN, over 85%
  full, not ready; and counts of failing pools, filesystems and stores and
  of failed or pending bucket claims.

Permissions: reads the Rook kinds above, ObjectBucketClaims, StorageClasses,
Pods, ConfigMaps and Secrets (Secrets only so that a claim's Secret is
recognised; plugins never see Secret values), and queries Prometheus. It
patches nothing.

Needs k8sman 0.2.22 or later (bars formatted as bytes).
