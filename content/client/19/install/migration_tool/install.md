+++
title = "Install Chef Infra Client using the migration tool in an online environment"

[menu.client_19]
title = "Online install"
identifier = "install/migration_tool/install_online"
parent = "install/migration_tool"
weight = 20
+++

Use the migration tool to install Chef Infra Client on a system without an existing Chef Infra Client installation.
For an existing installation, follow the [online upgrade guide](/client/19/install/migration_tool/upgrade_online/).

## Prerequisites

- A supported platform and architecture. See the [Chef Infra Client supported platforms](/platforms/#chef-infra-client-support-19).
- Root privileges on Linux or macOS, or an elevated PowerShell session on Windows.
- Network access to download the migration tool and Chef Infra Client.
- A valid Progress Chef license key for the version download.
- No Omnibus-based Chef Workstation or ChefDK installation on the target.

## Download the migration tool

To obtain the tool for your target platform:

1. Retrieve the migration-tool package metadata:

   ```shell
   curl -fsSL "https://chefdownload-commercial.chef.io/stable/migrate-ice/packages?v=<TOOL_VERSION>&license_id=<LICENSE_ID>"
   ```

   Replace `<TOOL_VERSION>` with the migration-tool version and `<LICENSE_ID>` with your license ID.
   The endpoint returns metadata, not the archive.
   Select the download URL for your operating system and architecture from the response.
   In Windows PowerShell, use `curl.exe` instead of `curl`.

1. Download and extract the matching archive on the target.
   For Linux or macOS, replace `<MIGRATION_TOOL_URL>` with the selected URL:

   ```shell
   curl -fL "<MIGRATION_TOOL_URL>" -o migrate-ice.tar.gz
   mkdir -p migrate-ice
   tar -xzf migrate-ice.tar.gz -C migrate-ice
   ```

   For Windows, run:

   ```powershell
   Invoke-WebRequest -Uri "<MIGRATION_TOOL_URL>" -OutFile "migrate-ice.zip"
   Expand-Archive -Path "migrate-ice.zip" -DestinationPath "migrate-ice"
   ```

1. Verify the tool and its available options:

   ```shell
   ./migrate-ice/migrate-ice --version
   ./migrate-ice/migrate-ice apply online --help
   ```

   On Windows, use `.\migrate-ice\migrate-ice.exe` in place of `./migrate-ice/migrate-ice`.

## Install Chef Infra Client

To install a specific Chef Infra Client version:

1. Run the migration tool on Linux or macOS:

   ```shell
   sudo ./migrate-ice/migrate-ice apply online --fresh-install --chef-version <CLIENT_VERSION> --license-key "<LICENSE_KEY>"
   ```

   On Windows, run this command in an elevated PowerShell session:

   ```powershell
   .\migrate-ice\migrate-ice.exe apply online --fresh-install --chef-version <CLIENT_VERSION> --license-key "<LICENSE_KEY>"
   ```

   Replace `<CLIENT_VERSION>` with a three-part Chef Infra Client 19 version and `<LICENSE_KEY>` with your license key.
   The tool verifies a version download against the download metadata's SHA-256 checksum in supported versions.
   Alternatively, specify `--download-url "<CHEF_TAR_URL>"` and, on supported versions, `--sha256 <CHECKSUM>`.
   See the [CLI reference](/client/19/install/migration_tool/reference/) for options and version-specific behavior.

1. Verify the installation in a new shell:

   ```shell
   chef-client --version
   ```

If the tool detects an existing Chef Infra Client, `--fresh-install` exits without installing.
Avoid exposing license keys in shell history or shared logs.

## More information

- [Chef Download API documentation](/download/)
- [Chef license configuration](/license/)
