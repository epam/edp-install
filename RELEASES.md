# KubeRocketCI Releases

## Overview

Get acquainted with the latest KubeRocketCI releases.

* [Version 3.17.0](#3.17.0)
* [Version 3.16.1](#3.16.1)
* [Version 3.16.0](#3.16.0)
* [Version 3.15.0](#3.15.0)
* [Version 3.14.1](#3.14.1)
* [Version 3.14.0](#3.14.0)
* [Version 3.13.5](#3.13.5)
* [Version 3.13.4](#3.13.4)
* [Version 3.13.3](#3.13.3)
* [Version 3.13.2](#3.13.2)
* [Version 3.13.1](#3.13.1)
* [Version 3.13.0](#3.13.0)

For earlier releases, please refer to the [OLD-RELEASES.md](OLD-RELEASES.md) file.

## Version 3.17.0 <a name="3.17.0"></a> (December 10, 2026)

### What's New

The portal gets a new **Factory mode** for Agent Substrate: pages for Actors, Agents, Workers and Worker pools, an Agent detail with its egress policy, review runs and diagram, and a fleet Overview with capacity and items that need attention. The **PipelineRuns** page can save filter combinations as views, and the tab bar of detail pages scrolls when its tabs do not fit.

KubeRocketCI 3.17.0 moves the **security views of the portal to DefectDojo**. The new **Findings** pages show vulnerabilities and exposed secrets of the platform, with a Security Findings tab on every codebase and the findings of each Environment on its Stage and CDPipeline pages, at the **Code**, **Image** and **Runtime** levels. The security scan tasks of the Tekton pipelines now tag every DefectDojo upload with the codebase, tenant and image, so the portal can find them. Read the upgrade guide before you upgrade: the **Container Scanning** pages no longer read Trivy Operator.

The Tekton cache server now ships as the **krci-cache** chart from its own repository, and it runs as a non-root user on a distroless image. Git Servers get a clearer flow in the portal and in the documentation, and the platform images and dependencies are updated to patched versions.

We continue to publish helpful video content on our [YouTube channel](https://www.youtube.com/@theplatformteam). Here's the latest content:

* [Stop Sharing Your Cluster the Wrong Way](https://www.youtube.com/watch?v=OH7Dt3X8RuU)
* [Why AI Needs a Delivery Standard - KubeRocketCI](https://www.youtube.com/watch?v=mCw6bOyr2gg)
* [Debug Kubernetes Deployments with AI (KubeRocketCI)](https://www.youtube.com/watch?v=bX6ZIap32S4)

### Breaking Changes

* The `edp-tekton.tekton-cache.*` values are renamed to `edp-tekton.krci-cache.*`, and the cache chart now comes from the krci-cache repository. The Service is named `krci-cache`. Rename the key in your values before you upgrade; otherwise the cache settings fall back to defaults. ([EPMDEDP-17545](https://jiraeu.epam.com/browse/EPMDEDP-17545), [#601](https://github.com/epam/edp-install/pull/601), [#731](https://github.com/epam/edp-tekton/pull/731), [#80](https://github.com/KubeRocketCI/krci-cache/pull/80))
* The **Container Scanning** pages **Overview**, **Vulnerability Reports** and **Exposed Secrets** of the portal are replaced by the **Findings** pages **Overview**, **Vulnerabilities** and **Exposed Secrets**, which read DefectDojo instead of Trivy Operator. The detail pages of one report are removed. Without DefectDojo (`DEFECTDOJO_URL`, `DEFECTDOJO_TOKEN`) the pages show `DefectDojo is not connected`, and the Runtime views need krci-security-operator chart 0.4.0 or later. Every user signed in to the portal sees all findings of the Product Type. See [Upgrade KubeRocketCI v3.16 to 3.17](https://docs.kuberocketci.io/docs/operator-guide/upgrade/upgrade-krci-3.17). ([EPMDEDP-16070](https://jiraeu.epam.com/browse/EPMDEDP-16070), [#506](https://github.com/KubeRocketCI/krci-portal/pull/506)) ([EPMDEDP-16072](https://jiraeu.epam.com/browse/EPMDEDP-16072), [#461](https://github.com/KubeRocketCI/krci-portal/pull/461)) ([EPMDEDP-16071](https://jiraeu.epam.com/browse/EPMDEDP-16071), [#603](https://github.com/epam/edp-install/pull/603))
* The image scans keep one DefectDojo test per image, scanner and branch, titled `<scan type> (<branch>)`. The tests of earlier scans, titled `Trivy Scan` or `Anchore Grype` only, get no more scans: delete them from the codebase products in DefectDojo and triage the findings of the new tests again. ([EPMDEDP-17703](https://jiraeu.epam.com/browse/EPMDEDP-17703), [#741](https://github.com/epam/edp-tekton/pull/741))

### Upgrades

* Updated the portal runtime image to the Docker Hardened Image `node:22-alpine3.24`, patched production dependency CVEs, and bumped Storybook, Vite and Vitest to patched versions. ([EPMDEDP-17547](https://jiraeu.epam.com/browse/EPMDEDP-17547), [#463](https://github.com/KubeRocketCI/krci-portal/pull/463), [#464](https://github.com/KubeRocketCI/krci-portal/pull/464), [#467](https://github.com/KubeRocketCI/krci-portal/pull/467))
* Bumped `golang.org/x/net` to v0.62.0 in edp-codebase-operator, edp-cd-pipeline-operator, edp-tekton, GitFusion and krci-cache. ([EPMDEDP-17543](https://jiraeu.epam.com/browse/EPMDEDP-17543), [#334](https://github.com/epam/edp-codebase-operator/pull/334), [#235](https://github.com/epam/edp-cd-pipeline-operator/pull/235), [#730](https://github.com/epam/edp-tekton/pull/730))
* Built the edp-codebase-operator image on Alpine 3.24, and pinned the Alpine packages of krci-cache by minor version. Bumped `github.com/klauspost/compress` to v1.20.4 in edp-cd-pipeline-operator. ([EPMDEDP-17544](https://jiraeu.epam.com/browse/EPMDEDP-17544), [#335](https://github.com/epam/edp-codebase-operator/pull/335), [#79](https://github.com/KubeRocketCI/krci-cache/pull/79), [#236](https://github.com/epam/edp-cd-pipeline-operator/pull/236))
* Bumped the third-party Tekton task images to patched versions, and the `tekton-dotnet` image to 6.0.4. ([EPMDEDP-17550](https://jiraeu.epam.com/browse/EPMDEDP-17550), [#733](https://github.com/epam/edp-tekton/pull/733), [#734](https://github.com/epam/edp-tekton/pull/734)) ([EPMDEDP-17578](https://jiraeu.epam.com/browse/EPMDEDP-17578), [#740](https://github.com/epam/edp-tekton/pull/740))
* Switched the krci-cache image to a distroless static base that runs as the non-root user 65532. ([EPMDEDP-17548](https://jiraeu.epam.com/browse/EPMDEDP-17548), [#83](https://github.com/KubeRocketCI/krci-cache/pull/83)) ([EPMDEDP-17726](https://jiraeu.epam.com/browse/EPMDEDP-17726), [#88](https://github.com/KubeRocketCI/krci-cache/pull/88))

### New Functionality

* Added the Security Findings to the portal on top of DefectDojo: the **Findings** pages **Overview**, **Vulnerabilities** and **Exposed Secrets** with one filter bar, severity bars and a verdict. The **Security Findings** tab of a codebase shows the **Code**, **Image** and **Runtime** levels, the **Overview** tab shows a security line, and the Stage and CDPipeline pages show the findings of each Environment. ([EPMDEDP-16072](https://jiraeu.epam.com/browse/EPMDEDP-16072), [#461](https://github.com/KubeRocketCI/krci-portal/pull/461)) ([EPMDEDP-17588](https://jiraeu.epam.com/browse/EPMDEDP-17588), [#480](https://github.com/KubeRocketCI/krci-portal/pull/480)) ([EPMDEDP-17589](https://jiraeu.epam.com/browse/EPMDEDP-17589), [#486](https://github.com/KubeRocketCI/krci-portal/pull/486))
* Added the DefectDojo settings of the portal to the chart: `DEFECTDOJO_URL` and `DEFECTDOJO_PRODUCT_TYPE` in `krci-portal.configEnv`, and `DEFECTDOJO_TOKEN` in the portal Secret. ([EPMDEDP-16071](https://jiraeu.epam.com/browse/EPMDEDP-16071), [#603](https://github.com/epam/edp-install/pull/603))
* Tagged the DefectDojo uploads of the CI security scans with the codebase, tenant and image, so the portal finds the **Code** and **Image** tests of a codebase. ([EPMDEDP-17587](https://jiraeu.epam.com/browse/EPMDEDP-17587), [#736](https://github.com/epam/edp-tekton/pull/736))
* Added **Factory mode** to the portal, which shows the Agent Substrate fleet when `AGENT_SUBSTRATE_URL` is set: the **Overview** with **At a glance**, **Capacity** and **Needs attention**, the **Actors**, **Agents** (also grouped by codebase), **Workers** and **Worker pools** pages, scheduling by worker selector, and the **Agent** detail with the egress policy, the **Produced** block of review runs, Tekton Results history of review runs and a **Diagram** view. The portal keeps the last fleet when Agent Substrate is unreachable. ([EPMDEDP-17596](https://jiraeu.epam.com/browse/EPMDEDP-17596), [#469](https://github.com/KubeRocketCI/krci-portal/pull/469)) ([EPMDEDP-17600](https://jiraeu.epam.com/browse/EPMDEDP-17600), [#471](https://github.com/KubeRocketCI/krci-portal/pull/471)) ([EPMDEDP-17632](https://jiraeu.epam.com/browse/EPMDEDP-17632), [#493](https://github.com/KubeRocketCI/krci-portal/pull/493))
* Added read access to Agent Substrate worker pools (`workerpools.ate.dev`) for the admin, developer and viewer groups in the `krci-agents` namespace, and management access for the admin group. The rules apply when `krci-portal.configEnv.AGENT_SUBSTRATE_URL` is set, and the `krci-agents` namespace must exist. ([EPMDEDP-17610](https://jiraeu.epam.com/browse/EPMDEDP-17610), [#602](https://github.com/epam/edp-install/pull/602))
* Added saved views to the **PipelineRuns** page. ([EPMDEDP-17528](https://jiraeu.epam.com/browse/EPMDEDP-17528), [#459](https://github.com/KubeRocketCI/krci-portal/pull/459), [#460](https://github.com/KubeRocketCI/krci-portal/pull/460))

### Enhancements

* Improved the tab bar of detail pages in the portal: it scrolls when the tabs do not fit. ([EPMDEDP-17526](https://jiraeu.epam.com/browse/EPMDEDP-17526), [#462](https://github.com/KubeRocketCI/krci-portal/pull/462))
* Normalized the image name and version of CI image scans, and kept one DefectDojo test per image, scanner and branch. ([EPMDEDP-17563](https://jiraeu.epam.com/browse/EPMDEDP-17563), [#735](https://github.com/epam/edp-tekton/pull/735)) ([EPMDEDP-17703](https://jiraeu.epam.com/browse/EPMDEDP-17703), [#741](https://github.com/epam/edp-tekton/pull/741))
* Enabled the pip cache in the Python pipelines by removing `--no-cache-dir`. ([EPMDEDP-17542](https://jiraeu.epam.com/browse/EPMDEDP-17542), [#737](https://github.com/epam/edp-tekton/pull/737))
* Improved the interceptor logs: webhook processing failures are now reported. ([EPMDEDP-17522](https://jiraeu.epam.com/browse/EPMDEDP-17522), [#729](https://github.com/epam/edp-tekton/pull/729))
* Improved server errors of the portal: public error messages and new reason tags are sent, and a server error returns only the status phrase and a request id. The REST contract document is generated and checked in CI. ([EPMDEDP-17766](https://jiraeu.epam.com/browse/EPMDEDP-17766), [#518](https://github.com/KubeRocketCI/krci-portal/pull/518)) ([EPMDEDP-17765](https://jiraeu.epam.com/browse/EPMDEDP-17765), [#517](https://github.com/KubeRocketCI/krci-portal/pull/517))

### Fixed Issues

* Fixed new Git Servers in the portal: they are named after their provider, the host shows on the codebase success page, and Gerrit is detected by provider in the branch name field and in PipelineRun source URLs. ([EPMDEDP-17421](https://jiraeu.epam.com/browse/EPMDEDP-17421), [#458](https://github.com/KubeRocketCI/krci-portal/pull/458))
* Fixed the portal image on arm64: it now loads the correct SQLite binding. ([EPMDEDP-17518](https://jiraeu.epam.com/browse/EPMDEDP-17518), [#455](https://github.com/KubeRocketCI/krci-portal/pull/455))
* Fixed the findings of Environments for users without Stage access. ([EPMDEDP-17645](https://jiraeu.epam.com/browse/EPMDEDP-17645), [#505](https://github.com/KubeRocketCI/krci-portal/pull/505))
* Fixed the PipelineRuns page: unsafe or mistyped URL filter values are handled, and deploy and clean runs show under one codebase and type **All**. ([EPMDEDP-17640](https://jiraeu.epam.com/browse/EPMDEDP-17640), [#511](https://github.com/KubeRocketCI/krci-portal/pull/511)) ([EPMDEDP-17641](https://jiraeu.epam.com/browse/EPMDEDP-17641), [#512](https://github.com/KubeRocketCI/krci-portal/pull/512))
* Fixed the PipelineRun change number and author: the portal reads them from the edp-tekton keys. ([EPMDEDP-17625](https://jiraeu.epam.com/browse/EPMDEDP-17625), [#488](https://github.com/KubeRocketCI/krci-portal/pull/488))
* Fixed portal dialogs without accessible descriptions. ([EPMDEDP-17616](https://jiraeu.epam.com/browse/EPMDEDP-17616), [#485](https://github.com/KubeRocketCI/krci-portal/pull/485))

### Documentation

* The [Upgrade KubeRocketCI v3.16 to 3.17](https://docs.kuberocketci.io/docs/operator-guide/upgrade/upgrade-krci-3.17) page has been added. ([EPMDEDP-16071](https://jiraeu.epam.com/browse/EPMDEDP-16071), [#461](https://github.com/KubeRocketCI/docs/pull/461)) ([EPMDEDP-17703](https://jiraeu.epam.com/browse/EPMDEDP-17703), [#462](https://github.com/KubeRocketCI/docs/pull/462))

The [Getting Started](https://docs.kuberocketci.io/docs/about-platform) section is updated with the following:

* The [Integrate GitHub](https://docs.kuberocketci.io/docs/quick-start/integrate-github) page has been updated. ([EPMDEDP-17421](https://jiraeu.epam.com/browse/EPMDEDP-17421), [#450](https://github.com/KubeRocketCI/docs/pull/450))

The [Operator Guide](https://docs.kuberocketci.io/docs/operator-guide) section is updated with the following:

* The [Runtime Security Findings in DefectDojo](https://docs.kuberocketci.io/docs/operator-guide/devsecops/runtime-security-findings) page has been added. ([EPMDEDP-17560](https://jiraeu.epam.com/browse/EPMDEDP-17560), [#452](https://github.com/KubeRocketCI/docs/pull/452)) ([EPMDEDP-17563](https://jiraeu.epam.com/browse/EPMDEDP-17563), [#456](https://github.com/KubeRocketCI/docs/pull/456)) ([EPMDEDP-17703](https://jiraeu.epam.com/browse/EPMDEDP-17703), [#462](https://github.com/KubeRocketCI/docs/pull/462))
* The [Security Scanning Pipelines](https://docs.kuberocketci.io/docs/operator-guide/devsecops/security-pipelines) page has been updated. ([EPMDEDP-17560](https://jiraeu.epam.com/browse/EPMDEDP-17560), [#452](https://github.com/KubeRocketCI/docs/pull/452)) ([EPMDEDP-16071](https://jiraeu.epam.com/browse/EPMDEDP-16071), [#461](https://github.com/KubeRocketCI/docs/pull/461)) ([EPMDEDP-17703](https://jiraeu.epam.com/browse/EPMDEDP-17703), [#462](https://github.com/KubeRocketCI/docs/pull/462))
* The [Install and Integrate DefectDojo](https://docs.kuberocketci.io/docs/operator-guide/devsecops/defectdojo) page has been updated for DefectDojo 3.5.0 and the portal configuration. ([EPMDEDP-17452](https://jiraeu.epam.com/browse/EPMDEDP-17452), [#454](https://github.com/KubeRocketCI/docs/pull/454), [#455](https://github.com/KubeRocketCI/docs/pull/455)) ([EPMDEDP-16071](https://jiraeu.epam.com/browse/EPMDEDP-16071), [#461](https://github.com/KubeRocketCI/docs/pull/461))
* The [Security and Compliance: Overview](https://docs.kuberocketci.io/docs/operator-guide/devsecops/overview) page has been updated. ([EPMDEDP-17560](https://jiraeu.epam.com/browse/EPMDEDP-17560), [#452](https://github.com/KubeRocketCI/docs/pull/452)) ([EPMDEDP-16071](https://jiraeu.epam.com/browse/EPMDEDP-16071), [#461](https://github.com/KubeRocketCI/docs/pull/461))
* The [Feature Is Not Configured](https://docs.kuberocketci.io/docs/operator-guide/troubleshooting/feature-not-configured), [PipelineRun History and Logs Are Missing](https://docs.kuberocketci.io/docs/operator-guide/troubleshooting/pipelinerun-history-missing), [Portal Login and Session Issues](https://docs.kuberocketci.io/docs/operator-guide/troubleshooting/portal-login-issues) and [Triggered By Is N/A or Administration Is Missing](https://docs.kuberocketci.io/docs/operator-guide/troubleshooting/triggered-by-and-administration) troubleshooting pages have been added. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [SonarQube Integration](https://docs.kuberocketci.io/docs/operator-guide/code-quality/sonarqube) page has been updated with the New way quality profile and the Mastery, Standard and Light quality gates. ([EPMDEDP-17530](https://jiraeu.epam.com/browse/EPMDEDP-17530), [#463](https://github.com/KubeRocketCI/docs/pull/463))
* The [Tekton Long-Term Log Storage](https://docs.kuberocketci.io/docs/operator-guide/ci/tekton-long-term-storage) and [Install Tekton](https://docs.kuberocketci.io/docs/operator-guide/install-tekton) pages have been updated for Tekton Results v0.21.0. ([EPMDEDP-17527](https://jiraeu.epam.com/browse/EPMDEDP-17527), [#449](https://github.com/KubeRocketCI/docs/pull/449))
* The [Install via Add-Ons](https://docs.kuberocketci.io/docs/operator-guide/add-ons-overview) page has been updated: Tekton Cache is renamed to krci-cache. ([EPMDEDP-17545](https://jiraeu.epam.com/browse/EPMDEDP-17545), [#451](https://github.com/KubeRocketCI/docs/pull/451))
* The [External Secrets Operator Integration](https://docs.kuberocketci.io/docs/operator-guide/secrets-management/external-secrets-operator-integration) and [Install External Secrets Operator](https://docs.kuberocketci.io/docs/operator-guide/secrets-management/install-external-secrets-operator) pages have been updated to the `external-secrets.io/v1` API. ([EPMDEDP-17449](https://jiraeu.epam.com/browse/EPMDEDP-17449), [#460](https://github.com/KubeRocketCI/docs/pull/460))
* The [Install Velero](https://docs.kuberocketci.io/docs/operator-guide/disaster-recovery/install-velero-add-ons) page has been updated for the Velero plugin v1.14.0. ([EPMDEDP-17458](https://jiraeu.epam.com/browse/EPMDEDP-17458), [#457](https://github.com/KubeRocketCI/docs/pull/457))
* The [ReportPortal SSO with Keycloak (SAML)](https://docs.kuberocketci.io/docs/operator-guide/project-management-and-reporting/reportportal-keycloak) page has been updated with signing SAML requests for ReportPortal 26.0.x. ([EPMDEDP-17461](https://jiraeu.epam.com/browse/EPMDEDP-17461), [#459](https://github.com/KubeRocketCI/docs/pull/459))

The [User Guide](https://docs.kuberocketci.io/docs/user-guide) section is updated with the following:

* The [Security Findings](https://docs.kuberocketci.io/docs/user-guide/security/security-findings) page has been added. ([EPMDEDP-16071](https://jiraeu.epam.com/browse/EPMDEDP-16071), [#461](https://github.com/KubeRocketCI/docs/pull/461)) ([EPMDEDP-17703](https://jiraeu.epam.com/browse/EPMDEDP-17703), [#462](https://github.com/KubeRocketCI/docs/pull/462))
* The [Add Git Server](https://docs.kuberocketci.io/docs/user-guide/add-git-server) and [Manage Git Servers](https://docs.kuberocketci.io/docs/user-guide/git-server-overview) pages have been updated. ([EPMDEDP-17421](https://jiraeu.epam.com/browse/EPMDEDP-17421), [#450](https://github.com/KubeRocketCI/docs/pull/450))
* The [Manage Deployments](https://docs.kuberocketci.io/docs/user-guide/manage-environments) page has been updated with the security findings of an Environment. ([EPMDEDP-16071](https://jiraeu.epam.com/browse/EPMDEDP-16071), [#461](https://github.com/KubeRocketCI/docs/pull/461))

The [Developer Guide](https://docs.kuberocketci.io/docs/developer-guide) section is updated with the following:

* The [KubeRocketCI Contribution](https://docs.kuberocketci.io/docs/developer-guide/edp-workflow) page has been updated. ([EPMDEDP-17447](https://jiraeu.epam.com/browse/EPMDEDP-17447), [#446](https://github.com/KubeRocketCI/docs/pull/446))

The [FAQ](https://docs.kuberocketci.io/faq/general-questions) section is updated with the following:

* The [General Questions](https://docs.kuberocketci.io/faq/general-questions) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [Logging, Monitoring, and Tracing](https://docs.kuberocketci.io/faq/observability) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [Pipelines Management](https://docs.kuberocketci.io/faq/pipelines) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [How to Deploy a Specific Version of an Application?](https://docs.kuberocketci.io/faq/how-to/application-deployment/deploy-specific-application-version) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [How Can I Access Application Logs?](https://docs.kuberocketci.io/faq/how-to/developer/access-application-logs) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [How to View Grafana Metrics for an Application?](https://docs.kuberocketci.io/faq/how-to/developer/access-grafana-dashboard) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [How to Understand the Deployment and Its Relation to Environments?](https://docs.kuberocketci.io/faq/how-to/developer/deployment-flow-and-environments) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [How Can I Open the Application Terminal?](https://docs.kuberocketci.io/faq/how-to/developer/open-application-terminal) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [How to (Re)Deploy an Application?](https://docs.kuberocketci.io/faq/how-to/developer/redeploy-application) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [How to Remove Applications or Perform Environment Cleanup?](https://docs.kuberocketci.io/faq/how-to/developer/remove-applications-cleanup) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [How to Troubleshoot Issues in the Create Resource Window?](https://docs.kuberocketci.io/faq/how-to/developer/unprocessable-entity-message) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [How Does KubeRocketCI Determine the Default Namespace on First Login?](https://docs.kuberocketci.io/faq/how-to/devops/determine-default-namespace-first-login) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))
* The [How Can I Set Namespaces in KubeRocketCI?](https://docs.kuberocketci.io/faq/how-to/devops/set-namespaces-kuberocketci) page has been updated. ([EPMDEDP-16750](https://jiraeu.epam.com/browse/EPMDEDP-16750), [#448](https://github.com/KubeRocketCI/docs/pull/448))

## Version 3.16.1 <a name="3.16.1"></a> (November 7, 2026)

### Breaking Changes

* Environment namespaces that already exist must carry the `app.edp.epam.com/tenant=<namespace>` label, where `<namespace>` is the platform namespace. An Environment on an unlabeled namespace stops reconciling and fails with `namespace is not owned by the tenant`. Nothing is deleted, and the operator deletes only the namespaces it owns. Label the namespaces before you upgrade. ([EPMDEDP-17418](https://jiraeu.epam.com/browse/EPMDEDP-17418), [#226](https://github.com/epam/edp-cd-pipeline-operator/pull/226))
* SSH connections to Bitbucket Cloud now use `ssh.bitbucket.org` instead of `bitbucket.org`: repository SSH URLs, the GitServer SSH check, Argo CD ApplicationSets, Tekton clone steps and PipelineRun source URLs in the portal. HTTPS URLs and self-hosted Bitbucket hosts do not change. Allow outbound TCP port 22 to `ssh.bitbucket.org`. ([EPMDEDP-17500](https://jiraeu.epam.com/browse/EPMDEDP-17500), [#330](https://github.com/epam/edp-codebase-operator/pull/330), [#230](https://github.com/epam/edp-cd-pipeline-operator/pull/230), [#725](https://github.com/epam/edp-tekton/pull/725), [#453](https://github.com/KubeRocketCI/krci-portal/pull/453))

### Upgrades

* Go bumped to 1.27.3 across edp-codebase-operator, edp-cd-pipeline-operator, edp-tekton, GitFusion, Gerrit operator and krci-cache. ([EPMDEDP-17470](https://jiraeu.epam.com/browse/EPMDEDP-17470), [#329](https://github.com/epam/edp-codebase-operator/pull/329), [#229](https://github.com/epam/edp-cd-pipeline-operator/pull/229), [#723](https://github.com/epam/edp-tekton/pull/723), [#100](https://github.com/KubeRocketCI/gitfusion/pull/100), [#104](https://github.com/epam/edp-gerrit-operator/pull/104), [#74](https://github.com/KubeRocketCI/krci-cache/pull/74))
* The default Go build image in the Tekton pipelines is bumped to `golang:1.27-trixie`. ([EPMDEDP-17471](https://jiraeu.epam.com/browse/EPMDEDP-17471), [#722](https://github.com/epam/edp-tekton/pull/722))
* The Tekton cache server is upgraded to krci-cache 0.4.0 (`tekton-cache` chart 0.4.6). ([EPMDEDP-17511](https://jiraeu.epam.com/browse/EPMDEDP-17511), [#726](https://github.com/epam/edp-tekton/pull/726), [#727](https://github.com/epam/edp-tekton/pull/727))

### New Functionality

* Added authentication to Tekton Results in the portal: it sends its projected ServiceAccount token over HTTPS, and the `tektonResults.caCert` chart value mounts the Tekton Results CA and restarts the portal when it changes. Access is granted by the opt-in `tektonResults.rbac.enabled` value. With a plain `http://` unauthenticated Results API nothing changes. ([EPMDEDP-17300](https://jiraeu.epam.com/browse/EPMDEDP-17300), [#442](https://github.com/KubeRocketCI/krci-portal/pull/442), [#446](https://github.com/KubeRocketCI/krci-portal/pull/446))

### Enhancements

* Changed the codebase-operator to run clone, push, checkout and commit through the `git` binary, so large repositories no longer exceed the operator memory limit. Pushes are atomic, and the Git pack memory is capped. The Gerrit operator image is built on Alpine 3.24 with a pinned `git`. ([EPMDEDP-17426](https://jiraeu.epam.com/browse/EPMDEDP-17426), [#327](https://github.com/epam/edp-codebase-operator/pull/327), [#328](https://github.com/epam/edp-codebase-operator/pull/328), [#103](https://github.com/epam/edp-gerrit-operator/pull/103))
* The CDPipeline Stage webhook rejects a Stage whose order is already used by another Stage of the CDPipeline. An existing duplicate is repaired by patching `spec.order` to the next free order. ([EPMDEDP-17435](https://jiraeu.epam.com/browse/EPMDEDP-17435), [#228](https://github.com/epam/edp-cd-pipeline-operator/pull/228))
* The portal error for a missing default host names every wildcard value it reads. ([EPMDEDP-17428](https://jiraeu.epam.com/browse/EPMDEDP-17428), [#441](https://github.com/KubeRocketCI/krci-portal/pull/441))

### Fixed Issues

* Fixed DefectDojo uploads: the `security`, `image-scan` and `image-scan-chart` tasks now fail when DefectDojo rejects the upload, for example with an expired token, instead of succeeding with report links that contain `null` ids. ([EPMDEDP-17438](https://jiraeu.epam.com/browse/EPMDEDP-17438), [#720](https://github.com/epam/edp-tekton/pull/720))
* Fixed the Tekton cache archive packing the previous archive into the next one, which made it grow on every run. `get-cache` also fails on HTTP errors now. ([EPMDEDP-17473](https://jiraeu.epam.com/browse/EPMDEDP-17473), [#724](https://github.com/epam/edp-tekton/pull/724))
* Fixed npm and pnpm package publishing including the cache and `HOME` files in the package. ([EPMDEDP-17423](https://jiraeu.epam.com/browse/EPMDEDP-17423), [#719](https://github.com/epam/edp-tekton/pull/719))
* Fixed GitFusion reading the GitServer credentials Secret before it checks that the provider supports the operation. ([EPMDEDP-17429](https://jiraeu.epam.com/browse/EPMDEDP-17429), [#99](https://github.com/KubeRocketCI/gitfusion/pull/99))
* Fixed the new Stage order in the portal: it is set to the highest existing order plus one, and taken at submit with a reset wizard form. ([EPMDEDP-17435](https://jiraeu.epam.com/browse/EPMDEDP-17435), [#448](https://github.com/KubeRocketCI/krci-portal/pull/448)) ([EPMDEDP-17432](https://jiraeu.epam.com/browse/EPMDEDP-17432), [#445](https://github.com/KubeRocketCI/krci-portal/pull/445))
* Fixed portal forms and the Pull Requests tab failing without a reason: password, textarea and switch fields show their errors, **Save** in the Cluster, Git Server and Registry forms runs validation, GitFusion error details are shown, and Pull Requests are reported as not supported for Gerrit projects. ([EPMDEDP-17437](https://jiraeu.epam.com/browse/EPMDEDP-17437), [#451](https://github.com/KubeRocketCI/krci-portal/pull/451))
* Fixed unknown `/rest/` paths in the portal returning the portal page: they now answer with a JSON `404`, and the `GET /rest/v1/pipeline-runs/{resultUid}/custom-runs` route from the OpenAPI document is served. ([EPMDEDP-17427](https://jiraeu.epam.com/browse/EPMDEDP-17427), [#440](https://github.com/KubeRocketCI/krci-portal/pull/440))
* Fixed portal table sorting by label keys that contain dots, and by **Resource Name**, which now sorts by the displayed name. Table cells are aligned. ([EPMDEDP-17431](https://jiraeu.epam.com/browse/EPMDEDP-17431), [#443](https://github.com/KubeRocketCI/krci-portal/pull/443)) ([EPMDEDP-17436](https://jiraeu.epam.com/browse/EPMDEDP-17436), [#447](https://github.com/KubeRocketCI/krci-portal/pull/447))
* Fixed archived PipelineRuns having a disabled checkbox with no explanation: it now shows "PipelineRun is archived". ([EPMDEDP-17467](https://jiraeu.epam.com/browse/EPMDEDP-17467), [#450](https://github.com/KubeRocketCI/krci-portal/pull/450))

### Documentation

* The [docs homepage](https://docs.kuberocketci.io/) has been redesigned around task-based navigation. ([EPMDEDP-17117](https://jiraeu.epam.com/browse/EPMDEDP-17117), [#441](https://github.com/KubeRocketCI/docs/pull/441))

The [Getting Started](https://docs.kuberocketci.io/docs/about-platform) section is updated with the following:

* The [Install KubeRocketCI: Helm Quick Start on Kubernetes](https://docs.kuberocketci.io/docs/quick-start/platform-installation) page has been updated for 3.16.1. ([EPMDEDP-17516](https://jiraeu.epam.com/browse/EPMDEDP-17516), [#445](https://github.com/KubeRocketCI/docs/pull/445))

The [Operator Guide](https://docs.kuberocketci.io/docs/operator-guide) section is updated with the following:

* The [Upgrade KubeRocketCI v3.15 to 3.16](https://docs.kuberocketci.io/docs/operator-guide/upgrade/upgrade-krci-3.16) page has been updated with the 3.16.0 to 3.16.1 upgrade section. ([EPMDEDP-17413](https://jiraeu.epam.com/browse/EPMDEDP-17413), [#444](https://github.com/KubeRocketCI/docs/pull/444)) ([EPMDEDP-17500](https://jiraeu.epam.com/browse/EPMDEDP-17500), [#443](https://github.com/KubeRocketCI/docs/pull/443)) ([EPMDEDP-17300](https://jiraeu.epam.com/browse/EPMDEDP-17300), [#439](https://github.com/KubeRocketCI/docs/pull/439))
* The [Tekton Long-Term Log Storage](https://docs.kuberocketci.io/docs/operator-guide/ci/tekton-long-term-storage) page has been updated. ([EPMDEDP-17300](https://jiraeu.epam.com/browse/EPMDEDP-17300), [#439](https://github.com/KubeRocketCI/docs/pull/439)) ([EPMDEDP-17413](https://jiraeu.epam.com/browse/EPMDEDP-17413), [#444](https://github.com/KubeRocketCI/docs/pull/444))
* The [Install Tekton](https://docs.kuberocketci.io/docs/operator-guide/install-tekton) page has been updated. ([EPMDEDP-17300](https://jiraeu.epam.com/browse/EPMDEDP-17300), [#439](https://github.com/KubeRocketCI/docs/pull/439))
* The [Kubernetes Namespace Management](https://docs.kuberocketci.io/docs/operator-guide/auth/namespace-management) page has been updated. ([EPMDEDP-17413](https://jiraeu.epam.com/browse/EPMDEDP-17413), [#444](https://github.com/KubeRocketCI/docs/pull/444))
* The [Environment Creation Issues](https://docs.kuberocketci.io/docs/operator-guide/troubleshooting/environment-creation) page has been updated. ([EPMDEDP-17413](https://jiraeu.epam.com/browse/EPMDEDP-17413), [#444](https://github.com/KubeRocketCI/docs/pull/444)) ([EPMDEDP-17516](https://jiraeu.epam.com/browse/EPMDEDP-17516), [#445](https://github.com/KubeRocketCI/docs/pull/445))
* The [Argo CD Integration](https://docs.kuberocketci.io/docs/operator-guide/cd/argocd-integration) page has been updated. ([EPMDEDP-17500](https://jiraeu.epam.com/browse/EPMDEDP-17500), [#443](https://github.com/KubeRocketCI/docs/pull/443))
* The [How to Install KubeRocketCI: Advanced Setup Guide](https://docs.kuberocketci.io/docs/operator-guide/install-kuberocketci) page has been updated. ([EPMDEDP-17516](https://jiraeu.epam.com/browse/EPMDEDP-17516), [#445](https://github.com/KubeRocketCI/docs/pull/445))

The [User Guide](https://docs.kuberocketci.io/docs/user-guide) section is updated with the following:

* The [Webhook Triggers in the KubeRocketCI Portal](https://docs.kuberocketci.io/docs/user-guide/webhook-triggers) page has been added. ([EPMDEDP-17117](https://jiraeu.epam.com/browse/EPMDEDP-17117), [#440](https://github.com/KubeRocketCI/docs/pull/440))
* The [Add Git Server](https://docs.kuberocketci.io/docs/user-guide/add-git-server) page has been updated. ([EPMDEDP-17500](https://jiraeu.epam.com/browse/EPMDEDP-17500), [#443](https://github.com/KubeRocketCI/docs/pull/443))

The [FAQ](https://docs.kuberocketci.io/faq/general-questions) section is updated with the following:

* The [How to Troubleshoot Git Server Connection?](https://docs.kuberocketci.io/faq/how-to/devops/troubleshoot-git-server-connection) page has been updated. ([EPMDEDP-17500](https://jiraeu.epam.com/browse/EPMDEDP-17500), [#443](https://github.com/KubeRocketCI/docs/pull/443))

## Version 3.16.0 <a name="3.16.0"></a> (October 20, 2026)

### What's New

KubeRocketCI 3.16.0 tightens who can change platform configuration. Developers now have read-only access to Tekton Pipelines, Tasks, Triggers and TriggerBindings in the platform namespace, and the Tekton configuration of the cluster add-ons rejects PipelineRuns and TaskRuns with an embedded spec, so what runs on the cluster comes from definitions managed through GitOps. Developers can still start and stop runs. The platform operators and the Tekton EventListener also run with reduced permissions.

The **portal** is faster and more predictable: tabs, dialogs and lists load only what they show, and tabs keep their state when you switch back to them. Additionally, you can now stop several PipelineRuns at once from the list and resize table columns.

Environments that KEDA scales to zero now **wake up on the first request**. The new `krci-env-daemon` add-on starts the environment and shows a waiting page while its workloads come up. A **Kyverno** add-on is also available for admission policies.

We continue to publish helpful video content on our [YouTube channel](https://www.youtube.com/@theplatformteam). Here's the latest content:

* [From Bug to PR - contributing to KubeRocketCI with AI agents](https://www.youtube.com/watch?v=cmS6t4dduWM)
* [The Repo that Wires Your Cluster - Add-ons](https://www.youtube.com/watch?v=g_0wiMeY5gs)
* [Pipelines Your Way - KubeRocketCI](https://www.youtube.com/watch?v=_zCDUgsKfo0)
* [The Invisible Foundation of CICD - Git Servers](https://www.youtube.com/watch?v=LGl8XDg4Txc)
* [AI-Ready CLI for CICD — KubeRocketCI](https://www.youtube.com/watch?v=MeXdWrmQDSc)
* [KubeRocketCI: GitOps Overview](https://www.youtube.com/watch?v=wyN5u40KtkM)
* [KubeRocketCI Quick Links: How to Add and Customize Navigation](https://www.youtube.com/watch?v=4L8u6RgcJWU)

### Breaking Changes

* The portal Ingress is no longer enabled by default: `krci-portal.ingress.enabled: true` is removed from the `edp-install` values, so the upgrade deletes the `krci-portal` Ingress and the portal stops being served at its Ingress host. Set `krci-portal.ingress.enabled: true`, or serve the portal through `krci-portal.httproute`, to keep it reachable. ([EPMDEDP-17408](https://jiraeu.epam.com/browse/EPMDEDP-17408), [#592](https://github.com/epam/edp-install/pull/592))
* GitFusion health probe overrides that set `tcpSocket`, `exec` or `grpc` fail the upgrade, because the probes now use HTTP `/healthz`. ([EPMDEDP-17383](https://jiraeu.epam.com/browse/EPMDEDP-17383), [#88](https://github.com/KubeRocketCI/gitfusion/pull/88))
* .NET builds with default versioning now take the version from the `<Version>` of the project and fail at the `get-version` task without it. Add a `<Version>` to every deployable `.csproj` before upgrading. ([EPMDEDP-17230](https://jiraeu.epam.com/browse/EPMDEDP-17230), [#672](https://github.com/epam/edp-tekton/pull/672))

### Upgrades

* GitFusion upgraded from 0.6.1 to 0.7.0. ([EPMDEDP-17381](https://jiraeu.epam.com/browse/EPMDEDP-17381), [#86](https://github.com/KubeRocketCI/gitfusion/pull/86), [#87](https://github.com/KubeRocketCI/gitfusion/pull/87), [#94](https://github.com/KubeRocketCI/gitfusion/pull/94), [#79](https://github.com/KubeRocketCI/gitfusion/pull/79), [#78](https://github.com/KubeRocketCI/gitfusion/pull/78)) ([EPMDEDP-17383](https://jiraeu.epam.com/browse/EPMDEDP-17383), [#96](https://github.com/KubeRocketCI/gitfusion/pull/96), [#92](https://github.com/KubeRocketCI/gitfusion/pull/92))
* Go bumped to 1.26.9 across edp-install, edp-tekton, codebase-operator, cd-pipeline-operator, GitFusion and the portal. ([EPMDEDP-17381](https://jiraeu.epam.com/browse/EPMDEDP-17381), [#589](https://github.com/epam/edp-install/pull/589), [#717](https://github.com/epam/edp-tekton/pull/717), [#323](https://github.com/epam/edp-codebase-operator/pull/323), [#219](https://github.com/epam/edp-cd-pipeline-operator/pull/219), [#95](https://github.com/KubeRocketCI/gitfusion/pull/95), [#427](https://github.com/KubeRocketCI/krci-portal/pull/427))
* The portal Node.js base image is bumped to 22.23.3, and vulnerable dependencies are updated for `@fastify/static` 10. ([EPMDEDP-17381](https://jiraeu.epam.com/browse/EPMDEDP-17381), [#428](https://github.com/KubeRocketCI/krci-portal/pull/428), [#429](https://github.com/KubeRocketCI/krci-portal/pull/429), [#430](https://github.com/KubeRocketCI/krci-portal/pull/430))

### New Functionality

* Added the `krci-env-daemon` add-on that wakes KEDA-scaled environments on the first request through Envoy Gateway, shows a waiting page while the workloads start, and lets KEDA scale them to zero after an idle window (15 minutes by default). It is disabled by default: enable it together with `krciEnvDaemon.enabled` in `envoy-gateway-resources` and `trigger: krci-env-daemon` in `keda-tenants`. ([EPMDEDP-17382](https://jiraeu.epam.com/browse/EPMDEDP-17382), [#460](https://github.com/epam/edp-cluster-add-ons/pull/460))
* Added the Kyverno add-on (chart 3.9.0, Kyverno 1.19.0) in admission-only mode as the policy engine for admission guardrails. It is disabled by default and ships no policies yet. ([EPMDEDP-17300](https://jiraeu.epam.com/browse/EPMDEDP-17300), [#451](https://github.com/epam/edp-cluster-add-ons/pull/451))
* Added bulk stopping of selected PipelineRuns from the portal list. Stopping stays graceful, so `finally` tasks still report the commit status. ([EPMDEDP-17362](https://jiraeu.epam.com/browse/EPMDEDP-17362), [#412](https://github.com/KubeRocketCI/krci-portal/pull/412))
* Added the `POST /rest/v1/pipelineruns/build` REST endpoint that starts the build pipeline of a codebase branch like the **Build** button. ([EPMDEDP-17346](https://jiraeu.epam.com/browse/EPMDEDP-17346), [#403](https://github.com/KubeRocketCI/krci-portal/pull/403))
* Added resizable table columns in the portal: drag the header edge to change a column width. ([EPMDEDP-17331](https://jiraeu.epam.com/browse/EPMDEDP-17331), [#381](https://github.com/KubeRocketCI/krci-portal/pull/381))
* Added URL-driven filters on the Pipeline Metrics page, so the selected codebase and time range survive reloads and can be shared. ([EPMDEDP-17247](https://jiraeu.epam.com/browse/EPMDEDP-17247), [#380](https://github.com/KubeRocketCI/krci-portal/pull/380))
* Added air-gapped cluster support in the portal: the YAML editor (Monaco) and fonts are served from the bundle instead of jsDelivr and Google Fonts. ([EPMDEDP-17341](https://jiraeu.epam.com/browse/EPMDEDP-17341), [#399](https://github.com/KubeRocketCI/krci-portal/pull/399))
* Added a **Cluster Certificate** field to the portal when TLS verification is enabled, so clusters behind a private CA can be added. ([EPMDEDP-17286](https://jiraeu.epam.com/browse/EPMDEDP-17286), [#369](https://github.com/KubeRocketCI/krci-portal/pull/369))
* Added Next.js to the JavaScript library frameworks in the portal. ([EPMDEDP-17293](https://jiraeu.epam.com/browse/EPMDEDP-17293), [#373](https://github.com/KubeRocketCI/krci-portal/pull/373))
* Added permission for developers to cancel PipelineRuns and TaskRuns. ([EPMDEDP-17287](https://jiraeu.epam.com/browse/EPMDEDP-17287), [#587](https://github.com/epam/edp-install/pull/587))
* Added a `REF` parameter to the `gitlab-set-status` task so a commit status can join a GitLab merge request pipeline. ([EPMDEDP-17350](https://jiraeu.epam.com/browse/EPMDEDP-17350), [#716](https://github.com/epam/edp-tekton/pull/716))
* Added a `CACHE_MAX_AGE_DAYS` parameter to the `save-cache` task to configure how long the cache archive is considered fresh. ([EPMDEDP-17318](https://jiraeu.epam.com/browse/EPMDEDP-17318), [#713](https://github.com/epam/edp-tekton/pull/713))

### Enhancements

* Made Tekton Pipelines, Tasks, TaskRuns, Triggers and TriggerBindings read-only for developers in the platform namespace: developers keep `create` and `patch` on PipelineRuns, so the portal **Stop** action now needs `patch` instead of `update`. To keep editing, move definitions to a Git repository delivered through Argo CD, or add a Role through `extraObjects`. ([EPMDEDP-17405](https://jiraeu.epam.com/browse/EPMDEDP-17405), [#590](https://github.com/epam/edp-install/pull/590))
* Disabled inline specs in the Tekton configuration of the cluster add-ons: PipelineRuns and TaskRuns must reference an existing Pipeline or Task. ([EPMDEDP-17300](https://jiraeu.epam.com/browse/EPMDEDP-17300), [#458](https://github.com/epam/edp-cluster-add-ons/pull/458))
* Reduced the permissions of codebase-operator, cd-pipeline-operator, GitFusion and the Tekton EventListener ServiceAccount to those they use: the operators no longer hold the `admin` ClusterRole, the EventListener no longer reads Secrets, and cd-pipeline-operator uses leader election. ([EPMDEDP-17305](https://jiraeu.epam.com/browse/EPMDEDP-17305), [#316](https://github.com/epam/edp-codebase-operator/pull/316)) ([EPMDEDP-17306](https://jiraeu.epam.com/browse/EPMDEDP-17306), [#212](https://github.com/epam/edp-cd-pipeline-operator/pull/212)) ([EPMDEDP-17302](https://jiraeu.epam.com/browse/EPMDEDP-17302), [#75](https://github.com/KubeRocketCI/gitfusion/pull/75)) ([EPMDEDP-17248](https://jiraeu.epam.com/browse/EPMDEDP-17248), [#711](https://github.com/epam/edp-tekton/pull/711))
* Limited the `edp-system` SecretStore of each Environment to the `regcred` Secret, and added support for both v1 and v1beta1 External Secrets APIs. ([EPMDEDP-17307](https://jiraeu.epam.com/browse/EPMDEDP-17307), [#221](https://github.com/epam/edp-cd-pipeline-operator/pull/221))
* Wired the portal environment sources by default: the portal reads the `portal-secret` Secret and the `portal-config` ConfigMap, and its pod no longer restarts in a loop without them. ([EPMDEDP-17380](https://jiraeu.epam.com/browse/EPMDEDP-17380), [#588](https://github.com/epam/edp-install/pull/588))
* Improved portal loading speed: tabs, dialogs and the Codebase Dependencies tab load on first use, Applications tabs request only the named Codebases, CodebaseBranches and CodebaseImageStreams, the PipelineRun details page no longer lists all Tasks, and hashed client assets are cached. ([EPMDEDP-17367](https://jiraeu.epam.com/browse/EPMDEDP-17367), [#415](https://github.com/KubeRocketCI/krci-portal/pull/415), [#417](https://github.com/KubeRocketCI/krci-portal/pull/417), [#418](https://github.com/KubeRocketCI/krci-portal/pull/418), [#419](https://github.com/KubeRocketCI/krci-portal/pull/419)) ([EPMDEDP-17370](https://jiraeu.epam.com/browse/EPMDEDP-17370), [#416](https://github.com/KubeRocketCI/krci-portal/pull/416))
* Unified table behavior in the portal: one table shell with server pagination, consistent text clipping in cells, restored column visibility, and one shared PipelineRun and TaskRun status classification. ([EPMDEDP-17337](https://jiraeu.epam.com/browse/EPMDEDP-17337), [#393](https://github.com/KubeRocketCI/krci-portal/pull/393), [#386](https://github.com/KubeRocketCI/krci-portal/pull/386), [#388](https://github.com/KubeRocketCI/krci-portal/pull/388), [#391](https://github.com/KubeRocketCI/krci-portal/pull/391)) ([EPMDEDP-17334](https://jiraeu.epam.com/browse/EPMDEDP-17334), [#382](https://github.com/KubeRocketCI/krci-portal/pull/382), [#383](https://github.com/KubeRocketCI/krci-portal/pull/383), [#384](https://github.com/KubeRocketCI/krci-portal/pull/384), [#385](https://github.com/KubeRocketCI/krci-portal/pull/385))
* Full status and condition messages are shown on hover in the portal. ([EPMDEDP-17354](https://jiraeu.epam.com/browse/EPMDEDP-17354), [#409](https://github.com/KubeRocketCI/krci-portal/pull/409))
* The **Platform Resource Usage** indicator finds tenant quotas labelled `projectcapsule.dev/tenant` (Capsule 0.14). ([EPMDEDP-17309](https://jiraeu.epam.com/browse/EPMDEDP-17309), [#435](https://github.com/KubeRocketCI/krci-portal/pull/435), [#437](https://github.com/KubeRocketCI/krci-portal/pull/437))
* The git server secret name in the portal is derived from the server name. ([EPMDEDP-17319](https://jiraeu.epam.com/browse/EPMDEDP-17319), [#377](https://github.com/KubeRocketCI/krci-portal/pull/377))
* The portal falls back to `global.dnsWildCard` for the default host. ([EPMDEDP-17380](https://jiraeu.epam.com/browse/EPMDEDP-17380), [#423](https://github.com/KubeRocketCI/krci-portal/pull/423))
* GitFusion errors in the portal show the request ID and actionable text, and upstream failures of SonarQube, Dependency-Track and Tekton Results on REST routes map to `502`, `503` or `504` instead of `500`. ([EPMDEDP-17383](https://jiraeu.epam.com/browse/EPMDEDP-17383), [#425](https://github.com/KubeRocketCI/krci-portal/pull/425)) ([EPMDEDP-17377](https://jiraeu.epam.com/browse/EPMDEDP-17377), [#422](https://github.com/KubeRocketCI/krci-portal/pull/422))
* The portal REST error envelope is built from allow-listed constants, and CEL filters are validated at the tRPC boundary. ([EPMDEDP-17385](https://jiraeu.epam.com/browse/EPMDEDP-17385), [#426](https://github.com/KubeRocketCI/krci-portal/pull/426)) ([EPMDEDP-17384](https://jiraeu.epam.com/browse/EPMDEDP-17384), [#424](https://github.com/KubeRocketCI/krci-portal/pull/424))
* The pnpm task installs through the registry of the mounted npm settings ConfigMap, an overridden Python settings ConfigMap must exist and hold all four keys, and the shared npm task exports `NPM_CACHE_DIR` so cache paths resolve correctly. ([EPMDEDP-17290](https://jiraeu.epam.com/browse/EPMDEDP-17290), [#708](https://github.com/epam/edp-tekton/pull/708)) ([EPMDEDP-17292](https://jiraeu.epam.com/browse/EPMDEDP-17292), [#709](https://github.com/epam/edp-tekton/pull/709)) ([EPMDEDP-17291](https://jiraeu.epam.com/browse/EPMDEDP-17291), [#707](https://github.com/epam/edp-tekton/pull/707))

### Fixed Issues

* Fixed the Resource Health widget on the Platform Overview page: the donut now draws every counted state instead of 2 of 5, a failed watch is no longer shown as an empty namespace, and a background refresh no longer blanks the card. ([EPMDEDP-17337](https://jiraeu.epam.com/browse/EPMDEDP-17337), [#387](https://github.com/KubeRocketCI/krci-portal/pull/387))
* Fixed security-scan PipelineRuns ending `Failed` with `CouldntGetPipelineResult` when DefectDojo is not configured: they now succeed with an empty `SCAN_REPORT_URL` result. ([EPMDEDP-17376](https://jiraeu.epam.com/browse/EPMDEDP-17376))
* Fixed review reports being posted twice and being published for cancelled or stopped runs, which now get the `app.edp.epam.com/pipeline-reported: skipped` annotation. ([EPMDEDP-17301](https://jiraeu.epam.com/browse/EPMDEDP-17301), [#710](https://github.com/epam/edp-tekton/pull/710), [#436](https://github.com/KubeRocketCI/krci-portal/pull/436))
* Fixed Gerrit helm review pipelines to run `helm-docs` after the checkout. ([EPMDEDP-17339](https://jiraeu.epam.com/browse/EPMDEDP-17339), [#715](https://github.com/epam/edp-tekton/pull/715))
* Fixed deletion webhooks ignoring CDPipelines that are being deleted when checking whether a Codebase is in use, so deleting a Codebase now waits for its deployments to be gone. ([EPMDEDP-17289](https://jiraeu.epam.com/browse/EPMDEDP-17289), [#317](https://github.com/epam/edp-codebase-operator/pull/317))
* Fixed the Delete action being disabled for every Environment when another Deployment in the namespace has more Environments. ([EPMDEDP-17314](https://jiraeu.epam.com/browse/EPMDEDP-17314), [#376](https://github.com/KubeRocketCI/krci-portal/pull/376))
* Fixed the portal checking the Pipeline instead of the PipelineRun `create` permission when running a pipeline. ([EPMDEDP-17298](https://jiraeu.epam.com/browse/EPMDEDP-17298), [#371](https://github.com/KubeRocketCI/krci-portal/pull/371))
* Fixed the re-run of a PipelineRun in the portal copying the pipeline-reported annotation, so re-runs are reported. ([EPMDEDP-17309](https://jiraeu.epam.com/browse/EPMDEDP-17309), [#436](https://github.com/KubeRocketCI/krci-portal/pull/436))
* Fixed portal tabs losing or duplicating state after being hidden and shown again, including Monaco editors, live and static logs, unsaved stage variables, chart legends and table sizes. ([EPMDEDP-17368](https://jiraeu.epam.com/browse/EPMDEDP-17368), [#413](https://github.com/KubeRocketCI/krci-portal/pull/413), [#414](https://github.com/KubeRocketCI/krci-portal/pull/414))
* Fixed portal lists showing partial data: custom resources are shown when one allowed namespace fails to list, the branch table stays in the loading state until its watch is ready, and session expiry is detected during streamed requests. ([EPMDEDP-17351](https://jiraeu.epam.com/browse/EPMDEDP-17351), [#404](https://github.com/KubeRocketCI/krci-portal/pull/404), [#405](https://github.com/KubeRocketCI/krci-portal/pull/405), [#406](https://github.com/KubeRocketCI/krci-portal/pull/406))
* Fixed PipelineRun counts and history footers not matching the displayed rows. ([EPMDEDP-17363](https://jiraeu.epam.com/browse/EPMDEDP-17363), [#410](https://github.com/KubeRocketCI/krci-portal/pull/410), [#411](https://github.com/KubeRocketCI/krci-portal/pull/411))
* Fixed table sorting for columns whose id differs from their sort key, and a corrupt saved table preference taking the page down. ([EPMDEDP-17342](https://jiraeu.epam.com/browse/EPMDEDP-17342), [#402](https://github.com/KubeRocketCI/krci-portal/pull/402)) ([EPMDEDP-17337](https://jiraeu.epam.com/browse/EPMDEDP-17337), [#398](https://github.com/KubeRocketCI/krci-portal/pull/398))
* Fixed an undecodable QuickLink SVG icon breaking the page. ([EPMDEDP-17337](https://jiraeu.epam.com/browse/EPMDEDP-17337), [#397](https://github.com/KubeRocketCI/krci-portal/pull/397))
* Fixed pinned items losing their identity in the portal. ([EPMDEDP-17353](https://jiraeu.epam.com/browse/EPMDEDP-17353), [#407](https://github.com/KubeRocketCI/krci-portal/pull/407))

### Documentation

* The [landing page](https://kuberocketci.io/) has been updated with new site messaging. ([EPMDEDP-17274](https://jiraeu.epam.com/browse/EPMDEDP-17274), [#411](https://github.com/KubeRocketCI/docs/pull/411))

The [Getting Started](https://docs.kuberocketci.io/docs/about-platform) section is updated with the following:

* The [About the KubeRocketCI Platform](https://docs.kuberocketci.io/docs/about-platform) page has been updated. ([EPMDEDP-17274](https://jiraeu.epam.com/browse/EPMDEDP-17274), [#411](https://github.com/KubeRocketCI/docs/pull/411)) ([EPMDEDP-16710](https://jiraeu.epam.com/browse/EPMDEDP-16710), [#415](https://github.com/KubeRocketCI/docs/pull/415))
* The [Install KubeRocketCI: Helm Quick Start on Kubernetes](https://docs.kuberocketci.io/docs/quick-start/platform-installation) page has been updated. ([EPMDEDP-17380](https://jiraeu.epam.com/browse/EPMDEDP-17380), [#433](https://github.com/KubeRocketCI/docs/pull/433)) ([EPMDEDP-17414](https://jiraeu.epam.com/browse/EPMDEDP-17414), [#436](https://github.com/KubeRocketCI/docs/pull/436)) ([EPMDEDP-17413](https://jiraeu.epam.com/browse/EPMDEDP-17413), [#437](https://github.com/KubeRocketCI/docs/pull/437))
* The [Supported Versions and Compatibility](https://docs.kuberocketci.io/docs/supported-versions) page has been updated for the 3.16 release. ([EPMDEDP-17414](https://jiraeu.epam.com/browse/EPMDEDP-17414), [#436](https://github.com/KubeRocketCI/docs/pull/436))

The [Operator Guide](https://docs.kuberocketci.io/docs/operator-guide) section is updated with the following:

* The [Upgrade KubeRocketCI v3.15 to 3.16](https://docs.kuberocketci.io/docs/operator-guide/upgrade/upgrade-krci-3.16) page has been added. ([EPMDEDP-17405](https://jiraeu.epam.com/browse/EPMDEDP-17405), [#435](https://github.com/KubeRocketCI/docs/pull/435)) ([EPMDEDP-17413](https://jiraeu.epam.com/browse/EPMDEDP-17413), [#437](https://github.com/KubeRocketCI/docs/pull/437))
* The [Align Custom Tekton Pipelines with 3.15](https://docs.kuberocketci.io/docs/operator-guide/upgrade/migrate-custom-tekton-pipelines-3.15) page has been added. ([EPMDEDP-17248](https://jiraeu.epam.com/browse/EPMDEDP-17248), [#412](https://github.com/KubeRocketCI/docs/pull/412), [#413](https://github.com/KubeRocketCI/docs/pull/413))
* The [krci CLI](https://docs.kuberocketci.io/docs/operator-guide/advanced-installation/krci-cli) page has been added. ([EPMDEDP-16710](https://jiraeu.epam.com/browse/EPMDEDP-16710), [#415](https://github.com/KubeRocketCI/docs/pull/415))
* The [Authentication and Authorization: Overview](https://docs.kuberocketci.io/docs/operator-guide/auth/platform-auth-model) page has been updated. ([EPMDEDP-17248](https://jiraeu.epam.com/browse/EPMDEDP-17248), [#414](https://github.com/KubeRocketCI/docs/pull/414)) ([EPMDEDP-17405](https://jiraeu.epam.com/browse/EPMDEDP-17405), [#435](https://github.com/KubeRocketCI/docs/pull/435))
* The [Install Capsule for Kubernetes Multi-Tenancy](https://docs.kuberocketci.io/docs/operator-guide/advanced-installation/capsule) page has been updated. ([EPMDEDP-17309](https://jiraeu.epam.com/browse/EPMDEDP-17309), [#431](https://github.com/KubeRocketCI/docs/pull/431))
* The [Integrate Dependency-Track](https://docs.kuberocketci.io/docs/operator-guide/devsecops/dependency-track) page has been updated. ([EPMDEDP-17376](https://jiraeu.epam.com/browse/EPMDEDP-17376), [#432](https://github.com/KubeRocketCI/docs/pull/432)) ([EPMDEDP-16966](https://jiraeu.epam.com/browse/EPMDEDP-16966), [#438](https://github.com/KubeRocketCI/docs/pull/438))
* The [Install and Integrate DefectDojo](https://docs.kuberocketci.io/docs/operator-guide/devsecops/defectdojo) page has been updated. ([EPMDEDP-17217](https://jiraeu.epam.com/browse/EPMDEDP-17217), [#422](https://github.com/KubeRocketCI/docs/pull/422))
* The [How to Install KubeRocketCI: Advanced Setup Guide](https://docs.kuberocketci.io/docs/operator-guide/install-kuberocketci) page has been updated. ([EPMDEDP-17380](https://jiraeu.epam.com/browse/EPMDEDP-17380), [#433](https://github.com/KubeRocketCI/docs/pull/433)) ([EPMDEDP-17414](https://jiraeu.epam.com/browse/EPMDEDP-17414), [#436](https://github.com/KubeRocketCI/docs/pull/436))

The [User Guide](https://docs.kuberocketci.io/docs/user-guide) section is updated with the following:

* The [Add Custom Tekton Triggers](https://docs.kuberocketci.io/docs/user-guide/customize-ci-triggers) page has been updated. ([EPMDEDP-17405](https://jiraeu.epam.com/browse/EPMDEDP-17405), [#435](https://github.com/KubeRocketCI/docs/pull/435))
* The [KubeRocketCI: Tekton Overview](https://docs.kuberocketci.io/docs/user-guide/tekton-pipelines) page has been updated. ([EPMDEDP-17405](https://jiraeu.epam.com/browse/EPMDEDP-17405), [#435](https://github.com/KubeRocketCI/docs/pull/435))
* The [Pipelines Overview](https://docs.kuberocketci.io/docs/user-guide/pipelines) page has been updated. ([EPMDEDP-17405](https://jiraeu.epam.com/browse/EPMDEDP-17405), [#435](https://github.com/KubeRocketCI/docs/pull/435))

The [Developer Guide](https://docs.kuberocketci.io/docs/developer-guide) section is updated with the following:

* The [Annotations and Labels](https://docs.kuberocketci.io/docs/developer-guide/annotations-and-labels) page has been updated. ([EPMDEDP-17280](https://jiraeu.epam.com/browse/EPMDEDP-17280), [#413](https://github.com/KubeRocketCI/docs/pull/413)) ([EPMDEDP-17413](https://jiraeu.epam.com/browse/EPMDEDP-17413), [#437](https://github.com/KubeRocketCI/docs/pull/437))

## Version 3.15.0 <a name="3.15.0"></a> (August 10, 2026)

### What's New

KubeRocketCI 3.15.0 is a **least-privilege release for the CI plane**. Tekton pipelines, the krci interceptor and the tekton-reporter no longer share a broad ServiceAccount: pipelines now run as `tekton-unprivileged` by default, every Role is reduced to the verbs it actually exercises, secret reads are scoped to named secrets, and configmap access is dropped entirely. Pipelines that legitimately call the Kubernetes API opt back in per Pipeline through the new `app.edp.epam.com/service-account` annotation. Review triggers on GitHub are additionally restricted to allowed pull request authors.

The **pull request reporter** introduced in 3.14.1 is refined for real-world use. Publishing failed-step logs into report comments is now **off by default** and, when enabled, can be overridden per PipelineRun or per GitServer with `app.edp.epam.com/reporter-logs`. Report comments gained a re-run hint, bolded failed rows and an optional recreate strategy instead of in-place updates.

The release also removes a large amount of superseded machinery: **Jira integration** is gone from Tekton pipelines and the portal, the **Tekton pruner** is replaced by Tekton Results, the legacy **Grafana/Prometheus** integration in pipelines-library gives way to the `tekton-monitoring` cluster add-on, and **edp-headlamp** is removed from the platform chart.

**codebase-operator** gets a substantially more robust git layer: CodebaseBranch operations move to a packless transport instead of full clones, create-strategy provisioning becomes idempotent and refuses destructive pushes, SSH host keys are verified for all git, GitServer and Gerrit connections, and TLS certificates are verified in integration secret connection checks. **gerrit-operator** is aligned with Gerrit 3.14 and drops its deprecated Keycloak integration.

### Breaking Changes

* Tekton pipelines now execute under the unprivileged `tekton-unprivileged` ServiceAccount by default, and pipeline, interceptor, autotest and reporter Roles are reduced to the verbs and named secrets they exercise. Custom pipelines whose tasks call the Kubernetes API must name a ServiceAccount with the `app.edp.epam.com/service-account` annotation on the Pipeline, or set `taskRunTemplate.serviceAccountName` in a custom TriggerTemplate. ([EPMDEDP-17248](https://jiraeu.epam.com/browse/EPMDEDP-17248), [#697](https://github.com/epam/edp-tekton/pull/697), [#696](https://github.com/epam/edp-tekton/pull/696), [#693](https://github.com/epam/edp-tekton/pull/693), [#691](https://github.com/epam/edp-tekton/pull/691), [#689](https://github.com/epam/edp-tekton/pull/689))
* Failed-step log publishing in pull request report comments is disabled by default (`reporter.logsReporting: false`), replacing best-effort secret masking with not reading pipeline secrets at all. Opt in globally, or per PipelineRun and GitServer with the `app.edp.epam.com/reporter-logs` annotation. ([EPMDEDP-17248](https://jiraeu.epam.com/browse/EPMDEDP-17248), [#694](https://github.com/epam/edp-tekton/pull/694), [#695](https://github.com/epam/edp-tekton/pull/695))
* The Tekton pruner is removed in favor of Tekton Results. ([EPMDEDP-17248](https://jiraeu.epam.com/browse/EPMDEDP-17248), [#690](https://github.com/epam/edp-tekton/pull/690), [#581](https://github.com/epam/edp-install/pull/581))
* Jira integration is removed from Tekton pipelines and from the build PipelineRun draft in the portal. ([EPMDEDP-17236](https://jiraeu.epam.com/browse/EPMDEDP-17236), [#676](https://github.com/epam/edp-tekton/pull/676), [#684](https://github.com/epam/edp-tekton/pull/684), [#359](https://github.com/KubeRocketCI/krci-portal/pull/359))
* The legacy Grafana/Prometheus integration is removed from pipelines-library, superseded by the `tekton-monitoring` cluster add-on. Enabling both caused Prometheus to scrape the same endpoint twice and double every `sum()`-based dashboard panel. ([EPMDEDP-17266](https://jiraeu.epam.com/browse/EPMDEDP-17266), [#702](https://github.com/epam/edp-tekton/pull/702), [#582](https://github.com/epam/edp-install/pull/582))
* `edp-headlamp` is removed from the platform chart. ([EPMDEDP-17210](https://jiraeu.epam.com/browse/EPMDEDP-17210), [#580](https://github.com/epam/edp-install/pull/580))
* The deprecated Keycloak integration is removed from gerrit-operator. ([#97](https://github.com/epam/edp-gerrit-operator/pull/97))

### Upgrades

* Go base image bumped to `golang:1.25-trixie` for edp-tekton. ([EPMDEDP-17238](https://jiraeu.epam.com/browse/EPMDEDP-17238), [#677](https://github.com/epam/edp-tekton/pull/677))
* gerrit-operator upgraded to Go 1.25, the Kubernetes 1.34 API and golangci-lint v2, with the default Gerrit image bumped for Gerrit 3.14. Provisioning now restores site-owner ownership of `All-Users` and `All-Projects`, drops the `plugin-manager` plugin, and replaces the fixed readiness delay with a startup probe. ([#97](https://github.com/epam/edp-gerrit-operator/pull/97))
* Dependency and vulnerability bumps across the platform: `golang.org/x/net` 0.52.0 → 0.55.0 in GitFusion, `golang.org/x/crypto` 0.50.0 → 0.52.0 and `go-git` 5.13.0 → 5.19.2 in gerrit-operator, and `cel-go`, `grpc`, `go-git` and `oras-go` in codebase-operator and cd-pipeline-operator. ([#73](https://github.com/KubeRocketCI/gitfusion/pull/73), [#95](https://github.com/epam/edp-gerrit-operator/pull/95), [#96](https://github.com/epam/edp-gerrit-operator/pull/96), [#101](https://github.com/epam/edp-gerrit-operator/pull/101), [#313](https://github.com/epam/edp-codebase-operator/pull/313), [#300](https://github.com/epam/edp-codebase-operator/pull/300), [#299](https://github.com/epam/edp-codebase-operator/pull/299), [#210](https://github.com/epam/edp-cd-pipeline-operator/pull/210), [#209](https://github.com/epam/edp-cd-pipeline-operator/pull/209), [#208](https://github.com/epam/edp-cd-pipeline-operator/pull/208), [#207](https://github.com/epam/edp-cd-pipeline-operator/pull/207))

### New Functionality

* Added a ServiceAccount resolution mechanism for PipelineRuns: the krci interceptor reads the `app.edp.epam.com/service-account` annotation from the Pipeline and falls back to `tekton.defaultServiceAccount`. ([EPMDEDP-17248](https://jiraeu.epam.com/browse/EPMDEDP-17248), [#697](https://github.com/epam/edp-tekton/pull/697))
* Added declarative custom Tekton Trigger registration: codebase-operator reconciles an EventListener `labelSelector` and the portal surfaces it in list and topology views. ([EPMDEDP-17247](https://jiraeu.epam.com/browse/EPMDEDP-17247), [#303](https://github.com/epam/edp-codebase-operator/pull/303), [#360](https://github.com/KubeRocketCI/krci-portal/pull/360))
* Added a `gitlab-set-label` task for merge request label voting. ([EPMDEDP-17247](https://jiraeu.epam.com/browse/EPMDEDP-17247), [#686](https://github.com/epam/edp-tekton/pull/686))
* Added a best-effort Argo CD diff preview to the GitOps review pipeline, rendering an MR manifest diff through the `argocd-diff-preview` cluster add-on (ALPHA, GitLab only; requires two flags). ([EPMDEDP-17228](https://jiraeu.epam.com/browse/EPMDEDP-17228), [#671](https://github.com/epam/edp-tekton/pull/671), [#704](https://github.com/epam/edp-tekton/pull/704))
* Added GitHub review pipeline trigger restriction to allowed pull request authors. ([EPMDEDP-17248](https://jiraeu.epam.com/browse/EPMDEDP-17248), [#692](https://github.com/epam/edp-tekton/pull/692))
* Added a normalized `gitUrlPath` hash label on Codebases, letting the interceptor resolve Codebases by label with a full-scan fallback. ([EPMDEDP-17250](https://jiraeu.epam.com/browse/EPMDEDP-17250), [#304](https://github.com/epam/edp-codebase-operator/pull/304), [#698](https://github.com/epam/edp-tekton/pull/698))
* Added validation of Codebase deletion against deployment usage, returning structured errors instead of silently orphaning resources. ([EPMDEDP-17271](https://jiraeu.epam.com/browse/EPMDEDP-17271), [#312](https://github.com/epam/edp-codebase-operator/pull/312))
* Added optional persistence of the portal SQLite session store on a PVC. ([EPMDEDP-17231](https://jiraeu.epam.com/browse/EPMDEDP-17231), [#351](https://github.com/KubeRocketCI/krci-portal/pull/351))
* Added inline duplicate project detection in the portal create wizard. ([EPMDEDP-17229](https://jiraeu.epam.com/browse/EPMDEDP-17229), [#349](https://github.com/KubeRocketCI/krci-portal/pull/349))
* Added optional SSH host key injection to gerrit-operator for predictable Gerrit host keys. ([#98](https://github.com/epam/edp-gerrit-operator/pull/98))
* Added a chart-wide `image` block to edp-tekton so the interceptor and reporter Deployments resolve their image from the values the deploy flow sets. ([EPMDEDP-17269](https://jiraeu.epam.com/browse/EPMDEDP-17269), [#705](https://github.com/epam/edp-tekton/pull/705))

### Enhancements

* Report comments now carry a re-run hint and drop emoji status icons. ([EPMDEDP-17196](https://jiraeu.epam.com/browse/EPMDEDP-17196), [#683](https://github.com/epam/edp-tekton/pull/683))
* Failed task rows are bolded in the report comment table, and a recreate comment strategy is available as an alternative to in-place updates. ([EPMDEDP-17263](https://jiraeu.epam.com/browse/EPMDEDP-17263), [#701](https://github.com/epam/edp-tekton/pull/701))
* GitServer annotations are passed through to the generated GitServer resource. ([EPMDEDP-17248](https://jiraeu.epam.com/browse/EPMDEDP-17248), [#695](https://github.com/epam/edp-tekton/pull/695))
* SonarQube projects are created without going through the Kubernetes API, and the unused `TENANT_NAME` result is dropped from `init-values`. ([EPMDEDP-17248](https://jiraeu.epam.com/browse/EPMDEDP-17248), [#687](https://github.com/epam/edp-tekton/pull/687))
* Host IPC access is denied in the interceptor SecurityContextConstraints on OpenShift. ([EPMDEDP-17248](https://jiraeu.epam.com/browse/EPMDEDP-17248), [#693](https://github.com/epam/edp-tekton/pull/693))
* Chart tests and Python caches are excluded from the packaged edp-tekton chart. ([EPMDEDP-17248](https://jiraeu.epam.com/browse/EPMDEDP-17248), [#693](https://github.com/epam/edp-tekton/pull/693))
* Removed dead git methods and vestigial CodebaseBranch workdir cleanup from codebase-operator. ([EPMDEDP-17257](https://jiraeu.epam.com/browse/EPMDEDP-17257), [#309](https://github.com/epam/edp-codebase-operator/pull/309))
* Replaced clone-based CodebaseBranch git operations with a packless transport. ([EPMDEDP-17251](https://jiraeu.epam.com/browse/EPMDEDP-17251), [#305](https://github.com/epam/edp-codebase-operator/pull/305))
* Made create-strategy provisioning idempotent and made it refuse destructive pushes. ([EPMDEDP-17252](https://jiraeu.epam.com/browse/EPMDEDP-17252), [#308](https://github.com/epam/edp-codebase-operator/pull/308))
* Added SSH host key verification for all git, GitServer and Gerrit connections. ([EPMDEDP-17256](https://jiraeu.epam.com/browse/EPMDEDP-17256), [#310](https://github.com/epam/edp-codebase-operator/pull/310))
* Added TLS certificate verification to integration secret connection checks. ([EPMDEDP-17262](https://jiraeu.epam.com/browse/EPMDEDP-17262), [#311](https://github.com/epam/edp-codebase-operator/pull/311))

### Fixed Issues

* Fixed build reporters voting on the wrong commit: GitHub, GitLab and Bitbucket build reporters now vote on the cloned commit, and a `Completed` aggregate without a cancel reason is reported as success. ([EPMDEDP-17241](https://jiraeu.epam.com/browse/EPMDEDP-17241), [#682](https://github.com/epam/edp-tekton/pull/682))
* Fixed timed-out pipelines never reporting commit status by reserving a `finally` budget. ([EPMDEDP-17203](https://jiraeu.epam.com/browse/EPMDEDP-17203), [#679](https://github.com/epam/edp-tekton/pull/679))
* Fixed the GitLab start commit status not always being posted as `running`. ([EPMDEDP-17203](https://jiraeu.epam.com/browse/EPMDEDP-17203), [#685](https://github.com/epam/edp-tekton/pull/685))
* Fixed PipelineRuns being stopped abruptly in the portal, so `finally` tasks now report the VCS commit status. ([EPMDEDP-17203](https://jiraeu.epam.com/browse/EPMDEDP-17203), [#358](https://github.com/KubeRocketCI/krci-portal/pull/358))
* Fixed archived PipelineRuns with an unfinalized Tekton Results summary rendering as **Running** instead of terminal. ([EPMDEDP-17203](https://jiraeu.epam.com/browse/EPMDEDP-17203), [#348](https://github.com/KubeRocketCI/krci-portal/pull/348))
* Fixed PipelineRun history timestamps not resolving across both Tekton Results watcher generations. ([EPMDEDP-17264](https://jiraeu.epam.com/browse/EPMDEDP-17264), [#363](https://github.com/KubeRocketCI/krci-portal/pull/363))
* Fixed Bitbucket review pipelines being retriggered on metadata-only pull request updates. ([EPMDEDP-17224](https://jiraeu.epam.com/browse/EPMDEDP-17224), [#674](https://github.com/epam/edp-tekton/pull/674))
* Fixed Helm chart publishing to ECR. ([EPMDEDP-17239](https://jiraeu.epam.com/browse/EPMDEDP-17239), [#678](https://github.com/epam/edp-tekton/pull/678))
* Fixed permanent report skips being logged at the wrong level. ([EPMDEDP-17196](https://jiraeu.epam.com/browse/EPMDEDP-17196), [#699](https://github.com/epam/edp-tekton/pull/699))
* Fixed remote checkout to check the fetched ref namespace and force-fetch. ([EPMDEDP-17253](https://jiraeu.epam.com/browse/EPMDEDP-17253), [#307](https://github.com/epam/edp-codebase-operator/pull/307))
* Removed a stray `init` master branch before pushing operator-authored repositories. ([EPMDEDP-17254](https://jiraeu.epam.com/browse/EPMDEDP-17254), [#306](https://github.com/epam/edp-codebase-operator/pull/306))
* Fixed the scaffolded Helm chart README drifting from `helm-docs` output. ([EPMDEDP-17244](https://jiraeu.epam.com/browse/EPMDEDP-17244), [#302](https://github.com/epam/edp-codebase-operator/pull/302))
* Fixed branch deletion in the portal being validated client-side by guesswork instead of against the operator webhook. ([EPMDEDP-17270](https://jiraeu.epam.com/browse/EPMDEDP-17270), [#365](https://github.com/KubeRocketCI/krci-portal/pull/365))
* Fixed the TriggerTemplate ServiceAccount placeholder not resolving for portal-started PipelineRuns. ([EPMDEDP-17267](https://jiraeu.epam.com/browse/EPMDEDP-17267), [#364](https://github.com/KubeRocketCI/krci-portal/pull/364))
* Fixed pipeline tasks not being bound to their own TaskRun. ([EPMDEDP-17234](https://jiraeu.epam.com/browse/EPMDEDP-17234), [#355](https://github.com/KubeRocketCI/krci-portal/pull/355))
* Fixed the `edpDefault` HTTPRoute hostname sentinel in the portal chart template. ([EPMDEDP-17232](https://jiraeu.epam.com/browse/EPMDEDP-17232), [#352](https://github.com/KubeRocketCI/krci-portal/pull/352))
* Fixed the portal SQLite database directory not being writable by the non-root runtime user. ([EPMDEDP-17231](https://jiraeu.epam.com/browse/EPMDEDP-17231), [#353](https://github.com/KubeRocketCI/krci-portal/pull/353))
* Fixed portal integration configuration vulnerabilities against SSRF probing and stored XSS, and removed a ReDoS-prone regex from git URL path normalization. ([EPMDEDP-17229](https://jiraeu.epam.com/browse/EPMDEDP-17229), [#350](https://github.com/KubeRocketCI/krci-portal/pull/350), [#354](https://github.com/KubeRocketCI/krci-portal/pull/354))
* Fixed Gerrit caches not being flushed after installing the All-Projects ACL. ([#100](https://github.com/epam/edp-gerrit-operator/pull/100))

### Documentation

* The [Isolate Deployment Environments with vcluster: Multi-Cluster CD Without a Second Cluster](https://docs.kuberocketci.io/blog/vcluster-deployment-isolation-kuberocketci) blog post has been published. ([EPMDEDP-17261](https://jiraeu.epam.com/browse/EPMDEDP-17261), [#406](https://github.com/KubeRocketCI/docs/pull/406))

The [Getting Started](https://docs.kuberocketci.io/docs/about-platform) section is updated with the following:

* The [Supported Versions and Compatibility](https://docs.kuberocketci.io/docs/supported-versions) page has been updated for the 3.15 release.

The [Operator Guide](https://docs.kuberocketci.io/docs/operator-guide) section is updated with the following:

* The [Tekton Pipeline Monitoring with Prometheus and Grafana](https://docs.kuberocketci.io/docs/operator-guide/ci/tekton-monitoring) page has been updated. ([EPMDEDP-17266](https://jiraeu.epam.com/browse/EPMDEDP-17266), [#407](https://github.com/KubeRocketCI/docs/pull/407))
* The [Tekton Long-Term Log Storage](https://docs.kuberocketci.io/docs/operator-guide/ci/tekton-long-term-storage) page has been updated. ([EPMDEDP-17261](https://jiraeu.epam.com/browse/EPMDEDP-17261), [#404](https://github.com/KubeRocketCI/docs/pull/404))
* The [Deploy Application In Remote Cluster via Token](https://docs.kuberocketci.io/docs/operator-guide/cd/deploy-application-in-remote-cluster-via-token) page has been updated. ([EPMDEDP-17261](https://jiraeu.epam.com/browse/EPMDEDP-17261), [#405](https://github.com/KubeRocketCI/docs/pull/405))
* The [Argo CD Integration](https://docs.kuberocketci.io/docs/operator-guide/cd/argocd-integration) page has been updated. ([EPMDEDP-17261](https://jiraeu.epam.com/browse/EPMDEDP-17261), [#405](https://github.com/KubeRocketCI/docs/pull/405))
* The [Upgrade KubeRocketCI v3.13 to 3.14](https://docs.kuberocketci.io/docs/operator-guide/upgrade/upgrade-krci-3.14) page has been updated. ([EPMDEDP-17210](https://jiraeu.epam.com/browse/EPMDEDP-17210), [#401](https://github.com/KubeRocketCI/docs/pull/401))
* The [Publish SonarQube Reports to Pull Requests](https://docs.kuberocketci.io/docs/operator-guide/code-quality/sonarqube-pr-decoration) page has been added. ([EPMDEDP-17222](https://jiraeu.epam.com/browse/EPMDEDP-17222), [#399](https://github.com/KubeRocketCI/docs/pull/399), [#400](https://github.com/KubeRocketCI/docs/pull/400))

The [User Guide](https://docs.kuberocketci.io/docs/user-guide) section is updated with the following:

* The [Add Custom Tekton Triggers](https://docs.kuberocketci.io/docs/user-guide/customize-ci-triggers) page has been added. ([EPMDEDP-17247](https://jiraeu.epam.com/browse/EPMDEDP-17247), [#402](https://github.com/KubeRocketCI/docs/pull/402))
* The [Add Cluster](https://docs.kuberocketci.io/docs/user-guide/add-cluster) page has been updated. ([EPMDEDP-17261](https://jiraeu.epam.com/browse/EPMDEDP-17261), [#405](https://github.com/KubeRocketCI/docs/pull/405))
* The [Add Git Server](https://docs.kuberocketci.io/docs/user-guide/add-git-server) page has been updated. ([EPMDEDP-16708](https://jiraeu.epam.com/browse/EPMDEDP-16708), [#403](https://github.com/KubeRocketCI/docs/pull/403))

## Version 3.14.1 <a name="3.14.1"></a> (July 20, 2026)

### Upgrades

Tekton cache is updated to the [0.4.5](https://artifacthub.io/packages/helm/epmdedp/tekton-cache/0.4.5) version.

### New Functionality

* Added review pipeline reporting to pull and merge requests: a finished review PipelineRun publishes a single self-updating comment with a per-task status table and the logs of any failed step, across GitHub, GitLab, and Bitbucket. The reporter ships as an independently toggleable `tekton-reporter` component. ([EPMDEDP-17196](https://jiraeu.epam.com/browse/EPMDEDP-17196), [#662](https://github.com/epam/edp-tekton/pull/662), [#663](https://github.com/epam/edp-tekton/pull/663), [#667](https://github.com/epam/edp-tekton/pull/667))
* Added an in-app notifications hub to the portal that surfaces platform events such as failed PipelineRuns in real time, with a header bell, unread badge, popover list, toasts, and per-user read state. ([EPMDEDP-17227](https://jiraeu.epam.com/browse/EPMDEDP-17227), [#342](https://github.com/KubeRocketCI/krci-portal/pull/342), [#344](https://github.com/KubeRocketCI/krci-portal/pull/344))

### Enhancements

* Review PipelineRuns now post a QUEUED commit status at webhook time and report their final state from a single aggregate-driven task, so queued and cancelled runs no longer leave a stuck "in progress" check on the commit. ([EPMDEDP-17203](https://jiraeu.epam.com/browse/EPMDEDP-17203), [#665](https://github.com/epam/edp-tekton/pull/665), [#666](https://github.com/epam/edp-tekton/pull/666))
* Superseded review pipelines (cancel-in-progress) now report a canceled commit status to the Git provider instead of a failure. ([EPMDEDP-17202](https://jiraeu.epam.com/browse/EPMDEDP-17202), [#664](https://github.com/epam/edp-tekton/pull/664))
* The portal now renders cancelled PipelineRuns as a neutral "Cancelled" state, with a dedicated status filter, instead of showing them as failed. ([EPMDEDP-17203](https://jiraeu.epam.com/browse/EPMDEDP-17203), [#346](https://github.com/KubeRocketCI/krci-portal/pull/346))

### Fixed Issues

* Fixed GitHub review pipelines reporting under the "Build Pipeline" status check; review runs now surface under the correct "Review Pipeline" context. ([EPMDEDP-17195](https://jiraeu.epam.com/browse/EPMDEDP-17195), [#660](https://github.com/epam/edp-tekton/pull/660))
* Fixed GitLab review pipelines retriggering on metadata-only merge request updates (label, assignee, title, or thread changes); only new commit pushes and comment commands now trigger a rerun. ([EPMDEDP-17223](https://jiraeu.epam.com/browse/EPMDEDP-17223), [#668](https://github.com/epam/edp-tekton/pull/668))

### Documentation

The [Getting Started](https://docs.kuberocketci.io/docs/about-platform) section is updated with the following:

* The [Install KubeRocketCI](https://docs.kuberocketci.io/docs/quick-start/platform-installation) page has been updated for the 3.14.1 release. ([#398](https://github.com/KubeRocketCI/docs/pull/398))

The [Operator Guide](https://docs.kuberocketci.io/docs/operator-guide) section is updated with the following:

* The [Upgrade KubeRocketCI v3.13 to 3.14](https://docs.kuberocketci.io/docs/operator-guide/upgrade/upgrade-krci-3.14) page has been added. ([#394](https://github.com/KubeRocketCI/docs/pull/394), [#398](https://github.com/KubeRocketCI/docs/pull/398))
* The [How to Install KubeRocketCI: Advanced Setup Guide](https://docs.kuberocketci.io/docs/operator-guide/install-kuberocketci) page has been updated for the 3.14.1 release. ([#398](https://github.com/KubeRocketCI/docs/pull/398))
* SEO metadata and interlinking were improved across the authentication and Microsoft Entra guides. ([#397](https://github.com/KubeRocketCI/docs/pull/397))

The [User Guide](https://docs.kuberocketci.io/docs/user-guide) section is updated with the following:

* The [Add Git Server](https://docs.kuberocketci.io/docs/user-guide/add-git-server) page has been updated to document Git token comment scopes for pull request reporting. ([#393](https://github.com/KubeRocketCI/docs/pull/393))

## Version 3.14.0 <a name="3.14.0"></a> (July 14, 2026)

### What's New

KubeRocketCI 3.14.0 adds **cancel-in-progress** for review pipelines, so superseded Tekton runs stop when a newer commit arrives on the same pull request or merge request. Enable it with `pipelines.cancelInProgress`; cancelled runs still execute `finally` tasks and report status to the git provider.

The release also introduces **Envoy Gateway** support across the platform. HTTPRoute exposure is available for Tekton EventListeners, GitServer webhooks, application Helm chart scaffolding, and the portal Networking tab on stage details. The portal surfaces Gateway API resources, external URLs derived from HTTPRoutes, and optional HTTPRoute configuration in the chart.

**Kubernetes mode** in the portal is significantly expanded with a redesigned cluster overview, custom resource and CRD browsing for users without cluster-wide CRD access, and scale, restart, and rollback actions for Deployments, StatefulSets, and DaemonSets. **GitLab CI** codebases now have a dedicated pipeline list and log viewer in the portal. Operators can sign in with a **Kubernetes Service Account token** when OIDC is not configured.

We continue to publish helpful video content on our [YouTube channel](https://www.youtube.com/@theplatformteam). Here's the latest content:

* [KubeRocketCI: Deep Dive into CI/CD Pipelines](https://www.youtube.com/watch?v=lC97P1XOEmU)
* [KubeRocketCI: Deep Dive into Projects](https://www.youtube.com/watch?v=P_L_R7z7fFY)
* [KubeRocketCI Portal Overview: Getting Started and Navigating the Platform](https://www.youtube.com/watch?v=Qne8WT6VZ9I)
* [KubeRocketCI v3.13 Release Demo | What's New](https://www.youtube.com/watch?v=i18BLlfScdM)
* [Secure Secret Data With ESO and AWS Parameter Store](https://www.youtube.com/watch?v=oa16R_tS_k8)

### Upgrades

* Tekton cache is updated to the [0.4.5](https://artifacthub.io/packages/helm/epmdedp/tekton-cache/0.4.5) version. ([EPMDEDP-17194](https://jiraeu.epam.com/browse/EPMDEDP-17194), [#655](https://github.com/epam/edp-tekton/pull/655))
* Tekton Pipelines dependency bumped to 1.6.2. ([#642](https://github.com/epam/edp-tekton/pull/642))

### New Functionality

* Added cancel-in-progress for review PipelineRuns superseded by a new commit on the same change. Controlled by `pipelines.cancelInProgress`. ([EPMDEDP-17181](https://jiraeu.epam.com/browse/EPMDEDP-17181), [#654](https://github.com/epam/edp-tekton/pull/654))
* Added Envoy Gateway and Gateway API support in the portal, including a Networking tab on stage details with Gateways, HTTPRoutes, and Ingresses, plus HTTPRoute-derived external URLs in the Applications table. ([EPMDEDP-17118](https://jiraeu.epam.com/browse/EPMDEDP-17118), [#311](https://github.com/KubeRocketCI/krci-portal/pull/311))
* Added optional HTTPRoute support for Tekton EventListeners and propagated Envoy Gateway configuration through the platform Helm chart. ([EPMDEDP-17140](https://jiraeu.epam.com/browse/EPMDEDP-17140), [#651](https://github.com/epam/edp-tekton/pull/651)) ([EPMDEDP-17177](https://jiraeu.epam.com/browse/EPMDEDP-17177), [#294](https://github.com/epam/edp-codebase-operator/pull/294))
* Added GitLab CI pipeline list and log viewer for codebases with `ciTool: gitlab`. ([EPMDEDP-17128](https://jiraeu.epam.com/browse/EPMDEDP-17128), [#314](https://github.com/KubeRocketCI/krci-portal/pull/314))
* Added Service Account token login to the portal and made OIDC configuration optional. ([EPMDEDP-17085](https://jiraeu.epam.com/browse/EPMDEDP-17085), [#277](https://github.com/KubeRocketCI/krci-portal/pull/277))
* Expanded Kubernetes mode with custom resource and CRD list and detail pages, permission-aware CR catalog, redesigned cluster overview, and scale, restart, and rollback actions for workloads. ([EPMDEDP-16788](https://jiraeu.epam.com/browse/EPMDEDP-16788), [#280](https://github.com/KubeRocketCI/krci-portal/pull/280))
* Added an admin audit events page with role-based access control and a date-range filter. ([EPMDEDP-17179](https://jiraeu.epam.com/browse/EPMDEDP-17179), [#334](https://github.com/KubeRocketCI/krci-portal/pull/334))
* Added a Monitoring tab on PipelineRun details with per-step CPU and memory metrics from Prometheus. ([EPMDEDP-17180](https://jiraeu.epam.com/browse/EPMDEDP-17180), [#338](https://github.com/KubeRocketCI/krci-portal/pull/338))
* Added stale branch detection and cleanup in codebase-operator, with a stale badge in the portal for branches missing in git. ([EPMDEDP-17188](https://jiraeu.epam.com/browse/EPMDEDP-17188), [#297](https://github.com/epam/edp-codebase-operator/pull/297), [#339](https://github.com/KubeRocketCI/krci-portal/pull/339))
* Added `clusterName` configuration for correct pipeline URLs in Tekton and the portal. ([EPMDEDP-17098](https://jiraeu.epam.com/browse/EPMDEDP-17098), [#647](https://github.com/epam/edp-tekton/pull/647))
* Added **Triggered By** actor display on PipelineRun details. ([EPMDEDP-17150](https://jiraeu.epam.com/browse/EPMDEDP-17150), [#332](https://github.com/KubeRocketCI/krci-portal/pull/332))
* Added current deployed version display in the stage deploy dropdown for CD promotion stages. ([EPMDEDP-17167](https://jiraeu.epam.com/browse/EPMDEDP-17167), [#330](https://github.com/KubeRocketCI/krci-portal/pull/330))
* Added a branch column to the pipeline applications table. ([EPMDEDP-17031](https://jiraeu.epam.com/browse/EPMDEDP-17031), [#267](https://github.com/KubeRocketCI/krci-portal/pull/267))
* Added scroll-to-top and scroll-to-bottom controls to the log viewer. ([EPMDEDP-17077](https://jiraeu.epam.com/browse/EPMDEDP-17077), [#272](https://github.com/KubeRocketCI/krci-portal/pull/272))

### Enhancements

* Added missing Tekton and Tekton Triggers permissions to the developer role. ([EPMDEDP-16728](https://jiraeu.epam.com/browse/EPMDEDP-16728), [#561](https://github.com/epam/edp-install/pull/561))
* PipelineRun list now uses numbered pagination instead of "Load More". ([EPMDEDP-17079](https://jiraeu.epam.com/browse/EPMDEDP-17079), [#316](https://github.com/KubeRocketCI/krci-portal/pull/316))
* Reduced Kubernetes events volume on overview and detail views in Kubernetes mode. ([EPMDEDP-16788](https://jiraeu.epam.com/browse/EPMDEDP-16788), [#280](https://github.com/KubeRocketCI/krci-portal/pull/280))
* Replaced the portal docs link with a YouTube channel card. ([EPMDEDP-17116](https://jiraeu.epam.com/browse/EPMDEDP-17116), [#333](https://github.com/KubeRocketCI/krci-portal/pull/333))
* Upgraded Node.js to 24.18.0 for npm and pnpm Tekton pipelines. ([EPMDEDP-17170](https://jiraeu.epam.com/browse/EPMDEDP-17170), [#653](https://github.com/epam/edp-tekton/pull/653))
* Enabled leader election in codebase-operator for improved HA. ([EPMDEDP-17188](https://jiraeu.epam.com/browse/EPMDEDP-17188), [#297](https://github.com/epam/edp-codebase-operator/pull/297))

### Fixed Issues

* Fixed Maven pipeline cache corruption by isolating the save-cache task from parallel push tasks. ([EPMDEDP-16759](https://jiraeu.epam.com/browse/EPMDEDP-16759), [#646](https://github.com/epam/edp-tekton/pull/646))
* Fixed Entra ID member login by deriving OIDC identity from the ID token. ([EPMDEDP-17138](https://jiraeu.epam.com/browse/EPMDEDP-17138), [#320](https://github.com/KubeRocketCI/krci-portal/pull/320))
* Fixed intermittent **Not Found** errors on Overview and namespace-scoped pages. ([EPMDEDP-17137](https://jiraeu.epam.com/browse/EPMDEDP-17137), [#319](https://github.com/KubeRocketCI/krci-portal/pull/319))
* Fixed silent submit when creating an environment without a Clean Pipeline template selected. ([EPMDEDP-17135](https://jiraeu.epam.com/browse/EPMDEDP-17135), [#318](https://github.com/KubeRocketCI/krci-portal/pull/318))
* Fixed deployed version dropdown population on CD promotion stages in multi-pipeline clusters. ([EPMDEDP-17124](https://jiraeu.epam.com/browse/EPMDEDP-17124), [#330](https://github.com/KubeRocketCI/krci-portal/pull/330))
* Fixed Git URL Path validation persisting when switching Git server provider. ([EPMDEDP-17144](https://jiraeu.epam.com/browse/EPMDEDP-17144), [#329](https://github.com/KubeRocketCI/krci-portal/pull/329))
* Fixed GitServer-owned credentials Secrets being treated as externally managed in the portal and garbage collection of credentials Secrets on GitServer deletion. ([EPMDEDP-17146](https://jiraeu.epam.com/browse/EPMDEDP-17146), [#288](https://github.com/epam/edp-codebase-operator/pull/288))
* Fixed nil-pointer render when gateway API values are unset in codebase-operator. ([EPMDEDP-17177](https://jiraeu.epam.com/browse/EPMDEDP-17177), [#294](https://github.com/epam/edp-codebase-operator/pull/294))
* Fixed allowed namespaces not being filtered in Kubernetes mode list views. ([EPMDEDP-17123](https://jiraeu.epam.com/browse/EPMDEDP-17123), [#308](https://github.com/KubeRocketCI/krci-portal/pull/308))
* Fixed silent save failure in resource edit forms and aligned stage quality gate step name validation to a minimum of 2 characters. ([EPMDEDP-17077](https://jiraeu.epam.com/browse/EPMDEDP-17077), [#270](https://github.com/KubeRocketCI/krci-portal/pull/270))
* Fixed release branches being creatable from a commit instead of a branch. ([EPMDEDP-17082](https://jiraeu.epam.com/browse/EPMDEDP-17082), [#275](https://github.com/KubeRocketCI/krci-portal/pull/275))
* Fixed Stage ConfigMap **Add variable** button visibility before permissions resolve. ([EPMDEDP-17091](https://jiraeu.epam.com/browse/EPMDEDP-17091), [#327](https://github.com/KubeRocketCI/krci-portal/pull/327))
* Fixed stale environment labels not being removed from CodebaseImageStream when an application is removed from a CD pipeline. ([EPMDEDP-17108](https://jiraeu.epam.com/browse/EPMDEDP-17108), [#202](https://github.com/epam/edp-cd-pipeline-operator/pull/202))
* Replaced the portal chart `tlsSecret` value with a structured `tlsCertificateRef`. ([EPMDEDP-17133](https://jiraeu.epam.com/browse/EPMDEDP-17133), [#326](https://github.com/KubeRocketCI/krci-portal/pull/326))
* Remediated dependency vulnerabilities in the portal and removed insecure TLS verification skip in GitFusion. ([EPMDEDP-17090](https://jiraeu.epam.com/browse/EPMDEDP-17090), [#281](https://github.com/KubeRocketCI/krci-portal/pull/281)) ([EPMDEDP-17112](https://jiraeu.epam.com/browse/EPMDEDP-17112), [#302](https://github.com/KubeRocketCI/krci-portal/pull/302)) ([EPMDEDP-17134](https://jiraeu.epam.com/browse/EPMDEDP-17134), [#70](https://github.com/KubeRocketCI/gitfusion/pull/70))

### Documentation

* The [landing page](https://kuberocketci.io/) has been updated. ([#376](https://github.com/KubeRocketCI/docs/pull/376))

The [Getting Started](https://docs.kuberocketci.io/docs/about-platform) section is updated with the following:

* The [Install KubeRocketCI](https://docs.kuberocketci.io/docs/quick-start/platform-installation) page has been updated. ([#392](https://github.com/KubeRocketCI/docs/pull/392))
* The [Supported Versions and Compatibility](https://docs.kuberocketci.io/docs/supported-versions) page has been updated for the 3.14 release. ([#392](https://github.com/KubeRocketCI/docs/pull/392))

The [Operator Guide](https://docs.kuberocketci.io/docs/operator-guide) section is updated with the following:

* The [Kubernetes Audit Trails Setup](https://docs.kuberocketci.io/docs/operator-guide/monitoring-and-observability/audit-trails-setup) page has been added. ([#387](https://github.com/KubeRocketCI/docs/pull/387))
* The [KubeRocketCI CLI Keycloak Client](https://docs.kuberocketci.io/docs/operator-guide/auth/krci-cli-client-for-keycloak) page has been updated. ([#385](https://github.com/KubeRocketCI/docs/pull/385))
* The [EKS OIDC With Keycloak](https://docs.kuberocketci.io/docs/operator-guide/auth/configure-keycloak-oidc-eks) page has been updated. ([#386](https://github.com/KubeRocketCI/docs/pull/386))
* The [How to Install KubeRocketCI: Advanced Setup Guide](https://docs.kuberocketci.io/docs/operator-guide/install-kuberocketci) page has been updated. ([#392](https://github.com/KubeRocketCI/docs/pull/392))
* The [Enable Git Resource Discovery](https://docs.kuberocketci.io/docs/operator-guide/extensions/git-discovery) page has been updated. ([#381](https://github.com/KubeRocketCI/docs/pull/381))
* The [Atlantis: Enterprise-Grade Terraform Automation for Kubernetes](https://docs.kuberocketci.io/docs/operator-guide/infrastructure-providers/atlantis-installation) page has been updated. ([#381](https://github.com/KubeRocketCI/docs/pull/381))
* The KrakenD documentation page has been removed from versions 3.13 and higher. ([#371](https://github.com/KubeRocketCI/docs/pull/371))

The [User Guide](https://docs.kuberocketci.io/docs/user-guide) section is updated with the following:

* The [Add Git Server](https://docs.kuberocketci.io/docs/user-guide/add-git-server) page has been updated. ([#382](https://github.com/KubeRocketCI/docs/pull/382)) ([#384](https://github.com/KubeRocketCI/docs/pull/384))
* The [Pipelines Overview](https://docs.kuberocketci.io/docs/user-guide/pipelines) page has been updated. ([#387](https://github.com/KubeRocketCI/docs/pull/387))
* The [KubeRocketCI: Tekton Overview](https://docs.kuberocketci.io/docs/user-guide/tekton-pipelines) page has been updated. ([#387](https://github.com/KubeRocketCI/docs/pull/387))

The [FAQ](https://docs.kuberocketci.io/faq/general-questions) section is updated with the following:

* The [How to Troubleshoot Git Server Connection?](https://docs.kuberocketci.io/faq/how-to/devops/troubleshoot-git-server-connection) page has been updated. ([#382](https://github.com/KubeRocketCI/docs/pull/382))

The [Use Cases](https://docs.kuberocketci.io/docs/use-cases) section is updated with the following:

* The [Deploy Application From a Feature Branch](https://docs.kuberocketci.io/docs/use-cases/deploy-application-from-feature-branch) page has been updated. ([#379](https://github.com/KubeRocketCI/docs/pull/379))
* The [Test Environment Using Environment Variables](https://docs.kuberocketci.io/docs/use-cases/cd-autotests-run-with-env-variables) page has been updated. ([#373](https://github.com/KubeRocketCI/docs/pull/373))
* The [Application With Custom Build Tool/Framework](https://docs.kuberocketci.io/docs/use-cases/tekton-custom-pipelines) page has been updated. ([#372](https://github.com/KubeRocketCI/docs/pull/372))
* The [Create and Use Custom Tekton Pipelines](https://docs.kuberocketci.io/docs/use-cases/custom-pipelines-flow) page has been updated. ([#370](https://github.com/KubeRocketCI/docs/pull/370))

## Version 3.13.5 <a name="3.13.5"></a> (May 22, 2026)

## Upgrades

Tekton cache is updated to the [0.4.4](https://artifacthub.io/packages/helm/epmdedp/tekton-cache/0.4.4) version.

## Version 3.13.4 <a name="3.13.4"></a> (May 21, 2026)

### What's New

KubeRocketCI 3.13.4 expands the KubeRocketCI Portal with a Kubernetes mode, webhook trigger management, richer PipelineRun operations, and more detailed Stage Monitoring. Users can now inspect platform resources from the portal, trigger PipelineRuns through the new endpoint with CLI parameters, and analyze stage health with per-pod historical metrics, network and storage metrics, and native deployment metrics.

Security and quality visibility were also improved. The portal now provides SCA findings APIs backed by Dependency-Track, server-side severity filtering with auto-paging and cancellation, SonarQube branch scope support, and SonarQube pull request proxy support.

The [KubeRocketCI Command Line Interface](https://github.com/KubeRocketCI/cli) is introduced as a new way to monitor and manage platform resources without opening the KubeRocketCI Portal. It helps users perform common operational tasks directly from the terminal.

### New Functionality

* Restored Kubernetes mode in the portal with a resources explorer and create resource action.
* Added REST and OpenAPI support used by the KubeRocketCI CLI, including accurate generated error response schemas for CLI and SDK consumers.
* Extended Stage Monitoring with per-pod historical data, network and storage metrics, and native deployment metrics.
* Added SCA REST endpoints with Dependency-Track integration and server-side severity filtering.

### Enhancements

* Replaced self-signed certificate generation with cert-manager.
* Improved PipelineRun list querying and filtering across platform-registered projects, including payload-aware codebase detection.
* Preserved pod templates and task scheduling configuration when rerunning PipelineRuns.
* Aligned the portal Helm chart fullname override with the `krci-portal` component name.
* Updated codebase-operator Kubernetes dependencies and bumped cd-pipeline-operator Argo CD dependencies.

### Fixed Issues

* Fixed Tekton cache failures caused by oversized `APPLICATIONS_PAYLOAD` results and conflicting files in cache archives.
* Fixed Kubernetes watch reconnect storms caused by stale `resourceVersion` values.
* Fixed branch deletion validation so branches used by deployment flows cannot be deleted.
* Fixed Tekton Results schema handling for `protojson` null values and Kubernetes metadata fields.
* Fixed broken portal links when configuration is not loaded and corrected PipelineRun visibility in stage details.
* Fixed repository URL validation so it runs only when the codebase creation strategy is **Clone**.
* Added a **Stop** action for running PipelineRuns with permission checks; the action is available in the list view and hidden in the PipelineRun details menu.

## Version 3.13.3 <a name="3.13.3"></a> (April 13, 2026)

### New Functionality

* Historical PipelineRuns can now be rerun from the portal. The portal resolves full PipelineRun data for historical records before starting the rerun action.
* The PipelineRun table now includes a sortable **Started at** column and a PipelineRun name search filter.
* Step logs now include copy and download actions, making troubleshooting and sharing logs easier.

### Fixed Issues

* Fixed incorrect change indicators in the CDPipeline resource edit form when application branch values were unchanged.
* Fixed branch diff rendering in the CDPipeline edit flow.
* Fixed the Project details page tour and Pipeline page crashes caused by undefined TriggerTemplate parameters.

## Version 3.13.2 <a name="3.13.2"></a> (April 8, 2026)

### New Functionality

* Added REST API endpoints to the portal and introduced OpenAPI specification generation.

### Enhancements

* Protected the portal `config.get` endpoint and moved cluster configuration under the authenticated application tree.
* Updated the changelog and commit validation workflow to support Jira-prefixed changelog entries and remove the previous pull request title length requirement. (needs careful review)
* Removed the legacy `krci-ai` framework from the portal.

### Fixed Issues

* Fixed Tekton trigger interceptor references by explicitly setting `kind: ClusterInterceptor`.
* Improved responsiveness of generic portal components and pages.
* Made `apiVersion` and `kind` optional for Kubernetes list items to improve compatibility with API responses.
* Fixed stage breadcrumbs and deployment create button permissions. (needs careful review)

## Version 3.13.1 <a name="3.13.1"></a> (April 4, 2026)

### Fixed Issues

* Fixed pagination failure in Tekton Results PipelineRun query and performance bottleneck caused by sequential summary lookups. Added promise coalescing to prevent thundering herd on cache miss. ([EPMDEDP-16623](https://jiraeu.epam.com/browse/EPMDEDP-16623), [#202](https://github.com/KubeRocketCI/krci-portal/pull/202), [#194](https://github.com/KubeRocketCI/krci-portal/pull/194))
* Fixed live log subscription causing page freezing by adding throttling to subscription updates. ([EPMDEDP-16617](https://jiraeu.epam.com/browse/EPMDEDP-16617), [#191](https://github.com/KubeRocketCI/krci-portal/pull/191))
* Fixed misaligned `inputDockerStreams` in CDPipeline edit form. ([EPMDEDP-16633](https://jiraeu.epam.com/browse/EPMDEDP-16633), [#197](https://github.com/KubeRocketCI/krci-portal/pull/197))
* Fixed GitFusion HTTP status codes not being mapped to tRPC error codes; 404 and 401 errors now surface correctly in the portal. ([EPMDEDP-16620](https://jiraeu.epam.com/browse/EPMDEDP-16620), [#193](https://github.com/KubeRocketCI/krci-portal/pull/193))
* Fixed security vulnerability in `go-git` library (5.16.5→5.17.1) in codebase-operator and cd-pipeline-operator. ([EPMDEDP-16599](https://jiraeu.epam.com/browse/EPMDEDP-16599), [#188](https://github.com/epam/edp-cd-pipeline-operator/pull/188))

### Enhancements

* OIDC issuer URL is now exposed in the `config.get` API response, enabling clients to discover the issuer without additional configuration. ([EPMDEDP-16577](https://jiraeu.epam.com/browse/EPMDEDP-16577), [#203](https://github.com/KubeRocketCI/krci-portal/pull/203))
* Aligned security pages layouts across Trivy, SonarQube, and Dependency Track sections. ([EPMDEDP-16616](https://jiraeu.epam.com/browse/EPMDEDP-16616), [#192](https://github.com/KubeRocketCI/krci-portal/pull/192))
* PipelineRun list migrated from records table to Tekton Results table for improved performance and reliability. ([EPMDEDP-16623](https://jiraeu.epam.com/browse/EPMDEDP-16623), [#196](https://github.com/KubeRocketCI/krci-portal/pull/196))
* CDPipeline form handling refactored for improved reliability and state management. ([EPMDEDP-16628](https://jiraeu.epam.com/browse/EPMDEDP-16628), [#200](https://github.com/KubeRocketCI/krci-portal/pull/200))
* GitFusion now disables `regcred` image pull secret usage by default, simplifying deployment in environments without private registries. ([EPMDEDP-16599](https://jiraeu.epam.com/browse/EPMDEDP-16599), [#58](https://github.com/KubeRocketCI/gitfusion/pull/58))

## Version 3.13.0 <a name="3.13.0"></a> (March 28, 2026)

### What's new

KubeRocketCI 3.13.0 introduces the new **KubeRocketCI Portal** — a completely new platform UI built from the ground up with React 19, tRPC, and Radix UI. The new portal replaces the previous edp-headlamp component and brings a modern, full-stack architecture with significantly improved user experience and performance.

The portal ships with a **Platform Overview Dashboard** featuring DORA metrics, resource health indicators, and pipeline activity trends. A new **Trivy Security suite** provides vulnerability scanning, configuration audit reports, cluster compliance reports, RBAC assessments, and exposed secrets detection. **SonarQube SAST integration** displays project quality gates, bugs, vulnerabilities, and code coverage directly in the portal. **Dependency Track SCA integration** enables software composition analysis visibility.

The platform now supports **multi-CI environments** with the ability to run both Tekton and GitLab CI pipelines side by side. A new `tektonDisabled` field on GitServer resources allows disabling Tekton Stack for servers that use GitLab CI exclusively.

**GitFusion** is now a core platform dependency (`enabled: true` by default), providing unified Git operations across GitHub, GitLab, and Bitbucket. A new pipeline listing API enables browsing CI/CD pipeline status directly from the portal. Now it also allows for Pull Request and Merge Request browsing.

Container image scanning with **Trivy and Grype** has been added to the CI pipelines, with per-image DefectDojo engagements and per-branch scan isolation for improved security traceability.

We continue to publish helpful video content on our [YouTube channel](https://www.youtube.com/@theplatformteam). Here's the latest content:

* [KubeRocketCI Portal Overview: Getting Started and Navigating the Platform](https://www.youtube.com/watch?v=bgfSDTQSopY)
* [Pipeline Tuning in KubeRocketCI](https://www.youtube.com/watch?v=f4LpMICI5OE)
* [Sensitive Data Management in KubeRocketCI](https://www.youtube.com/watch?v=J7jY7h_33Y4)
* [Quick Links in KubeRocketCI: How to Add and Customize Platform Navigation](https://www.youtube.com/watch?v=oXizHW3XlMw)
* [KubeRocketAI: AI Agents for IDEs](https://www.youtube.com/watch?v=so9E0xjEzp8)
* [Deploying Applications to Remote Kubernetes Clusters with KubeRocketCI and ArgoCD](https://www.youtube.com/watch?v=3Gm8YLj-0x4)

### Breaking Changes

* **Tekton v1beta1 → v1 API migration** — requires Tekton Pipelines >= v0.44. ([#573](https://github.com/epam/edp-tekton/issues/573))
* **External Secrets resources v1beta1 → v1 API** - with automatic fallback for older clusters. ([#486](https://github.com/epam/edp-install/issues/486))
* **GitFusion now enabled by default** — set `gitfusion.enabled: false` to opt out. ([#539](https://github.com/epam/edp-install/issues/539))
* **CodeMie integration** - removed from the platform chart and codebase-operator. ([#535](https://github.com/epam/edp-install/issues/535))
* **Parameter renames in Tekton tasks**: `COMPONENT_NAME` → `CODEBASE_NAME`, `PROJECT_BRANCH` → `CODEBASE_BRANCH`. Custom TriggerTemplates and pipelines referencing old parameter names must be updated. ([#612](https://github.com/epam/edp-tekton/pull/612)) ([#606](https://github.com/epam/edp-tekton/pull/606))
* **DefectDojo engagement naming** - changed to per-branch format. Historical findings will be orphaned under old engagement names. The hardcoded `product_type_name=Tenant` has been removed; use `DD_PRODUCT_TYPE_NAME` parameter. ([#606](https://github.com/epam/edp-tekton/pull/606))
* **`ciTool` enum validation** - added to Codebase CRD. Only `tekton` and `gitlab` values are accepted. Existing CRs with non-standard values will fail validation on next update. ([#260](https://github.com/epam/edp-codebase-operator/pull/260))
* **edp-headlamp deprecated** — migrated configuration values should be moved to the `krci-portal` section. `edp-headlamp.enabled: false` is set by default, replaced by `krci-portal`.
* **Java 8 and Java 11 Tekton pipelines** - marked as deprecated for all codebase types. ([#536](https://github.com/epam/edp-tekton/issues/536))

### Upgrades

* The chart-testing tool has been updated to the [v3.14.0](https://github.com/helm/chart-testing/releases) version. ([#588](https://github.com/epam/edp-tekton/issues/588))
* The golangci-lint component has been updated to the [v2.8.0](https://golangci-lint.run/docs/product/changelog/#v280) version. ([#257](https://github.com/epam/edp-codebase-operator/issues/257))
* Updated Gradle build tool to [7.6.5](https://docs.gradle.org/7.6.5/release-notes.html). ([#549](https://github.com/epam/edp-tekton/issues/549))
* Updated Operator SDK from v1.39.2 to [v1.42.0](https://github.com/operator-framework/operator-sdk/releases/tag/v1.42.0) across all operators. ([#252](https://github.com/epam/edp-codebase-operator/issues/252)) ([#180](https://github.com/epam/edp-cd-pipeline-operator/issues/180))
* Updated Go dependencies for Kubernetes [1.34](https://kubernetes.io/blog/2025/08/27/kubernetes-v1-34-release/) compatibility. ([#580](https://github.com/epam/edp-tekton/issues/580))
* Updated kubectl image from deprecated `bitnamilegacy/kubectl:1.25` to `alpine/kubectl:1.34.2` and migrated all task scripts from bash to POSIX sh for Alpine compatibility. ([#586](https://github.com/epam/edp-tekton/issues/586))

### New Functionality

* Introduced KubeRocketCI Portal ([krci-portal](https://github.com/KubeRocketCI/krci-portal) component) as a new platform UI component, replacing [edp-headlamp](https://github.com/epam/edp-headlamp). The portal is built with React 19, tRPC, and Radix UI and includes a Platform Overview Dashboard, Trivy Security suite, SonarQube SAST integration, and Dependency Track SCA integration. ([#537](https://github.com/epam/edp-install/issues/537))
* Added image digest propagation across the platform. Container image SHA256 digests are now stored in CodebaseImageStream CRD tags and propagated through ArgoCD ApplicationSets for immutable image references. ([#246](https://github.com/epam/edp-codebase-operator/issues/246))
* Added container image scanning with Trivy and Grype to CI pipelines with per-image DefectDojo engagements. ([#608](https://github.com/epam/edp-tekton/pull/608))
* Implemented CIS-based image discovery in image-scan-chart task for automated security scanning of Helm chart images. ([#610](https://github.com/epam/edp-tekton/pull/610))
* Added multi-CI support with `tektonDisabled` field on GitServer CRD and `ciTool` enum validation (`tekton`, `gitlab`) on Codebase CRD. ([#260](https://github.com/epam/edp-codebase-operator/pull/260))
* Added annotation-based GitLab CI template selection via ConfigMap lookup (replaces fragile auto-discovery). ([#261](https://github.com/epam/edp-codebase-operator/pull/261))
* Added pipeline listing API (`GET /api/v1/pipelines`) to GitFusion across GitHub, GitLab, and Bitbucket with filtering, pagination, and caching. ([#54](https://github.com/KubeRocketCI/gitfusion/issues/54))
* Added interactive Portal Tours for guided onboarding of the Projects and Deployments modules. ([#146](https://github.com/KubeRocketCI/krci-portal/pull/146))
* Added `security` pipeline field to CodebaseBranch CRD. ([#254](https://github.com/epam/edp-codebase-operator/issues/254))
* Added support for Python 3.13.11 in Tekton pipelines. ([#597](https://github.com/epam/edp-tekton/issues/597))
* Added support for Java 25 in Tekton build and autotest pipelines. ([#572](https://github.com/epam/edp-tekton/issues/572))
* Added PNPM as a build tool option for JavaScript/TypeScript projects in the portal. ([#801](https://github.com/epam/edp-headlamp/issues/801))
* Added step name parameter support for autotest execution in deploy pipelines, enabling custom naming of test execution steps. ([#590](https://github.com/epam/edp-tekton/pull/590))
* Added deployment submit review step to the portal deployment workflow. ([#184](https://github.com/KubeRocketCI/krci-portal/pull/184))

### Enhancements

* GitFusion is now included in the platform Helm chart and enabled by default. Added Pull Request and Merge Request browsing in the KubeRocketCI portal via GitFusion integration. ([#539](https://github.com/epam/edp-install/issues/539))
* Added KubeRocketAI agents to multiple KubeRocketCI repositories. ([#491](https://github.com/epam/edp-install/issues/491)) ([#535](https://github.com/epam/edp-tekton/issues/535)) ([#220](https://github.com/epam/edp-codebase-operator/issues/220))
* Migrated all Tekton resources from `v1beta1` to `v1` (GA) API. ([#573](https://github.com/epam/edp-tekton/issues/573))
* Migrated External Secrets resources from `v1beta1` to `v1` API version with automatic fallback for older clusters. ([#486](https://github.com/epam/edp-install/issues/486))
* Improved Git resource status updates performance (about 60% faster). ([#227](https://github.com/epam/edp-codebase-operator/issues/227))
* Extended PipelineRun metadata with full commit SHA, branch name, PR/MR number, full repository path, and target branch for review pipelines. ([#560](https://github.com/epam/edp-tekton/issues/560))
* Updated out-of-the-box autotest pipelines. ([#521](https://github.com/epam/edp-tekton/issues/521))
* Added support for scanning multiple Docker images in the `image-scan-remote` pipeline per execution. ([#531](https://github.com/epam/edp-tekton/issues/531))
* Added `CloneRepositoryCredentials` field to Codebase CR specification for clone strategy with private repositories. ([#234](https://github.com/epam/edp-codebase-operator/issues/234))
* Removed Maven test ignore flag for proper test execution. ([#601](https://github.com/epam/edp-tekton/issues/601))
* Added `securityContext` with `runAsUser: 0` to sonar-scanner step for proper permissions. ([#577](https://github.com/epam/edp-tekton/issues/577))
* Updated Git URL path validation in codebase creation (disallow trailing spaces). ([#236](https://github.com/epam/edp-codebase-operator/issues/236))
* Parameterized DefectDojo integration with per-branch scan isolation. Each git branch now gets its own engagement (e.g., `code-security-main`), preventing cross-branch finding contamination. ([#606](https://github.com/epam/edp-tekton/pull/606))
* Parameterized container images in security tasks with `BASE_IMAGE` parameters for centralized registry configuration. ([#594](https://github.com/epam/edp-tekton/pull/594))
* Replaced deprecated `sonar.login` SonarQube parameter with current supported alternative. ([#576](https://github.com/epam/edp-tekton/pull/576))
* Consolidated Bitbucket event processing to eliminate code duplication. ([#591](https://github.com/epam/edp-tekton/pull/591))

### Fixed Issues

* Fixed helm-lint and SonarQube configuration compatibility issues. ([#604](https://github.com/epam/edp-tekton/issues/604))
* Fixed image tagging to use branch name instead of SHA. ([#596](https://github.com/epam/edp-tekton/issues/596))
* Fixed git-sha value for GitLab when merge strategy doesn't create merge commit. ([#569](https://github.com/epam/edp-tekton/issues/569))
* Fixed GitLab interceptor to use `merge_commit_sha` with fallback to `last_commit.id` for fast-forward merges. ([#569](https://github.com/epam/edp-tekton/issues/569))
* Added `NEXUS_HOST_URL` variable to autotests task. ([#613](https://github.com/epam/edp-tekton/issues/613))
* Added support for onboarding Git projects using access token instead of SSH keys. ([#231](https://github.com/epam/edp-codebase-operator/issues/231))
* Fixed image-scan-remote to align with image-scan-chart approach, eliminating cross-contamination bug where shared engagements incorrectly closed findings from other images. ([#612](https://github.com/epam/edp-tekton/pull/612))
* Fixed auto-restart of K8s watch on API server timeout with improved stale data recovery in the portal. ([#182](https://github.com/KubeRocketCI/krci-portal/pull/182))
* (edp-headlamp) Fixed Base64 vulnerability connected with Quick Links in the portal. ([#856](https://github.com/epam/edp-headlamp/issues/856))
* (edp-headlamp) Fixed multiple autotests selection in quality gate configuration. ([#847](https://github.com/epam/edp-headlamp/issues/847))
* (edp-headlamp) Fixed release branch options display in portal. ([#830](https://github.com/epam/edp-headlamp/issues/830))

### Documentation

* Added platform [landing page](https://kuberocketci.io/). ([#313](https://github.com/KubeRocketCI/docs/pull/313))

The [Getting Started](https://docs.kuberocketci.io/docs/about-platform) section is updated with the following:

* The entire section has been updated to reflect UI changes and terminology. ([#335](https://github.com/KubeRocketCI/docs/pull/338)) ([#335](https://github.com/KubeRocketCI/docs/pull/336))

The [Operator Guide](https://docs.kuberocketci.io/docs/operator-guide) section is updated with the following:

* The [Automated Kubernetes Backup and Restore Workflows With Velero](https://docs.kuberocketci.io/docs/next/operator-guide/disaster-recovery/install-velero-add-ons#install-velero) page has been updated. ([#318](https://github.com/KubeRocketCI/docs/pull/318))
* The [Enable Git Resource Discovery](https://docs.kuberocketci.io/docs/next/operator-guide/extensions/git-discovery) page has been updated. ([#295](https://github.com/KubeRocketCI/docs/pull/295))
* The [Efficient Kubernetes Autoscaling With Karpenter and KEDA: A Comprehensive Guide](https://docs.kuberocketci.io/docs/next/operator-guide/kubernetes-cluster-scaling/namespace-and-cluster-autoscaling) page has been updated. ([#302](https://github.com/KubeRocketCI/docs/pull/302))
* The [Atlantis: Enterprise-Grade Terraform Automation for Kubernetes](https://docs.kuberocketci.io/docs/next/operator-guide/infrastructure-providers/atlantis-installation) page has been updated. ([#293](https://github.com/KubeRocketCI/docs/pull/293))

The [User Guide](https://docs.kuberocketci.io/docs/user-guide) section is updated with the following:

* The entire section has been updated to reflect UI changes and terminology. ([#333](https://github.com/KubeRocketCI/docs/pull/333)) ([#336](https://github.com/KubeRocketCI/docs/pull/336))

The [Developer Guide](https://docs.kuberocketci.io/docs/developer-guide) section is updated with the following:

* Update Autotest coverage scheme. ([#317](https://github.com/KubeRocketCI/docs/pull/317))
