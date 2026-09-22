# Homepage placement via Twig Hooks

The plugin ships `config/twig_hooks/shop.yaml` with an **empty** hook map —
it registers no storefront hookables of its own, so placement is your own
project's configuration. Putting the fixture suite's
`fashion-classic-arrows` slider on the homepage — the two steps chain
together — looks like this:

```yaml
# config/packages/vanssa_sylius_slider.yaml
sylius_twig_hooks:
    hooks:
        'sylius_shop.homepage.index':
            banner:
                enabled: false
            vanssa_sylius_slider_homepage:
                component: 'vanssa_sylius_slider:shop:homepage_slider'
                props:
                    code: 'fashion-classic-arrows'
                priority: 400
```

`sylius_shop.homepage.index` is Sylius core's hookable; its own hookables
are `banner` (priority 300), `latest_deals` (200), `new_collection` (100)
and `latest_products` (0), so a priority above 300 puts the slider at the
top. Disabling `banner` is optional — without it you get both. The
`homepage_slider` component applies the channel restriction and renders
nothing when no enabled slider matches the code and channel — no error, no
placeholder — which is the first thing to check if nothing appears. Other
placements (a single slide, a CMS block, the direct routes) are in
[docs/usage/storefront.md](https://github.com/vanssata/sylius-slider-plugin/blob/2.3/docs/usage/storefront.md).

Next: [Upgrading](Upgrading)
