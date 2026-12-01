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

Ally wants one authenticated URL where its compliance team can review
OpenShift compliance results for 12 clusters managed by three independent
Red Hat Advanced Cluster Security for Kubernetes (RHACS) Centrals. Today,
the team accesses each Central separately to retrieve compliance results.

This proof of concept demonstrates two ways to give a reporting collector
read-only access to the RHACS compliance APIs using short-lived RHACS
credentials:

- **GitHub Actions OIDC** uses a GitHub-issued identity token to obtain
  short-lived RHACS credentials for the reporting workflow.
  [RHACS 4.11 short-lived access documentation](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes/4.11/html/operating/managing-user-access#configure-short-lived-access) ·
  [StackRox Central Login action](https://github.com/stackrox/central-login)

- **Microsoft Entra ID** uses a service-principal token to obtain short-lived
  RHACS credentials for the reporting script. The lab uses a client secret
  for Entra sign-in.
  [StackRox Entra service-principal guide](https://github.com/stackrox/contributions/blob/main/guides/cloud-provider-integrations/azure-service-principal-m2m-auth.md) ·
  [Microsoft Entra application and service-principal setup](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal)

Both approaches were tested in a two-Central lab. They retrieve results from
completed compliance scans and combine them for reporting. The proposed Ally
pilot would extend collection to all three Centrals and publish the latest
consolidated results to a single authenticated dashboard, with CSV downloads
available from the same page. Report viewers would use the dashboard without
having to trigger the collector.

This proof of concept covers OpenShift configuration compliance reporting.
Quay image scanning, ServiceNow integration, and vulnerability reporting are
separate engagement items.
