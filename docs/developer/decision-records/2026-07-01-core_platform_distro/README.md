# Introduce a Core Platform Distribution Helm chart

## Decision

The Eclipse-CFM project is introducing a Core Platform Distribution Helm chart to
replace the raw Kubernetes manifests currently used for many dataspace deployments such as
[JAD](https://github.com/eclipse-dataspace-hub/jad).

This Core Platform Distribution Helm chart contains all necessary components to run and manage
a dataspace deployment as well as orchestrating participants and their resources.

## Rationale

Many dataspaces such as JAD are currently deployed from raw Kubernetes manifests assembled with
Kustomize. This works for a single demo environment but does not scale to running several
dataspaces, each with individual profiles:

* **Nothing is parameterized.** The namespace, in-cluster hostnames, image tags, replica counts,
  DIDs and credentials are hardcoded across dozens of manifests, so a new environment means
  copy-editing files.
* **Bootstrap logic is baked into the workloads.** Database, Vault and NATS initialization live
  inside bespoke deployments/jobs coupled to single-replica dev services.
* **There is no seam between platform and dataspace.** Generic, reusable machinery (connector,
  identity hub, issuer service, siglet, CFM agents and managers, jwtlet/clearglass, gateway) is
  intermixed with dataspace-specific configuration — the credential model and the dataspace
  profile. A different dataspace cannot plug in its own credentials without forking the whole
  deployment.
* **Upgrades are unmanaged** — Kustomize apply has no release lifecycle, ordered hooks, or clean
  uninstall.

The CFM effort is, however, producing a reusable multi-tenant dataspace platform that is not
specific to any one dataspace or domain. A dataspace like JAD is best understood as *one dataspace 
running on that platform*. Packaging the platform as a versioned, parameterized Helm artifact and
factoring the dataspace-specific parts out into a thin overlay lets many dataspaces share a
single, upgradeable platform distribution.

Alternatives considered:

* **Keep Kustomize with per-environment overlays.** Reduces some duplication but still offers no
  release lifecycle, no dependency management for infrastructure, and no natural boundary between
  generic and dataspace-specific configuration.
* **An umbrella chart of per-component sub-charts.** Rejected as premature: the components are
  tightly coupled and co-versioned, so a single chart with per-component toggles is simpler to
  build and operate while keeping the same override surface.

## Approach

The platform is packaged as a single Helm chart — the **Core Platform Distribution** — with a
per-component `enabled` toggle and helper-driven templating that replaces every hardcoded
namespace and FQDN. It provides:

* the EDC connector components (control plane, data plane, identity hub, issuer service, siglet),
  the CFM agents and managers, and the security/gateway layer (jwtlet, clearglass, JWT
  middlewares, Traefik gateway, RBAC);
* PostgreSQL, Vault and NATS as community sub-charts (their initialization re-implemented as
  chart-owned jobs that target the sub-chart services), plus an in-chart telemetry stack;
* **generic platform seeding** — jwtlet participant/scope mappings, provision-manager activity and
  orchestration definitions, the issuer *tenant*, and a tenant-manager *cell*. Seeding runs as
  ordered Helm hooks; the infrastructure bootstraps run as plain concurrent jobs so always-on
  sidecars are not deadlocked.

Dataspace-specific configuration such as credentials, CEL expressions, and issuer configuration
is out of scope for the Core Platform Distribution and must be administered by each dataspace 
individually. One way is to use a separate, per-dataspace **dataspace profile chart** that is
installed after the platform release and carries only what varies between dataspaces — the
issuer Attestation and Credential Definitions (the credential model) and the tenant-manager
Dataspace Profile, deployed onto the platform-provisioned cell (discovered at run time).

This is the approach taken by JAD, providing the exact same advantages like versioning and 
resource lifecycle administration. 

A dataspace such as JAD therefore consumes the Core Platform Distribution as-is and contributes
only its own dataspace profile chart. The existing Kustomize manifests become the reference for
the chart and are deleted once the Helm deployment is validated end-to-end.
