## What is unicorn
https://bogomips.org/unicorn/

## Architecture
Unicorn is an application server and it uses Master-Worker architecture  
![master-worker](http://ngocson2vn.github.io/unicorn/master-worker.png)  
At startup, unicorn master will open sockets and then forks worker processes.  
https://github.com/defunkt/unicorn/blob/e0b53967d74362c28da16bc2ecfccfd00a00a523/lib/unicorn/http_server.rb#L506-L524  
```ruby
  def spawn_missing_workers
    worker_nr = -1
    until (worker_nr += 1) == @worker_processes
      WORKERS.value?(worker_nr) and next
      worker = Worker.new(worker_nr)
      before_fork.call(self, worker)
      if pid = fork
        WORKERS[pid] = worker
        worker.atfork_parent
      else
        after_fork_internal
        worker_loop(worker)
        exit
      end
    end
    rescue => e
      @logger.error(e) rescue nil
      exit!
  end
```
Therefore, worker processes will inherit sockets from the master. In worker's main loop, worker will invoke `select(2)` system call via `IO.select`. Each HTTP request will be forwarded to unicorn worker by OS kernel. This means that load balancing is done by OS kernel.  
https://github.com/defunkt/unicorn/blob/e0b53967d74362c28da16bc2ecfccfd00a00a523/lib/unicorn/http_server.rb#L641-L687  
```ruby
  def worker_loop(worker)
    ppid = master_pid
    readers = init_worker_process(worker)
    nr = 0 # this becomes negative if we need to reopen logs

    # this only works immediately if the master sent us the signal
    # (which is the normal case)
    trap(:USR1) { nr = -65536 }

    ready = readers.dup
    @logger.info "worker=#{worker.nr} ready"

    begin
      nr < 0 and reopen_worker_logs(worker.nr)
      nr = 0
      worker.tick = Time.now.to_i
      tmp = ready.dup
      while sock = tmp.shift
        # Unicorn::Worker#kgio_tryaccept is not like accept(2) at all,
        # but that will return false
        if client = sock.kgio_tryaccept
          process_client(client)
          nr += 1
          worker.tick = Time.now.to_i
        end
        break if nr < 0
      end

      # make the following bet: if we accepted clients this round,
      # we're probably reasonably busy, so avoid calling select()
      # and do a speculative non-blocking accept() on ready listeners
      # before we sleep again in select().
      unless nr == 0
        tmp = ready.dup
        redo
      end

      ppid == Process.ppid or return

      # timeout used so we can detect parent death:
      worker.tick = Time.now.to_i
      ret = IO.select(readers, nil, nil, @timeout) and ready = ret[0]
    rescue => e
      redo if nr < 0 && readers[0]
      Unicorn.log_error(@logger, "listen loop error", e) if readers[0]
    end while readers[0]
  end
``` 

## Configuration
The unicorn config file is written in Ruby and is usually located at `config/unicorn.rb` within your application’s root folder.  

* Complete Configuration Document  
https://bogomips.org/unicorn/Unicorn/Configurator.html  

* Sample configuration file  
http://bogomips.org/unicorn/examples/unicorn.conf.rb

## Start unicorn in production
```bash
/usr/local/bin/unicorn -D -c $APP_ROOT/config/unicorn.rb
```

## SIGNALS
* QUIT - graceful shutdown, waits for workers to finish their current request before finishing.  
    ```bash
kill -QUIT $PID
    ```

* INT/TERM - quick shutdown, kills all workers immediately  
    ```bash
kill -TERM $PID
    ```

* HUP - reloads config file and gracefully restart all workers. If the "preload_app" directive is false (the default), then workers will also pick up any application code changes when restarted. If "preload_app" is true, then application code changes will have no effect; USR2 + QUIT (see below) must be used to load newer code in this case. When reloading the application, Gem.refresh will be called so updated code for your application can pick up newly installed RubyGems. It is not recommended that you uninstall libraries your application depends on while Unicorn is running, as respawned workers may enter a spawn loop when they fail to load an uninstalled dependency.  
    ```bash
kill -HUP $PID
    ```

* USR2 - reexecute the running binary. A separate QUIT should be sent to the original process once the child is verified to be up and running.  
    ```bash
kill -USR2 "$cur_pid" &&
sleep $UPGRADE_DELAY &&
new_pid=$(cat $PID) &&
test x"$new_pid" != x"$cur_pid" &&
kill -0 "$new_pid" &&
kill -QUIT "$cur_pid"
    ```
* Learn more  
https://bogomips.org/unicorn/SIGNALS.html  
https://bogomips.org/unicorn/examples/init.sh