## Todos required for 1.0 release

### Solid Test Coverage

* Add Cucumber for the whole of Refinery. (top priority)
* Add RSpec for the whole of Refinery, particularly:
  - User, User plugin and User mailer
  - Inquiry mailer and Inquiry setting

### Rails 3.0 Support

Work items still to do:

* Rework to exploit Rails 3 initialization hooks correctly (medium).
  - Don't know what that means
* Cucumber tests (medium) to check for regressions.
  - Covered above
* Explore making the application into multiple gems, managed by Bundler (as a reference, refer to Spree: http://github.com/railsdog/spree)
  - Went with only one gem instead
* Migrate to new generator API  (low).
  - Done!
* Migrate to new Mailer API (low).
  - Done!
* Fix other deprecations (low).
  - Only one is that save(:validate => false) weird warning.
* Figure out how to setup dragonfly for Heroku (medium).
  - Steven is on it.

### I18n support

* Check all the views for missing translations
  - You can run a rake task with your locale e.g for Slovenian:
  ``rake translate:lost_in_translation LOCALE=sl``
* Translate models and model attributes used in forms (Rails 2.3.8 supports translation form labels!)
  - Done?
* Javascript messages etc:
  - http://github.com/fnando/i18n-js
* Add in i18n support for the front-end as well

### Plugin API

* Install process, update process, copying assets to public
* All these things should be made standard so that it is easier for plugin authors
* The refinery_plugin generator should create those files necessary for the plugin to be installed elsewhere
* Most plugins should be packaged as gems for ease
* Standardize the naming (refinerycms-[plugin_name]), most do this already but there are a few exceptions

### Internet Explorer 7+ Support

* WYMEditor and the dialogs are the weakest areas right now.

## Organise a party and media for 1.0 release

* Looking forward to this the most.