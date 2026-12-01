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
