# drupal-theme

Create a custom Drupal theme the way you want it. The skill first looks at what the project already has, asks how the theme should be built, and then generates exactly that.

## Usage

```
/drupal-theme
/drupal-theme my_theme
```

Or just describe it: "create a theme called my_theme". Say "defaults" to skip the questions.

## What it asks

The skill looks at the installed themes, the current default and admin theme, the available starterkits and whether `npm` exists, and then asks everything in one message:

| Question | Options (default first) |
|---|---|
| Name | Machine name, label and short description |
| Starting point | **Starterkit copy** · sub-theme of an installed theme · sub-theme of a contrib base theme not installed yet · minimal theme from scratch |
| Role | Front-end (default) · administration · both. Set as default/admin now? Default: no |
| Regions | Keep the source theme's regions (default) or give a custom list |
| Styling | Plain CSS (default) · SCSS · PostCSS · Tailwind |
| Extras | Single Directory Components, theme settings form, breakpoints, template overrides, custom logo/favicon |

### Starterkit or sub-theme?

- **Starterkit copy:** a standalone theme you own. Core updates never break it. Generated with Drupal's `generate-theme` command.
- **Sub-theme:** inherits from a base theme and follows its changes. If you pick Olivero or Claro the skill warns you that core marks them `@internal`, so their markup can change between minor releases.
- **Contrib base theme:** the skill installs it first (see [drupal-install](drupal-install)) and uses its own sub-theme generator when its README documents one.

A sub-theme that declares no regions gets Drupal's default regions, not the base theme's. The skill copies the base theme's regions into the new `.info.yml` so nothing is lost.

## What it creates

```
web/themes/custom/my_theme/
├── my_theme.info.yml
├── my_theme.libraries.yml
├── my_theme.theme
├── css/style.css
└── templates/
```

Plus whatever extras you chose (`components/`, `theme-settings.php`, `my_theme.breakpoints.yml`, `package.json`, copied templates).

## Safe by default

- The theme is enabled, but **not** made the default or admin theme unless you say so.
- No npm or Composer package is installed without asking.
- The machine name is checked against every existing theme and module.
- At the end it checks that the theme is listed as enabled, requests the front page (HTTP status), and runs PHPCS on the theme. If the front page breaks after switching the default theme, it offers to revert.

## Related skills

- [drupal-contrib](drupal-contrib) — prepare the theme for publication on drupal.org
- [drupal-install](drupal-install) — install a contrib base theme
- [drupal-cr](drupal-cr) — rebuild caches after changes
