# Neos CMS optimization of JPEGs for Google PageSpeed

[![Latest Stable Version](https://poser.pugx.org/vivomedia/neos-jpeg-pagespeed-optimization/v/stable)](https://packagist.org/packages/vivomedia/neos-jpeg-pagespeed-optimization)
[![Total Downloads](https://poser.pugx.org/vivomedia/neos-jpeg-pagespeed-optimization/downloads)](https://packagist.org/packages/vivomedia/neos-jpeg-pagespeed-optimization)
[![License](https://poser.pugx.org/vivomedia/neos-jpeg-pagespeed-optimization/license)](https://packagist.org/packages/vivomedia/neos-jpeg-pagespeed-optimization)
[![Maintainability](https://api.codeclimate.com/v1/badges/b826947e599da98c2bda/maintainability)](https://codeclimate.com/github/vivomedia-de/neos-jpeg-pagespeed-optimization/maintainability)

As the [Google PageSpeed docs](https://developers.google.com/speed/docs/insights/OptimizeImages?hl=en) suggest, this Neos CMS package
saves JPEG thumbnails with a chroma subsampling of 4:2:0. Colour information is stored at half resolution, which makes JPEGs
noticeably smaller. On photos the difference is not visible; on hard coloured edges (e.g. white text on red) it can be.

The **behavior of this package has changed** with 3.0. It does not contain code anymore, it only sets the Neos option `jpeg_sampling_factors`, which Neos passes to
[Imagine](https://github.com/php-imagine/Imagine) when a thumbnail is saved.

Works very well in addition to [moc/imageoptimizer](https://github.com/mocdk/MOC.ImageOptimizer).

**Supported Imagine drivers:**
* [Imagick](https://pecl.php.net/package/imagick) (ImageMagick)
* [Gmagick](https://pecl.php.net/package/gmagick) (GraphicsMagick)

The GD driver ignores the option.

## Install

Install with composer

```
composer require vivomedia/neos-jpeg-pagespeed-optimization
```

The setting only applies to newly created thumbnails. To regenerate existing ones, clear all thumbnails and the cache:

```
./flow media:clearthumbnails
./flow flow:cache:flush --force
```

## Configuration

The package sets this configuration:

```yaml
Neos:
  Media:
    image:
      defaultOptions:
        jpeg_sampling_factors: [2]
```

Imagine casts the values to integers, so write them as numbers, not as `2x2` strings:

| Value       | Result                          |
|-------------|---------------------------------|
| `[2]`       | 4:2:0 (default of this package) |
| `[2, 1, 1]` | 4:2:2                           |
| `[1]`       | 4:4:4 (full colour resolution)  |

### Disable

To disable the subsampling, e.g. in development context, unset the option in your
`/Configuration/Development/Settings.yaml`:

```yaml
Neos:
  Media:
    image:
      defaultOptions:
        jpeg_sampling_factors: ~
```

The image library then decides on its own. Current ImageMagick versions use 4:4:4 for a quality of 90 or higher and 4:2:0 below.

## Upgrade from 2.x

Version 3.0 replaces the AOP aspect with plain configuration. It is a breaking change.
