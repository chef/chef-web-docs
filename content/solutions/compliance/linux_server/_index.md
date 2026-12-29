+++
title = "The Chef way of Linux server compliance"
description = "Use Chef InSpec to verify SSH hardening requirements across Linux servers."
draft = false
gh_repo = "chef-web-docs"

[menu.overview]
  identifier = "overview/solutions/compliance/linux_server"
  parent = "overview/solutions/compliance"
  title = "Linux server compliance"
  weight = 7
+++

Checking Linux server security settings by hand gets harder as your fleet grows.

Use Chef InSpec to check that each server matches a small, defined baseline.
In this guide, you'll create and run a profile that assesses that baseline across Linux
distributions.

This example checks four SSH hardening requirements. It doesn't assess a full CIS Benchmark or
DISA STIG.
For benchmark-specific content, see
[supported compliance standards and platforms](/solutions/compliance/#supported-compliance-standards-and-platforms).

This guide assesses existing server state.
Configure and maintain that state with your organization's existing configuration management
process.

## What you'll assess

You'll create a Chef InSpec profile that checks these common benchmark-style requirements on each
Linux server:

- Direct SSH login as `root` is disabled.
- SSH password authentication is disabled.
- The SSH server allows no more than four authentication attempts per connection.
- SSH login with an empty password is disabled.

This example demonstrates configuration consistency; it isn't a complete CIS Benchmark or DISA STIG.

{{< note >}}

**Where the details come from.**
The [Chef InSpec resource reference](/inspec/latest/resources/) documents the checks.
The profile uses common SSH hardening requirements to demonstrate how benchmark-style controls
work. Confirm the exact requirements, values, and identifiers in the benchmark your organization
uses.

{{< /note >}}

## Before you begin

You need:

- **Chef Workstation**, which includes Chef InSpec.
  Run `inspec version` to confirm it's available.
- **A disposable Ubuntu Server 24.04 LTS server** with OpenSSH Server configured.
- **SSH access** to the server if you run Chef InSpec from a separate workstation.
- **Administrative access** on the server to run the assessment with `sudo`.

Test on a non-production server first.
Adapt the SSH assertions to your organization's approved benchmark and operational requirements.

The target server must already have the following state:

- `PermitRootLogin` is set to `no`.
- `PasswordAuthentication` is set to `no`.
- `MaxAuthTries` is no greater than `4`.
- `PermitEmptyPasswords` is set to `no`.

This guide doesn't configure those items.
Use your existing configuration management process to prepare the target.

## Step 1: Write the compliance checks

Create a Chef InSpec profile:

```shell
inspec init profile linux-server-baseline
```

In `linux-server-baseline/inspec.yml`, set the `supports` section to:

```yaml
supports:
  - platform-family: linux
```

Replace the generated example control with `linux-server-baseline/controls/linux.rb`:

```ruby
control 'linux-ssh-01' do
  impact 'high'
  title 'Disable direct root login over SSH'
  desc 'The SSH server must not allow direct login as root.'
  tag 'linux', 'ssh'

  describe sshd_config do
    its('PermitRootLogin') { should cmp 'no' }
  end
end

control 'linux-ssh-02' do
  impact 'high'
  title 'Disable SSH password authentication'
  desc 'The SSH server must require an authentication method other than passwords.'
  tag 'linux', 'ssh'

  describe sshd_config do
    its('PasswordAuthentication') { should cmp 'no' }
  end
end

control 'linux-ssh-03' do
  impact 'medium'
  title 'Limit SSH authentication attempts'
  desc 'The SSH server must allow no more than four authentication attempts per connection.'
  tag 'linux', 'ssh'

  describe sshd_config do
    its('MaxAuthTries') { should cmp <= 4 }
  end
end

control 'linux-ssh-04' do
  impact 'high'
  title 'Disable empty SSH passwords'
  desc 'The SSH server must not allow login with an empty password.'
  tag 'linux', 'ssh'

  describe sshd_config do
    its('PermitEmptyPasswords') { should cmp 'no' }
  end
end
```

The `supports` entry lets Chef InSpec run the profile against Linux targets.
Each control checks one requirement, so the report and any waiver identify that requirement
independently.

## Step 2: Run the assessment and read the results

Confirm the Chef InSpec version you use for the assessment:

```console
$ inspec version
5.24.7
```

Check the profile before running it:

```shell
inspec check linux-server-baseline
```

To assess the server from your workstation over SSH, replace the placeholders with your SSH
username and server address:

```shell
inspec exec linux-server-baseline \
  --target ssh://<USER>@<SERVER> \
  --sudo
```

Chef InSpec reports a pass or failure for each assertion.
If an assertion fails, compare the result with your intended standard, correct the server state
with your existing configuration management process, and run the profile again.

The following output was captured with Chef InSpec 5.24.7.
Three controls pass, and the direct root-login control fails:

```text
Profile:   Linux server baseline (linux-server-baseline)
Version:   0.1.0
Target:    ssh://admin@web01.example.com

  ×  linux-ssh-01: Disable direct root login over SSH
     ×  SSHD Configuration PermitRootLogin is expected to cmp == "no"

     expected: no
          got:

     (compared using `cmp` matcher)

  ✔  linux-ssh-02: Disable SSH password authentication
     ✔  SSHD Configuration PasswordAuthentication is expected to cmp == "no"
  ✔  linux-ssh-03: Limit SSH authentication attempts
     ✔  SSHD Configuration MaxAuthTries is expected to cmp <= 4
  ✔  linux-ssh-04: Disable empty SSH passwords
     ✔  SSHD Configuration PermitEmptyPasswords is expected to cmp == "no"

Profile Summary: 3 successful controls, 1 control failure, 0 controls skipped
Test Summary: 3 successful, 1 failure, 0 skipped
```

In this example, `PermitRootLogin` isn't explicitly set.
The empty `got:` value means Chef InSpec didn't find the setting in the effective configuration.

## Step 3: Fix the finding and reassess

Add this setting to `/etc/ssh/sshd_config` or an approved file in
`/etc/ssh/sshd_config.d/`:

```text
PermitRootLogin no
```

Validate the OpenSSH configuration before you reload the service.
If the configuration is valid, reload SSH:

```shell
sudo sshd -t
sudo systemctl reload sshd
```

{{< note >}}

Keep a second SSH session open while you change the configuration.
The open session gives you a way back if the change prevents new SSH connections.

{{< /note >}}

Run the same assessment again:

```shell
inspec exec linux-server-baseline \
  --target ssh://<USER>@<SERVER> \
  --sudo
```

The rerun shows that the fix resolved the finding:

```text
  ✔  linux-ssh-01: Disable direct root login over SSH
     ✔  SSHD Configuration PermitRootLogin is expected to cmp == "no"
  ✔  linux-ssh-02: Disable SSH password authentication
     ✔  SSHD Configuration PasswordAuthentication is expected to cmp == "no"
  ✔  linux-ssh-03: Limit SSH authentication attempts
     ✔  SSHD Configuration MaxAuthTries is expected to cmp <= 4
  ✔  linux-ssh-04: Disable empty SSH passwords
     ✔  SSHD Configuration PermitEmptyPasswords is expected to cmp == "no"

Profile Summary: 4 successful controls, 0 control failures, 0 controls skipped
Test Summary: 4 successful, 0 failures, 0 skipped
```

## Step 4: Save assessment evidence

To keep a machine-readable report, select the CLI and JSON reporters:

```shell
inspec exec linux-server-baseline \
  --target ssh://<USER>@<SERVER> \
  --sudo \
  --reporter cli json:linux-server-results.json
```

The JSON file records each control and assertion result, including failures.
Chef InSpec exits with `100` when a run completes with failed tests; the report still contains
the results. Treat usage, license, or authentication errors as a broken run, not as findings.

## Step 5: Handle an accepted exception

Use a waiver only when an approved exception applies to one entire control.
For the waiver file, command, output, and expiration behavior, follow
[Waive an exception you've accepted in the SSH compliance guide](/solutions/compliance/ssh_baseline/#step-7-waive-an-exception-youve-accepted).
Because this profile uses one control per requirement, use the affected control ID, such as
`linux-ssh-01`, in your waiver file.

## Next steps

For ongoing assessments of Chef-managed nodes, add the profile to
[Chef Infra Client Compliance Phase](/client/latest/features/chef_compliance_phase/).

To assess published benchmarks, see the CIS Benchmark and DISA STIG coverage in
[Operating Systems](/premium_content/operating_systems/).
This custom profile checks only the four SSH requirements in this walkthrough.
