# Pint Preset

[![Packagist Version](https://img.shields.io/packagist/v/marcel-breuer/pint-preset)](https://packagist.org/packages/marcel-breuer/pint-preset)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A shared [Laravel Pint](https://laravel.com/docs/pint) configuration for PHP and Laravel projects. Install it once per project and keep the formatting rules in one place instead of copying `pint.json` around.

The preset extends Pint's `laravel` preset. Among other rules, it adds `declare(strict_types=1)`, imports global classes, functions and constants, enforces strict comparisons, orders class members, and formats Blade templates. See [`src/pint.json`](src/pint.json) for the complete list.

## Requirements

- PHP 8.3 or newer (required by current Pint releases)
- Laravel Pint 1.30 or newer (installed with this package)
- Node.js with npm, for Blade formatting

## Installation

```bash
composer require --dev marcel-breuer/pint-preset
npm install --save-dev prettier prettier-plugin-blade prettier-plugin-tailwindcss
```

Pint stops with an error if the three Prettier packages are missing, because the preset enables the `Pint/laravel_blade` rule.

## Usage

Create a `pint.json` in your project root that extends the preset:

```json
{
  "extend": "./vendor/marcel-breuer/pint-preset/src/pint.json"
}
```

Format the project, or only check it in CI:

```bash
./vendor/bin/pint
./vendor/bin/pint --test
```

> [!WARNING]
> `declare_strict_types` and `strict_comparison` can change how existing code behaves. Review the diff and run your tests after the first run.

## Development

```bash
composer install
composer test
```

Changes are listed in the [changelog](CHANGELOG.md).

## License

[MIT](LICENSE)
