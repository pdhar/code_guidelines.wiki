In this write up I will attempt to highlight some RoR best practices and some common bad practices that I have encountered so far.

1 As a developer that comes from a strong SQL background I am not a strong proponent of leaving all Db checks and balances on the App side. Things like relationships, null presence and indexes should be included in you Db migrations. This is very important if you are trying to build a scalable App. Imagine having a billion records. A single orphan record can wreck havoc on your application forcing you to rely on some hack query to make it work. You can avoid all these headaches by implementing good Db Management practices.

```ruby
# Here are some examples
# Adding a foreign key where possible
class AddAccountToInvitations < ActiveRecord::Migration
  def change
    add_column :invitations, :account_id, :integer
    add_foreign_key :invitations, :accounts
  end
end

#Adding a null constraint and default value enforced on the Db side 
class AddLockedToScheduledPosts < ActiveRecord::Migration
  def change
    add_column :scheduled_posts, :locked, :boolean, default: false, null: false
  end
end

# Indexing to make you queries lightning fast :)
class AddSocialMediaThreadIdToMessages < ActiveRecord::Migration
  def change
    add_column :messages, :social_media_thread_id, :string
    add_index :messages, [:social_media_thread_id, :social_media_id]
  end
end

```

2 Think before you write a query. I recently encountered this query below:

```ruby
class ChapterAdmin < ActiveRecord::Base
  belongs_to :chapter
  belongs_to :user
end

class Chapter < ActiveRecord::Base
  has_many :chapter_admins

  def admins
    User.where(:id => ChapterAdmin.where(:chapter_id=>id).pluck(:user_id))
  end
end
```

Lets look at the query to retrieve admins. There are two queries hitting the database. This is an unnecessary overhead when you can have a join query that can do this is one Db request has shown below.

```ruby
  # Now isn't this much more pretty :)
  has_many :admins, :class_name => "User", :through => :chapter_admins, :source => :user
```

Now you have some really complex queries that you need to write do not hesitate to write your own SQL code inside a ```join()``` method. However make sure the syntax you use is not specific to a particular Db as it might cause issues if you switch from, for example: PostgreSQL to MySQL. If you are still unsure about writing SQL code try using ```Arel``` gem it is a really amazing tool if you every need to write complex queries that are generally associated with analytics and reporting.

3 Do you find your self trying to handle nil invocations by wrapping your code around a ```.present?``` while this way is good enough, it makes your code harder to read and you tend to repeat the same pattern over and over in your entire codebase. This is where ```Maybe``` comes into the picture. Using the gem ```Monadic``` you can handle nil invocations in an elegant way.

These are some of the examples from their Github page to give you an idea.

```ruby
user = Maybe(User.find_by(id: 123))
user.name._

user.subscribed?              # always true
user.subscribed?.truly?       # true if subscribed is true
user.subscribed?.fetch(false) # same as above
user.subscribed?.or(false)    # same as above

# In this case if User.find_by returns a nil. 
# Any invocation of a method on the user object will return 'Nothing'.

# There are other awesome Monadics like Either and Validation. 
# Hope you will try and incorporate them in your future projects.  
```

4 Coding Style (Become a Makeup Artist, Beautify you code)

Your code is a reflection of you, bad coding style and horrible variable naming conventions 
show callousness in your attitude and general laziness in coding.

Keep you code well indented and make sure your code doesn't look like someone randomly hit the spacebar 
in your project files :P. If your method chain becomes unwieldy and long push it to a new line. Ex:

```ruby

# Example of the wrong way of writing code
Promotion.joins(:category).where(["lft>=? and rgt<=?", c.lft, c.rgt]).joins(:shops).where(:promotions_per_shops => { :shop_id => shops_id }).count('id', :distinct => true)

# You can change this to the following

Promotion.joins(:category).
         where(["lft>=? and rgt<=?", c.lft, c.rgt]).
         joins(:shops).
         where(:promotions_per_shops => { :shop_id => shops_id }).
         count('id', :distinct => true)

# Or if you want the periods prepended before the method you can also do the following

Promotion.joins(:category) \
         .where(["lft>=? and rgt<=?", c.lft, c.rgt]) \
         .joins(:shops) \
         .where(:promotions_per_shops => { :shop_id => shops_id }) \
         .count('id', :distinct => true)

```
Use Form Helpers. I have noticed that in quite a few projects that programmers tend to duplicate the form view logic over and over again. This is Form Helpers come in, this in addition to a Decorators, Presenters can make your client side code awesome. Check out the ```draper``` gem to see how you can incorporate this into your project.

A simple use case for Form Helpers can be as follows:

```erb

<!-- Inside view.html.erb
Imagine you have a view that shows a button to connect to a social media provider. 
Now if you have 4 social media links what do you do ? 
Do you copy the same view code 4 times over. Here is a nice way to tackle this issue. -->

<%= connect_button(@social_links[:facebook], @resource, {}) %>
<%= connect_button(@social_links[:linkedin]), @resource, {}) %>

```
Now in the form helper
```ruby
# connect_helper.rb

def connect_button(provider, resource, path_options = {})
    path_options = path_options.merge(provider: provider, resource: resource)

    button_to 'Connect Now', user_omniauth_authorize_url(path_options),
      method: :post,
      id: provider,
      class: 'btn button-extend-width dark-blue-button'
end
```