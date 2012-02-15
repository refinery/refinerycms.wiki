# Refinery 2.0 Changelog

## Major Changes

### Engines are now generated in a different format.

Now, use:

`rails generate refinery:engine <model_name> field:type field:type field:type --engine=<engine_name>`

### Settings are now customized in the `config/initializers/refinery` directory, not in the admin back-end.

All settings inside your Refinery application are now kept inside `config/initializers/refinery`. They're copied there when you generate your engine. 

Internally, they are handled inside engines in two separate files. 

First, default values are declared inside 

`lib/refinery/<engine_name>/configuration.rb`

Secondly, the file that is interpreted when generating the engine is kept inside 

`lib/generators/refinery/<engine_name>/templates/config/initializers/<engine_name>.rb.erb`

Settings are no longer referred to as `RefinerySetting`, but as `Refinery::<Engine>.value`.

### Namespacing has changed!

Now `Refinery::<Engine>::(Admin::)?Model`.

### You must run `rake db:seed` when installing an engine!