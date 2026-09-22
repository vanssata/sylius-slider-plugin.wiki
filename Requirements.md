# Requirements

| Dependency | Version |
| --- | --- |
| PHP | `>= 8.3` |
| Sylius | `^2.1` |
| Symfony | `^7.4` |
| `symfony/ux-turbo` | `^2.22` |
| Node.js | `>= 20` (Yarn Classic v1) |

The frontend requires an Encore + `@symfony/stimulus-bridge` build (the
Sylius-Standard default). **AssetMapper is not supported** — the plugin ships
no importmap entries.

## api-platform pin

`composer.json` temporarily pins `api-platform/metadata`,
`api-platform/symfony`, `api-platform/doctrine-common` and
`api-platform/doctrine-orm` below `4.3` via a `conflict` block: a fresh install
resolving api-platform `4.3.x` breaks `cache:warmup` in Sylius's ApiBundle
routing. Keep those sub-packages below `4.3` in your project until the pin is
lifted.

Next: [Installation](Installation)
