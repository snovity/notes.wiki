# Without args

From shell
```bash
rake gondor:backfill_user_qual_granted
```

From rails console
```ruby
Rails.application.load_tasks
Rake::Task['gondor:backfill_user_qual_granted'].invoke
```

# With args

TODO