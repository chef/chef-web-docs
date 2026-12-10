+++
title = "Upgrade Chef Infra Client using the migration tool in an online environment"

[menu.client_19]
title = "Online upgrade"
identifier = "install/migration_tool/upgrade_online"
parent = "install/migration_tool"
weight = 20
+++

Use the migration tool to upgrade an Omnibus-based or Habitat-based Chef Infra Client installation.
For a system without an existing installation, follow the [online install guide](/client/19/install/migration_tool/install/).

## Prerequisites

- A supported platform and architecture. See the [Chef Infra Client supported platforms](/platforms/#chef-infra-client-support-19).
- Root privileges on Linux or macOS, or an elevated PowerShell session on Windows.
- Network access to download the migration tool and Chef Infra Client.
- A valid Progress Chef license key for the version download.
- No Omnibus-based Chef Workstation or ChefDK installation on the target.
- A backup and a maintenance window appropriate for your environment.

## Upgrade Chef Infra Client

To upgrade an existing installation:

1. [Download and extract the migration tool](/client/19/install/migration_tool/install/#download-the-migration-tool) for the target platform.

1. Review the [migration-tool behavior and flags](/client/19/install/migration_tool/reference/).
   By default, supported versions remove the Omnibus installation and older complete Habitat-based Chef Infra Client releases after installing the target.
   Use `--preserve-omnibus` or `--skip-old-release-removal` if you need to keep them.
   Before removing Omnibus, the tool waits for running Chef Infra Client processes to finish and stops if they don't finish within five minutes.

1. Run the migration tool on Linux or macOS:

   ```shell
   sudo ./migrate-ice/migrate-ice apply online --chef-version <CLIENT_VERSION> --license-key "<LICENSE_KEY>"
   ```

   On Windows, run this command in an elevated PowerShell session:

   ```powershell
   .\migrate-ice\migrate-ice.exe apply online --chef-version <CLIENT_VERSION> --license-key "<LICENSE_KEY>"
   ```

   Replace `<CLIENT_VERSION>` with a three-part Chef Infra Client 19 version and `<LICENSE_KEY>` with your license key.
   Don't use `--fresh-install` for an upgrade.
   Alternatively, specify `--download-url "<CHEF_TAR_URL>"` and, on supported versions, `--sha256 <CHECKSUM>`.

1. Verify the upgrade in a new shell:

   ```shell
   chef-client --version
   ```

Avoid exposing license keys in shell history or shared logs.

## More information

- [Migration tool CLI reference](/client/19/install/migration_tool/reference/)
- [Chef license configuration](/license/)
