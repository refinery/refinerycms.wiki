## Setup test enviroment

If you develop your own engine and you want to test it. 
You can use refinerycms-testing gem so in the Gemfile uncomment its line

    group :development, :test do
      ...
      gem 'refinerycms-testing'
    end

And run

    bundle install

Now we can configure our test enviroment with

    rails generate refinerycms_testing

# Run tests
 
Now we can run all tests, refinerycms and engine tests

    rake

## Run only cucumber

    rake cucumber

Also you can use tags, e.g:

    rake cucumber --tags @my_engine

## Run only rspec

    rake spec

Also you can run one spec file e.g.:

    rake spec vendor/engine/my_engine/spec/models/modelname_spec.rb
