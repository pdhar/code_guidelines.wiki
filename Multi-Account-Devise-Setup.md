Resources:
http://stackoverflow.com/questions/8706012/login-to-other-users-account-with-deviseactive-adminswitch-user

https://github.com/flyerhzm/switch_user/issues/28

http://dennismonsewicz.com/post/73531898376/devise-fast-user-switching-using-a-custom

http://kyan.com/blog/2013/10/11/devise-authentication-strategies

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

update the migration code as follows: (Note: if fixing indexes on dev env comment the if condition and run on dev.
```ruby

class UpdateIndexOnUsers < ActiveRecord::Migration
  def up
    sql = 'DROP INDEX index_users_on_email'
    sql << ' ON users' if Rails.env == 'production' # Heroku pg
    ActiveRecord::Base.connection.execute(sql)
  end
end

```