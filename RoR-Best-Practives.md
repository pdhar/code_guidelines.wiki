In this write up I will attempt to highlight some RoR best practices and some common bad practices that I have encountered so far.

1. As a developer that comes from a very strong SQL background I am not a strong proponent of leaving all Db checks and balances on the App side. Thing like relationships, null presence and indexes should be included in you Db migrations. This is very important if you are trying to build a scalable App. Imagine having a billion records. A single orphan record can wreck havoc on your application forcing you to rely on some hack query to make it work. You can avoid all these headaches by implementing good Db Management practices.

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