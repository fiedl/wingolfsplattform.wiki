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