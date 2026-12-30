+++
title = "Windows configuration management"
draft = false
gh_repo = "chef-web-docs"

[menu.overview]
  identifier = "overview/solutions/infra_management/windows"
  parent = "overview/solutions/infra_management"
  title = "Windows configuration management"
  weight = 20
+++

Chef Infra Client helps you configure and maintain Windows servers and workstations.
You define settings in cookbooks, such as which software to install or which services to run.
Each time Chef Infra Client runs, it checks those settings and makes changes where needed.

This page covers how to install Chef Infra Client and manage Windows nodes.
For an overview of the solution, see [Chef Infrastructure Management](/solutions/infra_management/).

## When to use Chef Infra for Windows

Use Chef Infra when you need to configure multiple Windows machines consistently.
For example, you can use the same cookbook to install IIS and configure firewall rules on a group of web servers.
Test cookbook changes before rolling them out to your nodes.

If you already use PowerShell scripts or Desired State Configuration (DSC), you can run them from a cookbook.
You can also use built-in Chef resources to manage Windows settings directly.

## How Chef Infra manages Windows nodes

You can develop and test cookbooks with Chef Workstation and store them in Chef Infra Server or Chef 360 Platform Declarative State Management (DSM).
A Policyfile or run-list selects the recipes for a node.
Chef Infra Client runs on the Windows node and applies those recipes.
You can schedule runs to check the configuration over time.
If you use Chef Automate and configure reporting, you can review results on the [Client Runs](/automate/client_runs/) page.

## Before you begin

To write and test cookbooks or run `knife` commands, install [Chef Workstation](/workstation/latest/) on your workstation.
To bootstrap Chef Infra Client 19 or later, use Chef Workstation 26 or later.
Check the [Chef Infra Client licensing requirements](/client/latest/license/) for your installation and workflow.

Each Windows node that runs Chef Infra Client needs:

- A [supported Windows version](/platforms/#chef-infra-client).
- At least 512 MB of RAM during a Chef Infra Client run, at least 2.1 GB for the binaries, and cache space for downloaded cookbooks and packages.
  See [Chef Infra Client system requirements](/client/latest/install/system_requirements/).
- Network access to Chef Infra Server or Chef 360 Platform DSM, if you use either to distribute configuration.
- Administrator privileges for recipes that require elevation.
- A synchronized system clock, particularly when authenticating with Chef Infra Server.

To bootstrap over Windows Remote Management (WinRM), your workstation also needs network access to the configured WinRM port and credentials for the node.
Knife supports NT LAN Manager (NTLM) and Kerberos authentication for WinRM.

## Install Chef Infra Client on Windows nodes

Choose a method that fits how you provision and manage your Windows nodes:

- **Existing nodes:** [Bootstrap over WinRM](#bootstrap-a-windows-node) from your workstation to install Chef Infra Client and register the node.
- **Automatically provisioned nodes:** Use an [unattended bootstrap](#bootstrap-without-winrm) when nodes need to register as part of their startup process.
- **Manual or image-based installation:** Install the Microsoft Installer Package (MSI) from [Chef Downloads](https://www.chef.io/downloads) on a node or include it in an image.
  Installation alone doesn't register the node with Chef Infra Server.
- **Existing deployment tools:** Use a Windows management process such as System Center to distribute the installation package.

[Chef Infra Client Agentless Mode](/client/latest/features/agentless/) supports Linux targets; use a local Chef Infra Client installation for the Windows workflows on this page.

### Bootstrap a Windows node

Use this method for a Windows node that your workstation can reach over WinRM.
Configure `knife` to connect to Chef Infra Server and upload the cookbook before bootstrapping.
The example uses a WinRM HTTPS listener and an account with administrator privileges on the node.
Configure the workstation to trust the listener's certificate.
To install Chef Infra Client, register the node, and apply the initial run-list, run:

```shell
# Bootstrap a Windows node over WinRM with a run list
knife bootstrap <address> -o winrm --winrm-ssl -U <username> -P '<password>' \
  --node-name <node-name> --run-list 'recipe[<cookbook>]'
```

Replace the following:

- `<address>`: the IP address or fully qualified domain name (FQDN) of the node.
- `<username>` and `<password>`: credentials for an account with administrator privileges on the node.
- `<node-name>`: a unique name for the node.
- `<cookbook>`: the cookbook that the first run applies.

Knife connects to the node, installs Chef Infra Client if needed, registers the node, and starts a run with the specified run-list.
Review the command output for the run result.
To assign a Policyfile instead, replace `--run-list` with `--policy-name <policy-name> --policy-group <policy-group>`.

> **Note:** Supplying a password on the command line can expose it in shell history or process information.
> Follow your organization's practices for handling credentials.
> Check the [Chef license key guidance](/licensing/license_key/) for software downloads.

### Bootstrap without WinRM

Use an unattended bootstrap when your provisioning workflow creates Windows nodes without a workstation initiating each bootstrap.
The workflow installs Chef Infra Client, provides `first-boot.json` and `client.rb`, and starts the initial run.
Each node needs a unique node name and its own client identity.
The validator-based example in the linked guide also requires access to a shared validation key.
Protect that key and provide it securely rather than embedding it in a reusable image.
The default [validatorless approach](/client/latest/install/bootstrap/#validatorless-bootstrapping) is available when bootstrapping from a workstation.

For example, the following PowerShell excerpt installs an MSI already present at `C:\chef-client.msi` and configures a scheduled task:

```powershell
# Install Chef Infra Client and configure it as a scheduled task
Start-Process msiexec.exe -ArgumentList @(
  '/qn',
  '/lv C:\Windows\Temp\chef-log.txt',
  '/i C:\chef-client.msi',
  'ADDLOCAL="ChefClientFeature,ChefSchTaskFeature,ChefPSModuleFeature"'
) -Wait
```

This excerpt doesn't download the MSI, create the configuration files, or register the node.
For a complete example, see [Unattended bootstrapping](/client/latest/install/bootstrap/#unattended-bootstrapping).

### Run Chef Infra Client on a schedule

Schedule Chef Infra Client runs to check and reapply the node's configuration over time.
Choose how to create the scheduled task:

- **During MSI installation:** Include `ChefSchTaskFeature` in the `ADDLOCAL` parameter.
  Use `ChefClientFeature` to install Chef Infra Client and `ChefPSModuleFeature` if you also want the Chef PowerShell module.
  See [Install Chef Infra Client on Windows nodes](/client/latest/integrations/install_windows/) for an MSI example.
- **From a cookbook:** Add the [`chef_client_scheduled_task`](/client/latest/resources/bundled/chef_client_scheduled_task/) resource to a recipe in the node's run-list.
  Apply the recipe once to create the task.

For example, the following resource creates a task using the default 30-minute schedule:

```ruby
# Run Chef Infra Client every 30 minutes as a scheduled task
chef_client_scheduled_task 'Run Chef Infra Client as a scheduled task'
```

Before applying the recipe, check that the resource's default `chef_binary_path` matches your installation.
Set the property explicitly if the executable is in a different location.
To change the schedule, set `frequency` and `start_time`.
For example, `frequency 'daily'` and `start_time '01:00'` schedule a daily run at 01:00.
The `splay` setting can add a delay.

By default, the resource writes to `client.log` in `C:\chef\log`.
An MSI-configured task can use a different log location, so check the task configuration when troubleshooting.

> **Note:** The `--daemonize` option isn't available on Windows.
> To run Chef Infra Client as a Windows service, use the `chef-client::service` recipe in the [`chef-client` cookbook](https://supermarket.chef.io/cookbooks/chef-client).

## What you can manage

Chef Infra Client provides Windows-specific resources and cross-platform resources that you can use in your cookbooks.
Choose resources based on the settings you need to manage, and check each resource's documentation for its properties and platform requirements.

### Windows-specific resources

Use these resources to manage Windows settings:

- **Roles and features:** Use [`windows_feature`](/client/latest/resources/bundled/windows_feature/), [`windows_feature_dism`](/client/latest/resources/bundled/windows_feature_dism/), or [`windows_feature_powershell`](/client/latest/resources/bundled/windows_feature_powershell/).
- **Registry and environment:** Use [`registry_key`](/client/latest/resources/bundled/registry_key/), [`windows_env`](/client/latest/resources/bundled/windows_env/), and [`windows_path`](/client/latest/resources/bundled/windows_path/).
- **Services and tasks:** Use [`windows_service`](/client/latest/resources/bundled/windows_service/), [`windows_task`](/client/latest/resources/bundled/windows_task/), and [`windows_auto_run`](/client/latest/resources/bundled/windows_auto_run/).
- **Packages and updates:** Choose from [`windows_package`](/client/latest/resources/bundled/windows_package/), [`msu_package`](/client/latest/resources/bundled/msu_package/), [`cab_package`](/client/latest/resources/bundled/cab_package/), [`chocolatey_package`](/client/latest/resources/bundled/chocolatey_package/), and [`powershell_package`](/client/latest/resources/bundled/powershell_package/).
- **PowerShell and DSC:** Use [`powershell_script`](/client/latest/resources/bundled/powershell_script/), [`dsc_resource`](/client/latest/resources/bundled/dsc_resource/), or [`dsc_script`](/client/latest/resources/bundled/dsc_script/) to incorporate existing scripts and configurations.
- **Security settings:** Use [`windows_firewall_rule`](/client/latest/resources/bundled/windows_firewall_rule/) and [`windows_firewall_profile`](/client/latest/resources/bundled/windows_firewall_profile/) for firewall rules and profiles.
  Other resources include [`windows_security_policy`](/client/latest/resources/bundled/windows_security_policy/), [`windows_audit_policy`](/client/latest/resources/bundled/windows_audit_policy/), [`windows_user_privilege`](/client/latest/resources/bundled/windows_user_privilege/), [`windows_certificate`](/client/latest/resources/bundled/windows_certificate/), [`windows_uac`](/client/latest/resources/bundled/windows_uac/), and [`windows_defender`](/client/latest/resources/bundled/windows_defender/).
- **Domain and network services:** Use [`windows_ad_join`](/client/latest/resources/bundled/windows_ad_join/), [`windows_workgroup`](/client/latest/resources/bundled/windows_workgroup/), [`windows_dns_zone`](/client/latest/resources/bundled/windows_dns_zone/), [`windows_dns_record`](/client/latest/resources/bundled/windows_dns_record/), [`windows_share`](/client/latest/resources/bundled/windows_share/), and [`windows_printer`](/client/latest/resources/bundled/windows_printer/).

For the complete list, see the [Chef Infra Client resource reference](/client/latest/resources/).

### Resources shared with other platforms

You can also use core resources on Windows, including `cookbook_file`, `directory`, `execute`, `file`, `group`, `http_request`, `link`, `mount`, `package`, `remote_directory`, `remote_file`, `ruby_block`, `service`, `template`, and `user`.
These resources can use platform-specific providers and options, so check the resource reference when adapting a recipe from another platform.
For example, `cookbook_file`, `file`, `remote_file`, and `template` support the Windows properties `inherits`, `mode`, and `rights` for file inheritance, octal modes, and access control lists (ACLs).

### Chef-maintained cookbooks

These cookbooks provide resources for specific Windows workloads.
Review each cookbook's documentation and compatibility requirements before using it:

- [`iis`](https://github.com/chef-cookbooks/iis) installs and configures Internet Information Services (IIS).
- [`iis_urlrewrite`](https://github.com/chef-cookbooks/iis_urlrewrite) installs the IIS URL Rewrite 2.0 extension.
- [`powershell`](https://github.com/chef-cookbooks/powershell) installs and configures PowerShell.
- [`vcruntime`](https://github.com/chef-cookbooks/vcruntime) installs Microsoft Visual C++ runtimes.
- [`mingw`](https://github.com/chef-cookbooks/mingw) installs MSYS and MinGW compiler toolchains.
- [`webpi`](https://github.com/chef-cookbooks/webpi) runs the Microsoft Web Platform Installer.

## Configure a Windows node with a cookbook

This example creates and tests a cookbook, uploads it to Chef Infra Server, and applies it to a Windows node.
The recipe installs the Internet Information Services (IIS) role and a package, opens a firewall port, and sets a registry value.
Review these changes before applying the cookbook to a node in service.
If you use Chef 360 Platform DSM instead, see the [Declarative State Management overview](/360/latest/understand/dsm/) for information about storing and assigning cookbooks.

Before you begin, install [Chef Workstation](/workstation/latest/), configure `knife` to connect to Chef Infra Server, and ensure the workstation can reach the node over WinRM HTTPS.
Use Chef Workstation 26 or later to bootstrap Chef Infra Client 19 or later.
Configure your cookbook path so that `knife` can find the new cookbook.

1. Generate a cookbook:

   ```shell
   # Run from the directory where you keep your cookbooks
   chef generate cookbook win_web
   ```

1. Replace the contents of the `recipes/default.rb` file in the new cookbook with the following recipe:

   ```ruby
   # Install the IIS role and its management tools
   windows_feature 'Web-Server' do
     action :install
     management_tools true
     install_method :windows_feature_powershell
   end

   # Allow inbound HTTP traffic on port 80
   windows_firewall_rule 'IIS' do
     local_port '80'
     protocol 'TCP'
     firewall_action :allow
   end

   # Install a package from an MSI and verify the download
   windows_package '<package-name>' do
     source 'https://<artifact-server>/<package>.msi'
     checksum '<sha256-checksum>'
   end

   # Set a registry value, creating the key if it doesn't exist
   registry_key 'HKEY_LOCAL_MACHINE\SOFTWARE\Example' do
     values [{
       name: 'Environment',
       type: :string,
       data: 'production'
     }]
     recursive true
     action :create
   end
   ```

   Replace `<package-name>`, `<artifact-server>`, `<package>`, and `<sha256-checksum>` with the values for the package you deploy.

1. Configure Test Kitchen for a supported Windows test instance and add the tests you need.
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
   knife cookbook upload win_web
   ```

1. Bootstrap the node with the cookbook in its run list:

   ```shell
   # Install Chef Infra Client, register the node, and apply the cookbook
   knife bootstrap <address> -o winrm --winrm-ssl -U <username> -P '<password>' \
     --node-name <node-name> --run-list 'recipe[win_web]'
   ```

   Replace the placeholders with the values described in [Bootstrap a Windows node](#bootstrap-a-windows-node).
   Review the bootstrap output to confirm that the Chef Infra Client run completed successfully.
   Supplying a password on the command line can expose it in shell history or process information.

1. Confirm that the node registered and has the expected run-list:

   ```shell
   # Show the node's run list and attributes
   knife node show <node-name>
   ```

   This command shows the stored node data; it doesn't confirm that the run succeeded.
   If you use Chef Automate and have configured run reporting, the [Client Runs](/automate/client_runs/) page shows the run status and the resources that changed.

To change the configuration later, edit the cookbook, test it, and upload the new version.
The node applies the change on its next Chef Infra Client run.

## Run PowerShell and Desired State Configuration

If you already have PowerShell scripts or DSC resources, run them from a recipe.
Prefer a built-in resource when one exists, because built-in resources check the current state for you.
When you do run a script, add a guard so it runs only when work remains.

The [`powershell_script`](/client/latest/resources/bundled/powershell_script/) resource runs PowerShell code and accepts `not_if` and `only_if` guards:

```ruby
# Create a directory only if it doesn't exist
powershell_script 'create-app-directory' do
  code 'New-Item -ItemType Directory -Path C:\app'
  not_if 'Test-Path C:\app'
end
```

The [`dsc_resource`](/client/latest/resources/bundled/dsc_resource/) resource runs a single DSC resource.
To run a DSC configuration script, use [`dsc_script`](/client/latest/resources/bundled/dsc_script/).

```ruby
# Create a local group with a DSC resource
dsc_resource 'demogroupadd' do
  resource :group
  property :groupname, 'demo1'
  property :ensure, 'present'
end
```

## Handle reboots

Some changes, such as installing a Windows feature, need a reboot to finish.
Use the [`reboot`](/client/latest/resources/bundled/reboot/) resource to request one without stopping the run.
The following example requests a reboot at the end of a successful run when Chef Infra Client changes the IIS feature.
Schedule changes that can restart a node during an appropriate maintenance window.

```ruby
# Define a reboot that runs only when requested
reboot 'app_requires_reboot' do
  action :nothing
  reason 'Need to reboot when the run completes successfully.'
  delay_mins 5
end

# Request a reboot when the feature changes
windows_feature 'Web-Server' do
  action :install
  notifies :request_reboot, 'reboot[app_requires_reboot]', :immediately
end
```

## Check Windows nodes against a security benchmark

For benchmark coverage, see [Windows Server](/solutions/compliance/operating_systems/) and [Windows desktop](/solutions/compliance/desktop_client/) in Chef Compliance.

## Plan for production

Windows has a few behaviors that you should plan for before you apply a cookbook to nodes that are in service:

- **Run with administrator privileges.**
  Without them, a run that needs elevation can appear to succeed but make no changes.
  To fail the run instead, use the `--fatal-windows-admin-check` (`-A`) option.
- **Avoid spaces in directory paths.**
  Chef commands can fail against a directory with a space in its name, such as `C:\Users\User Name`.
- **Keep top-level directory names short.**
  Windows returns errors when path names get too long, so use a short top-level directory such as `C:\chef`.
- **Check the `PATH` variable.**
  The installer adds the Chef Infra Client directories to the system `PATH`, and Chef Infra Client doesn't run correctly without them.
- **Set proxy variables in lowercase.**
  If your nodes use a proxy, set `http_proxy` and `https_proxy` as system environment variables.
- **Review what the cookbook manages.**
  The first run on a node that's already in service can change settings that differ from those specified in the cookbook.
- **Protect credentials.**
  Don't put passwords in cookbooks, and don't store them in recipes in version control.
  Use WinRM over SSL or Kerberos when you bootstrap.
- **Test before you expand.**
  Apply a new or changed cookbook to a few nodes, review what changed, then expand.

## Troubleshoot common problems

### A run reports success but settings haven't changed

Check whether Chef Infra Client ran with the administrator privileges required by the recipe.
Run it as an administrator, or use the `-A` option to make the run fail when the required privileges are missing.

### Bootstrap can't connect to the node

If `knife bootstrap` can't connect, check that WinRM is running, the firewall allows the configured port, and the credentials and authentication method are correct.
Knife supports NTLM and Kerberos for WinRM.

### A node can't register

If registration returns `401 Unauthorized`, check the node's clock.
A drift of more than 15 minutes can cause authentication errors.
If you use validator-based registration, also check that the validation key is present and correct.

### Commands fail in a directory

Check whether the path contains spaces.
Some Chef commands can fail when a directory name contains a space; try a path without spaces.

### Chef Infra Client isn't found

If the `chef-client` command isn't found, check that the Chef Infra Client directories are in the system `PATH`.
Add them if needed, or reinstall Chef Infra Client from the MSI.

### A node can't reach the server through a proxy

Check that you set the `http_proxy` and `https_proxy` system environment variables in lowercase with the appropriate values.

For more detail, see [Troubleshooting](/client/latest/troubleshooting/).

## Related resources

- [Chef Infrastructure Management](/solutions/infra_management/)
- [Virtual machine configuration management](/solutions/infra_management/virtual_machines/)
- [Chef for Windows](/client/latest/integrations/windows/)
- [Install Chef Infra Client on Windows nodes](/client/latest/integrations/install_windows/)
- [Bootstrap a node with Chef Infra](/client/latest/install/bootstrap/)
- [Chef Infra Client resources](/client/latest/resources/)
- [Troubleshooting](/client/latest/troubleshooting/)
