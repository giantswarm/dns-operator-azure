# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.7.0] - 2026-12-16

### Removed

- Remove the Kyverno PolicyException and the `kyvernoPolicyExceptions` values. It excepted `disallow-host-ports` and `disallow-host-namespaces`, but the operator hasn't used the host network since 2.1.0, so it no longer fails them.
- Remove unused RBAC permissions for the deprecated `aadpodidentity.k8s.io` API group (`AzureIdentity`, `AzureIdentityBinding`).

### Fixed

- Let the Alloy monitoring agent scrape the operator metrics.

## [2.6.2] - 2026-11-17

### Fixed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.

## [2.6.1] - 2026-07-10

### Changed

- CI: offload the Aliyun (China) image push to a parallel `sync-china-registry` job via `split-china-push`.

## [2.6.0] - 2026-07-10

### Added

- Add support for AKS workload clusters (AzureASOManagedClusters).

## [2.5.0] - 2026-05-19

### Added

- Allow overriding the wildcard CNAME target for public DNS zones via a `Cluster` annotation.
- Allow overriding the wildcard CNAME target for private DNS zones via a `Cluster` annotation.
- Set GSDNSZoneReady status condition on the AzureCluster at the end of the reconcile loop.

## [2.4.0] - 2026-04-13

### Added

- Create A records for services annotated with `giantswarm.io/external-dns: managed` in `envoy-gateway-system`, deriving the record name from `external-dns.alpha.kubernetes.io/hostname` and the IP from the service's LoadBalancer status.
- Read the ingress A record name from the `external-dns.alpha.kubernetes.io/hostname` annotation on the nginx ingress service instead of using the hardcoded name `ingress`.

### Changed

- Move to CAPI v1beta2 API.
- Add new RBAC permissions needed after `controller-runtime` update.

### Removed

- Removed `PodSecurityPolicy`.
- Removed `global.podSecurityStandards.enforced` helm value.

## [2.3.3] - 2026-02-04

### Changed

- Go: Downgrade `github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/network/armnetwork` to v4. ([#331](https://github.com/giantswarm/dns-operator-azure/pull/331))

## [2.3.2] - 2026-01-30

### Changed

- Build with up-to-date pipelines.
- Migrate to App Build Suite (ABS) for building and publishing Helm charts.

## [2.3.1] - 2025-08-29

### Changed

- Update PolicyExceptions apiVersion to v2

## [2.3.0] - 2025-06-26

### Added

- Add workload cluster identity authentication method.

### Changed

- Repository: Some chores. ([#269](https://github.com/giantswarm/dns-operator-azure/pull/269))
  - CircleCI: Rework `config.yml`.
  - Chart: Update `values.schema.json`.
  - Chart: Rework `Chart.yaml`.
  - Repository: Remove leading whitespace from `.gitignore`.

## [2.2.0] - 2024-09-02

### Added

- Add support for tagging the resource group of the DNS zone for non-CAPZ workload clusters via prefixed annotations on the non-CAPZ workload cluster's Infrastructure Cluster resource.

## [2.1.1] - 2024-08-21

### Fixed

- Disable logger development mode to avoid panicking

## [2.1.0] - 2024-05-02

### Changed

- Do not run on the host network since it is not necessary when there is a defined AzurePodIdentityException.

## [2.0.2] - 2024-04-26

### Fixed

- Revert azure sdk package versions. The newer versions cause authentication failures.
- Revert github.com/Azure/azure-sdk-for-go/sdk/azidentity to v1.2.2
- Revert github.com/Azure/azure-sdk-for-go/sdk/azcore to v1.4.0
- Revert github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/privatedns/armprivatedns to v1.1.0
- Revert github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/resources/armprivatedns to v1.1.0

## [2.0.1] - 2024-04-25

### Added
- Add a helm switch for `PodMonitor`.

## [2.0.0] - 2024-04-24

### Added

- Add wildcard CNAME record to ingress.basedomain
- Add toleration for `node.cluster.x-k8s.io/uninitialized` taint.
- Add node affinity to prefer schedule to `control-plane` nodes.
- Enable creating DNS records in Azure for clusters of non-Azure providers

## [1.3.4] - 2024-01-22

## [1.3.3] - 2024-01-22

### Changed

- Add seccomp annotation to PSP.
- Add seccompProfile for pod too to fix failing deployments because of PSPs.

## [1.3.2] - 2024-01-22

### Changed

- Fix missing seccompProfile.

## [1.3.1] - 2023-10-12

### Added

- Add `PolicyException` for `kyverno` policies.

## [1.3.0] - 2023-05-16

### Added

- For privateLink based workload clusters, a `privateDNS` zone in the management cluster will get created
- new `metrics` for all the privateDNS related operations

### Changed

- Updated the documentation to visualize the new `privateDNS` behavior.

## [1.2.0] - 2023-04-20

### Added

- Introduced `metrics` about generated DNS zones, records and stats about API calls towards Azure
- Add `application.giantswarm.io/team` label

## [1.1.0] - 2023-03-28

### Added

- Push new releases to `capz-app-collection`
- Create `bastion` and `bastion1` record for the bastion host based `machineDeployment`

### Changed

- Depending on the referenced `AzureClusterIdentity` the internal `dnsClient` uses either `ManagedIdentityCredential` for MSI or `DefaultAzureCredential` for Service Principal
- Decrease TTL for `A-Records` from 60 minutes down to 5 minutes

## [1.0.3] - 2023-03-09

### Changed

- To make private CAPZ clusters work for now, an additional `A-Record` (called `apiserver`) for the API-Server got created.

## [1.0.2] - 2023-02-22

### Fixed

- `dns-operator-azure` run in `hostNetwork`

## [1.0.1] - 2023-02-16

### Fixed

- Push stable releases to `control-plane-catalog`.

## [1.0.0] - 2023-02-16


### Added

- Add support for private IP endpoints from `azurecluster.spec.network.loadbalancer`.
- Add documentation.

### Changed

- Changed to a flat DNS schema which we have for CAPI clusters.
- Add VerticalPodAutoscaler CR.
- `PodSecurityPolicy` are removed on newer k8s versions, so only apply it if object is registered in the k8s API.

### Removed

- Removed `CNAME` creation.

## [0.4.0] - 2021-10-11

### Removed

- Remove unused environment variables for workload cluster's Azure subscription from helm chart.

## [0.3.0] - 2021-09-16

## [0.2.0] - 2021-09-16

## [0.1.0] - 2021-09-15

### Added

- First release

[Unreleased]: https://github.com/giantswarm/dns-operator-azure/compare/v2.7.0...HEAD
[2.7.0]: https://github.com/giantswarm/dns-operator-azure/compare/v2.6.2...v2.7.0
[2.6.2]: https://github.com/giantswarm/dns-operator-azure/compare/v2.6.1...v2.6.2
[2.6.1]: https://github.com/giantswarm/dns-operator-azure/compare/v2.6.0...v2.6.1
[2.6.0]: https://github.com/giantswarm/dns-operator-azure/compare/v2.5.0...v2.6.0
[2.5.0]: https://github.com/giantswarm/dns-operator-azure/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/giantswarm/dns-operator-azure/compare/v2.3.3...v2.4.0
[2.3.3]: https://github.com/giantswarm/dns-operator-azure/compare/v2.3.2...v2.3.3
[2.3.2]: https://github.com/giantswarm/dns-operator-azure/compare/v2.3.1...v2.3.2
[2.3.1]: https://github.com/giantswarm/dns-operator-azure/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/giantswarm/dns-operator-azure/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/giantswarm/dns-operator-azure/compare/v2.1.1...v2.2.0
[2.1.1]: https://github.com/giantswarm/dns-operator-azure/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/giantswarm/dns-operator-azure/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/giantswarm/dns-operator-azure/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/giantswarm/dns-operator-azure/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/giantswarm/dns-operator-azure/compare/v1.3.4...v2.0.0
[1.3.4]: https://github.com/giantswarm/dns-operator-azure/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/giantswarm/dns-operator-azure/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/giantswarm/dns-operator-azure/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/giantswarm/dns-operator-azure/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/giantswarm/dns-operator-azure/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/giantswarm/dns-operator-azure/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/giantswarm/dns-operator-azure/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/giantswarm/dns-operator-azure/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/giantswarm/dns-operator-azure/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/giantswarm/dns-operator-azure/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/giantswarm/dns-operator-azure/compare/v0.4.0...v1.0.0
[0.4.0]: https://github.com/giantswarm/dns-operator-azure/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/giantswarm/dns-operator-azure/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/dns-operator-azure/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/giantswarm/dns-operator-azure/releases/tag/v0.1.0
