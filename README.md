# Blade Car Makes Icons

> [!WARNING]
> **This package is abandoned and no longer maintained.** Version 1.0.9 is the final release. It supports Laravel 9 to 12 and will not receive Laravel 13 support, bug fixes or security updates. Existing installs keep working, but please don't use it in new projects. See [Moving off this package](#moving-off-this-package) to keep using the icons without it.

<a href="https://packagist.org/packages/johan-boshoff/blade-car-makes-icons">
    <img src="https://img.shields.io/packagist/v/johan-boshoff/blade-car-makes-icons" alt="Latest Stable Version">
</a>
<a href="https://packagist.org/packages/johan-boshoff/blade-car-makes-icons">
    <img src="https://img.shields.io/packagist/dt/johan-boshoff/blade-car-makes-icons" alt="Total Downloads">
</a>

A package to easily make use of [car-makes-icons](https://github.com/dangnelson/car-makes-icons) SVG icons in your Laravel Blade views.

The original [car-makes-icons](https://github.com/dangnelson/car-makes-icons) is a set of icons consisting logos of car makes to match the Edmunds API. The icons are designed and maintained by [Dan G Nelson](https://github.com/dangnelson).

For a full list of available icons see [the SVG directory](resources/svg) or preview them on the [car-makes-icons README](https://github.com/dangnelson/car-makes-icons/blob/master/README.md) or on [Iconduck](https://iconduck.com/sets/car-company-logos).

## Moving off this package

The icons are plain SVG files, and [Blade Icons](https://github.com/blade-ui-kit/blade-icons) can load a directory of SVGs as an icon set without a dedicated package. Registering them under the same `carmakes` prefix keeps your existing components, such as `<x-carmakes-acura/>`, working unchanged.

1. Copy the SVG files from this package into your app:

    ```bash
    mkdir -p resources/svg/carmakes
    cp vendor/johan-boshoff/blade-car-makes-icons/resources/svg/*.svg resources/svg/carmakes/
    ```

2. Publish the Blade Icons config file, if you haven't already:

    ```bash
    php artisan vendor:publish --tag=blade-icons
    ```

3. Register the icons as a set in `config/blade-icons.php`:

    ```php
    'sets' => [
        'carmakes' => [
            'path' => 'resources/svg/carmakes',
            'prefix' => 'carmakes',
        ],
    ],
    ```

    If you published `config/blade-car-makes-icons.php` to set a default `class` or `attributes`, move those options into this set and delete that file.

4. Remove the package and clear the view cache:

    ```bash
    composer remove johan-boshoff/blade-car-makes-icons
    php artisan view:clear
    ```

    If you use [icon caching](https://github.com/blade-ui-kit/blade-icons#caching), also run `php artisan icons:clear` followed by `php artisan icons:cache`.

Raw SVGs you published to `public/vendor/blade-car-makes-icons` are files in your app, so they keep working after the package is removed.

The original SVGs are also available from Dan G Nelson's [car-makes-icons](https://github.com/dangnelson/car-makes-icons) repository. The copies in this package were adjusted to remove embedded `<style>` elements, so they pick up classes you apply.

## Requirements

- PHP 8.0 or higher
- Laravel 9.0 to 12.x

## Installation

This package is abandoned. Existing projects can keep installing it, but Composer will show an abandonment warning.

```bash
composer require johan-boshoff/blade-car-makes-icons
```

## Updating

Please refer to [`the upgrade guide`](https://github.com/blade-ui-kit/blade-icons/blob/1.x/UPGRADE.md) when updating the library.

## Blade Icons

Blade Car Makes Icons uses Blade Icons under the hood. Please refer to [the Blade Icons readme](https://github.com/blade-ui-kit/blade-icons) for additional functionality. We also recommend to [enable icon caching](https://github.com/blade-ui-kit/blade-icons#caching) with this library.

## Configuration

Blade Car Makes Icons also offers the ability to use features from Blade Icons like default classes, default attributes, etc. If you'd like to configure these, publish the `blade-car-makes-icons.php` config file:

```bash
php artisan vendor:publish --tag=blade-car-makes-icons-config
```

## Usage

Icons can be used as self-closing Blade components which will be compiled to SVG icons:

```blade
<x-carmakes-acura/>
```

You can also pass classes to your icon components:

```blade
<x-carmakes-acura class="w-6 h-6 text-gray-500"/>
```

And even use inline styles:

```blade
<x-carmakes-acura style="color: #555"/>
```

### Raw SVG Icons

If you want to use the raw SVG icons as assets, you can publish them using:

```bash
php artisan vendor:publish --tag=blade-car-makes-icons --force
```

Then use them in your views like:

```blade
<img src="{{ asset('vendor/blade-car-makes-icons/acura.svg') }}" width="10" height="10"/>
```

## Changelog

Check out the [CHANGELOG](CHANGELOG.md) in this repository for all the recent changes.

## Maintainers

Blade Car Makes Icons was developed and maintained by Johan Boshoff. It is no longer maintained.

## License

Blade Car Makes Icons is open-sourced software licensed under [the MIT license](LICENSE.md).
