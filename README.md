# Stell Blue with Colors Theme

[![Lint](https://github.com/home-assistant-community-themes/stell-blue-with-colors/actions/workflows/lint.yml/badge.svg?branch=master)](https://github.com/home-assistant-community-themes/stell-blue-with-colors/actions/workflows/lint.yml)
[![hacs_badge](https://img.shields.io/badge/HACS-Default-orange.svg)](https://github.com/hacs/integration)

<a href="https://www.buymeacoffee.com/maartenpaauw" target="_blank"><img src="https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png" alt="Buy Me A Coffee" style="height: auto !important;width: auto !important;" ></a>

> The Stell Blue with Colors Theme by joselito11

## Screenshots

### Overview

![Theme - Overview](https://raw.githubusercontent.com/home-assistant-community-themes/stell-blue-with-colors/master/docs/theme-overview.png)

### Map

![Theme - Map](https://raw.githubusercontent.com/home-assistant-community-themes/stell-blue-with-colors/master/docs/theme-map.png)

### Logbook

![Theme - Logbook](https://raw.githubusercontent.com/home-assistant-community-themes/stell-blue-with-colors/master/docs/theme-logbook.png)

### History

![Theme - History](https://raw.githubusercontent.com/home-assistant-community-themes/stell-blue-with-colors/master/docs/theme-history.png)

### Developer Tools

![Theme - Developer Tools](https://raw.githubusercontent.com/home-assistant-community-themes/stell-blue-with-colors/master/docs/theme-developer-tools.png)

### Configuration

![Theme - Configuration](https://raw.githubusercontent.com/home-assistant-community-themes/stell-blue-with-colors/master/docs/theme-configuration.png)

### Profile

![Theme - Profile](https://raw.githubusercontent.com/home-assistant-community-themes/stell-blue-with-colors/master/docs/theme-profile.png)

## Installation

Add the following code to your `configuration.yaml` file (reboot required).

```yaml
frontend:
  ... # your configuration.
  themes: !include_dir_merge_named themes
  ... # your configuration.
```

### HACS

1. Go to the Community Store.
2. Search for `Stell Blue with Colors`.
3. Navigate to `Stell Blue with Colors` theme.
4. Press `Install`.
6. Go to services and trigger the `frontend.reload_themes` service.

### Manual

Clone this repository in your existing (or create it) `themes/` folder.

```bash
cd themes/
git clone https://github.com/home-assistant-community-themes/stell-blue-with-colors.git
```

Or using submodules:

```bash
cd themes/
git submodule add https://github.com/home-assistant-community-themes/stell-blue-with-colors.git
```

## Development

With Docker and Compose installed, run these from this repository:

```bash
docker compose up               # Home Assistant with this theme, at http://localhost:8123
docker compose run --rm lint    # the pull request check
```

Sign in with `dev` / `dev`. Saving `themes/stell_blue_with_colors.yaml` updates the open page. The "Theme check" dashboard shows the common cards and controls.

Editors that support [dev containers](https://containers.dev/supporting) can open this repository in the same container.
