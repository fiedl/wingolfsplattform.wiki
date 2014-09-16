## General Caching

As an introduction, please read the guide [Caching with Rails: An overview](http://guides.rubyonrails.org/caching_with_rails.html).

Since the application view heavily depend on the current user, we do not use [page caching](http://guides.rubyonrails.org/caching_with_rails.html#page-caching). Instead we user [fragment caching](http://guides.rubyonrails.org/caching_with_rails.html#fragment-caching) and, in particular, [model caching](http://railscasts.com/episodes/115-model-caching-revised).

Since we often do several deployments per day and perform one to two machine reboots per week, we use a [file store](http://guides.rubyonrails.org/caching_with_rails.html#activesupport-cache-filestore) rather than having the cache in memory. Otherwise, we would have to rebuild the entire cache after each deployment or restart, which could take several hours, in which the application would suffer from timeouts.

## Model Caching

The basic idea of model caching is to cache time-expensive methods instead of executing the expensive code on every call.

```ruby
class Foo
  def expensive_method
    # expensive calculation, which could take several seconds of queries and processing.
  end
  def cached_expensive_method
    Rails.cache.fetch([self, 'expensive_method'], expires_in: 1.week) { expensive_method }
  end
  def delete_cached_expensive_method
    Rails.cache.delete [self, 'expensive_method']
  end

  def fill_cache
    cached_expensive_method
    # ...
  end
  def delete_cache
    delete_cached_expensive_method
    # ...
  end
end
```

To get the cached result, one may call `foo.cached_expensive_method`, to get the uncached, freshly calculated one, `foo.expensive_method`.

## Caching in This Application

Since this requires a lot of model code to only manage the cache, we have extended `ActiveRecord::Base` to incorporate a large part of this code.

* No need to define a `cached_expensive_method`.
* No need to define a `delete_cached_expensive_method`.
* No need to include the cached method in the `delete_cache` method.
* But one has to include the method to cache in the `fill_cache` method.

Thus, the above example code, looks like this in our application:

```
class Foo
  def expensive_method
    # expensive calculation, which could take several seconds of queries and processing.
  end

  def fill_cache
    cached(:expensive_method)
    # ...
  end
end
```

**To get the cached result, one may call `foo.cached(:expensive_method)`, to get the uncached, freshly calculated one, `foo.expensive_method`.**

Although this might not be applicable to all situations, one can also use the `cached` method for methods with arguments: Call `foo.cached(:expensive_method, bar)` to get the cached `foo.expensive_method(bar)`.

## Writing Specs

There are three points to watch out for in specs.

1. The application cache is reset between separate specs.
1. The automatic cache invalidation is only exact to whole seconds, because, internally, the `updated_at` column is used in the cache keys. If you suspect a spec to fail due to this point, do not use `sleep 2` to wait for the cache to be invalidated. Instead use `wait_for_cache`, which simulates time elapse using the [Timecop gem](https://github.com/travisjeffery/timecop).
1. Make sure to test if the cache is properly invalidated when dependent data has changed. For example:

  ```ruby
  group = create :group
  user = create :user

  group.cached(:members)
  group.members << user
  wait_for_cache

  group.cached(:members).should include user
  ```

## Nightly Caching

We use a rake task at [lib/tasks/cache.rake](https://github.com/fiedl/wingolfsplattform/blob/master/lib/tasks/cache.rake) to fill expired and invalidated caches. This task calls the `fill_cache` method on several objects including all users, groups and memberships.

Manually, this task can be executed by calling `bundle exec rake cache:all`.

The task is automatically executed on a nightly basis.