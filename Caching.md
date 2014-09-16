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
```


* Model- und ggf. Fragment-Caching, aber kein Page-Caching.
* Teure Methoden sollen als gecachte und ungecachte Version existieren:

  ```ruby
  class Foo
    def expensive_bar
      # expensive operations
    end
    def cached_expensive_bar
      Rails.cache.fetch(['Foo', id, 'expensive_bar'], expires_in: 1.week) { expensive_bar }
    end
    def delete_cached_expensive_bar
      Rails.cache.delete ['Foo', id, 'expensive_bar']
    end
    
    def cache
      # ...
      cached_expensive_bar
    end
    def delete_cache
      # ...
      delete_cached_expensive_bar
    end
  end
  ```

* TODO: Hierfür vermutlich am Besten eine Hilfs-Methode erstellen, sodass man nur noch `cache_instance_method :expensive_bar` aufrufen muss.

* Caches werden in `lib/tasks/cache.rake` erneuert, falls abgelaufen. Der Task wird jede Nacht ausgeführt.