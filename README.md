# Mage2Expert CMS Categories – Hyvä Compatibility

Makes [Mage2Expert CMS Categories](https://magentoexpert.co.in/extensions/cms-category.html) work on stores
that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features, category management and admin settings. This module
only replaces its Luma (RequireJS / jQuery widget / LESS) storefront templates with Hyvä versions built on
Alpine.js and Tailwind CSS, so no RequireJS is loaded on Hyvä pages.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert CMS Categories](https://magentoexpert.co.in/extensions/cms-category.html)
  (`mage2expert/module-cms-category`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-cms-category
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's classes are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

- **CMS page sidebar tree** (Stores → Configuration → Magento Expert → CMS Category Tree): left or right
  sidebar, tree title and root category, following the page layout like the base module
- The current page's category starts open and the current page is highlighted (`aria-current`)
- Expand / collapse buttons for every category, keyboard and screen-reader friendly (`aria-expanded`)
- **"CMS Category Tree" widget** with its title, root category and maximum depth settings
- Category breadcrumbs on CMS pages (provided by the base module, unchanged)
- Works with Hyvä's Content Security Policy (strict CSP) mode

## How it works

The module registers with Hyvä's compatibility module fallback, so on Hyvä themes its templates are used
instead of the base module's templates. Luma themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
