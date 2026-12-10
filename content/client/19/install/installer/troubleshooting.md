+++
title = "Chef Infra Client native installer troubleshooting"

[menu.client_19]
title = "Troubleshooting"
identifier = "install/installer/troubleshooting"
parent = "install/installer"
weight = 200
+++

The recovery behavior in this topic applies to packages built with the corresponding installer and migration-tool changes.
Older packages may require different recovery steps.

## Conflicts with Omnibus Chef Workstation or ChefDK

The installer refuses to run when it detects Omnibus-based Chef Workstation or ChefDK.
Habitat-based Chef Workstation can coexist with Chef Infra Client.
Recent packages check for this conflict before installing.
Older packages may fail during post-install instead.

To resolve a conflict, uninstall the Omnibus product or upgrade to Habitat-based Chef Workstation, then reinstall the Chef Infra Client package.
See the [Chef Workstation uninstall guide](/workstation/26.2/uninstall/).
If a previous DEB or RPM install failed during post-install, reinstall the package after resolving the conflict; configuring the existing DEB alone may fail because the staged bundle was removed.

## Invalid license

Check that your Progress Chef license is valid and configure it for Chef Infra Client separately.
The [installer configuration guide](..) explains how to pass `CHEF_LICENSE_KEY` and `CHEF_LICENSE_SERVER` to the migration tool.
Don't include license keys when sharing logs.

## Logs

| Platform | Log location |
| --- | --- |
| Linux and macOS | Package manager output and `/var/log/chef-hab-migrate.log`. |
| Windows | Migration log at `%TEMP%\chef-migration-logs\chef-hab-migrate.log` for the installer account and installer output at `C:\ProgramData\Chef\Logs\chef-infra-install.log`. |

For MSI failures, capture a verbose Windows Installer log with `/l*v <LOG_PATH>`.
The installer account is normally SYSTEM, so its temporary directory may differ from the interactive user's.
MSI exit code `1603` indicates a failure; `3010` indicates success with a reboot required.

## Repair an interrupted installation

If post-install fails after the package manager records the package, an incomplete release may remain.
After correcting the error, reinstall the same package and supply the settings again.
On Linux, use the appropriate command:

```shell
sudo dpkg -i "chef-ice-<VERSION>-linux.deb"
```

```shell
sudo rpm -Uvh --replacepkgs "chef-ice-<VERSION>-linux.rpm"
```

Replace `<VERSION>` with the package version.
On macOS, rerun `installer -pkg "<PATH_TO_PKG>" -target /` with administrator privileges.
On Windows, use the same MSI filename recorded at installation and pass the settings again:

```powershell
msiexec /i "chef-ice-<VERSION>-windows.msi" REINSTALL=ALL REINSTALLMODE=vamus CHEF_PRESERVE_OMNIBUS=1 CHEF_SKIP_OLD_RELEASE_REMOVAL=1 /qn /norestart /l*v C:\chef-ice-repair.log
```

Choose the settings that match your installation.
Don't create an empty `IDENT` file to repair an incomplete release.

If a Linux or macOS installation fails before post-install starts, a `/tmp/chef_env` settings file can remain.
Check for and securely remove any stale file before retrying or installing another package.
