# MageSuite_Category

## Overview

- Module: `MageSuite_Category`
- Namespace: `MageSuite\Category`
- Package: `creativestyle/magesuite-category`
- GitLab repo: `magesuite/category`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Catalog`: category EAV attributes and admin category form
  - `MageSuite_ThemeHelpers` (not declared in `module.xml` or composer): attribute codes come from `\MageSuite\ThemeHelpers\Block\Category\View\Headline` constants, which also read the attributes on the frontend

## Summary

Adds category EAV attributes used by other MageSuite packages: `category_identifier` (an extra CSS/developer identifier read by navigation and content constructor) and the SEO headline settings `headline_html_tag` (h1–h6) and `hide_headline`. It holds no frontend logic of its own; it only installs the attributes and places them in the admin category form, including the Adobe Commerce staging form.

## Features

### 1. Category identifier

- Entry: `Setup/InstallData.php` (legacy, runs once on install); field in `view/adminhtml/ui_component/category_form.xml` and `catalogstaging_category_update_form.xml`, fieldset `design`, labelled "Category group"
- DB: category attribute `category_identifier` (varchar, global)
- Logic:
  - read by `magesuite-navigation` (`Model/Navigation/Item::getCategoryIdentifier()`, `data-category-identifier` in theme-creativeshop navigation templates) and `magesuite-content-constructor-frontend` (`DataProviders/NavigationDataProvider`)

### 2. Category headline tag and visibility (TOYS-859)

- Why: SEO; marketing wants to hide the category name or render it with a different heading level
- Entry: data patches `Setup/Patch/Data/AddHeadlineHtmlTagAttribute.php`, `AddHideHeadlineAttribute.php` (revertable); source models in `Model/Attribute/Source/`; fields in fieldset `display_settings` of both category forms
- DB: category attributes `headline_html_tag` (varchar, select h1–h6), `hide_headline` (int, select No/Yes), both global
- Logic:
  - rendering lives in `\MageSuite\ThemeHelpers\Block\Category\View\Headline` (default tag there when empty)
- Gotchas:
  - the patches reference `MageSuite\ThemeHelpers` classes; installing this module without theme-helpers fails `setup:upgrade`

## Known inaccuracies

- `module.xml` and `composer.json` lack `MageSuite_ThemeHelpers`
- the category resource model and helper for product counts were removed (MGS-5795, duplicate Redis cache); the counting now lives only in content-constructor-frontend
