make user email not required in the model level

```ruby
def email_required?
  false
end

def email_changed?
  false
end
```

create migration to remove user email index
```bash
rails g migration update_index_on_users
```
```ruby

class UpdateIndexOnUsers < ActiveRecord::Migration
  def up
    sql = 'DROP INDEX index_users_on_email'
    sql << ' ON users' if Rails.env == 'production' # Heroku pg
    ActiveRecord::Base.connection.execute(sql)
  end
end

```