+++
title = "Migration tool CLI reference"

[menu.client_19]
title = "CLI reference"
identifier = "install/migration_tool/reference"
parent = "install/migration_tool"
weight = 999
+++

<!-- cspell:ignore binlinking -->

This reference describes `migrate-ice` 1.2.46.
Options and behavior can differ in other versions, including the version bundled with a native installer.
Run the relevant command with `--help` to check your build.
Run installation and removal commands as root or as an administrator.

## Syntax

```shell
migrate-ice apply online [flags]
migrate-ice apply airgap "<PATH_TO_BUNDLE>" [flags]
migrate-ice remove [flags]
```

For online installation, specify either `--chef-version` or `--download-url`.
For air-gapped installation, provide a local Chef Infra Client tar bundle.
The tool deletes the regular bundle file when the airgap command ends, including on failure or when no migration is needed.
Keep a separate copy for retries.

`apply` checks flags and existing installations before making changes.
It refuses an Omnibus-based Chef Workstation or ChefDK installation.
When an existing Chef Infra Client is detected, `--fresh-install` reports it and exits without installing; omit the flag to migrate.
Without `--fresh-install`, the tool uses fresh-install mode if it finds no existing Chef Infra Client.

## Flags

The following flags apply to both `apply` modes unless noted otherwise.
Boolean flags default to `false` unless stated otherwise.

<!-- markdownlint-disable MD006 MD007 -->

`--channel <CHANNEL>`
: Online only. Select `stable`, `current`, or `unstable` for a version download.
  The default is `stable`.

`--chef-version <VERSION>`
: Online only. Download a specific Chef Infra Client 19 version in `19.x.y` format.
  Requires `--license-key` and can't be combined with `--download-url`.
  The tool verifies the package against the download metadata's SHA-256 checksum.

`--debug`
: Enable debug logging.
  Logs are written to `/var/log/chef-hab-migrate.log` on Linux and macOS, and `%TEMP%\chef-migration-logs\chef-hab-migrate.log` on Windows.

`--download-url <URL>`
: Online only. Download the Chef Infra Client tar bundle from the specified URL.
  This can't be combined with `--chef-version`.

`--fresh-install`
: Select fresh-install mode.
  Don't use this flag to upgrade an existing Chef Infra Client.

`--fstab <OPTION>`
: During migration, handle an existing `/opt/chef` mount.
  `apply` mounts the device at the Habitat root and unmounts `/opt/chef`; `fail` stops if `/opt/chef` is mounted; `ignore` skips the check.
  The default is `apply`.
  This flag has no effect on Windows.

`--habitat-upgrade`
: Upgrade an existing Habitat installation when the bundled Habitat version is newer.

`--help`
: Show help for the command.

`--license-key <KEY>`
: Provide a Progress Chef license key for the download API.
  Required with `--chef-version`; the tool doesn't configure the key for subsequent Chef Infra Client runs.

`--license-server <URL>`
: Validate and record a license server URL in the migration tool.
  In version 1.2.46, this flag doesn't configure Chef Infra Client or perform license validation.
  Configure licensing separately for Chef Infra Client.

`--preserve-omnibus`
: Keep the existing Omnibus Chef Infra Client instead of removing it after migration.

`--process-config <OPTION>`
: During migration, check `client.rb` for paths referring to `/opt/chef`.
  Choose `error` to stop, `warn` to continue with a warning, or `ignore` to skip the check.
  The default is `error`.

`--selinux-ignore-warnings`
: Ignore warnings when handling the SELinux profile.

`--selinux-profile <PROFILE>`
: Install the `default` SELinux profile or a custom `.te` profile file.

`--set-chef-schedule-task`
: On Windows, create a scheduled task that runs Chef Infra Client every 30 minutes.
  This option is off by default for direct migration-tool runs.

`--sha256 <CHECKSUM>`
: Online only, with `--download-url`. Verify the downloaded bundle against a 64-character hexadecimal SHA-256 checksum.
  Without this flag, a URL download isn't checksum-verified.

`--skip-binlinking`
: Skip creating Habitat command binlinks.

`--skip-old-release-removal`
: Keep older Habitat-based Chef Infra Client releases after installation.
  By default, the tool removes older complete releases after the target is installed.

`--symlink`
: During migration on Linux or macOS, replace matching Omnibus binary paths with links to Habitat-based binaries.
  Requires `--preserve-omnibus`; this flag has no effect on Windows.

<!-- markdownlint-enable MD006 MD007 -->

## Examples

Install a specific version on Linux or macOS:

```shell
sudo migrate-ice apply online --fresh-install --chef-version <VERSION> --license-key "<LICENSE_KEY>"
```

Replace `<VERSION>` with the Chef Infra Client version and `<LICENSE_KEY>` with your license key.
For Windows, run `migrate-ice` from an elevated shell without `sudo`.
Avoid exposing license keys in shell history or shared logs.

Migrate an existing installation while keeping Omnibus and older Habitat releases:

```shell
sudo migrate-ice apply online --chef-version <VERSION> --license-key "<LICENSE_KEY>" --preserve-omnibus --skip-old-release-removal
```

Install from a local bundle on Linux or macOS:

```shell
sudo migrate-ice apply airgap "<PATH_TO_BUNDLE>" --fresh-install
```

Replace `<PATH_TO_BUNDLE>` with the path to a disposable copy of the bundle.
For an upgrade, omit `--fresh-install`.

## Remove releases

The `remove` command removes Habitat-based Chef Infra Client releases, not Omnibus Chef Infra Client or the native package registration.
Select either `--version <VERSION>` to remove every release of one version, or `--all` to remove every version.
The command asks for confirmation; use `--yes` or `-y` to skip the prompt, including when running without a terminal.

```shell
sudo migrate-ice remove --version <VERSION>
```

The command refuses to remove selected releases used by a running process.
It removes launchers that point to removed releases but doesn't relink them to a remaining release.
The Habitat CLI, other Habitat packages, and Chef configuration remain.
If another release remains, use Habitat binlinking to select its launcher.

## More information

- [Chef Download API documentation](/download/)
