# Installation

## 1. Register the recipe endpoint

The plugin ships its own [Flex recipe endpoint](https://github.com/vanssata/sylius-slider-plugin/blob/2.3/docs/FLEX_RECIPE.md), which
lets `composer require` auto-register the bundle, its config import, its
routes and its Stimulus controller manifests. `composer config --json
extra.symfony.endpoint` **replaces** the whole array, though: a stock
Sylius-Standard project already lists Sylius's own recipes endpoint there,
and a naive two-entry command silently drops it, after which Sylius's own
recipes stop resolving.

*Option A — with the `composer config` command:*

```bash
composer config --json extra.symfony.endpoint '["https://api.github.com/repos/Sylius/SyliusRecipes/contents/index.json?ref=flex/main","https://raw.githubusercontent.com/vanssata/sylius-slider-plugin/2.3/flex/index.json","flex://defaults"]'
```

The first entry is Sylius's own recipes endpoint — keep it, since a plain
Sylius-Standard project already ships it and this command has to restate the
whole array. `flex://defaults` stays last: Flex tries each endpoint in order
and falls back to it.

*Option B — editing `composer.json` by hand*, for projects that prefer it,
or whose `extra.symfony` block already carries other keys:

```json
{
    "extra": {
        "symfony": {
            "endpoint": [
                "https://api.github.com/repos/Sylius/SyliusRecipes/contents/index.json?ref=flex/main",
                "https://raw.githubusercontent.com/vanssata/sylius-slider-plugin/2.3/flex/index.json",
                "flex://defaults"
            ]
        }
    }
}
```

The plugin's entry goes before `flex://defaults` — order is significant,
since Flex resolves endpoints in order and stops at the first match. This is
equivalent to Option A.

## 2. Install the package

```bash
composer require vanssa/sylius-slider-plugin -W
bin/console doctrine:migrations:migrate -n
yarn install --force && yarn build && bin/console assets:install && bin/console sylius:install:assets
```

`--force` matters on the first install too: Yarn Classic *copies* `file:`
dependencies into `node_modules` instead of symlinking them, so a plain
`yarn install` can leave a stale copy of the plugin's assets in place.

The Flex recipe registers the bundle, imports the config, mounts the admin
and shop routes, and patches the storefront pair into your
`assets/shop/controllers.json` and the full 14-controller set into your
`assets/admin/controllers.json`. Separately, core Flex's
`PackageJsonSynchronizer` seeds your root `assets/controllers.json` with all
14 controllers, but only the storefront pair active — the per-context files
above take precedence in both builds. Manual wiring, the frontend contract
and the optional Twig Hooks homepage integration are in
[docs/usage/getting-started.md](https://github.com/vanssata/sylius-slider-plugin/blob/2.3/docs/usage/getting-started.md);
[docs/FLEX_RECIPE.md](https://github.com/vanssata/sylius-slider-plugin/blob/2.3/docs/FLEX_RECIPE.md) explains what the endpoint resolves
and writes.

## 3. Load the demo fixtures (optional)

Optional — meant for trying the plugin out or developing against it, not for
loading on a production shop:

```bash
bin/console sylius:fixtures:load vanssa_sylius_slider_demo -n
```

`sylius:fixtures:load` takes the suite name as a **positional argument** —
there is no `--suite` option, and passing one aborts the command. The suite
(`vanssa_sylius_slider_demo`, defined in `config/fixtures.yaml`) creates six
demo sliders, one per shipped style preset, with bundled photos and a video
clip. The full table of what it seeds is in
[docs/usage/getting-started.md](https://github.com/vanssata/sylius-slider-plugin/blob/2.3/docs/usage/getting-started.md#demo-fixtures).

Next: [Homepage placement via Twig Hooks](Homepage-Placement-via-Twig-Hooks)
