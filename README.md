# Silverstripe Classes and Fields Info

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-classes-and-fields-info.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-classes-and-fields-info)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-classes-and-fields-info/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-classes-and-fields-info/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-classes-and-fields-info/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-classes-and-fields-info?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/classes-and-fields-info/version)](https://packagist.org/packages/sunnysideup/classes-and-fields-info)
[![License](https://poser.pugx.org/sunnysideup/classes-and-fields-info/license)](https://packagist.org/packages/sunnysideup/classes-and-fields-info)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/classes-and-fields-info/d/monthly)](https://packagist.org/packages/sunnysideup/classes-and-fields-info)

## TL;DR

Here is how you use it:

```php
class MyDataObject extends DataObject
{

    private static array $class_and_field_inclusion_exclusion_schema = [
        'only_include_models_with_cmseditlink' => true,
        'only_include_models_with_can_create' => false,
        'only_include_models_with_can_edit' => false,
        'only_include_models_with_records' => true,
        'excluded_models' => [],
        'included_models' => [],
        'excluded_fields' => [],
        'included_fields' => [],
        'excluded_field_types' => [],
        'included_field_types' => [],
        'excluded_class_field_combos' => [],
        'included_class_field_combos' => [],
        'grouped' => false,
    ];

    public function getListOfClasses()
    {
     
        return Injector::inst()->get(ClassAndFieldInfo::class)
            ->getListOfClasses(
                $this->Config()->get('class_and_field_inclusion_exclusion_schema'),
            );
    }

    public function getListOfFields()
    {
        return Injector::inst()->get(ClassAndFieldInfo::class)
            ->getListOfFields(
                $this->ClassName,
                ['db', 'casting', 'has_one', 'belongs', 'has_many', 'many_many']
               $this->Config()->get('class_and_field_inclusion_exclusion_schema'),
            );
    }
}
```

### Outstanding issues (Silverstripe 6 review)

- src/Api/ClassAndFieldInfo.php: results of canView/canCreate/canEdit are cached without the current member in the cache key, so lists can leak model names/record counts across users (low-medium).
- src/Api/ClassAndFieldInfo.php: uses SiteTree, SiteConfig, UserForms and Versioned class references without declaring them in composer.json (low; only `::class` constants).

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/classes-and-fields-info
```

### Configuration

In the `_config` folder you will find the `classes-and-fields-info.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `classes-and-fields-info.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
