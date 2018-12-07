# Rozdział 14 - Following Users

## Sekcja 14.1.2

> 1.Using the create method from Table 14.1 in the console, create an active relationship for the first user in the database where the followed id is the second user.

    > user=User.first
    > user.active_relationships.create(followed_id: 2)
          (0.1ms)  begin transaction
           User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? 
           LIMIT ?  [["id", 1], ["LIMIT", 1]] User Load (0.1ms)  SELECT  "users".* 
           FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
           SQL (1.9ms)  INSERT INTO "relationships" ("follower_id", "followed_id",
           "created_at", "updated_at") VALUES (?, ?, ?, ?)  [["follower_id", 1], 
           ["followed_id", 2], ["created_at", "2018-12-07 16:28:42.306007"], 
           ["updated_at", "2018-12-07 16:28:42.306007"]] (7.2ms)  commit transaction
     => #<Relationship id: 1, follower_id: 1, followed_id: 2, created_at: "2018-12-07 16:28:42", 
        updated_at: "2018-12-07 16:28:42"> 

> 2.Confirm that the values for active_relationship.followed and active_relationship.follower are correct.

    # correct