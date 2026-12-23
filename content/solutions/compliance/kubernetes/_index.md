+++
title = "The Chef Way of Kubernetes compliance"
description = "Audit Kubernetes namespaces for missing network policies and check pod image digests with Chef InSpec. Read the findings, fix the configuration, and verify the changes."
draft = false
gh_repo = "chef-web-docs"

[menu.overview]
  identifier = "overview/solutions/compliance/kubernetes"
  parent = "overview/solutions/compliance"
  title = "Kubernetes compliance"
  weight = 13
+++

A pod can start in a new namespace before anyone adds a network policy.
It can also start with an image such as `nginx:latest`: the next time Kubernetes pulls that tag, it might get a different build.
Neither condition prevents a deployment. How do you find them before signing off on the namespace?

Use Chef InSpec to read the Kubernetes API and test the configuration against your requirements.
The profile below checks that an application namespace exists, that it contains at least one NetworkPolicy, and that a named container specifies an image digest.
The [Kubernetes resource pack](/inspec/resource_packs/k8s/) provides the resources that read those objects. You supply the controls that decide what passes.
This is a custom assessment, not a CIS benchmark, an admission policy, or a change to the cluster.

## Before you begin

You need [Chef InSpec](/inspec/latest/install/), `kubectl`, and a kubeconfig for a cluster whose API server you can reach.
Chef InSpec started shipping the `train-kubernetes` transport for the `k8s://` target in [version 5.22.3](/release_notes/inspec/#chef-inspec-5223).
The commands and assessment results below were tested with Chef InSpec **5.24.24** against a local Kubernetes **v1.37.0** cluster created with kind.
Set `KUBECONFIG` to one file, or use the default `~/.kube/config`. Confirm the current context before running either tool:

```shell
kubectl config current-context
inspec version
```

Use a **disposable cluster** for the setup, fixes, and cleanup below. Those steps change Kubernetes objects; the assessment only reads them.
To audit an existing cluster, skip the setup and fixes, and supply your own object names when you run the profile.
For profile basics, see [SSH compliance](/solutions/compliance/ssh_baseline/). For how resource packs differ from prebuilt content, see [Custom compliance checks](/solutions/compliance/custom_compliance_checks/).

## Set up a namespace with two findings

On the test cluster, create a **new** namespace and a pod whose single container is named `web`.
If the namespace already exists, stop and choose another name; don't reuse a namespace that contains other workloads.

```shell
kubectl create namespace inspec-audit
```

```shell
kubectl run web --namespace inspec-audit --image=nginx:latest --restart=Never
kubectl get pod web -n inspec-audit -o jsonpath='{.spec.containers[*].name}{"\n"}'
kubectl get networkpolicies -n inspec-audit
```

The pod spec should list `web`, and the namespace should have no network policies.
If the cluster automatically adds policies or rejects tag-only images, use a test cluster that permits the example. Don't disable admission controls to reproduce these findings.

## Define the namespace checks

From an empty working directory, create `cluster-audit/controls/`:

```shell
mkdir -p cluster-audit/controls
```

Save the following as `cluster-audit/inspec.yml`. The dependency URL selects one revision of the pack so that a later change to the pack doesn't change the example.

```yaml
name: cluster-audit
title: Kubernetes namespace baseline
summary: Check for a namespace network policy and a digest-pinned container image
maintainer: Platform engineering
copyright: Example Organization
license: Apache-2.0
version: 0.1.0
supports:
  - platform: k8s
depends:
  - name: inspec-k8s
    url: https://github.com/inspec/inspec-k8s/archive/c511b7052ad4597e1a4aa375e609209f132512fe.tar.gz
inputs:
  - name: app_namespace
    type: String
    required: true
  - name: pod_name
    type: String
    required: true
  - name: container_name
    type: String
    required: true
```

Save the controls as `cluster-audit/controls/namespace.rb`:

```ruby
require 'active_support/core_ext/object/blank'

app_namespace = input('app_namespace')
pod_name = input('pod_name')
container_name = input('container_name')

control 'k8s-namespaces-exist' do
  title "Namespace #{app_namespace} exists"
  desc 'Distinguish a missing namespace from a namespace with no policies.'
  describe k8s_namespace(name: app_namespace) do
    it { should exist }
  end
end

control "k8s-network-policy-#{app_namespace}" do
  title "Namespace #{app_namespace} has a network policy"
  desc 'Every application namespace must declare at least one network policy.'
  describe k8s_network_policies(namespace: app_namespace) do
    its('table.length') { should be >= 1 }
  end
end

control 'k8s-container-image-digest' do
  title "#{app_namespace}/#{pod_name}: #{container_name} specifies an image digest"
  desc 'Redeploying the same image reference must select the same build.'
  container = k8s_container(namespace: app_namespace, pod_name: pod_name, name: container_name)
  describe container.image do
    it { should match(/@sha256:[0-9a-f]{64}\z/) }
  end
end
```

The [network policies resource](/inspec/resource_packs/k8s/k8s_network_policies/) checks for **any** policy in the namespace.
The `require` line loads the helper this revision of the pack uses to handle an empty list. A count of zero is a finding, not a skipped check.
A pass doesn't mean a policy selects this pod, blocks a particular connection, or that the cluster's network plugin enforces it.
The [container resource](/inspec/resource_packs/k8s/k8s_container/) reads the image **requested in the pod spec**, not the image ID reported by the runtime.
Even a version tag fails this requirement: a tag can move, but a digest identifies specific content.

## Assess the cluster

Use the assessment identity and the same cluster context for `kubectl` and Chef InSpec.
Check that this identity can read each object. If a command returns `no`, resolve access before interpreting a missing object as a finding.

```shell
kubectl auth can-i get namespace/inspec-audit
kubectl auth can-i list networkpolicies.networking.k8s.io -n inspec-audit
kubectl auth can-i get pod/web -n inspec-audit
```

Download the pack, then run the profile against the API. Substitute your namespace, pod, and container for the three inputs when you assess your own workload.
The JSON reporter keeps the first result for comparison.

```shell
inspec vendor cluster-audit
inspec exec cluster-audit -t k8s:// --input app_namespace=inspec-audit pod_name=web container_name=web \
  --reporter cli json:before.json
```

The first run produced the following output (excerpts):

```console
  ✔  k8s-namespaces-exist: Namespace inspec-audit exists
    ✔  inspec-audit is expected to exist
  ×  k8s-network-policy-inspec-audit: Namespace inspec-audit has a network policy
    ×  k8s_network_policies table.length is expected to be >= 1
    expected: >= 1
       got:    0
  ×  k8s-container-image-digest: inspec-audit/web: web specifies an image digest
    ×  nginx:latest is expected to match /@sha256:[0-9a-f]{64}\z/
    expected "nginx:latest" to match /@sha256:[0-9a-f]{64}\z/
```

```console
Profile:   InSpec Profile (inspec-k8s)
Version:   0.1.3
Target:    kubernetes://chef-docs-4797-audit-control-plane:6443
Target ID: f2215bf6-521c-5c9b-9bbf-d5f7f45fcdf3

    No tests executed.

Profile Summary: 1 successful control, 2 control failures, 0 controls skipped
Test Summary: 1 successful, 2 failures, 0 skipped
```

The namespace exists, so `got: 0` means the request returned no policies there. The image check found the `web` container but read a tag where the requirement calls for a digest.
`No tests executed.` belongs to **inspec-k8s**, the dependency that supplies resource definitions. The three controls belong to **cluster-audit** and ran against the cluster.

## Fix the findings and reassess

In **the example namespace only**, apply a default-deny ingress policy. It selects all pods in the namespace and allows no incoming connections of its own.
In a live namespace, first identify the traffic the application needs and review the selectors and allow rules with its owner.

```shell
kubectl apply -f - <<'YAML'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: inspec-audit
spec:
  podSelector: {}
  policyTypes: [Ingress]
YAML
```

Update the example pod to request an image by digest. For a pod managed by a Deployment, change the Deployment's pod template in your deployment source instead; the controller can replace an individually edited pod.

```shell
kubectl set image pod/web -n inspec-audit web=nginx@sha256:b34848eff6db786b6b1282d3a9c3fd0b5563dfb6d261df4923378b419e0d24f0
inspec exec cluster-audit -t k8s:// --input app_namespace=inspec-audit pod_name=web container_name=web \
  --reporter cli json:after.json
```

After the policy change alone, the network policy control passed and the image control still failed. After both changes, the same profile reported:

```console
Profile Summary: 3 successful controls, 0 control failures, 0 controls skipped
Test Summary: 3 successful, 0 failures, 0 skipped
```

Keep both reports. A passing reassessment shows that the named objects meet these requirements at the time of the second run, not that every namespace or workload in the cluster complies.
For an approved exception, use the [SSH guide's waiver example](/solutions/compliance/ssh_baseline/#waive-an-exception-youve-accepted).
The network policy control ID includes the namespace, but not the cluster: don't reuse a waiver for a namespace of the same name elsewhere without checking its scope.

When you're finished with the disposable namespace, delete it and the test objects it contains:

```shell
kubectl delete namespace inspec-audit
```
