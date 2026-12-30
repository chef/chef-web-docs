+++
title = "Virtual machine configuration management"
draft = false
gh_repo = "chef-web-docs"

[menu.overview]
  identifier = "overview/solutions/infra_management/virtual_machines"
  parent = "overview/solutions/infra_management"
  title = "Virtual machine configuration management"
  weight = 10
+++

Chef Infra Client manages the configuration inside your virtual machines, including packages, files, services, and operating system settings.
You define that configuration in cookbooks and apply it to new or existing machines.
On subsequent runs, Chef Infra Client checks the resources in those cookbooks and corrects settings that differ from the desired state.
Your hypervisor or cloud platform remains responsible for creating and managing the virtual machines.

This page describes how to bring virtual machines under Chef Infra management and apply a cookbook.
For an overview of the solution, see [Chef Infrastructure Management](/solutions/infra_management/).

## When to use Chef Infra for virtual machines

Choose an approach based on whether you can install software on the guest and how you want to run your cookbooks:

- **Install Chef Infra Client on each machine:** Use this approach when you want each guest to apply its configuration locally, including on a schedule.
  You need to maintain the Chef Infra Client installation on each machine.
- **Use [Agentless Mode](/client/latest/features/agentless/):** Use this approach when you don't want to install Chef Infra Client on the target machines.
  Chef Infra Client runs from another host and connects to Linux targets over SSH.
  The host needs network access and credentials for each target, and your recipes must use resources that support Agentless Mode.

## How Chef Infra manages virtual machines

To manage an existing machine with a local installation, you can [bootstrap it](#bootstrap-an-existing-virtual-machine) to install Chef Infra Client and register the node.
For machines created from an image, you can configure an [unattended bootstrap](#bootstrap-from-a-template-or-image).
Chef also provides [VMware](#clone-and-bootstrap-vmware-virtual-machines) and [cloud integrations](#bootstrap-cloud-virtual-machines) for provisioning or bootstrapping machines.

A [Policyfile](/client/latest/policy/policyfile/) or run-list selects the recipes for a node.
You can store cookbooks and policies in Chef Infra Server or Chef 360 Platform Declarative State Management (DSM).
Schedule Chef Infra Client runs to apply the selected configuration regularly.
If you use Chef Automate for reporting, the [Client Runs](/automate/client_runs/) page shows run status and results.

## Before you begin

To write and test cookbooks or run `knife` commands, install [Chef Workstation](/workstation/latest/) on your workstation.
Check the [Chef Infra Client licensing requirements](/client/latest/license/) for your installation and workflow.

If you install Chef Infra Client on each virtual machine, check that each machine has:

- A [supported operating system](/platforms/#chef-infra-client) and sufficient resources.
  Chef Infra Client requires at least 512 MB of RAM during a run and at least 600 MB of disk space on Linux or 2.1 GB on Windows for its binaries.
  See the [system requirements](/client/latest/install/system_requirements/) for details.
- Space for cached cookbooks and packages.
  On Linux, the default cache directory is `/var/chef/cache`.
  Start with 5 GB and adjust it for your workload.
- Network access to Chef Infra Server or Chef 360 Platform DSM, if you use either to distribute configuration.
- A synchronized system clock, particularly when authenticating with Chef Infra Server.
  Clock drift can cause authentication errors.

For Agentless Mode, prepare a host with Chef Infra Client and SSH access to the Linux target machines.
You also need target credentials and recipes that use supported resources.
See the [Agentless Mode requirements](/client/latest/features/agentless/#requirements).

## Bring virtual machines under management

Choose how to bring your machines under management based on your existing infrastructure and provisioning workflow:

- **Existing machines:** [Bootstrap a virtual machine](#bootstrap-an-existing-virtual-machine) from your workstation to install Chef Infra Client and register the node.
- **Machines created automatically:** Use an [unattended bootstrap](#bootstrap-from-a-template-or-image) when new machines need to register without someone running a command for each one.
- **VMware environments:** Use a [VMware knife plugin](#clone-and-bootstrap-vmware-virtual-machines) to clone and bootstrap machines as part of your provisioning workflow.
- **Azure or Google Cloud:** Use a [cloud integration](#bootstrap-cloud-virtual-machines) to connect Chef Infra Client with your cloud environment.
- **Linux machines without Chef Infra Client:** Use [Agentless Mode](/client/latest/features/agentless/) to run supported recipes from another host.

If you use Chef 360 Platform, you can also [enroll nodes](/360/latest/use/operators/node_enrollment/cookbook/) for platform management.
Enrollment is separate from selecting and applying cookbooks to configure a node.

### Bootstrap an existing virtual machine

Use this method for a running Linux machine that your workstation can reach over SSH.
Configure `knife` to connect to Chef Infra Server, and upload the cookbook before you bootstrap the machine.
The SSH account needs permission to run commands with `sudo`.
To bootstrap Chef Infra Client 19 or later, use Chef Workstation 26 or later.

To install Chef Infra Client, register the node, and apply its initial run-list, run:

```shell
# Install Chef Infra Client over SSH and register the node
knife bootstrap <address> -U <username> --sudo \
  --node-name <node-name> --run-list 'recipe[<cookbook>]' \
  --chef-license-key <license-key>
```

Replace the following:

- `<address>`: the IP address or fully qualified domain name (FQDN) of the machine.
- `<username>`: the account that connects to the machine.
- `<node-name>`: a unique name for the node.
- `<cookbook>`: the cookbook that the first run applies.
- `<license-key>`: your Chef license key.

The `--sudo` option elevates privileges on the target machine.
The bootstrap operation connects over SSH, installs Chef Infra Client if needed, creates the node's credentials, and registers the node with Chef Infra Server.
It then starts a Chef Infra Client run using the specified run-list.
If you don't specify a run-list, the first run has an empty run-list.
Review the command output for the run result.

### Bootstrap from a template or image

Use an unattended bootstrap when your provisioning workflow creates machines without a workstation initiating each bootstrap.
You can include the bootstrap configuration in an image or provide it as user data.
The machine registers itself, so your workstation doesn't need SSH or WinRM access to start the bootstrap.

For the Chef Infra Server example in this section, provide each machine with:

| Item | Purpose |
| --- | --- |
| Chef Infra Client | Installed before the first run; check the licensing requirements for your installation |
| A `client.rb` file | Sets the server URL, the node name, and the validation key settings |
| A `first-boot.json` file | Sets the initial run list |
| Access to the validation key | Lets the machine register its own identity with Chef Infra Server |

Each machine needs a unique node name.
By default, Chef Infra Client uses the machine's FQDN.
The following example uses validator-based registration, which requires access to a shared validation key.
Protect that key and provide it securely rather than embedding it in a reusable image.
For interactive bootstrapping, the default [validatorless approach](/client/latest/install/bootstrap/#validatorless-bootstrapping) avoids sharing a validation key.

For example, configure `client.rb` for your Chef Infra Server organization:

```ruby
chef_server_url        'https://<server-fqdn>/organizations/<organization>'
validation_client_name '<organization>-validator'
validation_key         '/etc/chef/<organization>-validator.pem'
node_name              '<unique-node-name>'
```

Replace the placeholders with your server, organization, and unique node details.
After installing Chef Infra Client and providing `client.rb`, the validation key, and `first-boot.json`, start the initial run:

```shell
# Run Chef Infra Client with the initial run list
chef-client -j /etc/chef/first-boot.json
```

For complete Linux and Windows examples, see [Unattended bootstrapping](/client/latest/install/bootstrap/#unattended-bootstrapping).

### Clone and bootstrap VMware virtual machines

Use a knife plugin when you want to integrate Chef Infra with your VMware provisioning workflow.
Choose a plugin that supports your VMware environment:

| Plugin | Supports | Use for |
| --- | --- | --- |
| [`knife-vsphere`](https://github.com/chef-partners/knife-vsphere) | vCenter later than 5.0 | VMware compute workflows, including cloning and bootstrapping a machine |
| [`knife-vcenter`](https://github.com/chef/knife-vcenter) | vCenter 6.5 and later, using the REST API | Environments that use the vCenter Server Appliance or plan to upgrade to vCenter 6.5 or later |
| [`knife-vrealize`](https://github.com/chef-partners/knife-vrealize) | vRealize Automation and vRealize Orchestrator | Provisioning from predefined blueprints, catalogs, and workflows |

Version 7.0.0 and later of `knife-vrealize` supports vRealize Automation 8.x.
Version 6.0.3 and earlier supports vRealize Automation 7.x.

Configure the connection settings for your chosen plugin.
For example, `knife-vsphere` uses the following settings in `config.rb`:

```ruby
knife[:vsphere_host] = '<vcenter-hostname>'
knife[:vsphere_user] = '<username>'
knife[:vsphere_pass] = '<password>'
knife[:vsphere_dc] = '<datacenter>'
```

Replace the placeholders with the values for your environment and protect the configuration file because it contains credentials.
To clone a machine from a template and bootstrap it with Chef Infra Client, run:

```shell
# Clone a machine from a VMware template, then bootstrap it
knife vsphere vm clone <vm-name> --template <template-name> --bootstrap --cips dhcp
```

Replace `<vm-name>` and `<template-name>` with the names of the new machine and the source template.
To delete a machine and remove its node from Chef Infra Server, add the `-P` option to `knife vsphere vm delete`.
For the full set of plugin options, see [Chef and VMware](/client/latest/integrations/vmware/).

### Bootstrap cloud virtual machines

If you use Azure or Google Cloud, choose the integration that fits your provisioning workflow:

| Platform | Integration | What it does |
| --- | --- | --- |
| Microsoft Azure | [Azure Chef Extension](/client/latest/integrations/azure_powershell/) | Turns on Chef Infra Client on an Azure virtual machine with PowerShell cmdlets or the Azure CLI |
| Google Cloud | [`knife-google`](/client/latest/integrations/google/) | Creates, bootstraps, and manages Google Compute Engine instances |

## Configure a virtual machine with a cookbook

This example creates and tests a cookbook, uploads it to Chef Infra Server, and applies it to a Linux virtual machine.
It modifies the machine's package, login banner, and kernel settings, so review the recipe before running it on an existing machine.
If you use Chef 360 Platform DSM instead, see the [Declarative State Management overview](/360/latest/understand/dsm/) for information about storing and assigning cookbooks.

Before you begin, install [Chef Workstation](/workstation/latest/), configure `knife` to connect to Chef Infra Server, and ensure the workstation can reach the machine over SSH.
Use Chef Workstation 26 or later to bootstrap Chef Infra Client 19 or later.
Configure your cookbook path so that `knife` can find the new cookbook.

1. Generate a cookbook:

   ```shell
   # Run from the directory where you keep your cookbooks
   chef generate cookbook vm_baseline
   ```

1. Replace the contents of the `recipes/default.rb` file in the new cookbook with the following recipe.
   It installs a package, manages a file, and sets a kernel parameter:

   ```ruby
   # Install a package
   package 'curl'

   # Manage the login banner
   file '/etc/motd' do
     content "This system is managed by Chef Infra.\n"
     owner 'root'
     group 'root'
     mode '0644'
   end

   # Set a kernel parameter
   sysctl 'vm.swappiness' do
     value 10
   end
   ```

1. Configure Test Kitchen for a supported Linux test instance and add the tests you need.
   From the cookbook directory, converge the test instance and run the configured tests:

   ```shell
   # Apply the cookbook and run the configured tests
   kitchen converge
   kitchen verify
   ```

   See [Run Test Kitchen](/workstation/latest/tools/kitchen/run/) for configuration details.

1. Upload the cookbook to Chef Infra Server:

   ```shell
   # Upload the cookbook from the configured cookbook path
   knife cookbook upload vm_baseline
   ```

1. Bootstrap the machine with the cookbook in its run list:

   ```shell
   # Install Chef Infra Client, register the node, and apply the cookbook
   knife bootstrap <address> -U <username> --sudo \
     --node-name <node-name> --run-list 'recipe[vm_baseline]' \
     --chef-license-key <license-key>
   ```

   Replace `<address>`, `<username>`, `<node-name>`, and `<license-key>` with the values described in [Bootstrap an existing virtual machine](#bootstrap-an-existing-virtual-machine).
   Review the bootstrap output to confirm that the Chef Infra Client run completed successfully.

1. Confirm that the node registered and has the expected run-list:

   ```shell
   # Show the node's run list and attributes
   knife node show <node-name>
   ```

   This command shows the stored node data; it doesn't confirm that the run succeeded.
   If you use Chef Automate and have configured run reporting, the [Client Runs](/automate/client_runs/) page shows the run status and the resources that changed.

To change the configuration later, edit the cookbook, test it, and upload the new version.
Each machine applies the change on its next Chef Infra Client run.

## Keep virtual machines in the desired state

A Chef Infra Client run applies the configuration once.
To check and reapply it over time, configure a schedule for subsequent runs.
A `splay` value adds a random delay, helping prevent machines from contacting the server at the same time.

For a local installation on Linux, add one of the following resources to a recipe in the node's run-list.
Both examples use their default 30-minute schedule:

```ruby
# Run Chef Infra Client every 30 minutes with a systemd timer
chef_client_systemd_timer 'Run Chef Infra Client as a systemd timer'
```

```ruby
# Run Chef Infra Client every 30 minutes as a cron job
chef_client_cron 'Run Chef Infra Client as a cron job'
```

Apply the recipe once to create the schedule.
For options, including the interval and splay, see [`chef_client_systemd_timer`](/client/latest/resources/bundled/chef_client_systemd_timer/), [`chef_client_cron`](/client/latest/resources/bundled/chef_client_cron/), and [Run Chef Infra Client as a service](/client/latest/reference/ctl_chef_client/#run-as-a-service).
On Windows, use a scheduled task.
See [Windows configuration management](/solutions/infra_management/windows/#run-chef-infra-client-on-a-schedule).
For Agentless Mode, schedule the run on the host that connects to the target machines.

## Check virtual machines against a security baseline

To assess virtual machines against security benchmarks, see [Chef Compliance](/solutions/compliance/).

## Plan for production

Before you apply a cookbook to machines that are in service, follow these practices:

- Test a new or changed cookbook on a few machines, review the results, and then expand the rollout.
- Review what the cookbook manages before the first run on a machine that's already in service.
  The first run can change settings that differ from those specified in the cookbook.
- Give every machine a unique node name and its own client key.
  Don't copy a registered client's key into a template.
- Keep cookbooks in version control and review every change.
- Don't put passwords or keys in cookbooks.
- Keep each machine's system clock synchronized with an NTP server.

## Troubleshoot common problems

### A new machine can't register

If registration returns `401 Unauthorized`, check the machine's clock.
A drift of more than 15 minutes can cause authentication errors.
If you use validator-based registration, also check that the validation key is present and correct.

### A registered machine can't authenticate

If a previously registered machine returns `401 Unauthorized`, check the node name and client key settings.
Confirm that the local key matches the client registered with Chef Infra Server.
If you need to recreate the identity, follow your recovery procedure before deleting the local key and the node and client records, then register the node again.

### Chef Infra Server denies a request

If a run returns `403 Forbidden`, check the client's permissions on Chef Infra Server.
Run Chef Infra Client with the `-l debug` option to identify the request, then grant the required permission.

### Bootstrap can't connect to the machine

If `knife bootstrap` can't connect, check network access to the machine's SSH port and verify the account and credentials.
Test the SSH connection from your workstation before retrying.

### Two machines appear as one node

Check whether a cloned machine inherited the template's node name or client key.
Give each machine a unique node name and client identity.

For more detail, see [Troubleshooting](/client/latest/troubleshooting/).

## Limitations

- Chef Infra manages the guest operating system and what runs on it.
  It doesn't create, size, or delete machines, and it doesn't manage hypervisor settings.
  Use your hypervisor's tooling or one of the knife plugins for those tasks.
- [Agentless Mode](/client/latest/features/agentless/) runs only on Linux nodes and supports the SSH protocol.
- Each knife plugin supports specific platform versions.
  Check the plugin's documentation before you plan around it.

## Related resources

- [Chef Infrastructure Management](/solutions/infra_management/)
- [Windows configuration management](/solutions/infra_management/windows/)
- [Chef and VMware](/client/latest/integrations/vmware/)
- [Bootstrap a node with Chef Infra](/client/latest/install/bootstrap/)
- [Chef Infra Client resources](/client/latest/resources/)
- [Troubleshooting](/client/latest/troubleshooting/)
