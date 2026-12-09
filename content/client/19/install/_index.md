+++
title = "Install Chef Infra Client"
linkTitle = "Install"

[menu]
  [menu.client_19]
    title = "Overview"
    identifier = "install/overview"
    parent = "install"
    weight = 10
+++

Use either a native installer or the Chef Infra Client migration tool to install or upgrade Chef Infra Client.

## Supported platforms

See the [Chef Infra Client supported platforms](/platforms/#chef-infra-client-support-19) documentation.

## Native installers

The [Chef Infra Client native installers](installer) provide packages for Windows, macOS, Debian, and RPM-based Linux distributions.
Availability depends on the platform and package release.

## Migration tool

The [Chef Infra Client migration tool](migration_tool) (`migrate-ice`) lets you install or upgrade Chef Infra Client in online and air-gapped environments.

**Key functions:**

- **Fresh installation:** Install Chef Infra Client
- **Side-by-side installation:** Keep the existing Omnibus installation or older Habitat releases using the applicable options
- **Omnibus upgrade:** Upgrade from Omnibus-based Chef Infra Client 17.x or 18.x versions
- **Habitat upgrade:** Upgrade from Habitat-packaged Chef Infra Client releases

## More information

- [Chef Download API documentation](https://docs.chef.io/download/)
