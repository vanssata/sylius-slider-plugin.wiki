# Upgrading

```bash
composer update vanssa/sylius-slider-plugin
composer recipes:update vanssa/sylius-slider-plugin
bin/console doctrine:migrations:migrate -n
yarn install --force && yarn build && bin/console assets:install
```

`composer recipes:update` re-applies the Flex recipe's patches — this is what
picks up a changed recipe `ref`, such as the controller-manifest split added
in 2.3.2. Yarn Classic *copies* `file:` dependencies instead of symlinking
them, so `yarn install --force` is not optional after an upgrade — a plain
install can keep serving a stale copy of the plugin's assets. Check
[CHANGELOG.md](https://github.com/vanssata/sylius-slider-plugin/blob/2.3/CHANGELOG.md) for new config keys, migrations or controller
manifest changes; see [UPGRADE.md](https://github.com/vanssata/sylius-slider-plugin/blob/2.3/UPGRADE.md) for the 2.3.2 controller-split
migration specifically.

Next: [Documentation](Documentation)
