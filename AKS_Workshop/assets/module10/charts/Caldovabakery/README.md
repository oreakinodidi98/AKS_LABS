# Caldova Bakery Helm chart

This chart installs the application Deployment and Service from
[module 3](../../../module3/kubernetes/app-deploy.yaml). It does not install
SQL Server, persistent storage, or a database Secret.

Before installing, provision SQL Server and a Secret named `mssql` in the
release namespace. The Secret must contain `ConnectionStrings__BakeryDatabase`
with a working SQL Server connection string. See the
[module 9 prerequisites](../../../../09.KubernetesDevOps.md#cd-prerequisites-and-one-time-setup)
and [application README](../../../module3/README.md#optional-sql-server).
Do not put credentials in chart values or source control. The Secret name and
key can be changed through `database.secretName` and
`database.connectionStringKey`.

From the repository root, for example:

```sh
helm lint AKS_Workshop/assets/module10/charts/Caldovabakery --namespace caldova-namespace
helm install bakery AKS_Workshop/assets/module10/charts/Caldovabakery --namespace caldova-namespace
helm test bakery --namespace caldova-namespace
```

Create the namespace and its prerequisites first. Helm's `--namespace` selects
the release namespace; the chart does not create one. The `namespace` value
defaults to `caldova-namespace` and must match `--namespace`; setting the value
alone does not change Helm's release namespace. For a different namespace,
change both values, or set `namespace` to an empty string to use Helm's release
namespace. Resources use Helm release-scoped names, so they do not replace a
separately installed module 3 Deployment or Service. Override `image.repository`
and `image.tag` when using a different image.

The Service defaults to `LoadBalancer` on port 8080, matching module 3. This
can expose the unauthenticated demo publicly and may incur cloud charges; use
`--set service.type=ClusterIP` for a private demo. Access via a different host
requires an explicit `AllowedHosts` application environment override using
`extraEnv`, and should be restricted to a trusted demo environment. For local
access with `ClusterIP`, use the port-forward command printed by Helm.

The app stores sessions in memory. Keep one replica and autoscaling disabled:
multiple replicas do not share carts or session state. The startup, readiness,
and liveness probes send `Host: localhost`; preserve that allowed host when
overriding `AllowedHosts`. The Helm test checks `/health` with the same header.
