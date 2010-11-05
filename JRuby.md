**EXPERIMENTAL FEATURE**

## How To

You must be using jruby 1.6.0 which is unreleased. Therefore, install it with rvm:
    rvm install jruby-head
    rvm jruby-head
This is due to the following bug: [[https://jira.codehaus.org/browse/JRUBY-5103?page=com.atlassian.jira.plugin.system.issuetabpanels:all-tabpanel]]

Then, just run bundle install. If Bundler keeps installing activerecord-jdbcsqlite3-adapter 0.9.2, run these commands to rebundle:
    rm Gemfile.lock
    jruby -S bundle install

## Working

Specs all pass:
    Finished in 5.21 seconds
    31 examples, 0 failures, 1 pending

Everything else I tested, try it out yourself.

## Not working

Some features fail (all from images due to rmagick4j):
    57 scenarios (5 failed, 52 passed)
    426 steps (5 failed, 22 skipped, 399 passed)
    0m47.332s
Also, colouring of the test results just doesn't happen.

Images, anything to do with them produces "uninitialized constant Magick::ImageMagickError"