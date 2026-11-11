Welcome to the laravel-form-components wiki!

# Installation

You can install the package via composer:

```bash
composer require okipa/laravel-form-components
```

# Configuration

You can publish the config file with:

```bash
php artisan vendor:publish --tag=form-components:config
```

Among its configurations, this package allows you to choose which UI framework will be use.

Please note that you'll have to install and configure the UI framework you want to use before using this package.

# Views

You can publish the package views to customize them if necessary:

```bash
php artisan vendor:publish --tag=form-components:views
```
# Localization

If no placeholder or label is set for the form field it will default to the locale key 'validation.attributes.[form field name]', so creating the corespondig files is recomended.

Further details on how to handle placeholders and lable can be found [here](../How-to#manage-label-and-placeholder).