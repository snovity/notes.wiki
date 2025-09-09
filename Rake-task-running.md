# Without args

From shell
```bash
rake namespace_name:task_name
```

From rails console
```ruby
Rails.application.load_tasks
Rake::Task['namespace_name:task_name'].invoke
```

# With args

```ruby
Rake::Task['namespace_name:task_name'].invoke('your_first_arg')
```