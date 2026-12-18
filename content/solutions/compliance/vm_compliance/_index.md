+++
title = "The Chef way of virtual machine compliance"
description = "Assess virtual machines with Chef InSpec: check the guest operating system, the VM's configuration in the platform that hosts it, and the templates you clone from, then scale the assessment across on-premises and cloud VMs."
draft = false
gh_repo = "chef-web-docs"

[menu.overview]
  identifier = "overview/solutions/compliance/vm_compliance"
  parent = "overview/solutions/compliance"
  title = "VM compliance"
  weight = 12
+++

A VM can pass its operating system benchmark and still have a problem specific to how it was built.
For example, VMware guest tools might not be running, or a clone might have kept the machine ID from its template.
Checking the template before you use it can help you catch problems before they reach the rest of the fleet.

In this guide, you'll write a Chef InSpec profile to check a Linux VM for these conditions.
You'll run it over SSH alongside an operating system benchmark, then use it to test a clone of your template.
The guide also points to ways to schedule checks across a fleet with Chef Infra Client and Chef Automate.

If you haven't written a Chef InSpec profile before, start with
[The Chef way of SSH compliance](/solutions/compliance/ssh_baseline/).

## What VM compliance covers

This walkthrough checks the Linux operating system running inside the VM.
It doesn't check the VM's cloud configuration or the hypervisor host.
For those assessments, see [Check the VM's configuration in the platform](#check-the-vms-configuration-in-the-platform) and [Assess hypervisor hosts](#assess-hypervisor-hosts).

## Before you begin

You need:

- **Chef InSpec**, from [Chef Workstation](/workstation/latest/) or a [standalone install](/inspec/latest/install/).
  Run `inspec version` to confirm it's available.
- **A Linux VM to assess**, on any hypervisor or cloud, that you can reach over SSH with an account that can escalate with `sudo`.
- **A VM cloned from a sealed template**, and the machine ID recorded before sealing it.
  Read the ID with `cat /etc/machine-id` before sealing the template.
  Then prepare the template so `/etc/machine-id` is empty before creating clones.
  Run `vm-03` against a booted clone, not against the template.
  The check compares the clone's generated ID with the recorded ID.

You don't need to install anything on the VM or the hypervisor.
Chef InSpec connects to the guest and reads what it needs.

## Create a profile

Generate a profile:

```shell
inspec init profile vm-guest-baseline
```

```text
─────────────────────────── InSpec Code Generator ───────────────────────────

Creating new profile at ./vm-guest-baseline
 • Creating file README.md
 • Creating directory ./vm-guest-baseline/controls
 • Creating file controls/example.rb
 • Creating file inspec.yml
```

Replace `vm-guest-baseline/inspec.yml` with:

```yaml
name: vm-guest-baseline
title: Virtual machine guest baseline
maintainer: Example Organization, Inc.
copyright: Example Organization, Inc.
copyright_email: compliance@example.com
license: Apache-2.0
summary: Verify that Linux virtual machines run on an approved platform and were provisioned correctly from a template
version: 0.1.0
supports:
  - platform-family: linux
inputs:
  - name: approved_hypervisors
    description: Virtualization platforms that virtual machines in scope may run on
    type: Array
    value:
      - vmware
      - kvm
      - hyper-v
  - name: template_machine_id
    description: Machine ID recorded before sealing the template
    type: String
    required: true
```

The `inputs` hold the values that differ between organizations: which platforms you approve and the machine ID recorded before sealing the template.
Keeping them out of the controls means you don't edit the controls when those values change.
Override them at run time with `--input`, or keep them in an input file for each environment.
See [Chef InSpec inputs](/inspec/latest/profiles/inputs/).

`supports` limits the profile to Linux, as in [Create a profile in SSH compliance](/solutions/compliance/ssh_baseline/#create-a-profile).

## Write the controls

Delete `controls/example.rb` and create `controls/vm.rb`:

```ruby
control 'vm-01' do
  impact 'high'
  title 'Run only on an approved virtualization platform'
  desc 'Virtual machines in scope must run as guests on a hypervisor the organization has approved.'
  desc 'rationale', 'A VM on an unapproved platform sits outside the controls, backups, and monitoring built for approved ones.'
  tag 'vm'

  describe virtualization do
    its('role') { should cmp 'guest' }
    its('system') { should be_in input('approved_hypervisors') }
  end
end

control 'vm-02' do
  impact 'medium'
  title 'Install guest tools on VMware virtual machines'
  desc 'VMware guests must run open-vm-tools so the platform can report guest state, shut the guest down cleanly, and quiesce it for snapshots.'
  tag 'vm', 'vmware'

  only_if('This control applies to VMware guests only.') do
    virtualization.system == 'vmware'
  end

  describe package('open-vm-tools') do
    it { should be_installed }
  end

  describe processes('vmtoolsd') do
    it { should exist }
  end
end

control 'vm-03' do
  impact 'high'
  title 'Generate a new machine ID for the clone'
  desc 'A VM cloned from a sealed template must have a valid machine ID that differs from the ID recorded before the template was sealed.'
  desc 'rationale', 'If a clone retains the ID recorded before the template was sealed, the image may not have been prepared to generate a new ID when it booted.'
  tag 'vm', 'template'

  describe file('/etc/machine-id') do
    its('content') { should match(/\A\h{32}\s*\z/) }
    its('content.strip') { should_not eq input('template_machine_id').strip }
  end
end
```

What's specific to VMs here:

`describe virtualization`
: The [`virtualization` resource](/inspec/latest/resources/core/virtualization/) reports the platform the target runs on as `system`, such as `vmware`, `kvm`, or `hyper-v`, and whether the target is a `guest` or a `host` as `role`.
  On a physical machine both are empty, so `vm-01` fails, which is the right result for a profile meant only for VMs.

`only_if`
: Runs the control only when the condition is true, and reports it as skipped otherwise, with the message you supply.
  `vm-02` uses it so the VMware requirement doesn't fail on KVM or Hyper-V guests.
  Use the same pattern for requirements specific to any one platform.

`processes('vmtoolsd')`
: Checks the guest tools daemon by process name rather than by service name, because the service unit is named differently across distributions.

`input('template_machine_id')`
: Reads the value from `inspec.yml`, or from `--input` at run time.
  `vm-03` compares a booted clone's ID with the ID recorded before the template was sealed.
  The format check also catches a clone where a valid ID wasn't generated.

For the parts of a control that aren't specific to VMs (`impact`, `desc`, `tag`, and `cmp`), see [Write the controls in SSH compliance](/solutions/compliance/ssh_baseline/#write-the-controls).

## Validate the profile

```shell
inspec check vm-guest-baseline
```

```text
Location :   vm-guest-baseline
Profile :    vm-guest-baseline
Controls :   3
Timestamp :  2026-11-04T15:31:43+05:30
Valid :      true

No errors, warnings, or offenses
```

## Run the assessment against a VM

Run the profile against a VM over SSH:

```shell
inspec exec vm-guest-baseline \
  --target ssh://admin@app01.example.com \
  --key-files ~/.ssh/id_rsa \
  --sudo \
  --input 'template_machine_id=REPLACE_WITH_RECORDED_TEMPLATE_ID'
```

Replace `REPLACE_WITH_RECORDED_TEMPLATE_ID` with the ID you recorded before sealing the template.
This walkthrough covers Linux over SSH.
For Windows targets, see the [Chef InSpec CLI reference](/inspec/latest/reference/cli/) for WinRM connection options and write controls against Windows resources.

### Run it with the operating system benchmark

The profile above checks what's specific to VMs.
The guest operating system still needs its own benchmark.
`inspec exec` accepts more than one profile, so pass both and assess the VM in a single run:

```shell
inspec exec vm-guest-baseline path/to/os-benchmark-profile \
  --target ssh://admin@app01.example.com \
  --key-files ~/.ssh/id_rsa \
  --sudo \
  --input 'template_machine_id=REPLACE_WITH_RECORDED_TEMPLATE_ID' \
  --reporter cli json:app01-results.json
```

Get the operating system benchmark profile for your distribution from the [Chef Automate Profiles page](/automate/profiles/), and confirm the benchmark version you need is covered in [Operating Systems](/premium_content/operating_systems/).
Each profile reports its own results, so a reviewer can tell a VM-specific finding from a benchmark finding.

## Read the results

Illustrative output for a VMware VM that retained the ID recorded before its template was sealed
and doesn't have guest tools installed. This output wasn't captured from a real VM.
The profile validation was run with Chef InSpec 5.24.7:

```text
Profile:   Virtual machine guest baseline (vm-guest-baseline)
Version:   0.1.0
Target:    ssh://admin@app01.example.com:22

  ✔  vm-01: Run only on an approved virtualization platform
     ✔  Virtualization Detection role is expected to cmp == "guest"
     ✔  Virtualization Detection system is expected to be in "vmware", "kvm", and "hyper-v"
  ×  vm-02: Install guest tools on VMware virtual machines (2 failed)
     ×  System Package open-vm-tools is expected to be installed
     expected that `System Package open-vm-tools` is installed
     ×  Processes vmtoolsd is expected to exist
     expected Processes vmtoolsd to exist
  ×  vm-03: Generate a new machine ID for the clone (1 failed)
     ✔  File /etc/machine-id content is expected to match /\A\h{32}\s*\z/
     ×  File /etc/machine-id content.strip is expected not to eq "5f1a7c3e9b2d4e6f8a0b1c2d3e4f5a6b"


Profile Summary: 1 successful control, 2 control failures, 0 controls skipped
Test Summary: 3 successful, 3 failures, 0 skipped
```

`vm-03` is the finding to act on first.
The machine ID is well-formed but matches the ID recorded before the template was sealed.
Check the template preparation and rebuild clones from the corrected template.

On a KVM or Hyper-V guest, `vm-02` reports as skipped with the `only_if` message, not as a pass.

For exit codes, keeping results as evidence, and recording an accepted exception as a waiver, the steps are the same as for any profile:

- [Check the exit code](/solutions/compliance/ssh_baseline/#check-the-exit-code)
- [Keep the results](/solutions/compliance/ssh_baseline/#keep-the-results)
- [Waive an exception you've accepted](/solutions/compliance/ssh_baseline/#waive-an-exception-youve-accepted)

## Check the template before you clone it

Every finding in a template is copied into every VM built from it.
The cheapest place to catch a finding is the template, before you publish it, because you fix it once.

Use [Test Kitchen](/workstation/latest/tools/kitchen/) to build a VM from the template, run your profiles against it, and destroy it.
Configure the InSpec verifier in `kitchen.yml` to run the same profiles you run in production:

```yaml
verifier:
  name: inspec

suites:
  - name: template
    verifier:
      inspec_tests:
        - path: ../vm-guest-baseline
        - path: ../os-benchmark-profile
      inputs:
        template_machine_id: "REPLACE_WITH_RECORDED_TEMPLATE_ID"
```

Replace `REPLACE_WITH_RECORDED_TEMPLATE_ID` with the machine ID recorded before sealing the template.
The verifier passes this input to the InSpec profile when it checks the clone.

Then build, verify, and destroy the test instance:

```shell
kitchen test template
```

Two things to account for when you verify a template this way:

- **Test Kitchen tests a clone, not the template.**
  The instance it builds boots from the template like any other clone.
  A clone with a valid, newly generated ID passes; a clone that retained the ID recorded before sealing the template fails.
- **Use the same driver your clones use.**
  A template verified on a different hypervisor reports a different `virtualization.system`, so `vm-01` and `vm-02` don't test what your clones will see.
  Test Kitchen has drivers for VMware vCenter, Hyper-V, and cloud providers; see [Chef and VMware](/client/latest/integrations/vmware/#test-kitchen) for the VMware drivers.

## Assess VMs across your fleet

For VMs managed by Chef Infra Client, use the [Compliance Phase](/client/latest/features/chef_compliance_phase/) to run compliance checks with client runs.
For other VMs, see [Chef Automate scan jobs](/automate/scan_jobs/) and [node integrations](/automate/node_integrations/) for supported ways to connect to and assess them.

## Check the VM's configuration in the platform

Some requirements are about the VM, not the operating system inside it: which image it was launched from, which extensions are installed, or which security groups it's in.
Use cloud resource packs to assess those settings against the provider API.
For a tested AWS walkthrough, see [The Chef way of AWS compliance](/solutions/compliance/aws_foundations/); for available packs and resources, see [custom compliance checks](/solutions/compliance/custom_compliance_checks/#available-resource-packs).

## Assess hypervisor hosts

The hypervisor is part of the compliance boundary for every VM it runs.
The [Virtualization](/premium_content/virtualization/) catalog currently covers VMware ESXi: CIS ESXi 6.5 has remediation content, while CIS ESXi 7.0 and 8.0 have audit content only.
Check the catalog for benchmark versions and coverage details before planning an assessment.

There's no supported Chef InSpec resource pack for hypervisor APIs such as vSphere.
The `inspec-vmware` resource pack mentioned in [Chef and VMware](/client/latest/integrations/vmware/#chef-inspec) was an incubation project and is archived, so don't plan new work around it.

## Fix what fails

For the guest operating system, [compliance remediation](/solutions/compliance/#compliance-remediation) content corrects the configuration behind failing benchmark controls on VMs managed by Chef Infra Client.
Check remediation coverage for your benchmark first; it's narrower than audit coverage.

For VM-specific findings, fix the source rather than each VM:

- **A finding on every clone** is a template finding.
  Fix the template, reverify it with [Test Kitchen](#check-the-template-before-you-clone-it), then rebuild or remediate the existing clones.
- **A finding on one VM** is drift.
  Fix it with Chef Infra Client, so the fix is reapplied if it drifts again, and reassess to confirm the control passes.
- **A finding you've accepted**, such as a legacy VM on an unapproved platform that's scheduled for migration, is a waiver with a justification and an expiration date, not an ignored failure.

## Where to go next

**Find the benchmark for each guest.**
Use the [Operating Systems](/premium_content/operating_systems/) coverage table to match each guest operating system and version to its benchmark.

**Prepare for an assessment.**
See [Prepare for a compliance assessment](/solutions/compliance/#prepare-for-a-compliance-assessment) for filtering, exporting, and accounting for every failing control.

## Related

- [Compliance solution overview](/solutions/compliance/)
- [The Chef way of SSH compliance](/solutions/compliance/ssh_baseline/)
- [The Chef way of AWS compliance](/solutions/compliance/aws_foundations/)
- [The Chef way of custom compliance checks](/solutions/compliance/custom_compliance_checks/)
- [Virtualization benchmark coverage](/premium_content/virtualization/)
- [Chef Automate node integrations](/automate/node_integrations/)
- [Chef InSpec `virtualization` resource](/inspec/latest/resources/core/virtualization/)
- [Chef InSpec inputs](/inspec/latest/profiles/inputs/)
