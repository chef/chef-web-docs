+++
title = "Install Chef Infra Client with a native installer"
linkTitle = "Native installer"

[menu.client_19]
title = "Install"
identifier = "install/installer/install"
parent = "install/installer"
weight = 10
+++

<!-- cspell:ignore BINLINKING -->

The Chef Infra Client native installers provide packages for Windows, macOS, Debian, and RPM-based Linux distributions.
Package availability and installer behavior depend on the release.
The behavior and settings described in this topic apply to packages built with the corresponding installer and migration-tool changes; older packages may behave differently.

The package includes the Habitat-based Chef Infra Client bundle and `migrate-ice`.
The post-install step runs the migration tool against the bundled archive, so the target doesn't need internet access to download Chef Infra Client during installation.

## Supported platforms

See the [Chef Infra Client supported platforms](/platforms/#chef-infra-client-support-19) documentation.

## Prerequisites

This installation process has the following prerequisites:

- Omnibus-based Chef Workstation and ChefDK aren't installed on the target system.
  Habitat-based Chef Workstation can coexist with Chef Infra Client.
- On Debian-based systems, the dpkg package manager is installed on the target system.
- On RPM-based systems, the RPM and either the DNF or Yum package managers are installed on the target system.

  For Amazon Linux 2, use the RPM and Yum package managers.

- You have a valid Progress Chef license key.
- You have administrator or root privileges.
- You can download the package on the target system or transfer it from a connected system.

## Install Chef Infra Client

To install Chef Infra Client, follow these steps:

1. Download the Chef Infra Client installer.

    {{< accordion-list data-allow-all-closed="true" >}}

    {{< accordion-item accordion-title="Download Debian-based installer" >}}

    For Debian-based distributions:

    - Using Wget:

      For x86-64 (amd64):

      ```sh
      wget -O "chef-ice-<VERSION>-linux.deb" "https://chefdownload-commercial.chef.io/stable/chef-ice/download?eol=false&license_id=<LICENSE_ID>&m=x86_64&p=linux&pm=deb&v=<VERSION>"
      ```

      For ARM (aarch64):

      ```sh
      wget -O "chef-ice-<VERSION>-linux.deb" "https://chefdownload-commercial.chef.io/stable/chef-ice/download?eol=false&license_id=<LICENSE_ID>&m=aarch64&p=linux&pm=deb&v=<VERSION>"
      ```

    - Using curl:

      For x86-64 (amd64):

      ```sh
      curl -fL -o "chef-ice-<VERSION>-linux.deb" "https://chefdownload-commercial.chef.io/stable/chef-ice/download?eol=false&license_id=<LICENSE_ID>&m=x86_64&p=linux&pm=deb&v=<VERSION>"
      ```

      For ARM (aarch64):

      ```sh
      curl -fL -o "chef-ice-<VERSION>-linux.deb" "https://chefdownload-commercial.chef.io/stable/chef-ice/download?eol=false&license_id=<LICENSE_ID>&m=aarch64&p=linux&pm=deb&v=<VERSION>"
      ```

    {{< /accordion-item >}}
    {{< accordion-item accordion-title="Download RPM-based installer" >}}

    For RPM-based distributions:

    - Using Wget:

      For x86-64 (amd64):

      ```sh
      wget -O "chef-ice-<VERSION>-linux.rpm" "https://chefdownload-commercial.chef.io/stable/chef-ice/download?eol=false&license_id=<LICENSE_ID>&m=x86_64&p=linux&pm=rpm&v=<VERSION>"
      ```

      For ARM (aarch64):

      ```sh
      wget -O "chef-ice-<VERSION>-linux.rpm" "https://chefdownload-commercial.chef.io/stable/chef-ice/download?eol=false&license_id=<LICENSE_ID>&m=aarch64&p=linux&pm=rpm&v=<VERSION>"
      ```

    - Using curl:

      For x86-64 (amd64):

      ```sh
      curl -fL -o "chef-ice-<VERSION>-linux.rpm" "https://chefdownload-commercial.chef.io/stable/chef-ice/download?eol=false&license_id=<LICENSE_ID>&m=x86_64&p=linux&pm=rpm&v=<VERSION>"
      ```

      For ARM (aarch64):

      ```sh
      curl -fL -o "chef-ice-<VERSION>-linux.rpm" "https://chefdownload-commercial.chef.io/stable/chef-ice/download?eol=false&license_id=<LICENSE_ID>&m=aarch64&p=linux&pm=rpm&v=<VERSION>"
      ```

    {{< /accordion-item >}}
    {{< accordion-item accordion-title="Download Windows installer" >}}

    For Windows:

    - Using curl:

      ```sh
      curl -fL -o "chef-ice-<VERSION>-windows.msi" "https://chefdownload-commercial.chef.io/stable/chef-ice/download?eol=false&license_id=<LICENSE_ID>&m=x86_64&p=windows&pm=msi&v=<VERSION>"
      ```

    - Using PowerShell:

      ```ps1
      Invoke-WebRequest -Uri "https://chefdownload-commercial.chef.io/stable/chef-ice/download?eol=false&license_id=<LICENSE_ID>&m=x86_64&p=windows&pm=msi&v=<VERSION>" -OutFile "chef-ice-<VERSION>-windows.msi"
      ```

    {{< /accordion-item >}}
    {{< accordion-item accordion-title="Download macOS installer" >}}

    On a connected system, retrieve the package metadata:

    ```shell
    curl -fsSL "https://chefdownload-commercial.chef.io/stable/chef-ice/packages?v=<VERSION>&license_id=<LICENSE_ID>"
    ```

    Replace `<VERSION>` with the Chef Infra Client version and `<LICENSE_ID>` with your license ID.
    Select the macOS DMG URL for your architecture from the response and download it.
    The macOS package described here is built for Apple silicon and installs on the startup disk.

    {{< /accordion-item >}}
    {{< /accordion-list >}}

1. Go to the directory with the installer and install the package.

   {{< accordion-list data-allow-all-closed="true" >}}

   {{< accordion-item accordion-title="Install on Debian-based distributions" >}}

   For Debian-based distributions:

   ```sh
   sudo dpkg -i "chef-ice-<VERSION>-linux.deb"
   ```

   {{< /accordion-item >}}
   {{< accordion-item accordion-title="Install on RPM-based distributions" >}}

   For RPM-based distributions:

   ```sh
   sudo dnf install "chef-ice-<VERSION>-linux.rpm" -y
   ```

   or:

   ```sh
   sudo rpm -ivh "chef-ice-<VERSION>-linux.rpm"
   ```

   {{< /accordion-item >}}
   {{< accordion-item accordion-title="Install on Windows" >}}

   Install on Windows:

   - Open the MSI package and follow the installer prompts.

   or:

   - Run this command in an elevated PowerShell session:

     ```powershell
     msiexec /i "chef-ice-<VERSION>-windows.msi"
     ```

   {{< /accordion-item >}}
   {{< accordion-item accordion-title="Install on macOS" >}}

   Mount the DMG, then install the `.pkg` on the startup disk:

   ```shell
   sudo installer -pkg "<PATH_TO_PKG>" -target /
   ```

   Replace `<PATH_TO_PKG>` with the path to the package on the mounted volume.

   {{< /accordion-item >}}
   {{< /accordion-list >}}

   Replace `<VERSION>` with the Chef Infra Client version and `<LICENSE_ID>` in the download URLs with your license ID.

1. Verify the installation:

    ```sh
    chef-client --version
    ```

## Installer behavior

The installer detects an existing Omnibus or Habitat-based Chef Infra Client and selects migration or fresh-install mode.
By default, migration removes the Omnibus installation and older complete Habitat-based Chef Infra Client releases after installing the target release.
It creates command launchers using Habitat binlinks.
Existing Chef configuration is preserved.
Review the options below before upgrading, especially if you need to keep an existing installation.

On Linux, package payloads are staged under `/hab/migration`; on macOS, they're staged under `/opt/hab/migration`.
On Windows, the default is `C:\hab\migration`, and the MSI install location determines the Habitat root unless `FS_ROOT` overrides it.
The MSI creates a scheduled task to run Chef Infra Client every 30 minutes by default.

## Configure the installer

The following settings require an installer built with settings support.
Boolean settings accept `true`, `false`, `1`, `0`, `yes`, `no`, `on`, or `off`.
Invalid values cause an error.

| Setting | Effect |
| --- | --- |
| `CHEF_PRESERVE_OMNIBUS` | Keep the Omnibus Chef Infra Client installation. |
| `CHEF_SKIP_OLD_RELEASE_REMOVAL` | Keep older Habitat-based Chef Infra Client releases. |
| `CHEF_SKIP_BINLINKING` | Skip creating command launchers. |
| `CHEF_MIGRATE_DEBUG` | Enable migration-tool debug logging. |
| `CHEF_LICENSE_KEY` | Pass the license key to the migration tool. |
| `CHEF_LICENSE_SERVER` | Pass the license server URL to the migration tool. See the [CLI reference](../migration_tool/reference/) for its behavior. |
| `CHEF_FRESH_INSTALL` | On Linux and macOS, force fresh-install mode with `true` or suppress it with `false`. Unset selects automatic detection. |
| `CHEF_FSTAB` | On Linux, select mount handling: `apply`, `fail`, or `ignore`. |
| `CHEF_MIGRATE_EXTRA_ARGS` | On Linux and macOS, pass additional migration-tool arguments. Values are split on whitespace; quoting isn't interpreted. |

On Linux, pass settings in the environment when the package manager preserves it, or use `/tmp/chef_env`.
On macOS, use `/tmp/chef_env` because the installer doesn't pass environment variables to package scripts.
The file takes precedence over environment variables and must be a root-owned regular file that isn't group- or world-writable.
The installer parses supported `KEY=VALUE` lines instead of sourcing the file.

For example, to keep the Omnibus installation and older releases, create the settings file before installing:

```shell
printf 'CHEF_PRESERVE_OMNIBUS=1\nCHEF_SKIP_OLD_RELEASE_REMOVAL=1\n' | sudo sh -c 'umask 077; cat > /tmp/chef_env'
```

The post-install step deletes the file when it exits.
If installation is interrupted before post-install starts, check for and securely remove any stale `/tmp/chef_env` before another installation.

On Windows, pass public MSI properties to an elevated command prompt.
For example:

```powershell
msiexec /i "chef-ice-<VERSION>-windows.msi" /qn /norestart CHEF_PRESERVE_OMNIBUS=1 CHEF_SKIP_OLD_RELEASE_REMOVAL=1 /l*v C:\chef-ice-install.log
```

Replace `<VERSION>` with the package version.
The MSI reads `CHEF_LICENSE_KEY` and `CHEF_LICENSE_SERVER` from the machine, process, or user environment, not from MSI properties.
The other supported properties can fall back to environment variables.
Avoid putting license keys in command history or MSI logs.
Passing these settings to the migration tool doesn't configure licensing for subsequent Chef Infra Client runs.

## Upgrade and remove

Use the platform's package manager to upgrade the native package.
For RPM packages, use an upgrade operation such as `rpm -U`, rather than the fresh-install `rpm -i` operation.
On Windows, a newer MSI replaces the existing MSI registration.

On removal, RPM and DEB packages uninstall their associated Chef Infra Client version, not the Habitat CLI, other Habitat packages, or the Omnibus installation.
On macOS, use the uninstall command included on the DMG or the script under `/opt/hab/migration`.
Package upgrades don't run the removal step.
To remove Habitat-based releases independently of the native package, see the [migration-tool remove command](../migration_tool/reference/#remove-releases).

## More information

- [Chef Download API documentation](https://docs.chef.io/download/)
- [Native installer troubleshooting](troubleshooting)
