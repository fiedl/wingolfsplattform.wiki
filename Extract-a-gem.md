
## Setup the Gem

1. `bundle gem gem_name`
1. edit `gem_name.gemspec`
1. `bundle install`
1. edit `Rakefile`:
```ruby
require 'bundler/gem_tasks'
require 'rspec/core/rake_task'
RSpec::Core::RakeTask.new( :spec )
task default: :spec
```
1. edit `lib/gem_name/version.rb` (add `.alpha`)
1. create `spec/spec_helper.rb`
```ruby
require 'gem_name'
```
1. edit `README.md`

## Transfer code
* Copy the specs into the gem

## Literature
* See, for example, Railscasts #301