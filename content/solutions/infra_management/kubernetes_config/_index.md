+++
title = "The Chef way of Kubernetes configuration management"
description = "Configure the Linux nodes that run Kubernetes with Chef: write the node settings and the kubelet configuration as code, correct drift, and give each node pool its own values."
draft = false
gh_repo = "chef-web-docs"

[menu.overview]
  identifier = "overview/solutions/infra_management/kubernetes_config"
  parent = "overview/solutions/infra_management"
  title = "Kubernetes configuration management"
  weight = 15
+++

<!-- cspell:ignore dropin uncordon daemonsets configz kubeadm -->

Worker nodes in the same pool should behave the same, and they rarely stay that way when people configure them by hand.
Someone raises the kubelet's `maxPods` on one node during an incident and never lowers it, so that node accepts more pods than its neighbors.
A node built last year still has the kernel and kubelet settings from a runbook that has changed since, and the difference only shows up as a pod that behaves oddly on one node.

You need one reviewed definition of how a node is configured, and a way to make every node match it.
With Chef, you write that definition as a cookbook.
Chef Infra Client runs on each node, compares the node with the cookbook, and changes only what's different.
A setting that someone edited by hand is put back at the next run, and the run reports what it changed.

This page builds a small cookbook, `k8s_node_baseline`, that turns on IPv4 forwarding and manages the kubelet's `maxPods`, cgroup driver, and eviction thresholds in a drop-in configuration file.
You'll converge a node, check what the kubelet reports, correct a hand-made change, and give a pool of larger nodes a different pod limit.
The cookbook configures the node, not the cluster.
It doesn't create or join nodes, and it doesn't manage Deployments, namespaces, or other Kubernetes objects.

## Before you begin

You need:

- A workstation with [Chef Workstation](/workstation/latest/install/), where you write the cookbook.
  It includes the `chef` command.
- A Linux node of a disposable test cluster, where you can run commands as `root`, with [Chef Infra Client 19](/client/latest/install/) installed and licensed.
  See [Apply a license in Chef Infra Client](/client/latest/license/) for the license steps.
  The example writes files under `/etc` and restarts the kubelet, so don't run it on a node that's part of a real cluster.
- `kubectl` access to that cluster, and [`jq`](https://jqlang.github.io/jq/), to check what the kubelet is running.
- A kubelet that reads a drop-in configuration directory.
  The Kubernetes documentation describes the drop-in directory for Kubernetes v1.28 and later, and says that v1.28 and v1.29 need an extra environment variable.
  See [Set kubelet parameters with a configuration file](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/).

The output on this page comes from Chef Infra Client 19.4.46 on a Debian 13 worker node in a kind cluster that runs Kubernetes v1.37.0.
The `chef` commands ran in Chef Workstation 25.14.2.
Output from a later release or another distribution can differ.

## Write the cookbook

To create a cookbook that manages your node configuration, follow these steps on your workstation:

1. Create a repository and a cookbook inside it:

   ```shell
   chef generate repo chef-repo
   cd chef-repo
   chef generate cookbook cookbooks/k8s_node_baseline
   ```

   You'll edit `recipes/default.rb` and add an `attributes` directory and a `templates` directory.
   See [cookbooks](/client/latest/cookbooks/) for what each part of a cookbook is for.

1. Create `cookbooks/k8s_node_baseline/attributes/default.rb`:

   ```ruby
   default['k8s_node_baseline']['kubelet_dropin_dir'] = '/etc/kubernetes/kubelet.conf.d'
   default['k8s_node_baseline']['cgroup_driver'] = 'systemd'
   default['k8s_node_baseline']['max_pods'] = 110

   # Set every threshold. Setting only one leaves the others unset.
   default['k8s_node_baseline']['eviction_hard'] = {
     'memory.available' => '100Mi',
     'nodefs.available' => '10%',
     'nodefs.inodesFree' => '5%',
     'imagefs.available' => '15%',
     'imagefs.inodesFree' => '5%',
   }

   # Restart the kubelet when its configuration changes.
   default['k8s_node_baseline']['restart_kubelet'] = false
   ```

   An attribute holds a value that changes between nodes or node pools, so the recipe doesn't have to.
   The Kubernetes documentation says that if you change one `evictionHard` value and don't set the others, the others don't keep their defaults.
   The `restart_kubelet` attribute is off by default, because restarting the kubelet on a running node needs planning.
   See [Make the kubelet use a change](#make-the-kubelet-use-a-change).

   Set `cgroup_driver` to the value your nodes already use, and make sure the container runtime uses the same one.
   The Kubernetes documentation calls changing the cgroup driver of a node that has joined a cluster a sensitive operation.
   See [cgroup drivers](https://kubernetes.io/docs/setup/production-environment/container-runtimes/#cgroup-drivers).

1. Create `cookbooks/k8s_node_baseline/templates/kubelet-dropin.conf.erb`:

   ```erb
   # Managed by Chef. Local edits are replaced on the next Chef Infra Client run.
   apiVersion: kubelet.config.k8s.io/v1beta1
   kind: KubeletConfiguration
   cgroupDriver: <%= @cgroup_driver %>
   maxPods: <%= @max_pods %>
   evictionHard:
   <% @eviction_hard.each do |name, value| -%>
     <%= name %>: "<%= value %>"
   <% end -%>
   ```

   This is a kubelet drop-in file.
   The kubelet reads the files in its drop-in directory in alphanumeric order.
   A file name must end in `.conf`, and the file must include `apiVersion` and `kind`.
   Chef owns one small file and leaves the kubelet's main configuration file alone.

1. Replace `cookbooks/k8s_node_baseline/recipes/default.rb` with:

   ```ruby
   settings = node['k8s_node_baseline']

   sysctl 'net.ipv4.ip_forward' do
     value 1
   end

   directory settings['kubelet_dropin_dir'] do
     recursive true
     mode '0755'
   end

   template "#{settings['kubelet_dropin_dir']}/99-chef.conf" do
     source 'kubelet-dropin.conf.erb'
     mode '0644'
     variables(
       cgroup_driver: settings['cgroup_driver'],
       max_pods: settings['max_pods'],
       eviction_hard: settings['eviction_hard']
     )
     notifies :restart, 'service[kubelet]', :delayed if settings['restart_kubelet']
   end

   service 'kubelet' do
     action :nothing
   end
   ```

   Each block is a [resource](/client/latest/resources/bundled/) that states what should be true.
   [`sysctl`](/client/latest/resources/bundled/sysctl/) sets a kernel parameter and writes it to a file in `/etc/sysctl.d`.
   The Kubernetes documentation says the Linux kernel doesn't route IPv4 packets between interfaces by default, and that some cluster networking implementations expect you to turn it on.
   [`directory`](/client/latest/resources/bundled/directory/) and [`template`](/client/latest/resources/bundled/template/) create the drop-in directory and the file in it.
   The [`service`](/client/latest/resources/bundled/service/) resource does nothing on its own (`action :nothing`).
   It exists so that the template can ask for a restart when you turn on `restart_kubelet`.

## Converge a node and correct drift

Copy the `chef-repo` directory to the node.
To see Chef Infra Client apply the cookbook and then undo a manual change, follow these steps from the `chef-repo` directory on the node:

1. Run the recipe in local mode, which runs the cookbook from your repository without a Chef server:

   ```shell
   chef-client -z -o 'recipe[k8s_node_baseline]'
   ```

   The `-o` option runs only that recipe and doesn't save the node, which is why the run warns that it skipped the final node save.
   On a new node, Chef Infra Client sets the kernel parameter and creates the directory and the file:

   ```text
   Converging 4 resources
   Recipe: k8s_node_baseline::default
     * sysctl[net.ipv4.ip_forward] action apply
       * directory[/etc/sysctl.d] action create (up to date)
       * file[/etc/sysctl.d/99-chef-net.ipv4.ip_forward.conf] action create
         - create new file /etc/sysctl.d/99-chef-net.ipv4.ip_forward.conf
         - update content in file /etc/sysctl.d/99-chef-net.ipv4.ip_forward.conf from none to e2c2ac
         --- /etc/sysctl.d/99-chef-net.ipv4.ip_forward.conf	2026-12-29 09:44:31.037728008 +0000
         +++ /etc/sysctl.d/.chef-99-chef-net20261229-4726-1642e8.ipv4.ip_forward.conf	2026-12-29 09:44:31.037728008 +0000
         @@ -0,0 +1 @@
         +net.ipv4.ip_forward = 1
       * execute[Load sysctl values] action run
         - execute sysctl --system
       - create net.ipv4.ip_forward
       -   set value    to "1"
       -   set conf_dir to "/etc/sysctl.d" (default value)
     * directory[/etc/kubernetes/kubelet.conf.d] action create
       - create new directory /etc/kubernetes/kubelet.conf.d
       - change mode from '' to '0755'
     * template[/etc/kubernetes/kubelet.conf.d/99-chef.conf] action create
       - create new file /etc/kubernetes/kubelet.conf.d/99-chef.conf
       - update content in file /etc/kubernetes/kubelet.conf.d/99-chef.conf from none to fe452c
       --- /etc/kubernetes/kubelet.conf.d/99-chef.conf	2026-12-29 09:44:31.059728008 +0000
       +++ /etc/kubernetes/kubelet.conf.d/.chef-99-chef20261229-4726-691vgj.conf	2026-12-29 09:44:31.059728008 +0000
       @@ -0,0 +1,11 @@
       +# Managed by Chef. Local edits are replaced on the next Chef Infra Client run.
       +apiVersion: kubelet.config.k8s.io/v1beta1
       +kind: KubeletConfiguration
       +cgroupDriver: systemd
       +maxPods: 110
       +evictionHard:
       +  memory.available: "100Mi"
       +  nodefs.available: "10%"
       +  nodefs.inodesFree: "5%"
       +  imagefs.available: "15%"
       +  imagefs.inodesFree: "5%"
       - change mode from '' to '0644'
     * service[kubelet] action nothing (skipped due to action :nothing)
   [2026-12-29T09:44:31+00:00] WARN: Skipping final node save because override_runlist was given

   Running handlers:
   Running handlers complete
   Infra Phase complete, 5/7 resources updated in 00 seconds
   ```

   The output starts with `Converging 4 resources` because the recipe declares four resources.
   The summary counts more, because it counts the resources that `sysctl` runs for itself, such as the file in `/etc/sysctl.d` and the command that loads it.
   Chef Infra Client also prints its version and some startup messages before `Converging`, which this page leaves out, and your checksums and timings differ.

1. Point the kubelet at the drop-in directory.
   The kubelet doesn't look for drop-in files unless you start it with `--config-dir`, and it won't start if that directory doesn't exist.
   The converge created the directory, so it's safe to add the flag now.
   kubeadm reads extra kubelet flags from `KUBELET_EXTRA_ARGS` in `/etc/default/kubelet`, so on a node set up with kubeadm, add the flag there, and add it to the existing value if the file already sets `KUBELET_EXTRA_ARGS`:

   ```shell
   echo 'KUBELET_EXTRA_ARGS=--config-dir=/etc/kubernetes/kubelet.conf.d' > /etc/default/kubelet
   systemctl restart kubelet
   ps -o args= -C kubelet | tr ' ' '\n' | grep -- --config
   ```

   The kubelet now runs with the directory:

   ```text
   --config=/var/lib/kubelet/config.yaml
   --config-dir=/etc/kubernetes/kubelet.conf.d
   ```

1. Check what the kubelet is running.
   The kubelet reports its merged configuration through the API server.
   Run this from a machine with `kubectl` access, and replace `<NODE_NAME>` with the name of the node:

   ```shell
   kubectl get --raw "/api/v1/nodes/<NODE_NAME>/proxy/configz" | jq '.kubeletconfig | {cgroupDriver, maxPods, evictionHard}'
   kubectl get node <NODE_NAME> -o jsonpath='{.status.capacity.pods}{"\n"}'
   ```

   The values come from the drop-in file, and the node reports the pod limit as its capacity:

   ```text
   {
     "cgroupDriver": "systemd",
     "maxPods": 110,
     "evictionHard": {
       "imagefs.available": "15%",
       "imagefs.inodesFree": "5%",
       "memory.available": "100Mi",
       "nodefs.available": "10%",
       "nodefs.inodesFree": "5%"
     }
   }
   110
   ```

1. Run the recipe again:

   ```shell
   chef-client -z -o 'recipe[k8s_node_baseline]'
   ```

   Nothing has drifted, so nothing changes.

   ```text
   Converging 4 resources
   Recipe: k8s_node_baseline::default
     * sysctl[net.ipv4.ip_forward] action apply (up to date)
     * directory[/etc/kubernetes/kubelet.conf.d] action create (up to date)
     * template[/etc/kubernetes/kubelet.conf.d/99-chef.conf] action create (up to date)
     * service[kubelet] action nothing (skipped due to action :nothing)
   [2026-12-29T09:44:52+00:00] WARN: Skipping final node save because override_runlist was given

   Running handlers:
   Running handlers complete
   Infra Phase complete, 0/4 resources updated in 00 seconds
   ```

   Running Chef Infra Client again on a node that already matches changes nothing, so you can run it on a schedule.

1. Change the file by hand, as an administrator might during an incident:

   ```shell
   sed -i 's/maxPods: 110/maxPods: 500/' /etc/kubernetes/kubelet.conf.d/99-chef.conf
   grep maxPods /etc/kubernetes/kubelet.conf.d/99-chef.conf
   kubectl get node <NODE_NAME> -o jsonpath='{.status.capacity.pods}{"\n"}'
   ```

   The file now says 500, but the kubelet is still running with the value it read when it started:

   ```text
   maxPods: 500
   ```

1. Run the recipe again:

   ```shell
   chef-client -z -o 'recipe[k8s_node_baseline]'
   ```

   Chef Infra Client finds the difference, reverts it, and shows what it changed:

   ```text
   Converging 4 resources
   Recipe: k8s_node_baseline::default
     * sysctl[net.ipv4.ip_forward] action apply (up to date)
     * directory[/etc/kubernetes/kubelet.conf.d] action create (up to date)
     * template[/etc/kubernetes/kubelet.conf.d/99-chef.conf] action create
       - update content in file /etc/kubernetes/kubelet.conf.d/99-chef.conf from e7d5ee to fe452c
       --- /etc/kubernetes/kubelet.conf.d/99-chef.conf	2026-12-29 09:44:52.872217254 +0000
       +++ /etc/kubernetes/kubelet.conf.d/.chef-99-chef20261229-5362-n6jaht.conf	2026-12-29 09:44:54.401018004 +0000
       @@ -2,7 +2,7 @@
        apiVersion: kubelet.config.k8s.io/v1beta1
        kind: KubeletConfiguration
        cgroupDriver: systemd
       -maxPods: 500
       +maxPods: 110
        evictionHard:
          memory.available: "100Mi"
          nodefs.available: "10%"
     * service[kubelet] action nothing (skipped due to action :nothing)
   [2026-12-29T09:44:54+00:00] WARN: Skipping final node save because override_runlist was given

   Running handlers:
   Running handlers complete
   Infra Phase complete, 1/4 resources updated in 00 seconds
   ```

{{< warning >}}

Chef changes the file on disk.
It doesn't make the kubelet read the file again.
A corrected or changed file takes effect when the kubelet next starts, so decide how that restart happens before you rely on drift correction.
See [Make the kubelet use a change](#make-the-kubelet-use-a-change).

{{< /warning >}}

## Use different settings for different node pools

Clusters usually have more than one kind of node: small and large machines, or nodes for different workloads.
Keep the logic in the cookbook the same, and change only the attributes.

To give a pool of large nodes a higher pod limit, set the attribute for that pool.
This JSON file, `large-pool.json`, sets it for one run, and it turns on `restart_kubelet` for a pool where a kubelet restart is acceptable:

```json
{
  "k8s_node_baseline": {
    "max_pods": 250,
    "restart_kubelet": true
  }
}
```

```shell
chef-client -z -o 'recipe[k8s_node_baseline]' -j large-pool.json
```

The template changes, and because the file changed, Chef Infra Client restarts the kubelet at the end of the run:

```text
Converging 4 resources
Recipe: k8s_node_baseline::default
  * sysctl[net.ipv4.ip_forward] action apply (up to date)
  * directory[/etc/kubernetes/kubelet.conf.d] action create (up to date)
  * template[/etc/kubernetes/kubelet.conf.d/99-chef.conf] action create
    - update content in file /etc/kubernetes/kubelet.conf.d/99-chef.conf from fe452c to 2e0bec
    --- /etc/kubernetes/kubelet.conf.d/99-chef.conf	2026-12-29 09:44:54.401018004 +0000
    +++ /etc/kubernetes/kubelet.conf.d/.chef-99-chef20261229-5639-e0z9gi.conf	2026-12-29 09:45:04.964018009 +0000
    @@ -2,7 +2,7 @@
     apiVersion: kubelet.config.k8s.io/v1beta1
     kind: KubeletConfiguration
     cgroupDriver: systemd
    -maxPods: 110
    +maxPods: 250
     evictionHard:
       memory.available: "100Mi"
       nodefs.available: "10%"
  * service[kubelet] action nothing (skipped due to action :nothing)
  * service[kubelet] action restart
    - restart service service[kubelet]
[2026-12-29T09:45:05+00:00] WARN: Skipping final node save because override_runlist was given

Running handlers:
Running handlers complete
Infra Phase complete, 2/5 resources updated in 00 seconds
```

The kubelet now reports the new value, and the node's capacity follows it:

```shell
kubectl get --raw "/api/v1/nodes/<NODE_NAME>/proxy/configz" | jq '.kubeletconfig | {maxPods}'
kubectl get node <NODE_NAME> -o jsonpath='{.status.capacity.pods}{"\n"}'
```

```text
{
  "maxPods": 250
}
250
```

For a group of nodes, set the attributes in a Policyfile instead of a JSON file.
A Policyfile locks a run list and cookbook versions into one versioned revision, and it can carry attributes.
Create `policyfiles/k8s-large-nodes.rb` in your repository:

```ruby
name 'k8s-large-nodes'
default_source :supermarket
run_list 'k8s_node_baseline::default'
cookbook 'k8s_node_baseline', path: '../cookbooks/k8s_node_baseline'
default['k8s_node_baseline']['max_pods'] = 250
default['k8s_node_baseline']['restart_kubelet'] = true
```

Running `chef install policyfiles/k8s-large-nodes.rb` evaluates this file and writes `policyfiles/k8s-large-nodes.lock.json`, which records the run list, the cookbook, and the attributes.
After the lock file exists, `chef install` reuses it and doesn't read changes to the attributes, so run `chef update policyfiles/k8s-large-nodes.rb` when you change the Policyfile.

To try the policy on a node, export it from your workstation, copy the exported directory to the node, and run Chef Infra Client from it:

```shell
chef export policyfiles/k8s-large-nodes.lock.json export
```

```shell
cd export
chef-client -z
```

The exported directory carries its own client configuration, so no recipe option is needed.
On a node that still had `maxPods: 110`, the run applies the values from the Policyfile and restarts the kubelet:

```text
Converging 4 resources
Recipe: k8s_node_baseline::default
  * sysctl[net.ipv4.ip_forward] action apply (up to date)
  * directory[/etc/kubernetes/kubelet.conf.d] action create (up to date)
  * template[/etc/kubernetes/kubelet.conf.d/99-chef.conf] action create
    - update content in file /etc/kubernetes/kubelet.conf.d/99-chef.conf from fe452c to 2e0bec
    --- /etc/kubernetes/kubelet.conf.d/99-chef.conf	2026-12-29 09:46:48.109629001 +0000
    +++ /etc/kubernetes/kubelet.conf.d/.chef-99-chef20261229-6935-bxlvyu.conf	2026-12-29 09:47:09.933629012 +0000
    @@ -2,7 +2,7 @@
     apiVersion: kubelet.config.k8s.io/v1beta1
     kind: KubeletConfiguration
     cgroupDriver: systemd
    -maxPods: 110
    +maxPods: 250
     evictionHard:
       memory.available: "100Mi"
       nodefs.available: "10%"
  * service[kubelet] action nothing (skipped due to action :nothing)
  * service[kubelet] action restart
    - restart service service[kubelet]

Running handlers:
Running handlers complete
Infra Phase complete, 2/5 resources updated in 00 seconds
```

The node's capacity is now 250:

```text
250
```

To roll a change out gradually, you promote the same Policyfile revision to one group of nodes at a time, so nodes in the later groups don't see the change until you promote it.
See [Policyfiles](/client/latest/policy/policyfile/) for the syntax and for policy groups.

## Make the kubelet use a change

The kubelet reads its configuration when it starts, so a changed file only takes effect after a restart.
You have two options, and the right one depends on the change:

- **Leave `restart_kubelet` off** and restart the kubelet as a separate, planned step, such as in a maintenance window.
- **Turn `restart_kubelet` on** for a node pool where a kubelet restart is acceptable.
  The `template` then asks the `service` resource to restart the kubelet at the end of the run, but only when the file changed.

Chef doesn't move workloads off a node for you.
The Kubernetes documentation describes how to drain a node before maintenance, and how to let it take pods again afterward:

```shell
kubectl drain --ignore-daemonsets <NODE_NAME>
kubectl uncordon <NODE_NAME>
```

Run these in your own runbook or tooling around the change.
See [Safely drain a node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/).

## Run Chef on a schedule

A node stays in the state you defined only if Chef runs regularly.
The `chef_client_systemd_timer` resource sets up Chef Infra Client to run as a systemd timer.
Set `chef_binary_path` to where `chef-client` is installed on your node, which `command -v chef-client` shows:

```ruby
chef_client_systemd_timer 'Run Chef Infra Client every hour' do
  interval '1hr'
  chef_binary_path '/usr/bin/chef-client'
end
```

The timer runs `/usr/bin/chef-client -c /etc/chef/client.rb`, so the node needs that client configuration file.
The timer also adds a random delay of up to five minutes, so Chef Infra Client runs on your nodes don't all start together.
See [`chef_client_systemd_timer`](/client/latest/resources/bundled/chef_client_systemd_timer/) for every property, and [`chef_client_cron`](/client/latest/resources/bundled/chef_client_cron/) for the cron equivalent.

Pick an interval that matches how fast you need drift corrected.
If `restart_kubelet` is on for a pool, a configuration change can restart the kubelet at any run, so check that the schedule suits that pool.

## Test before you ship

A cookbook that changes nodes needs testing before it runs on them.
Use [Test Kitchen](/workstation/latest/tools/kitchen/) to converge the cookbook on a throwaway Linux machine before you roll it out.
The `kitchen.yml` that `chef generate cookbook` creates is the starting point.

## Related documentation

- [Chef Infra Client](/client/latest/)
- [Policyfiles](/client/latest/policy/policyfile/)
- [Kubernetes documentation: Set kubelet parameters with a configuration file](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/)
- [Kubernetes documentation: Container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Kubernetes documentation: Safely drain a node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/)
