+++
title = "The Chef way of on-prem configuration management"
description = "Keep the packages, services, SSH settings, and kernel parameters of servers in your own data center consistent with Chef: write the baseline as a cookbook, correct drift, and give each server group its own settings."
draft = false
gh_repo = "chef-web-docs"

[menu.overview]
  identifier = "overview/solutions/infra_management/on_prem_config"
  parent = "overview/solutions/infra_management"
  title = "On-prem configuration management"
  weight = 35
+++

<!-- cspell:ignore chrony iburst maxauthtries passwordauthentication permitrootlogin sshd somaxconn sysctl syncookies -->

Two servers in the same rack, built the same way, stop matching within weeks.
One administrator tightens the SSH settings on one machine and forgets the others.
A kernel parameter is changed during an outage and never changed back.
A new server is built from last year's notes, and the difference only shows up when something fails on that one machine.
As the number of servers you run grows, you can't keep them aligned by logging in to each one.

With Chef, you describe how a server should be configured in a cookbook.
Chef Infra Client runs on each server, compares the server with the cookbook, and changes only what's different.
A setting that someone changed by hand is put back at the next run, and every run reports what it changed.

This page builds a small cookbook, `onprem_baseline`, that sets up time synchronization with chrony, applies SSH settings, and sets kernel parameters on Ubuntu servers.
You'll converge a server, correct a manual change, and give a group of servers their own NTP servers.
The cookbook configures the operating system of servers you already run.
It doesn't provision hardware or install operating systems.

## Before you begin

You need:

- [Chef Workstation](/workstation/latest/install/), where you write the cookbook.
  It includes the `chef` command.
- An Ubuntu 22.04 or later server where you have `sudo`, that's running the OpenSSH server (most Ubuntu servers are), and that has [Chef Infra Client 19](/client/latest/install/) installed and licensed.
  See [Apply a license in Chef Infra Client](/client/latest/license/) for the license steps.
  The example changes SSH settings, restarts services, and writes files under `/etc`, so don't run it on a production server.

The output on this page comes from Chef Infra Client 19.4.46 on Ubuntu 24.04, in a container that runs systemd, not on a physical server.
The `chef` commands ran in Chef Workstation 25.14.2.
Output from a later release, another Ubuntu version, or a physical server can differ.

## Write the cookbook

To create a cookbook that describes the baseline, follow these steps on your workstation:

1. Create a repository and a cookbook inside it:

   ```shell
   chef generate repo chef-repo
   cd chef-repo
   chef generate cookbook cookbooks/onprem_baseline
   ```

   The cookbook contains `recipes/default.rb`, `metadata.rb`, `Policyfile.rb`, and a `kitchen.yml` for testing.
   See [cookbooks](/client/latest/cookbooks/) for what each part is for.

1. Create `cookbooks/onprem_baseline/attributes/default.rb`.
   The attributes keep the values out of the recipe, so a group of servers can change them without changing the logic:

   ```ruby
   default['onprem_baseline']['ntp_servers'] = %w(
     0.pool.ntp.org
     1.pool.ntp.org
     2.pool.ntp.org
     3.pool.ntp.org
   )

   default['onprem_baseline']['ssh_config'] = {
     'PermitRootLogin' => 'no',
     'PasswordAuthentication' => 'no',
     'MaxAuthTries' => '3',
     'LogLevel' => 'VERBOSE',
   }

   default['onprem_baseline']['kernel_params'] = {
     'net.ipv4.tcp_syncookies' => '1',
     'net.ipv4.tcp_max_syn_backlog' => '2048',
     'net.core.somaxconn' => '8192',
   }
   ```

1. Replace `cookbooks/onprem_baseline/recipes/default.rb` with:

   ```ruby
   package 'chrony'

   directory '/etc/chrony/conf.d' do
     mode '0755'
   end

   file '/etc/chrony/conf.d/onprem-baseline.conf' do
     content node['onprem_baseline']['ntp_servers'].map { |server| "server #{server} iburst\n" }.join
     notifies :restart, 'service[chrony]'
   end

   service 'chrony' do
     action %i(enable start)
   end

   file '/etc/ssh/sshd_config.d/00-onprem-baseline.conf' do
     content node['onprem_baseline']['ssh_config'].map { |key, value| "#{key} #{value}\n" }.join
     notifies :run, 'execute[validate-sshd-config]', :immediately
     notifies :restart, 'service[ssh]'
   end

   execute 'validate-sshd-config' do
     command 'sshd -t'
     action :nothing
   end

   service 'ssh' do
     action %i(enable start)
   end

   node['onprem_baseline']['kernel_params'].each do |name, setting|
     sysctl name do
       value setting
     end
   end
   ```

   Each block is a [resource](/client/latest/resources/bundled/) that states what should be true, such as a package being installed or a service running.
   The two `file` resources write drop-in configuration files, so Chef owns small files and leaves the main `chrony.conf` and `sshd_config` alone.
   Ubuntu's `chrony.conf` reads the files in `/etc/chrony/conf.d`, and its `sshd_config` includes the files in `/etc/ssh/sshd_config.d` near the top.
   The `00-` prefix makes the SSH file load before files with later names.

   Each `file` resource notifies the service that reads it, so a service restarts only when its file changed.
   Before `sshd` restarts, the `execute` resource runs `sshd -t` to check the configuration, and the run stops with an error if the check fails.
   The loop gives each [`sysctl`](/client/latest/resources/bundled/sysctl/) resource its own value.
   The block variable is `setting` and not `value`, because inside a resource block `value` refers to the resource's own property.

1. Replace `cookbooks/onprem_baseline/metadata.rb`:

   ```ruby
   name 'onprem_baseline'
   description 'Manage on-premises server baseline configuration'
   license 'Apache-2.0'
   version '0.1.0'
   chef_version '>= 19.0'

   supports 'ubuntu', '>= 22.04'
   ```

   The recipe is for Ubuntu.
   Other distributions use different file paths and service names, such as `/etc/chrony.conf` and `sshd` on Red Hat Enterprise Linux, so `metadata.rb` lists only Ubuntu.

{{< warning >}}

This example turns off root login and password authentication over SSH.
A server with no SSH key for your user is unreachable after the next run.
Confirm that key-based login works before you converge a server, and keep a second session open while you test.

{{< /warning >}}

## Converge a server and correct drift

Copy the `chef-repo` directory to your Ubuntu server.
To see Chef Infra Client apply the cookbook and then undo manual changes, follow these steps from the `chef-repo` directory on the server:

1. Run the recipe in local mode, which runs the cookbook from your repository without a Chef server:

   ```shell
   sudo chef-client -z -o 'recipe[onprem_baseline]'
   ```

   The `-o` option runs only that recipe and doesn't save the node, which is why the run warns that it skipped the final node save.
   On a new server, Chef Infra Client installs `chrony`, writes the two configuration files, sets the kernel parameters, and restarts the services that read the changed files:

   ```text
   Converging 10 resources
   Recipe: onprem_baseline::default
     * apt_package[chrony] action install
       - install version 4.5-1ubuntu4.2 of package chrony
     * directory[/etc/chrony/conf.d] action create (up to date)
     * file[/etc/chrony/conf.d/onprem-baseline.conf] action create
       - create new file /etc/chrony/conf.d/onprem-baseline.conf
       - update content in file /etc/chrony/conf.d/onprem-baseline.conf from none to b5c669
       --- /etc/chrony/conf.d/onprem-baseline.conf	2026-12-30 07:39:59.820688010 +0000
       +++ /etc/chrony/conf.d/.chef-onprem-baseline20261230-830-rwkfb0.conf	2026-12-30 07:39:59.820688010 +0000
       @@ -0,0 +1,4 @@
       +server 0.pool.ntp.org iburst
       +server 1.pool.ntp.org iburst
       +server 2.pool.ntp.org iburst
       +server 3.pool.ntp.org iburst
     * service[chrony] action enable (up to date)
     * service[chrony] action start
       - start service service[chrony]
     * file[/etc/ssh/sshd_config.d/00-onprem-baseline.conf] action create
       - create new file /etc/ssh/sshd_config.d/00-onprem-baseline.conf
       - update content in file /etc/ssh/sshd_config.d/00-onprem-baseline.conf from none to 9e8359
       --- /etc/ssh/sshd_config.d/00-onprem-baseline.conf	2026-12-30 07:39:59.876688010 +0000
       +++ /etc/ssh/sshd_config.d/.chef-00-onprem-baseline20261230-830-fs88pu.conf	2026-12-30 07:39:59.876688010 +0000
       @@ -0,0 +1,4 @@
       +PermitRootLogin no
       +PasswordAuthentication no
       +MaxAuthTries 3
       +LogLevel VERBOSE
     * execute[validate-sshd-config] action run
       - execute sshd -t
     * execute[validate-sshd-config] action nothing (skipped due to action :nothing)
     * service[ssh] action enable (up to date)
     * service[ssh] action start (up to date)
     * sysctl[net.ipv4.tcp_syncookies] action apply
       * directory[/etc/sysctl.d] action create (up to date)
       * file[/etc/sysctl.d/99-chef-net.ipv4.tcp_syncookies.conf] action create
         - create new file /etc/sysctl.d/99-chef-net.ipv4.tcp_syncookies.conf
         - update content in file /etc/sysctl.d/99-chef-net.ipv4.tcp_syncookies.conf from none to 16a892
         --- /etc/sysctl.d/99-chef-net.ipv4.tcp_syncookies.conf	2026-12-30 07:39:59.914688010 +0000
         +++ /etc/sysctl.d/.chef-99-chef-net20261230-830-ucn5rh.ipv4.tcp_syncookies.conf	2026-12-30 07:39:59.914688010 +0000
         @@ -0,0 +1 @@
         +net.ipv4.tcp_syncookies = 1
       * execute[Load sysctl values] action run
         - execute sysctl --system
       - create net.ipv4.tcp_syncookies
       -   set value    to "1"
       -   set conf_dir to "/etc/sysctl.d" (default value)
     * sysctl[net.ipv4.tcp_max_syn_backlog] action apply
       * directory[/etc/sysctl.d] action create (up to date)
       * file[/etc/sysctl.d/99-chef-net.ipv4.tcp_max_syn_backlog.conf] action create
         - create new file /etc/sysctl.d/99-chef-net.ipv4.tcp_max_syn_backlog.conf
         - update content in file /etc/sysctl.d/99-chef-net.ipv4.tcp_max_syn_backlog.conf from none to 1b0712
         --- /etc/sysctl.d/99-chef-net.ipv4.tcp_max_syn_backlog.conf	2026-12-30 07:39:59.930688010 +0000
         +++ /etc/sysctl.d/.chef-99-chef-net20261230-830-ha6pnf.ipv4.tcp_max_syn_backlog.conf	2026-12-30 07:39:59.930688010 +0000
         @@ -0,0 +1 @@
         +net.ipv4.tcp_max_syn_backlog = 2048
       * execute[Load sysctl values] action run
         - execute sysctl --system
       - create net.ipv4.tcp_max_syn_backlog
       -   set value    to "2048"
       -   set conf_dir to "/etc/sysctl.d" (default value)
     * sysctl[net.core.somaxconn] action apply
       * directory[/etc/sysctl.d] action create (up to date)
       * file[/etc/sysctl.d/99-chef-net.core.somaxconn.conf] action create
         - create new file /etc/sysctl.d/99-chef-net.core.somaxconn.conf
         - update content in file /etc/sysctl.d/99-chef-net.core.somaxconn.conf from none to 59259e
         --- /etc/sysctl.d/99-chef-net.core.somaxconn.conf	2026-12-30 07:39:59.958688010 +0000
         +++ /etc/sysctl.d/.chef-99-chef-net20261230-830-q9ky2x.core.somaxconn.conf	2026-12-30 07:39:59.958688010 +0000
         @@ -0,0 +1 @@
         +net.core.somaxconn = 8192
       * execute[Load sysctl values] action run
         - execute sysctl --system
       - create net.core.somaxconn
       -   set value    to "8192"
       -   set conf_dir to "/etc/sysctl.d" (default value)
     * service[chrony] action restart
       - restart service service[chrony]
     * service[ssh] action restart
       - restart service service[ssh]
   [2026-12-30T07:40:00+00:00] WARN: Skipping final node save because override_runlist was given

   Running handlers:
   Running handlers complete
   Infra Phase complete, 16/24 resources updated in 06 seconds
   ```

   The output starts with `Converging 10 resources` because the recipe declares ten resources.
   The summary counts more, because it includes the resources that `sysctl` runs for itself, such as the file in `/etc/sysctl.d` and the command that loads it.
   Chef Infra Client also prints its version and some startup messages before `Converging`, which this page leaves out, and your checksums and timings differ.

1. Check the result.
   Before the run, `sshd -T` reported `maxauthtries 6`, `permitrootlogin without-password`, `passwordauthentication yes`, and `loglevel INFO`, and `net.ipv4.tcp_max_syn_backlog` was 512.

   ```shell
   sudo sshd -T | grep -iE '^(permitrootlogin|passwordauthentication|maxauthtries|loglevel) '
   sysctl net.ipv4.tcp_syncookies net.ipv4.tcp_max_syn_backlog net.core.somaxconn
   cat /etc/chrony/conf.d/onprem-baseline.conf
   ```

   The server now reports the values from the cookbook:

   ```text
   maxauthtries 3
   permitrootlogin no
   passwordauthentication no
   loglevel VERBOSE
   net.ipv4.tcp_syncookies = 1
   net.ipv4.tcp_max_syn_backlog = 2048
   net.core.somaxconn = 8192
   server 0.pool.ntp.org iburst
   server 1.pool.ntp.org iburst
   server 2.pool.ntp.org iburst
   server 3.pool.ntp.org iburst
   ```

1. Run the recipe again:

   ```shell
   sudo chef-client -z -o 'recipe[onprem_baseline]'
   ```

   Nothing has drifted, so nothing changes.

   ```text
   Converging 10 resources
   Recipe: onprem_baseline::default
     * apt_package[chrony] action install (up to date)
     * directory[/etc/chrony/conf.d] action create (up to date)
     * file[/etc/chrony/conf.d/onprem-baseline.conf] action create (up to date)
     * service[chrony] action enable (up to date)
     * service[chrony] action start (up to date)
     * file[/etc/ssh/sshd_config.d/00-onprem-baseline.conf] action create (up to date)
     * execute[validate-sshd-config] action nothing (skipped due to action :nothing)
     * service[ssh] action enable (up to date)
     * service[ssh] action start (up to date)
     * sysctl[net.ipv4.tcp_syncookies] action apply (up to date)
     * sysctl[net.ipv4.tcp_max_syn_backlog] action apply (up to date)
     * sysctl[net.core.somaxconn] action apply (up to date)
   [2026-12-30T07:40:02+00:00] WARN: Skipping final node save because override_runlist was given

   Running handlers:
   Running handlers complete
   Infra Phase complete, 0/12 resources updated in 00 seconds
   ```

   Running Chef Infra Client again on a server that already matches changes nothing, so you can run it on a schedule.

1. Change two settings by hand, as an administrator might during an incident:

   ```shell
   sudo sed -i 's/MaxAuthTries 3/MaxAuthTries 5/' /etc/ssh/sshd_config.d/00-onprem-baseline.conf
   sudo sysctl -w net.core.somaxconn=1024
   grep MaxAuthTries /etc/ssh/sshd_config.d/00-onprem-baseline.conf
   sysctl net.core.somaxconn
   ```

   ```text
   net.core.somaxconn = 1024
   MaxAuthTries 5
   net.core.somaxconn = 1024
   ```

1. Run the recipe again:

   ```shell
   sudo chef-client -z -o 'recipe[onprem_baseline]'
   ```

   Chef Infra Client finds both differences and reverts them.
   For the file, it shows the line it changed, runs the `sshd -t` check, and restarts `ssh`.
   For the kernel parameter, it sets the value again:

   ```text
   Converging 10 resources
   Recipe: onprem_baseline::default
     * apt_package[chrony] action install (up to date)
     * directory[/etc/chrony/conf.d] action create (up to date)
     * file[/etc/chrony/conf.d/onprem-baseline.conf] action create (up to date)
     * service[chrony] action enable (up to date)
     * service[chrony] action start (up to date)
     * file[/etc/ssh/sshd_config.d/00-onprem-baseline.conf] action create
       - update content in file /etc/ssh/sshd_config.d/00-onprem-baseline.conf from 0a803d to 9e8359
       --- /etc/ssh/sshd_config.d/00-onprem-baseline.conf	2026-12-30 07:41:02.056189302 +0000
       +++ /etc/ssh/sshd_config.d/.chef-00-onprem-baseline20261230-1918-n7rthj.conf	2026-12-30 07:41:04.178068012 +0000
       @@ -1,4 +1,4 @@
        PermitRootLogin no
        PasswordAuthentication no
       -MaxAuthTries 5
       +MaxAuthTries 3
        LogLevel VERBOSE
     * execute[validate-sshd-config] action run
       - execute sshd -t
     * execute[validate-sshd-config] action nothing (skipped due to action :nothing)
     * service[ssh] action enable (up to date)
     * service[ssh] action start (up to date)
     * sysctl[net.ipv4.tcp_syncookies] action apply (up to date)
     * sysctl[net.ipv4.tcp_max_syn_backlog] action apply (up to date)
     * sysctl[net.core.somaxconn] action apply
       * directory[/etc/sysctl.d] action create (up to date)
       * file[/etc/sysctl.d/99-chef-net.core.somaxconn.conf] action create (up to date)
       * execute[Load sysctl values] action run
         - execute sysctl --system
       - create net.core.somaxconn
       -   set value    to "8192"
       -   set conf_dir to "/etc/sysctl.d" (default value)
     * service[ssh] action restart
       - restart service service[ssh]
   [2026-12-30T07:41:04+00:00] WARN: Skipping final node save because override_runlist was given

   Running handlers:
   Running handlers complete
   Infra Phase complete, 5/17 resources updated in 01 seconds
   ```

   Both settings are back to the cookbook values:

   ```text
   MaxAuthTries 3
   net.core.somaxconn = 8192
   ```

{{< note >}}

Chef changes the file on disk, and the notification restarts the service.
On a server where people are logged in, decide when a restart is acceptable.
See [Plan for restarts](#plan-for-restarts).

{{< /note >}}

## Use different settings for different server groups

Server groups often need different settings.
A development rack might use its own NTP servers.
Keep the logic in the cookbook the same, and change only the attributes.

A [Policyfile](/policyfile/) locks a run list and cookbook versions into one versioned revision, and it can carry attributes.
Create `policyfiles/onprem-prod.rb` in your repository, with the NTP servers for the production servers:

```ruby
name 'onprem-prod'
default_source :supermarket
run_list 'onprem_baseline::default'
cookbook 'onprem_baseline', path: '../cookbooks/onprem_baseline'
override['onprem_baseline']['ntp_servers'] = %w(ntp1.example.com ntp2.example.com)
```

The Policyfile sets the list with `override`.
When the same list was set with `default`, Chef Infra Client added the two servers to the four in the cookbook instead of replacing them.

Lock the policy, which records the run list, the cookbook, and the attribute in `policyfiles/onprem-prod.lock.json`, and export it:

```shell
chef install policyfiles/onprem-prod.rb
chef export policyfiles/onprem-prod.lock.json export
```

After the lock file exists, `chef install` reuses it and doesn't read changes to the attributes.
Run `chef update policyfiles/onprem-prod.rb` when you change the Policyfile.

Copy the `export` directory to the server and run Chef Infra Client from it:

```shell
cd export
sudo chef-client -z
```

The exported directory carries its own client configuration, so no recipe option is needed.
On a server that still had the cookbook's NTP servers, the run replaces them with the servers from the policy and restarts `chrony`:

```text
Converging 10 resources
Recipe: onprem_baseline::default
  * apt_package[chrony] action install (up to date)
  * directory[/etc/chrony/conf.d] action create (up to date)
  * file[/etc/chrony/conf.d/onprem-baseline.conf] action create
    - update content in file /etc/chrony/conf.d/onprem-baseline.conf from b5c669 to bcff8f
    --- /etc/chrony/conf.d/onprem-baseline.conf	2026-12-30 07:45:02.705358011 +0000
    +++ /etc/chrony/conf.d/.chef-onprem-baseline20261230-3964-ufuddy.conf	2026-12-30 07:45:22.585007006 +0000
    @@ -1,4 +1,2 @@
    -server 0.pool.ntp.org iburst
    -server 1.pool.ntp.org iburst
    -server 2.pool.ntp.org iburst
    -server 3.pool.ntp.org iburst
    +server ntp1.example.com iburst
    +server ntp2.example.com iburst
  * service[chrony] action enable (up to date)
  * service[chrony] action start (up to date)
  * file[/etc/ssh/sshd_config.d/00-onprem-baseline.conf] action create (up to date)
  * execute[validate-sshd-config] action nothing (skipped due to action :nothing)
  * service[ssh] action enable (up to date)
  * service[ssh] action start (up to date)
  * sysctl[net.ipv4.tcp_syncookies] action apply (up to date)
  * sysctl[net.ipv4.tcp_max_syn_backlog] action apply (up to date)
  * sysctl[net.core.somaxconn] action apply (up to date)
  * service[chrony] action restart
    - restart service service[chrony]

Running handlers:
Running handlers complete
Infra Phase complete, 2/13 resources updated in 01 seconds
```

A second Policyfile with a different `name` and different attributes serves another group of servers.
See [Policyfiles](/policyfile/) for the full syntax.

## Plan for restarts

The cookbook restarts `chrony` and `ssh` when their files change.
That's the right behavior for a drift correction, and it needs planning on a server that's in service:

- **SSH.** Try an SSH change on a small set of servers first, and keep a second session open.
- **Kernel parameters.** A value such as `net.core.somaxconn` affects every application on the server. Test it with the workloads that run there.
- **Schedule.** Pick a run interval that suits servers that can't restart a service at any time.

## Run Chef on a schedule

A server stays in the state you defined only if Chef Infra Client runs regularly.
The `chef_client_systemd_timer` resource sets up Chef Infra Client to run as a systemd timer, so Chef manages its own schedule.
Set `chef_binary_path` to where `chef-client` is installed on your server, which `command -v chef-client` shows:

```ruby
chef_client_systemd_timer 'Run Chef Infra Client every hour' do
  interval '1hr'
  chef_binary_path '/usr/bin/chef-client'
end
```

The timer runs `/usr/bin/chef-client -c /etc/chef/client.rb`, so the server needs that client configuration file.
It starts one minute after boot, and adds a random delay of up to five minutes so that your servers don't all run at once.
See [`chef_client_systemd_timer`](/client/latest/resources/bundled/chef_client_systemd_timer/) for every property, and [`chef_client_cron`](/client/latest/resources/bundled/chef_client_cron/) for the cron equivalent.

## Manage many servers

The steps on this page run the cookbook from a local repository.
To manage many servers, they need a central service to get their cookbooks and policies from.
Which commands bring a server under management depends on that service, so follow its documentation:

- **Chef 360 Platform Declarative State Management (DSM)** stores cookbooks, policies, and node metadata that nodes request with Chef Infra Client.
  Start with [Connect to DSM](/360/latest/use/operators/dsm_operations/connect_to_dsm/), and see the [`chef-dsm-cli` reference](/360/latest/reference/cli/chef_dsm_cli/) and [node enrollment](/360/latest/use/operators/node_enrollment/).
  The DSM documentation says the DSM Nodes page lists only nodes that were bootstrapped with the DSM CLI.
- **Chef Infra Server** registers nodes when you bootstrap them with `knife bootstrap`.
  See [Bootstrap a node with Chef Infra](/client/latest/install/bootstrap/).
  To bootstrap a node with Chef Infra Client 19 or later, you need Chef Workstation 26 or later.

This page didn't run these workflows against DSM or Chef Infra Server.

## Test before you ship

A cookbook that changes servers needs testing before it runs on them.
Use [Test Kitchen](/workstation/latest/tools/kitchen/) to converge the cookbook on a throwaway Linux machine before you roll it out.
The `kitchen.yml` that `chef generate cookbook` creates is the starting point.

To check servers against security or regulatory requirements after a run, see [The Chef way of compliance](/solutions/compliance/).

## Related documentation

- [Chef Infra Client](/client/latest/)
- [Policyfiles](/policyfile/)
- [The `secret` helper](/client/latest/infra_language/secrets/), for credentials that you shouldn't write into a cookbook
- [Chef 360 Platform: Declarative State Management](/360/latest/understand/dsm/)
- [The Chef way of compliance](/solutions/compliance/)
