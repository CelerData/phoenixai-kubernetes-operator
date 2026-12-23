---
sidebar_label: Air-gapped environments
sidebar_position: 36
title: Run Anywhere in an air-gapped environment
description: What crosses the boundary to install and operate PhoenixAI Anywhere with no route to the internet, what the control plane does and does not call at runtime, and how a support bundle leaves.
since: v2.1.0
---

# Run Anywhere in an air-gapped environment

One rule covers the whole of it: **everything you get from us crosses the boundary out of band, and
nothing crosses back on its own.** There is no activation call, no license server, no update check
and no telemetry. Once the images, the chart and the license are inside, the install and the day-to-day
operation are the same as anywhere else, and the rest of these pages apply unchanged.

This page is the delta. It names what has to cross, in the order you need it, and what the control
plane does on the network once it is running.

## What has to cross in

### The images

Four images, and a fifth if you turn on the optional FE proxy. Pull them on a host that can reach
both sides — a jump host, sometimes called a bastion — push them into a registry inside your
boundary, then point the chart at that registry.

The image list, and the values key that overrides each one, is the mirroring table in
[Step 1 of the Helm install](./install_with_helm.md#step-1--get-the-images-and-teach-kubernetes-to-pull-them).
Follow it as written. Two points there decide whether the install works:

- The FE proxy does not use the pull secret of the cluster's components. It needs its own reference
  in `phoenixai.phoenixAIFeProxySpec.imagePullSecrets`, or its pod sits in `ImagePullBackOff`
  trying to reach Docker Hub.
- Create the pull secret for **your** registry. The `_json_key` recipe in Step 1 is for Google
  Artifact Registry; your own registry probably takes a user name and password instead.

A sixth image, `busybox:1.36`, is needed only if you run the verification procedure in
[Restrict access to the operator API](../security/restrict_operator_api_access_howto.md). Mirror it
too if you intend to follow that page.

### The chart

The chart repository at `celerdata.github.io` is not reachable from inside the boundary, so the
`helm repo add` route in [Step 2](./install_with_helm.md#step-2--get-the-chart) does not apply. Ask
your account team for the chart as a package file, `kube-anywhere-<version>.tgz`, and carry it in
with the images. Step 4 of the install shows the one line that differs when you install from a file
rather than from a repository.

The chart has no dependencies outside itself. Everything `kube-anywhere` pulls in is a subchart
inside the same package.

### The license

The license is a file. Your account team sends it to you, it crosses the boundary the same way the
images do, and you apply it from the console. [License a cluster](./40_license_cluster.md) covers
applying it and what the console does when it is close to expiry.

Nothing in the product contacts PhoenixAI to validate a license. The console reads the registered
license from the cluster's own coordinator, so expiry and renewal are entirely inside your boundary.

### The documentation

This site is public, so it is not reachable from inside the boundary either. The console's help menu
links to `docs.phoenixdata.ai`, and so do some of the pointers it shows in its own pages. They are
links, not calls, and they are dead in an air gap. Mirror or download the pages your operators need.

## Install

With the registry, the chart and the license in hand, there is nothing further that is specific to
an air-gapped environment. Follow [Install with Helm](./install_with_helm.md) from Step 3, with the
image repositories pointed at your mirror.

The same applies to everything after the install: upgrades, scaling, warehouses, monitoring and
backups all work the same way. Point any page that names our registry at your mirror instead.

## What the control plane calls

The Anywhere Control Plane — the Anywhere Operator and the Anywhere Console — makes no outbound
connections of its own. It has no telemetry, no analytics, no crash reporting and no version check.

Every network connection it opens stays inside the cluster or goes to an address you configured:

| Component | Connects to | When |
| --- | --- | --- |
| Operator | The coordinator Service inside the cluster | To read the coordinator's feature list |
| Operator | The Kubernetes API server | Always, as any operator does |
| Console | The operator's API, at the addresses in `anywhere.operatorApiAddrs` | Discovering and operating the clusters an operator manages. The console does not install without at least one |
| Console | The Kubernetes API server | Reading the cluster's objects and Events, pod logs, pod exec, and the Secrets it is granted |
| Console | The coordinators and compute nodes of the clusters it serves | Serving its pages |
| Console | The Prometheus you named | Monitoring and usage pages, if configured |
| Console | The object store you named | Storing support bundles and exports |
| Console | The identity provider you named | Only if you configure OIDC or LDAP sign-in |

Two things a security review will raise, neither of which is an outbound call:

- **Cloud storage SDKs are linked into the console** (AWS, Azure, Google Cloud). They are reached
  only for the object store you configure. In a deployment backed by an S3-compatible store inside
  your boundary, they talk to that store and nowhere else.
- **Cloud credential discovery reads the instance metadata endpoint**, the link-local address
  `169.254.169.254`, when it looks for ambient credentials. That is not an internet address. Where
  there is no metadata service, the lookup fails and static credentials are used instead.

:::note
This section describes the operator and the console. The PhoenixAI Database engine opens the
connections its own configuration asks for — object storage, external catalogs, data sources, an
identity provider, an AI provider. Each of those is an address you supply, so whether any of them
leaves your boundary is your choice, documented on that feature's own page.
:::

## What leaves, and how

Nothing leaves on its own. The two things you may want to send out are a support bundle and a usage
export, and both are downloads.

A support bundle is built inside the cluster, stored in your object store, and served to your
browser as a file download over your console session. It reaches your workstation and stops there.
Sending it to PhoenixAI support is a transfer you make, out of band, the same way the images came
in. [Generate a support bundle](../administration/management/troubleshooting/generate_support_bundle.md)
covers what goes into one and how to narrow it.

Usage exports behave the same way: generated in the cluster, downloaded through the console.

:::caution
A support bundle contains cluster configuration, logs and diagnostic output. Credential values in
manifests and configuration files are masked, but review a bundle before it leaves a regulated
environment.
:::
