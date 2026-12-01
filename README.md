# Consolidated RHACS Compliance Reporting

## Table of contents

1. [Objective and scope](#1-objective-and-scope)
2. [What the demos validated](#2-what-the-demos-validated)
3. [High-level architecture](#3-high-level-architecture)
4. [Authentication options](#4-authentication-options)
5. [Demo 1: GitHub Actions OIDC](#5-demo-1-github-actions-oidc)
6. [Demo 2: Microsoft Entra ID](#6-demo-2-microsoft-entra-id)
7. [Report output and publishing](#7-report-output-and-publishing)
8. [Pilot acceptance and ownership](#8-pilot-acceptance-and-ownership)
9. [References](#9-references)

## 1. Objective and scope

Ally wants one place to retrieve OpenShift configuration compliance
results for all 12 clusters managed by three independent Red Hat
Advanced Cluster Security for Kubernetes (RHACS) Centrals. Today, the
compliance team accesses each Central separately to retrieve results.

The proof of concept tested two ways for a reporting collector to obtain
short-lived RHACS credentials and read completed compliance scan results
from two independent Centrals in a temporary lab. Both approaches used
[RHACS 4.11 short-lived machine access](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-user-access#configure-short-lived-access).

- **GitHub Actions OIDC.** The reporting workflow exchanged a GitHub-issued
  identity token for short-lived RHACS credentials on each Central.
  [StackRox Central Login action](https://github.com/stackrox/central-login)
- **Microsoft Entra ID.** The reporting script exchanged an Entra
  service-principal token for short-lived RHACS credentials on each
  Central. The lab used a client secret for Entra sign-in.
  [StackRox Entra service-principal guide](https://github.com/stackrox/contributions/blob/main/guides/cloud-provider-integrations/azure-service-principal-m2m-auth.md) ·
  [Microsoft Entra application and service-principal setup](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal)

The proposed Ally pilot would extend collection to all three Centrals
and publish the latest consolidated results at one authenticated
dashboard URL. The compliance team would use the same URL to review
results and download a consolidated CSV. Scheduled collection would
refresh the report in the background, so viewers would not need to
trigger a workflow or run a script.

## 2. What the demos validated

Both demos used two independent RHACS Centrals in a temporary lab.
Each demo obtained a short-lived token from each Central and used it
to retrieve completed OpenShift compliance scan results with read-only
access.

| Demo | What was validated | Report output |
|---|---|---|
| **GitHub Actions OIDC** | A manually triggered workflow authenticated to both Centrals. Each Central matched the GitHub token's `sub` claim to the rule for the `ComplianceReporter` role and issued its own short-lived RHACS token. The workflow collected and merged the results. | The workflow produced a downloadable artifact containing a consolidated summary CSV and a detailed checks CSV. |
| **Microsoft Entra ID** | A shell script used one Entra service principal to access both Centrals. Each Central matched the Entra token's `appid` claim to the rule for the `ComplianceReporter` role and issued its own short-lived RHACS token. | The script includes a local export for the consolidated summary and detailed checks CSVs. |

The Entra demo used a client secret. The Entra application owner manages
secret rotation, and the collector owner updates the credential used by
the script. Rotating the secret for the same application preserves the
issuer and `appid` configured on each Central.

### Proposed Ally pilot

Extend collection to all 12 clusters across three Centrals, schedule
automatic refreshes, and publish the latest complete results at one
authenticated dashboard URL. The compliance team would open that URL to
review results and download a CSV. The collector would run in the background.

RHACS provides the short-lived machine access used in both demos. The
workflow and shell script handle cross-Central collection and aggregation.
The dashboard and automated publishing are part of the proposed pilot.

### Documentation

- [Red Hat RHACS 4.11 short-lived machine access](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-user-access#configure-short-lived-access)
- [StackRox Central Login GitHub Action](https://github.com/stackrox/central-login)
- [GitHub Actions workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts)
- [StackRox Entra service-principal walkthrough](https://github.com/stackrox/contributions/blob/main/guides/cloud-provider-integrations/azure-service-principal-m2m-auth.md)

## 3. High-level architecture

### Native RHACS compliance view

In RHACS 4.11, **Compliance → OpenShift Coverage** displays compliance
results for the clusters managed by the Central you are signed into.
The RHACS 4.11 documentation does not describe a native option to launch
or display a consolidated report across independent Centrals from that
view. The proposed pilot uses a separate authenticated dashboard to
show results from all three Centrals.

[Red Hat RHACS 4.11 compliance documentation](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-compliance)

### Proposed cross-Central reporting architecture

![Proposed Ally pilot showing three RHACS Centrals feeding one authenticated compliance dashboard](docs/images/rhacs-compliance-architecture.png)

1. **Collect.** The collector authenticates separately to each Central
   and reads the latest completed OpenShift compliance scan results.
   The two tested approaches were GitHub Actions OIDC and a shell
   script authenticated through Microsoft Entra ID.
2. **Consolidate.** The reporting automation combines the results and
   verifies that all 12 expected clusters are represented. The report
   includes the source Central, cluster, compliance profile, and scan
   timestamp so viewers can see where and when each result was produced.
3. **Publish.** The reporting automation publishes the latest complete
   snapshot to one authenticated dashboard URL. The compliance team can
   review results and download a consolidated CSV from the same page.
   Opening the dashboard displays the published snapshot without
   triggering collection or starting a new scan.

The temporary two-Central lab validated authentication and compliance
data collection. Scheduled collection across all three Centrals,
automated publishing, and viewer access through the shared URL are
proposed pilot steps.

[Red Hat RHACS 4.11 short-lived machine access](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-user-access#configure-short-lived-access)

## 4. Authentication options

The reporting collector uses read-only access to retrieve cluster inventory
and completed OpenShift compliance scan results. Each RHACS Central
configures its own machine-access rule and issues a short-lived RHACS
token for requests to its API.

| Setting | GitHub Actions OIDC | Microsoft Entra ID |
|---|---|---|
| Collector | GitHub Actions workflow | Shell script |
| RHACS machine-access configuration | **GitHub Actions** | **Generic** |
| Issuer | `https://token.actions.githubusercontent.com` | `https://sts.windows.net/<tenant-id>/` for the Entra v1 token used in the demo |
| Claim key | `sub` | `appid` |
| Expected claim value | Exact subject emitted by the approved reporting workflow | Application (client) ID of the approved Entra service principal |
| RHACS role | `ComplianceReporter` with read access to cluster and compliance data | `ComplianceReporter` with read access to cluster and compliance data |
| Credential lifecycle | GitHub Actions obtains an OIDC token during each workflow run and exchanges it for a short-lived RHACS token on each Central. | The script uses the Entra client secret to obtain an Entra token and exchanges it for a short-lived RHACS token on each Central. The client secret requires rotation. |

### Credential ownership

The RHACS platform team maintains the machine-access rule and read-only
role on each Central. For the Entra approach tested in the lab, the Entra
application owner manages client-secret rotation, and the collector owner
updates the credential used by the script and verifies the next run.
Rotating the secret for the same app registration preserves the issuer
and `appid` values configured in RHACS.

### Choosing an approach

Use **GitHub Actions OIDC** if the reporting collector will run in GitHub
Actions. Use **Microsoft Entra ID** if the collector will run as a shell
script and the platform team can support the Entra application and its
credential lifecycle. Both approaches feed the same consolidated report.
Viewer authentication for the proposed dashboard is handled by the report
site.

### Documentation

- [Red Hat RHACS 4.11 short-lived machine access](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-user-access#configure-short-lived-access)
- [StackRox Central Login GitHub Action](https://github.com/stackrox/central-login)
- [StackRox Entra service-principal walkthrough](https://github.com/stackrox/contributions/blob/main/guides/cloud-provider-integrations/azure-service-principal-m2m-auth.md)
- [Microsoft Entra application and service-principal setup](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal)

## 5. Demo 1: GitHub Actions OIDC

This demo uses one manually triggered GitHub Actions workflow to retrieve
completed OpenShift compliance scan results from two independent RHACS
Centrals. Each Central exchanges the workflow's GitHub OIDC token for a
short-lived RHACS token with read-only access. A final job merges the
results and uploads the consolidated CSVs as a workflow artifact.

### Prerequisites

- A GitHub repository with Actions enabled and permission to add and run
  the reporting workflow.
- Two RHACS 4.11 Centrals reachable from the GitHub Actions runner over
  HTTPS. Verify that the runner trusts each Central's certificate and
  that the certificate matches the endpoint hostname.
- Administrative access to configure machine access and a read-only
  reporting role on each Central.
- A completed OpenShift compliance scan for the selected cluster and
  profile on each Central.

### Configure machine access on each Central

In each RHACS Central, open **Platform Configuration → Integrations →
Authentication Tokens → Machine access configuration** and create a
configuration with the following settings.

| Setting | Value |
|---|---|
| Configuration type | **GitHub Actions** |
| OIDC issuer | `https://token.actions.githubusercontent.com` |
| Rule key | `sub` |
| Rule value | Exact subject emitted by the reporting workflow when it runs in the intended repository and branch or environment |
| Role | `ComplianceReporter`, with read access to cluster inventory and compliance data |
| RHACS token lifetime | `15m` was used in the lab |
| Audience requested by the workflow | `central.stackrox.io` was used in the lab |

Use the `sub` value from the workflow's actual OIDC token. If you add a
diagnostic step, print only the selected claims and keep the token out
of the logs. A repository-and-branch subject can apply to other workflows
with the same subject, so protect the branch and review changes to
workflow files. Configure the rule separately on each Central.

[Red Hat RHACS 4.11 short-lived machine access](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-user-access#configure-short-lived-access)

### Configure the workflow

Use [the consolidated compliance workflow](.github/workflows/rhacs-compliance-consolidated.yml).
Set each matrix entry to the Central base URL and the cluster name as it
appears in that Central. Set the compliance profile to the identifier
used by the completed scan, such as `rhcos4-moderate`.

1. Grant `id-token: write` to the collection job so it can request a
   GitHub OIDC token.
2. Run one collection job per Central. Each job uses
   `stackrox/central-login` to exchange its GitHub OIDC token with its
   assigned Central.
3. Use the resulting RHACS token to look up the cluster ID and retrieve
   the completed compliance results. Upload the results as an
   intermediate artifact for the merge job.
4. Merge the results from both Centrals, write the workflow summary,
   and upload the consolidated CSVs. Keep the scan timestamps and check
   counts visible so the operator can verify what was collected.

[StackRox Central Login action](https://github.com/stackrox/central-login) ·
[GitHub Actions workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts)

### Run the demo and download the report

1. In the repository, open **Actions** and select the consolidated
   compliance workflow.
2. Select **Run workflow** and use the branch configured in the RHACS
   `sub` rule.
3. Confirm that both collection jobs and the merge job succeed. In the
   run summary, verify that both expected clusters appear with their
   compliance profile, latest scan time, and check counts.
4. Under **Artifacts**, download `consolidated-rhacs-compliance` and
   verify that it contains both files:

   | File | Contents |
   |---|---|
   | `consolidated-summary.csv` | Compliance summary for each cluster |
   | `consolidated-checks.csv` | Detailed compliance check results from both Centrals |

[GitHub documentation for manually running a workflow](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

### Pilot extension

The demo validates GitHub OIDC authentication, two-Central collection,
and consolidated CSV export. For the Ally pilot, extend the workflow
to all three Centrals and verify coverage of all 12 clusters before
publishing. Scheduled collection and publishing to a single authenticated
dashboard URL are proposed pilot steps.


## 6. Demo 2: Microsoft Entra ID

This demo uses a Microsoft Entra service principal and a shell script
to retrieve completed OpenShift compliance scan results from two
independent RHACS Centrals. The script exchanges an Entra access token
for a separate short-lived RHACS token on each Central and combines the
results for reporting.

### Prerequisites

- A Microsoft Entra tenant where you can register an application and
  create a client secret.
- Administrative access to configure machine access on each RHACS
  4.11 Central.
- Bash, Azure CLI, `curl`, and `jq` on the machine running the collector.
- A reachable HTTPS endpoint with a trusted certificate for each Central.
- A completed OpenShift compliance scan for the target cluster and
  profile on each Central.

### Create the Entra application

1. In the Microsoft Entra admin center, go to **App registrations →
   New registration**. Create a single-tenant application for the
   reporting collector.
2. Record the **Application (client) ID** and **Directory (tenant) ID**
   from the application overview.
3. Under **Certificates & secrets**, create a short-lived client secret
   for the demo. Copy the secret **Value** when it is displayed and
   store it securely. Supply it to the collector at runtime.

The service principal in this demo uses `az login --service-principal`
with `--allow-no-subscriptions`. It requires no Azure subscription role
for the sign-in flow demonstrated here.

[Microsoft Entra application and service-principal setup](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal)

### Configure machine access on each Central

In each RHACS Central, open **Platform Configuration → Integrations →
Authentication Tokens → Machine access configuration** and configure
the following settings.

| Setting | Value |
|---|---|
| Configuration type | **Generic** |
| Issuer | `https://sts.windows.net/<tenant-id>/` for the Entra v1 token used in this demo. Keep the trailing slash. |
| Rule key | `appid` |
| Rule value | The service principal's **Application (client) ID** |
| Role | `ComplianceReporter`, with read access to cluster inventory and compliance data |
| RHACS token lifetime | `15m` was used in the lab |

Configure the trust rule separately on each Central. Each Central must
be able to reach the issuer's OpenID discovery endpoint at
`https://sts.windows.net/<tenant-id>/.well-known/openid-configuration`.

[Red Hat RHACS 4.11 short-lived machine access](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-user-access#configure-short-lived-access) ·
[StackRox Entra service-principal walkthrough](https://github.com/stackrox/contributions/blob/main/guides/cloud-provider-integrations/azure-service-principal-m2m-auth.md)

### Run the collector

1. Configure the script with the tenant ID, the two Central base URLs,
   the cluster names as they appear in RHACS, and the profile identifier
   for the completed scans, such as `rhcos4-moderate`.
2. Sign in with Azure CLI as the service principal. Use a dedicated
   `AZURE_CONFIG_DIR` for both sign-in and token retrieval so the script
   consistently uses the service-principal session. Verify that the
   account type is `servicePrincipal`.
3. Run the collector. It requests an Entra access token and exchanges
   it with each Central at `POST /v1/auth/m2m/exchange`. It uses each
   Central's returned token to look up the cluster ID and retrieve the
   completed compliance results.
4. Verify that the combined output includes both expected clusters,
   their scan timestamps, and their check counts. With the CSV export
   step enabled, the script writes these files to `compliance-downloads/`.

   | File | Contents |
   |---|---|
   | `consolidated-summary.csv` | Compliance summary for each cluster |
   | `consolidated-checks.csv` | Detailed compliance check results from both Centrals |

If the exchange returns `401` with `no valid role`, verify that Azure CLI
is using the service-principal session and that the token's `iss` and
`appid` match the configuration on the Central you are querying.
Inspect only the claims you need and keep the token out of logs.

### Credential rotation and pilot extension

The Entra application owner manages client-secret rotation. The
collector owner updates the credential used by the script and verifies
that collection succeeds. Rotating the secret for the same application
preserves the issuer and `appid` configured on each Central.

The lab validated Entra authentication and compliance API access across
two Centrals. Running the collector on a schedule across all three Ally
Centrals and publishing results to one authenticated dashboard URL are
proposed pilot steps.

## 7. Report output and publishing

Both demos collect results from completed OpenShift compliance scans.
The GitHub Actions workflow bundles the CSVs into a downloadable
workflow artifact. The Microsoft Entra ID collector provides a local
CSV export when the export step is enabled.

[GitHub Actions workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts)

### Report files

| File | Contents |
|---|---|
| `consolidated-summary.csv` | One row per reported cluster and compliance profile, with the last scan time and counts by check status. |
| `consolidated-checks.csv` | Detailed check results for the reported clusters, including the check identifier and status. |

The demo CSVs are generated by the reporting automation. If Ally
requires compatibility with the native RHACS CSV export, use an export
from the same cluster, profile, and completed scan as the reference.
Verify column names and order, row counts, status values, and field
semantics before using the consolidated CSV in an existing import.
In particular, verify that the exported assessment time has the
required meaning and that any required remediation fields are populated.

[Red Hat RHACS 4.11 compliance documentation](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-compliance)

### Proposed publishing flow

1. **Collect on a schedule.** Run the selected collector after the
   RHACS compliance scans are expected to finish.
2. **Validate coverage.** Compare the results with the expected inventory
   of 12 clusters across three Centrals. Check that the expected profiles
   have completed results and that the API responses are complete.
3. **Publish the report.** Publish the dashboard and its CSV downloads
   together at a stable, authenticated HTTPS URL. Give the collector
   permission to publish and the compliance team permission to view
   and download.
4. **Show freshness.** Display the last successful publication time
   and each cluster's scan timestamp. If a refresh fails or returns
   incomplete results, keep the previous complete report available
   and show the failed refresh.

The compliance team would use one bookmark to review the latest
published results and download either CSV. Opening the report serves
the published snapshot without starting a scan or triggering collection.

The demos produce report files. Automated publishing and access through
the shared dashboard URL are proposed pilot steps.

## 8. Pilot acceptance and ownership

The pilot is complete when the Ally compliance team can open one
authenticated URL and review the latest published OpenShift compliance
results for all 12 expected clusters across three independent RHACS
Centrals. Collection and publishing run on a schedule, so the compliance
team can use the dashboard without triggering a workflow or running a
script.

### Acceptance criteria

| Area | How to verify |
|---|---|
| **Cluster coverage** | Compare the published report with the expected inventory. Verify that all 12 clusters are present and that each result identifies its source Central and compliance profile. |
| **Result accuracy** | Compare a sample from each Central with its native RHACS results for the same cluster, profile, and scan. Verify that check statuses and counts agree. |
| **Viewer access** | Open the dashboard using a compliance viewer account. Verify that the dashboard and CSV downloads are accessible to that account and require authentication. |
| **Scheduled refresh** | After a scheduled collection and publication, reopen the same URL. Verify that the last successful publication time reflects the new run and that each cluster's scan timestamp is visible. |
| **Incomplete collection** | In the pilot environment, test a missing cluster result or an unavailable Central. Verify that the dashboard retains the last complete report and indicates that the latest refresh failed. |
| **CSV downloads** | Download both CSVs and verify that they match the published snapshot. If a downstream import requires the native RHACS CSV format, validate compatibility with that import. |

### Proposed ownership

| Owner | Responsibility |
|---|---|
| **RHACS platform team** | Maintain the machine-access configuration and read-only role on each Central. Confirm the expected cluster inventory and compliance profiles. |
| **Reporting automation owner** | Maintain the GitHub Actions workflow or Entra-authenticated script, operate the schedule, and investigate collection or publishing failures. |
| **Entra application owner, if used** | Manage client-secret expiration and rotation. Coordinate with the reporting automation owner to update the collector's credential and verify successful collection after rotation. |
| **Dashboard hosting owner** | Maintain the authenticated URL, viewer permissions, and the automation's publishing access. |
| **Compliance team** | Validate that the dashboard and CSV exports meet reporting needs and confirm pilot acceptance. |

Confirm the owner for each responsibility before enabling scheduled
publishing. One team can own multiple responsibilities.

## 9. References

### Red Hat Advanced Cluster Security for Kubernetes

- [RHACS 4.11 short-lived machine access](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-user-access#configure-short-lived-access) — Configure machine access, map token claims to RHACS roles, and exchange identity tokens for short-lived RHACS credentials.
- [RHACS 4.11 compliance documentation](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-compliance) — Configure OpenShift compliance scans and review results in the native OpenShift Coverage view.

### GitHub Actions OIDC

- [StackRox Central Login action](https://github.com/stackrox/central-login) — Exchange a GitHub Actions OIDC token for a short-lived RHACS token.
- [Manually running a workflow](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow) — Trigger the demo workflow from the GitHub Actions tab.
- [GitHub Actions workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts) — Store and download the consolidated CSV files produced by the workflow.

### Microsoft Entra ID

- [Microsoft Entra application and service-principal setup](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal) — Register an application, create its service principal, and configure a client secret.
- [StackRox Entra service-principal walkthrough](https://github.com/stackrox/contributions/blob/main/guides/cloud-provider-integrations/azure-service-principal-m2m-auth.md) — Configure RHACS machine access using the Entra token's `appid` claim and test the token exchange. The contribution guide is provided as-is under its stated support terms.
