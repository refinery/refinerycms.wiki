> I keep getting __Could not load the bundler gem. Install it with `gem install bundler`.__ even though bundler is installed?

Two reasons for this:
a) you have the incorrect gem path
Double check your gem paths or switch to using Ruby Version Manager.

b) your rubygems is < 1.3.6
Simply run `gem update --system`.

## Where is the list of available overrides?

It would be very useful for the `rake refinery:override` task to provide an option to list out all available overrides. It seems, currently, that you have to poke around Refinery's source on Github and try things.