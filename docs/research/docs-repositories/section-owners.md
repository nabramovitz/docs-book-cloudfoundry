# Which working group knows each section

Status: proposed. No working group has agreed to this list. It covers what is known as of 2026-12-28.

The Docs Working Group owns every repository of the book, so the repositories do not show which working group knows the subject. This page proposes one for each section, as a starting point for asking them.

## How the proposal was made

1. **The `owner:` line of the page.** Most pages name a team at the top of the source file, and the site publishes the list as [owners.json](https://docs.cloudfoundry.org/owners.json). The teams are older than the working groups. Where a team's work now belongs to one working group, that group is proposed.
2. **The working group charters.** Where the page names no team, or a team with no clear successor (for example, Core Services), the subject of the page was matched to the [area](https://github.com/cloudfoundry/community/tree/main/toc/working-groups) that maintains the component.

223 of the 276 pages name a team with one clear successor. The proposal follows that line on 217 of them. The other 6 are listed under [Questions](#questions).

## Result

| Working group | Pages |
|---------------|-------|
| App Runtime Interfaces | 139 |
| App Runtime Platform | 79 |
| Foundational Infrastructure | 31 |
| Documentation | 16 |
| App Runtime Deployments | 8 |
| More than one | 3 |

## Sections with one working group

| Section | Repository | Pages | Working group | Area |
|---------|------------|-------|---------------|------|
| /buildpacks/ | docs-buildpacks | 62 | App Runtime Interfaces | Buildpacks and Stacks |
| /bbr/ | docs-bbr | 9 | Foundational Infrastructure | VM deployment lifecycle (BOSH) |
| /loggregator/ | docs-loggregator | 9 | App Runtime Platform | Logging and Metrics |
| /cf-cli/ | docs-cf-cli | 8 | App Runtime Interfaces | CLI |
| /credhub/ | docs-credhub | 7 | Foundational Infrastructure | Credential Management (CredHub) |
| /uaa/ | docs-uaa | 7 | Foundational Infrastructure | Identity and Auth (UAA) |

These sites are outside the book, and a charter already names their repositories:

| Site | Working group | Area |
|------|---------------|------|
| UAA API reference | Foundational Infrastructure | Identity and Auth (UAA) |
| CredHub API reference | Foundational Infrastructure | Credential Management (CredHub) |
| BOSH documentation (`bosh.io`) | Foundational Infrastructure | VM deployment lifecycle (BOSH) |
| Stratos documentation | App Runtime Interfaces | Stratos Console for Cloud Foundry |
| Tutorials | Documentation | Cloud Foundry Tutorials |

## Sections that cover several subjects

These sections are organized by reader, not by component, so they need an owner for each page or group of pages.

| Section | Pages | App Runtime Interfaces | App Runtime Platform | Foundational Infrastructure | App Runtime Deployments | Documentation | More than one |
|---------|-------|---|---|---|---|---|---|
| /devguide/ | 60 | 28 | 28 |  |  | 3 | 1 |
| /adminguide/ | 37 | 14 | 19 | 1 |  | 3 |  |
| /concepts/ | 29 | 6 | 11 | 1 | 2 | 8 | 1 |
| /running/ | 24 | 10 | 9 | 3 |  | 1 | 1 |
| /deploying/ | 13 | 1 | 2 | 3 | 6 | 1 |  |
| /services/ | 11 | 10 | 1 |  |  |  |  |

### /devguide/

| Working group | Area | Pages |
|---------------|------|-------|
| App Runtime Interfaces | CAPI | `capi/client-libraries`, `deploy-apps/cf-scale`, `deploy-apps/environment-variable`, `deploy-apps/healthchecks`, `deploy-apps/large-app-deploy`, `deploy-apps/manifest`, `deploy-apps/manifest-attributes`, `deploy-apps/prepare-to-deploy`, `deploy-apps/rolling-deploy`, `deploy-apps/start-restart-restage`, `deploy-apps/stop-delete`, `multiple-processes`, `revisions`, `services-index`, `services/application-binding`, `services/index`, `services/managing-services`, `services/service-keys`, `services/sharing-instances`, `services/user-provided`, `sidecars`, `using-tasks` |
| App Runtime Interfaces | CLI | `deploy-apps/deploy-app`, `push`, `push-sub-commands` |
| App Runtime Interfaces | Buildpacks and Stacks | `deploy-apps/stacks`, `deploy-apps/windows-stacks`, `services/play-service-bindings` |
| App Runtime Platform | Networking | `custom-per-route-options`, `custom-ports`, `deploy-apps/blue-green`, `deploy-apps/cf-networking`, `deploy-apps/identity-aware-routing`, `deploy-apps/routes-domains`, `egress-policies`, `hash-based-routing`, `http2-protocol`, `routing-index`, `services/route-binding` |
| App Runtime Platform | Diego | `deploy-apps/app-lifecycle`, `deploy-apps/app-ssh-overview`, `deploy-apps/instance-identity`, `deploy-apps/push-docker`, `deploy-apps/ssh-apps`, `deploy-apps/ssh-services`, `deploy-apps/trusted-system-certificates`, `ssh-index` |
| App Runtime Platform | Logging and Metrics | `deploy-apps/streaming-logs`, `services/fluentd`, `services/integrate-splunk`, `services/log-management`, `services/log-management-thirdparty-svc`, `services/metrics`, `services/oms-nozzle`, `streaming-logs-index` |
| App Runtime Platform | Volume Services | `services/using-vol-services` |
| Documentation | Docs | `deploy-apps/index`, `index`, `managing-apps-index` |
| More than one | Not one area | `deploy-apps/troubleshoot-app-health` |

### /adminguide/

| Working group | Area | Pages |
|---------------|------|-------|
| App Runtime Interfaces | CAPI | `configuring-delayed-job-priorities`, `delayed-jobs-index`, `encrypting-cc-db`, `isolation-segment-index`, `isolation-segments`, `listing-feature-flags`, `managing-stacks`, `metadata`, `quota-plans` |
| App Runtime Interfaces | Buildpacks and Stacks | `buildpacks`, `managing-apps-stacks-index` |
| App Runtime Interfaces | CLI | `cli-user-management`, `stack-auditor` |
| App Runtime Interfaces | Notifications | `notifications` |
| App Runtime Platform | Networking | `archive/routing-keepalive`, `configure-lb-healthcheck`, `distributed-tracing`, `enabling-tcp-routing`, `enabling_ipv6`, `routing-index`, `routing-is`, `securing-traffic`, `supporting-http2`, `supporting-websockets`, `troubleshooting-router-error-responses`, `troubleshooting_slow_requests`, `troubleshooting_tcp_routing`, `w3c_tracing`, `zipkin_tracing` |
| App Runtime Platform | Diego | `bbs-encryption-keys`, `docker`, `instance-identity` |
| App Runtime Platform | Garden Containers | `examining_grootfs_disk` |
| Foundational Infrastructure | VM deployment lifecycle (BOSH) | `start-stop-vms` |
| Documentation | Docs | `index`, `platform-index`, `user-accounts-index` |

### /concepts/

| Working group | Area | Pages |
|---------------|------|-------|
| App Runtime Interfaces | CAPI | `architecture/cloud-controller`, `cc-blobstore`, `how-applications-are-staged`, `managing-roles`, `orgs-and-spaces`, `roles` |
| App Runtime Platform | Networking | `asg`, `cf-routing-architecture`, `http-routing`, `identity-aware-routing`, `understand-cf-networking` |
| App Runtime Platform | Garden Containers | `architecture/garden`, `container-security`, `grootfs-disk` |
| App Runtime Platform | Diego | `diego/diego-architecture`, `diego/diego-auction`, `diego/ssh-conceptual` |
| Foundational Infrastructure | Identity and Auth (UAA) | `architecture/uaa` |
| App Runtime Deployments | CF Deployment | `high-availability`, `maintaining-high-availability` |
| Documentation | Docs | `apps-index`, `architecture/index`, `contribute`, `glossary`, `ha-index`, `index`, `overview`, `security-index` |
| More than one | Not one area | `security` |

### /running/

| Working group | Area | Pages |
|---------------|------|-------|
| App Runtime Interfaces | CAPI | `archive/cf-api-endpoint`, `archive/setting-rate-limit-cloud-api`, `managing-cf/app-event`, `managing-cf/audit-events`, `managing-cf/multi-process-cloud-controller`, `managing-cf/scaling-cloud-controller`, `managing-cf/scaling-cloud-controller-k8s`, `managing-cf/usage-events`, `rate-limit-cloud-controller-api` |
| App Runtime Interfaces | Buildpacks and Stacks | `custom-stack` |
| App Runtime Platform | Diego | `archive/trusted-system-certificates`, `config-ssh`, `diego-upgrades`, `monitoring-test` |
| App Runtime Platform | Logging and Metrics | `all_metrics`, `managing-cf/logging`, `managing-cf/logging-config` |
| App Runtime Platform | Volume Services | `archive/deploy-vol-services` |
| App Runtime Platform | Garden Containers | `config-cell-cleanup` |
| Foundational Infrastructure | Identity and Auth (UAA) | `managing-cf/uaa-audit-requirements`, `uaa-performance` |
| Foundational Infrastructure | VM deployment lifecycle (BOSH) | `hm-notifications` |
| Documentation | Docs | `index` |
| More than one | Not one area | `troubleshooting` |

### /deploying/

| Working group | Area | Pages |
|---------------|------|-------|
| App Runtime Interfaces | CAPI | `common/cc-blobstore-config` |
| App Runtime Platform | Diego | `archive/max-container-starts` |
| App Runtime Platform | Networking | `cf-deployment/enable-identity-aware-routing` |
| Foundational Infrastructure | VM deployment lifecycle (BOSH) | `archive/azure`, `cf-deployment/gcp`, `common/aws` |
| App Runtime Deployments | CF Deployment | `archive/cf-release-eol`, `archive/migrating`, `cf-deployment/deploy-cf`, `cf-deployment/index`, `common/dns_prereqs`, `index` |
| Documentation | Docs | `subnav-index` |

### /services/

| Working group | Area | Pages |
|---------------|------|-------|
| App Runtime Interfaces | CAPI | `access-control`, `binding-credentials`, `dashboard-sso`, `enable-sharing`, `examples`, `index`, `managing-service-brokers`, `overview`, `route-services`, `supporting-multiple-cf-instances` |
| App Runtime Platform | Logging and Metrics | `app-log-streaming` |

Pages under `archive/` are not in the navigation, but they are still published.

## Questions

- **Deploying BOSH on AWS, GCP, and Azure:** the pages name Release Integration, whose work is now in App Runtime Deployments. They describe `bbl`, which Foundational Infrastructure maintains, so that group is proposed.
- **Health Monitor notifications:** the page names the Notifications team, but the Health Monitor is part of BOSH, so Foundational Infrastructure is proposed.
- **Landing pages of the developer guide's deployment section and of Running Cloud Foundry:** the pages name CAPI. They are lists of links, so the Docs Working Group is proposed.
- **Pages with more than one subject:** the security overview and the two general troubleshooting pages cover components of several working groups. Who reviews them is open.
- **`owner:` lines:** whether to replace the old team names with working groups, so that the source file records the answer.
