+++
title = "The Chef way of database configuration management"
description = "Configure the servers that run your databases with Chef: write the database settings and host settings as code, converge servers on a schedule, correct drift, and apply changes with the reload or restart that each setting needs."
draft = false
gh_repo = "chef-web-docs"

[menu.overview]
  identifier = "overview/solutions/infra_management/database_config"
  parent = "overview/solutions/infra_management"
  title = "Database configuration management"
  weight = 20
+++

<!-- cspell:ignore postmaster -->

Two database servers that should match rarely do when people configure them by hand.
Someone raises `max_connections` during an incident and never lowers it.
Staging runs the default `shared_buffers` because nobody copied the production value across.
A new replica is built from last year's runbook, and the difference only shows up as a slow query on that one server.

You need one reviewed definition of how a PostgreSQL server is configured, and a way to make every server match it.
With Chef, you write that definition as a cookbook.
Chef Infra Client runs on each server, compares the server with the cookbook, and changes only what's different.
A setting that someone edited by hand is put back at the next run, and the run reports what it changed.

This page builds a small cookbook, `postgres_baseline`, that installs PostgreSQL on Ubuntu and manages three settings in a configuration file.
You'll converge a server, change a setting by hand and watch Chef correct it, and see which settings PostgreSQL applies on a reload and which need a restart.
The cookbook configures the server and its settings.
It doesn't create databases or run schema migrations.

## Before you begin

You need two machines:

- A workstation with [Chef Workstation 26](/workstation/latest/install/), where you write the cookbook.
  It includes the `chef` command.
- A Linux test machine where you can run commands as `root`, with [Chef Infra Client 19](/client/latest/install/) installed and licensed.
  See [Apply a license in Chef Infra Client](/client/latest/license/) for the license steps.
  Use a disposable virtual machine, not a server that holds data you care about.
  The example installs PostgreSQL with `apt` and writes files under `/etc`, so it targets Ubuntu or Debian.

The output on this page comes from Chef Infra Client 19.4.46.1 on Ubuntu 24.04 with systemd, which installed PostgreSQL 16.16, and from Chef Workstation 26.2.0.
Output from a later release or another distribution can differ.

## Write the cookbook

To create a cookbook that manages your database configuration, follow these steps on your workstation:

1. Create a repository and a cookbook inside it:

   ```shell
   chef generate repo chef-repo
   cd chef-repo
   chef generate cookbook cookbooks/postgres_baseline
   ```

   You'll edit `recipes/default.rb` and add an `attributes` directory and a `templates` directory.
   See [cookbooks](/client/latest/cookbooks/) for what each part of a cookbook is for.

1. Create `cookbooks/postgres_baseline/attributes/default.rb`:

   ```ruby
   # The PostgreSQL major version and cluster name that your distribution's package creates.
   default['postgres_baseline']['version'] = '16'
   default['postgres_baseline']['cluster'] = 'main'

   default['postgres_baseline']['settings'] = {
     'max_connections' => 100,
     'shared_buffers' => '128MB',
     'log_min_duration_statement' => 250,
   }

   # Restart PostgreSQL when the settings change. The default is a reload.
   default['postgres_baseline']['restart_on_change'] = false
   ```

   An attribute holds a value that changes between servers or server groups, so the recipe doesn't have to.
   The `restart_on_change` attribute is off by default, because restarting a database needs planning.
   See [Reload or restart](#reload-or-restart).

1. Create `cookbooks/postgres_baseline/templates/postgresql-chef.conf.erb`:

   ```erb
   # Managed by Chef. Local edits are replaced on the next Chef Infra Client run.
   <% @settings.sort.each do |name, value| -%>
   <%= name %> = <%= value.is_a?(String) ? "'#{value}'" : value %>
   <% end -%>
   ```

   This is a drop-in file for PostgreSQL.
   The Ubuntu package's `postgresql.conf` includes the files in `conf.d` that end in `.conf`.
   Chef owns one small file and leaves the main configuration file that the package installs alone.
   Other distributions lay out their files differently, so check where your package expects drop-in files.

1. Replace `cookbooks/postgres_baseline/recipes/default.rb` with:

   ```ruby
   settings = node['postgres_baseline']
   version = settings['version']
   unit = "postgresql@#{version}-#{settings['cluster']}"
   conf_dir = "/etc/postgresql/#{version}/#{settings['cluster']}/conf.d"

   apt_update 'postgres_baseline'

   package "postgresql-#{version}"

   service unit do
     action [:enable, :start]
   end

   template "#{conf_dir}/99-chef.conf" do
     source 'postgresql-chef.conf.erb'
     owner 'postgres'
     group 'postgres'
     mode '0644'
     variables(settings: settings['settings'])
     notifies settings['restart_on_change'] ? :restart : :reload, "service[#{unit}]", :delayed
   end
   ```

   Each block is a [resource](/client/latest/resources/bundled/) that states what should be true.
   [`apt_update`](/client/latest/resources/bundled/apt_update/) refreshes the package lists, [`package`](/client/latest/resources/bundled/package/) installs PostgreSQL, and [`service`](/client/latest/resources/bundled/service/) enables and starts it.
   The [`template`](/client/latest/resources/bundled/template/) writes the drop-in file.
   If the file changes, it asks the service to reload, or restart, at the end of the run.

   On Ubuntu and Debian, the unit that runs a cluster is `postgresql@16-main`, not `postgresql`.
   The `postgresql` unit is a wrapper whose reload command is `/bin/true`, so a reload aimed at it wouldn't reload anything.
   Check which unit your distribution uses.

## Converge a server and correct drift

Copy the `chef-repo` directory to the Linux test machine.
To see Chef Infra Client apply the cookbook and then undo a manual change, follow these steps from the `chef-repo` directory on the test machine:

1. Run the recipe in local mode, which runs the cookbook from your repository without a Chef server:

   ```shell
   chef-client -z -o 'recipe[postgres_baseline]'
   ```

   The `-o` option runs only that recipe and doesn't save the node, which is why the run warns that it skipped the final node save.
   On a new server, Chef Infra Client installs the package, starts the service, and creates the file:

   ```text
   Converging 4 resources
   Recipe: postgres_baseline::default
     * apt_update[postgres_baseline] action periodic
       * directory[/var/lib/apt/periodic] action create (up to date)
       * directory[/etc/apt/apt.conf.d] action create (up to date)
       * file[/etc/apt/apt.conf.d/15update-stamp] action create_if_missing
         - create new file /etc/apt/apt.conf.d/15update-stamp
         - update content in file /etc/apt/apt.conf.d/15update-stamp from none to 174cdb
         --- /etc/apt/apt.conf.d/15update-stamp	2026-12-22 14:59:48.056524001 +0000
         +++ /etc/apt/apt.conf.d/.chef-15update-stamp20261222-786-jo2rt5	2026-12-22 14:59:48.053478209 +0000
         @@ -0,0 +1 @@
         +APT::Update::Post-Invoke-Success {"touch /var/lib/apt/periodic/update-success-stamp 2>/dev/null || true";};
       * execute[apt-get -q update] action run
         - execute ["apt-get", "-q", "update"]
       - update new lists of packages
     * apt_package[postgresql-16] action install
       - install version 16.16-0ubuntu0.24.04.1 of package postgresql-16
     * service[postgresql@16-main] action enable
       - enable service service[postgresql@16-main]
     * service[postgresql@16-main] action start
       - start service service[postgresql@16-main]
     * template[/etc/postgresql/16/main/conf.d/99-chef.conf] action create
       - create new file /etc/postgresql/16/main/conf.d/99-chef.conf
       - update content in file /etc/postgresql/16/main/conf.d/99-chef.conf from none to 76e7cb
       --- /etc/postgresql/16/main/conf.d/99-chef.conf	2026-12-22 15:02:03.523703008 +0000
       +++ /etc/postgresql/16/main/conf.d/.chef-99-chef20261222-786-hyc46p.conf	2026-12-22 15:02:03.522703008 +0000
       @@ -0,0 +1,4 @@
       +# Managed by Chef. Local edits are replaced on the next Chef Infra Client run.
       +log_min_duration_statement = 250
       +max_connections = 100
       +shared_buffers = '128MB'
       - change mode from '' to '0644'
       - change owner from '' to 'postgres'
       - change group from '' to 'postgres'
     * service[postgresql@16-main] action reload
       - reload service service[postgresql@16-main]
   [2026-12-22T15:02:04+00:00] WARN: Skipping final node save because override_runlist was given

   Running handlers:
   Running handlers complete
   Infra Phase complete, 8/10 resources updated in 02 minutes 45 seconds
   ```

   The output starts with `Converging 4 resources` because the recipe declares four resources.
   The summary counts more, because it counts every resource action that ran, including the resources that `apt_update` runs for itself and the reload that the template triggers.
   Eight of those ten changed something.
   Chef Infra Client prints the version and some startup messages before this point, and your checksums, timings, and any warnings about the machine differ.

1. Run it again:

   ```shell
   chef-client -z -o 'recipe[postgres_baseline]'
   ```

   Nothing has drifted, so nothing changes, and the service isn't reloaded because the file didn't change.

   ```text
   Converging 4 resources
   Recipe: postgres_baseline::default
     * apt_update[postgres_baseline] action periodic (up to date)
     * apt_package[postgresql-16] action install (up to date)
     * service[postgresql@16-main] action enable (up to date)
     * service[postgresql@16-main] action start (up to date)
     * template[/etc/postgresql/16/main/conf.d/99-chef.conf] action create (up to date)
   [2026-12-22T15:03:02+00:00] WARN: Skipping final node save because override_runlist was given

   Running handlers:
   Running handlers complete
   Infra Phase complete, 0/5 resources updated in 36 seconds
   ```

   The `template` resource reports `(up to date)`, and the summary reads `0/5`.
   Running Chef Infra Client again on a server that already matches changes nothing, so you can run it on a schedule.

1. Change the file by hand, as an administrator might during an incident:

   ```shell
   sed -i 's/max_connections = 100/max_connections = 500/' /etc/postgresql/16/main/conf.d/99-chef.conf
   ```

1. Run the recipe again:

   ```shell
   chef-client -z -o 'recipe[postgres_baseline]'
   ```

   Chef Infra Client finds the difference, reverts it, reloads the service, and shows what it changed:

   ```text
   Converging 4 resources
   Recipe: postgres_baseline::default
     * apt_update[postgres_baseline] action periodic (up to date)
     * apt_package[postgresql-16] action install (up to date)
     * service[postgresql@16-main] action enable (up to date)
     * service[postgresql@16-main] action start (up to date)
     * template[/etc/postgresql/16/main/conf.d/99-chef.conf] action create
       - update content in file /etc/postgresql/16/main/conf.d/99-chef.conf from 9cadbe to 76e7cb
       --- /etc/postgresql/16/main/conf.d/99-chef.conf	2026-12-22 15:03:02.622558008 +0000
       +++ /etc/postgresql/16/main/conf.d/.chef-99-chef20261222-9797-9bce7r.conf	2026-12-22 15:03:49.770516002 +0000
       @@ -1,4 +1,4 @@
        # Managed by Chef. Local edits are replaced on the next Chef Infra Client run.
        log_min_duration_statement = 250
       -max_connections = 500
       +max_connections = 100
        shared_buffers = '128MB'
     * service[postgresql@16-main] action reload
       - reload service service[postgresql@16-main]
   [2026-12-22T15:03:50+00:00] WARN: Skipping final node save because override_runlist was given

   Running handlers:
   Running handlers complete
   Infra Phase complete, 2/6 resources updated in 36 seconds
   ```

For the full sequence of steps in a run, see [the Chef Infra Client run](/client/latest/#the-chef-infra-client-run).

## Reload or restart

Not every PostgreSQL setting takes effect the same way, and this is the part of database configuration that surprises people most.
PostgreSQL applies some settings when it receives a reload.
Others, such as `max_connections` and `shared_buffers`, only change when the server starts, and PostgreSQL ignores a change in the file until then.
The `pg_settings` view shows which is which: the `context` column says how a setting changes, and `pending_restart` is true when the file holds a value that needs a restart.

To see this with Chef, change all three settings at once and let the cookbook reload PostgreSQL.
Create a JSON file, `pool.json`, in the `chef-repo` directory that sets new values for one run:

```json
{
  "postgres_baseline": {
    "settings": {
      "max_connections": 200,
      "shared_buffers": "256MB",
      "log_min_duration_statement": 500
    }
  }
}
```

Save this query as `settings.sql` in the same directory:

```sql
SELECT name, setting, context, pending_restart
FROM pg_settings
WHERE name IN ('max_connections', 'shared_buffers', 'log_min_duration_statement')
ORDER BY name;
```

Run the query before the change, apply `pool.json`, and run the query again:

```shell
su postgres -c 'psql -At -F" | "' < settings.sql
chef-client -z -o 'recipe[postgres_baseline]' -j pool.json
su postgres -c 'psql -At -F" | "' < settings.sql
```

Chef rewrites the file and reloads the service.
The query returns the following results:

```text
-- Before
log_min_duration_statement | 250 | superuser | f
max_connections | 100 | postmaster | f
shared_buffers | 16384 | postmaster | f

-- After the reload
log_min_duration_statement | 500 | superuser | f
max_connections | 100 | postmaster | t
shared_buffers | 16384 | postmaster | t
```

The reload applied `log_min_duration_statement`.
The other two settings are in the file, but the server is still running with the old values, and `pending_restart` says so.
The `shared_buffers` value is in 8 kB blocks, so 16384 is 128MB.

After you restart `postgresql@16-main`, all three take effect:

```text
-- After the restart
log_min_duration_statement | 500 | superuser | f
max_connections | 200 | postmaster | f
shared_buffers | 32768 | postmaster | f
```

If you set `restart_on_change` to `true`, the template restarts the service at the end of the run instead of reloading it.
With that attribute on, a run that changes `max_connections` applies it without a manual restart.
A reload is safe to do on every change.
A restart interrupts connections, so decide when it happens, and keep `restart_on_change` off for servers where you restart on your own schedule.
Use `pending_restart` to find servers that are waiting for a restart.

Chef can't tell you which of your settings need a restart, and it can't pick a safe moment.
Read the PostgreSQL documentation for each parameter you manage:

- [Setting parameters](https://www.postgresql.org/docs/current/config-setting.html) covers `include_dir`, reloading, and settings that need a restart.
- [The `pg_settings` view](https://www.postgresql.org/docs/current/view-pg-settings.html) covers `context` and `pending_restart`.

The same pattern applies to other databases that read their settings from a file, but which settings need a restart depends on the database and its version.

## Use different settings for different servers

A reporting server, a small service database, and a replica need different values.
Keep the logic in the cookbook the same, and change only the attributes.

For a group of servers, set the attributes in a Policyfile instead of a JSON file.
A Policyfile locks a run list and cookbook versions into one versioned revision, and it can carry attributes.
Create `policyfiles/postgres-reporting.rb` in your repository:

```ruby
name 'postgres-reporting'
default_source :supermarket
run_list 'postgres_baseline::default'
cookbook 'postgres_baseline', path: '../cookbooks/postgres_baseline'
default['postgres_baseline']['settings'] = {
  'max_connections' => 200,
  'shared_buffers' => '256MB',
  'log_min_duration_statement' => 500,
}
```

Running `chef install policyfiles/postgres-reporting.rb` evaluates this file and writes `policyfiles/postgres-reporting.lock.json`, which records the run list, the cookbook, and the attributes.
To try the policy on the test machine, export it from your workstation, copy the exported directory to the test machine, and run Chef Infra Client from it:

```shell
chef export policyfiles/postgres-reporting.lock.json export
```

```shell
cd export
chef-client -z
```

The exported directory carries its own client configuration, so no recipe option is needed.
Chef Infra Client applies the values from the Policyfile, and the drop-in file changes to match:

```text
Converging 4 resources
Recipe: postgres_baseline::default
  * apt_update[postgres_baseline] action periodic (up to date)
  * apt_package[postgresql-16] action install (up to date)
  * service[postgresql@16-main] action enable (up to date)
  * service[postgresql@16-main] action start (up to date)
  * template[/etc/postgresql/16/main/conf.d/99-chef.conf] action create
    - update content in file /etc/postgresql/16/main/conf.d/99-chef.conf from 76e7cb to dd6c63
    --- /etc/postgresql/16/main/conf.d/99-chef.conf	2026-12-23 05:35:19.472529007 +0000
    +++ /etc/postgresql/16/main/conf.d/.chef-99-chef20261223-15337-8e4s38.conf	2026-12-23 05:36:14.884597005 +0000
    @@ -1,4 +1,4 @@
     # Managed by Chef. Local edits are replaced on the next Chef Infra Client run.
    -log_min_duration_statement = 250
    -max_connections = 100
    -shared_buffers = '128MB'
    +log_min_duration_statement = 500
    +max_connections = 200
    +shared_buffers = '256MB'
  * service[postgresql@16-main] action reload
    - reload service service[postgresql@16-main]

Running handlers:
Running handlers complete
Infra Phase complete, 2/6 resources updated in 37 seconds
```

To roll a change out gradually, you promote the same Policyfile revision to one group of servers at a time, so servers in the later groups don't see the change until you promote it.
See [Policyfiles](/client/latest/policy/policyfile/) for the syntax and for policy groups.

Settings you don't put in the cookbook keep their defaults, or whatever the package or an administrator set.
If you want a setting to be the same everywhere, put it in the cookbook.

## Handle credentials

Database configuration often needs a password or a key, such as a replication password.
Don't write one into a recipe, an attribute file, or a template.
Read it at run time with [the `secret` helper](/client/latest/infra_language/secrets/), which supports AWS Secrets Manager, Akeyless Vault, Azure Key Vault, and HashiCorp Vault.
Set the `sensitive` property on any resource that handles a credential, so Chef Infra Client doesn't log the data.
This page's cookbook sets no credentials, so none of the examples use the helper.

## Test before you ship

A cookbook that changes database servers needs testing before it runs on them.
Use [Test Kitchen](/workstation/latest/tools/kitchen/) to converge the cookbook on a throwaway Linux machine before you roll it out.
The `kitchen.yml` that `chef generate cookbook` creates is the starting point.

To check whether a running database meets a benchmark such as CIS, use [Chef Compliance](/solutions/compliance/).

## Run Chef on a schedule

A server stays in the state you defined only if Chef runs regularly.
The `chef_client_systemd_timer` resource sets up Chef Infra Client to run as a systemd timer:

```ruby
chef_client_systemd_timer 'Run Chef Infra Client every hour' do
  interval '1hr'
  chef_binary_path '/usr/bin/chef-client'
end
```

Without `chef_binary_path`, the timer points at the full path of the installed release, under `/hab/pkgs/chef/chef-infra-client`, which includes the version and release number.
The timer runs `/usr/bin/chef-client -c /etc/chef/client.rb`, so the server needs that client configuration file.
The timer also adds a random delay of up to five minutes, so Chef Infra Client runs on your servers don't all start together.
See [`chef_client_systemd_timer`](/client/latest/resources/bundled/chef_client_systemd_timer/) for every property, and [`chef_client_cron`](/client/latest/resources/bundled/chef_client_cron/) for the cron equivalent.

Pick an interval that matches how fast you need drift corrected.
If `restart_on_change` is on for a group of servers, a configuration change can restart the database at any run.

## Related documentation

- [Chef Infra Client](/client/latest/)
- [Policyfiles](/client/latest/policy/policyfile/)
- [Declarative State Management](/360/latest/understand/dsm/)
- [PostgreSQL cookbooks on Supermarket](https://supermarket.chef.io/cookbooks?q=postgresql)
