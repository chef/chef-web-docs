+++
title = "Chef way of using Chef Agentless configuration management"
description = "Use Chef Infra Client in Agentless Mode to apply a recipe to a remote Linux server over SSH without installing Chef Infra Client on the target."
draft = false
gh_repo = "chef-web-docs"

[menu.overview]
  identifier = "overview/solutions/infra_management/agentless_mode"
  parent = "overview/solutions/infra_management"
  title = "Chef Agentless configuration management"
  weight = 6
+++

You can use Chef Agentless Mode to configure a server when you don't want to install Chef Infra Client on it.
Chef Infra Client runs on a separate host, connects to the target over SSH, and applies the desired state using supported Chef Infra resources.

This guide uses Chef Infra Client 19 on a Linux host to configure a remote Linux server.
It runs a local recipe without a central Chef service.
For other target platforms and resource compatibility, see [Agentless Mode](/client/19/features/agentless/) and the [supported resources list](/client/19/features/agentless/resources/).

## Choose how to manage your servers

| Approach | Use it when | Trade-off |
| --- | --- | --- |
| Agentless Mode | You can reach targets over SSH and want to run Chef Infra Client from a separate host. | The host must initiate each run, and recipes must use resources supported in Agentless Mode. |
| Chef Infra Client in local mode | You can install Chef Infra Client on each server and want the server to run its own policy. | You distribute the policy and manage the local schedule. See [Small fleet configuration management](/solutions/infra_management/small_fleet_config/). |
| Chef 360 Platform Declarative State Management (DSM) | You need a central service for managing enrolled nodes and policies. | Your organization needs access to Chef 360 Platform. See the [DSM overview](/360/latest/understand/dsm/). |

Agentless Mode doesn't run continuously on the target.
To correct drift, run the recipe again or schedule it on the host that runs Chef Infra Client.

## What you'll build

You'll configure an SSH target and run a small recipe that creates a directory and a marker file on a test server.
You'll check the file and run the recipe again to confirm that the target remains in the desired state.

## Before you begin

You need:

- A Linux host with [Chef Workstation](/workstation/latest/install/), including the `chef-client` command.
- A [Chef license key](/licensing/license_key/) and any license configuration required for your installation.
- A disposable Linux target server reachable from the host over SSH.
- An SSH user and private key for the target.
  The user needs permission to write under `/tmp`; it doesn't need root access for this example.
- A verified SSH host key for the target in the host's known-hosts file.

The commands use these placeholders:

- `<TARGET_HOST>`: The target server's IP address or fully qualified domain name.
- `<SSH_USER>`: The SSH user on the target.
- `<PRIVATE_KEY_PATH>`: The absolute path to the SSH private key on the host.

## Configure the target

Create a credentials file on the Linux host so Chef Infra Client can connect to the target:

1. Verify SSH connectivity with the user and key you plan to use:

   ```shell
   ssh -i <PRIVATE_KEY_PATH> <SSH_USER>@<TARGET_HOST> 'echo SSH connection successful'
   ```

1. Create `~/.chef/target_credentials`, or add the following target to the existing file:

   ```toml
   ['test-server']
   host = '<TARGET_HOST>'
   user = '<SSH_USER>'
   key_files = ['<PRIVATE_KEY_PATH>']
   verify_host_key = true
   ```

   Replace the placeholders with your target's connection details.
   The name `test-server` identifies this connection when you run Chef Infra Client.
   Keep private keys and credentials out of version control.

For connection options, including bastion hosts and privilege escalation, see [Configure the target credentials file](/client/19/features/agentless/#configure-the-target-credentials-file).

## Create the recipe

On the Linux host, create a file named `agentless-example.rb` with the following recipe:

```ruby
directory '/tmp/chef-agentless-example' do
  mode '0755'
end

file '/tmp/chef-agentless-example/managed-by-chef' do
  content "Managed by Chef Agentless Mode.\n"
  mode '0644'
end
```

The recipe uses the `directory` and `file` resources, which are listed as supported for Agentless Mode.
For your own recipes, check every resource against the [supported resources list](/client/19/features/agentless/resources/) before running it.

## Apply the recipe

Run Chef Infra Client on the host to converge the test server:

```shell
chef-client -z -t test-server ./agentless-example.rb
```

The `-z` option runs Chef Infra Client in local mode, and `-t test-server` selects the connection in `target_credentials`.
Run the command from the directory containing the recipe.
Check the output for a successful Chef Infra Client run summary before continuing.

## Verify the result

To confirm the recipe created the marker on the target, run:

```shell
ssh -i <PRIVATE_KEY_PATH> <SSH_USER>@<TARGET_HOST> \
  'cat /tmp/chef-agentless-example/managed-by-chef'
```

The output should contain:

```console
Managed by Chef Agentless Mode.
```

Run the `chef-client` command again.
If the directory and file still match the recipe, the run should report that no resources were updated.
If someone changes the marker, the next successful run restores its contents.

## Apply the recipe to other servers

After you verify the test server, add a separate target entry for each server in `target_credentials`.
Run the same recipe with the matching target name, then review the output for that server before continuing.

For recurring convergence, schedule the command on the Linux host using your organization's scheduler.
The host needs access to the recipe, Chef license configuration, target credentials, private key, and target server whenever the job runs.
Protect those files and review job output so failed runs don't go unnoticed.

## Need access to this capability?

Chef Infra Client requires a license.
See [Chef license keys](/licensing/license_key/) for license information.
If you need centralized node management, see [Chef 360 Platform](/360/latest/) or contact your Chef account representative.

## Common problems

| Problem | What to check |
| --- | --- |
| The target isn't found. | Match the name passed to `-t` with the section name in `target_credentials`. |
| SSH authentication or host-key verification fails. | Check the target address, user, key path, key permissions, and verified host key. |
| A resource can't run in Agentless Mode. | Check the [supported resources list](/client/19/features/agentless/resources/) and the target platform. |
| The recipe can't write a file. | Check the SSH user's permissions on the target; configure privilege escalation only when the recipe requires it. |
| A scheduled run doesn't start. | Check the scheduler's output and confirm that its account can access Chef Infra Client, the recipe, credentials, and SSH key. |

## Related resources

- [Agentless Mode reference](/client/19/features/agentless/) for connection settings and execution options.
- [Agentless Mode example](/client/19/features/agentless/example/) for another end-to-end recipe.
- [Supported resources in Agentless Mode](/client/19/features/agentless/resources/) for resource and platform details.
- [Small fleet configuration management](/solutions/infra_management/small_fleet_config/) for a server-local approach.
