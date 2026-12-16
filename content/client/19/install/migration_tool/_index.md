+++
title = "Install Chef Infra Client using the migration tool"
linkTitle = "Migration tool"

[menu.client_19]
title = "Overview"
parent = "install/migration_tool"
weight = 10
+++

The Chef Infra Client migration tool (`migrate-ice`) lets you install or upgrade Chef Infra Client in online and air-gapped environments.
The options and behavior described in these guides depend on the migration-tool version.
Run `migrate-ice apply online --help` or `migrate-ice apply airgap --help` to check the options in your build.

## Key functions

- **Fresh installation:** Install Chef Infra Client
- **Side-by-side installation:** Keep the existing Omnibus installation or older Habitat releases using the applicable options
- **Omnibus upgrade:** Upgrade from Omnibus-based Chef Infra Client 17.x or 18.x versions
- **Habitat upgrade:** Upgrade Habitat-packaged Chef Infra Client releases

## Supported platforms

See the [Chef Infra Client supported platforms](/platforms/#chef-infra-client-support-19) documentation.

## Install guides

To install or upgrade Chef Infra Client, see these guides:

- [Online install](install)
- [Air-gapped install](install_airgap)
- [Online upgrade](upgrade_online)
- [Air-gapped upgrade](upgrade_airgap)
- [`migrate-ice` CLI reference](reference)

## More information

- [Chef Download API documentation](https://docs.chef.io/download/)
