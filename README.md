# Silverstripe Video (Tiny MCE) Embed  Extras
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-video-embed-extras.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-video-embed-extras)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-video-embed-extras/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-video-embed-extras/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-video-embed-extras/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-video-embed-extras?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/video-embed-extras/version)](https://packagist.org/packages/sunnysideup/video-embed-extras)
[![License](https://poser.pugx.org/sunnysideup/video-embed-extras/license)](https://packagist.org/packages/sunnysideup/video-embed-extras)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/video-embed-extras/d/monthly)](https://packagist.org/packages/sunnysideup/video-embed-extras)


## TL;DR

This module adds `allowFullScreen` attribute to your YouTube and Vimeo iframe tag created in your tinyMCE editor by overriding the standard html.

It also adds lazy loading attribute: `loading="lazy"`, see [web.dev/iframe-lazy-loading](https://web.dev/iframe-lazy-loading/). 

It does so by swapping out the default class doing this work, like this (already added to module):

```yml
SilverStripe\Core\Injector\Injector:
  SilverStripe\View\Shortcodes\EmbedShortcodeProvider:
    class: Sunnysideup\VideoEmbedExtras\View\ShortCodes\VideoExtras
```

There is no need to turn on anything.

### credits

A huge thank you to [Lukas](https://github.com/lerni) for providing the idea of the lazy loading.


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/video-embed-extras
```

### Configuration



In the `_config` folder you will find the `video-embed-extras.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `video-embed-extras.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
