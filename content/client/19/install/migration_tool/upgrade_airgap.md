+++
title = "Upgrade Chef Infra Client using the migration tool in an air-gapped environment"

[menu.client_19]
title = "Air-gapped upgrade"
identifier = "install/migration_tool/upgrade_airgap"
parent = "install/migration_tool"
weight = 20
+++

Use the migration tool and a local Chef Infra Client tar bundle to upgrade an Omnibus-based or Habitat-based installation without downloading packages on the target.

## Prerequisites

- A supported platform and architecture. See the [Chef Infra Client supported platforms](/platforms/#chef-infra-client-support-19).
- Root privileges on Linux or macOS, or an elevated PowerShell session on Windows.
- A connected system to download the migration tool and Chef Infra Client bundle.
- A valid Progress Chef license and any required access to your license server.
- No Omnibus-based Chef Workstation or ChefDK installation on the target.
- A backup and a maintenance window appropriate for your environment.

## Prepare the packages

To prepare the target:

1. On a connected system, retrieve metadata for both packages:

   ```shell
   curl -fsSL "https://chefdownload-commercial.chef.io/stable/migrate-ice/packages?v=<TOOL_VERSION>&license_id=<LICENSE_ID>"
   curl -fsSL "https://chefdownload-commercial.chef.io/stable/chef-ice/packages?v=<CLIENT_VERSION>&license_id=<LICENSE_ID>"
   ```

   Replace `<TOOL_VERSION>` and `<CLIENT_VERSION>` with the respective versions and `<LICENSE_ID>` with your license ID.
   The responses contain metadata, not package archives.
   Select the migration-tool archive and Chef Infra Client **tar bundle** for the target operating system and architecture.
   In Windows PowerShell, use `curl.exe` instead of `curl`.

1. Download the two archives using their URLs from the metadata.
   Verify their checksums using the metadata and transfer them to the target using your approved transfer method.
   Keep a separate copy of the Chef Infra Client bundle: migration-tool version 1.2.46 deletes the regular bundle file after an airgap run, including a failed run.

1. On the target, extract the migration tool.
   On Linux or macOS:

   ```shell
   mkdir -p migrate-ice
   tar -xzf "<PATH_TO_TOOL_ARCHIVE>" -C migrate-ice
   ```

   On Windows:

   ```powershell
   Expand-Archive -Path "<PATH_TO_TOOL_ARCHIVE>" -DestinationPath "migrate-ice"
   ```

   Replace `<PATH_TO_TOOL_ARCHIVE>` with the path to the migration-tool archive.
   Don't extract the Chef Infra Client tar bundle.

## Upgrade Chef Infra Client

To upgrade the target:

1. Review the [migration-tool behavior and flags](/client/19/install/migration_tool/reference/).
   By default, supported versions remove the Omnibus installation and older complete Habitat-based Chef Infra Client releases after installing the target.
   Use `--preserve-omnibus` or `--skip-old-release-removal` if you need to keep them.
   Before removing Omnibus, the tool waits for running Chef Infra Client processes to finish and stops if they don't finish within five minutes.

1. On Linux or macOS, run:

   ```shell
   sudo ./migrate-ice/migrate-ice apply airgap "<PATH_TO_BUNDLE>"
   ```

   On Windows, run this command in an elevated PowerShell session:

   ```powershell
   .\migrate-ice\migrate-ice.exe apply airgap "<PATH_TO_BUNDLE>"
   ```

   Replace `<PATH_TO_BUNDLE>` with the path to the disposable copy of the Chef Infra Client tar bundle.
   Don't use `--fresh-install` for an upgrade.
   Configure Chef Infra Client licensing separately; the migration tool doesn't configure it for subsequent runs.

1. Verify the upgrade in a new shell:

   ```shell
   chef-client --version
   ```

## More information

- [Migration tool CLI reference](/client/19/install/migration_tool/reference/)
- [Chef license configuration](/license/)
