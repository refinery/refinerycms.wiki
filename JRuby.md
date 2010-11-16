**EXPERIMENTAL FEATURE**

## How To

You must be using jruby 1.6.0 which is unreleased. Therefore, install it with rvm:
    rvm install jruby-head
    rvm jruby-head
This is due to the following bug: [[https://jira.codehaus.org/browse/JRUBY-5103?page=com.atlassian.jira.plugin.system.issuetabpanels:all-tabpanel]], and subsequently at dragonfly: [[https://github.com/markevans/dragonfly/issues#issue/35]]

Then, just run bundle install. If Bundler keeps installing activerecord-jdbcsqlite3-adapter 0.9.2, run these commands to rebundle:
    rm Gemfile.lock
    jruby -S bundle install

## Working and Tested

After the switch away from RMagick for dragonfly, everything appears to be working! Plus, all the features and specs pass. Try it out for yourself.

Test output isn't coloured though, which is weird.