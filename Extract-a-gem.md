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
* Copy the code into the gem
* ActiveRecord integration: see: 
    * https://github.com/fiedl/acts_as_paranoid_dag/tree/master/spec
    * https://github.com/fiedl/acts_as_paranoid_dag/blob/master/acts_as_paranoid_dag.gemspec

## Model Additions
* `module GemName::ModelAdditions`
    ```ruby
    # lib/gem_name/model_additions.rb
    module GemName
      module ModelAdditions
        def acts_as_something
        end
      end
    end
    ActiveRecord::Base.extend GemName::ModelAdditions
    ```
* require that file in `lib/gem_name.rb`
* instead of direct ActiveRecord::Base extension, may use railtie:
```ruby
# lib/gem_name/railtie.rb
module GemName
  class Railtie < Rails::Railtie
    initializer 'gem_name.model_additions' do
      ActiveSupport.on_load :active_record do
        extend ModelAdditions
      end 
    end
  end 
end
```
* add to `lib/gem_name.rb`:
```ruby
require "spec_name/railtie" if defined? Rails
```

## Test the gem locally
* add it to the `Gemfile` of some test app:
```
gem 'gem_name', path: 'path/to/gem'

## Literature
* See, for example, Railscasts #301