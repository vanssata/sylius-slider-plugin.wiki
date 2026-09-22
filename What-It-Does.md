# What it does

- **Editing workspace** — the live preview is the main surface; settings live
  in a right-hand drawer with Save, language and breakpoint always visible.
- **Per-breakpoint everything** — Desktop / Tablet / Mobile each get their own
  image, optional video and layout settings; anything left empty falls back to
  the wider breakpoint.
- **Per-locale overrides** — translations always override texts and can
  optionally override media and display settings.
- **Slide edit modal** — edit a slide from the grid without leaving it.
- **Style presets** — one-click bundles for sliders and slides, from project
  config and/or admin-managed database presets, with a gallery on the create
  pages and hover try-on in the toolbar.
- **Content animations** — nine entrance types with per-type duration/delay,
  triggered when the slider scrolls into view.
- **Video slides** — self-hosted uploads or an external URL (YouTube via the
  privacy-enhanced `youtube-nocookie` player); the provider layer is extensible.
- **Autoplay, navigation and pagination** — progress bar, five transition
  effects, configurable arrow/pagination placement and styling, keyboard
  navigation, touch swipe, parallax, lazy-loaded media.
- **Symfony UX storefront** — Twig Components plus a `vanssa-slider` Stimulus
  controller; every admin-configured value is exposed as a CSS custom property
  or data attribute for theming.
- **Twig Hooks integration** for the admin CRUD pages and, optionally, the shop
  homepage.
- **Demo fixtures** — a dedicated suite with bundled photos and a video clip.

Full option-by-option reference: [docs/usage/options-reference.md](https://github.com/vanssata/sylius-slider-plugin/blob/2.3/docs/usage/options-reference.md).

Next: [Requirements](Requirements)
