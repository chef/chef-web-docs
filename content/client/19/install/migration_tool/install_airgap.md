+++
title = "Install Chef Infra Client using the migration tool in an air-gapped environment"

[menu.client_19]
title = "Air-gapped install"
identifier = "install/migration_tool/install_airgap"
parent = "install/migration_tool"
weight = 20
+++

Use the migration tool and a local Chef Infra Client tar bundle to install Chef Infra Client without downloading packages on the target.
This procedure is for systems without an existing Chef Infra Client installation.

## Prerequisites

- A supported platform and architecture. See the [Chef Infra Client supported platforms](/platforms/#chef-infra-client-support-19).
- Root privileges on Linux or macOS, or an elevated PowerShell session on Windows.
- A connected system to download the migration tool and Chef Infra Client bundle.
- A valid Progress Chef license and any required access to your license server.
- No Omnibus-based Chef Workstation or ChefDK installation on the target.

## Install Chef Infra Client

To install Chef Infra Client:

1. [Prepare and transfer the migration tool and Chef Infra Client bundle](/client/19/install/migration_tool/upgrade_airgap/#prepare-the-packages).
   Keep a separate copy of the bundle: migration-tool version 1.2.46 deletes the regular bundle file after an airgap run, including a failed run.

1. On Linux or macOS, run:

   ```shell
   sudo ./migrate-ice/migrate-ice apply airgap "<PATH_TO_BUNDLE>" --fresh-install
   ```

   On Windows, run this command in an elevated PowerShell session:

   ```powershell
   .\migrate-ice\migrate-ice.exe apply airgap "<PATH_TO_BUNDLE>" --fresh-install
   ```

   Replace `<PATH_TO_BUNDLE>` with the path to the disposable copy of the Chef Infra Client tar bundle.
   Configure Chef Infra Client licensing separately; the migration tool doesn't configure it for subsequent runs.
   If the tool detects an existing Chef Infra Client, it exits without installing; follow the [air-gapped upgrade guide](/client/19/install/migration_tool/upgrade_airgap/) instead.

1. Verify the installation in a new shell:

   ```shell
   chef-client --version
   ```

## More information

- [Migration tool CLI reference](/client/19/install/migration_tool/reference/)
- [Chef license configuration](/license/)
