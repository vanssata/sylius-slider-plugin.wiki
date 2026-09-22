# Vanssa Sylius Slider Plugin

A Sylius 2.x plugin for building and managing rich storefront sliders and
banners: a two-column admin workspace with a live preview, per-breakpoint
media and layout, per-locale overrides, one-click style presets, content
animations and video slides (self-hosted or YouTube) — rendered on the
storefront through Symfony UX (Stimulus + Twig Components) and Twig Hooks.

[![Build](https://github.com/vanssata/sylius-slider-plugin/actions/workflows/build.yaml/badge.svg)](https://github.com/vanssata/sylius-slider-plugin/actions/workflows/build.yaml)
[![Packagist Version](https://img.shields.io/packagist/v/vanssa/sylius-slider-plugin.svg)](https://packagist.org/packages/vanssa/sylius-slider-plugin)
[![Packagist Downloads](https://img.shields.io/packagist/dt/vanssa/sylius-slider-plugin.svg)](https://packagist.org/packages/vanssa/sylius-slider-plugin)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/vanssata/sylius-slider-plugin/blob/2.3/LICENSE)

![Editing workspace](https://raw.githubusercontent.com/vanssata/sylius-slider-plugin/2.3/docs/media/admin-workspace.gif)

## Quick start

```bash
composer require vanssa/sylius-slider-plugin -W
bin/console doctrine:migrations:migrate -n
yarn install --force && yarn build && bin/console assets:install && bin/console sylius:install:assets
```

Register the Flex recipe endpoint first — see [Installation](Installation) for the full steps.

## Wiki contents

| Page | What it covers |
| --- | --- |
| [Feature tour](Feature-Tour) | GIF walkthrough of the workspace, presets and storefront |
| [What it does](What-It-Does) | Feature overview |
| [Requirements](Requirements) | PHP, Sylius, Symfony, Node.js and the api-platform pin |
| [Installation](Installation) | Recipe endpoint, package install, demo fixtures |
| [Homepage via Twig Hooks](Homepage-Placement-via-Twig-Hooks) | Putting a slider on the shop homepage |
| [Upgrading](Upgrading) | Updating to a newer plugin version |
| [Documentation](Documentation) | Index of the in-repo user and developer docs |
| [License](License) | MIT + Sylius trademark note |
