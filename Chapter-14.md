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


## Sekcja 14.1.5

> 1.At the console, create several followers for the first user in the database (which you should call user). What is the value of user.followers.map(&:id)?

		> user=User.first
		  User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
		=> #<User id: 1, name: "Example User", email: "example@railstutorial.org", 
		   created_at: "2018-11-30 18:26:24", updated_at: "2018-11-30 18:26:24", 
		   password_digest: "$2a$10$ikAdwLfUcIp3DvBDj3yWHuj6JLLX1z1ZtXfcgqnYmsK...", remember_digest: nil, 
		   admin: true, activation_digest: "$2a$10$6lQvAc.0EtyZ/hlNXo8Z6OnBQeDdg5v0PPi4yae0wkZ...", 
		   activated: true, activated_at: "2018-11-30 18:26:24", reset_digest: nil, reset_sent_at: nil> 
		> for i in 15..21 do
		>     User.find(i).follow(user)
		>   end
		  User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ? 
		  [["id", 15], ["LIMIT", 1]] (0.1ms)  begin transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 15], ["LIMIT", 1]]
		  SQL (2.7ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") 
		  VALUES (?, ?, ?, ?)  [["follower_id", 15], ["followed_id", 1], 
		  ["created_at", "2018-12-07 18:24:46.785528"], ["updated_at", "2018-12-07 18:24:46.785528"]]
		   (7.6ms)  commit transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 16], ["LIMIT", 1]] (0.0ms)  begin transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 16], ["LIMIT", 1]]
		  SQL (1.7ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") 
		  VALUES (?, ?, ?, ?)  [["follower_id", 16], ["followed_id", 1], 
                  ["created_at", "2018-12-07 18:24:46.801294"], 
		  ["updated_at", "2018-12-07 18:24:46.801294"]](7.2ms)  commit transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 17], ["LIMIT", 1]](0.0ms)  begin transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 17], ["LIMIT", 1]]
		  SQL (1.6ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") 
		  VALUES (?, ?, ?, ?)  [["follower_id", 17], ["followed_id", 1], 
                  ["created_at", "2018-12-07 18:24:46.815029"], 
		  ["updated_at", "2018-12-07 18:24:46.815029"]] (7.3ms)  commit transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 18], ["LIMIT", 1]] (0.0ms)  begin transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 18], ["LIMIT", 1]]
		  SQL (1.5ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") 
		  VALUES (?, ?, ?, ?)  [["follower_id", 18], ["followed_id", 1], 
                  ["created_at", "2018-12-07 18:24:46.828600"], 
		  ["updated_at", "2018-12-07 18:24:46.828600"]]
		   (6.5ms)  commit transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 19], ["LIMIT", 1]] (0.0ms)  begin transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 19], ["LIMIT", 1]]
		  SQL (1.6ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") 
		  VALUES (?, ?, ?, ?)  [["follower_id", 19], ["followed_id", 1], 
                  ["created_at", "2018-12-07 18:24:46.841503"], 
		  ["updated_at", "2018-12-07 18:24:46.841503"]]
		   (6.7ms)  commit transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 20], ["LIMIT", 1]](0.1ms)  begin transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 20], ["LIMIT", 1]]
		  SQL (1.6ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") 
		  VALUES (?, ?, ?, ?)  [["follower_id", 20], ["followed_id", 1], 
                  ["created_at", "2018-12-07 18:24:46.854687"], 
		  ["updated_at", "2018-12-07 18:24 46.854687"]]
		   (7.6ms)  commit transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 21], ["LIMIT", 1]](0.1ms)  begin transaction
		  User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
		  [["id", 21], ["LIMIT", 1]]
		  SQL (1.5ms)  INSERT INTO "relationships" ("follower_id", "followed_id", "created_at", "updated_at") 
		  VALUES (?, ?, ?, ?)  [["follower_id", 21], ["followed_id", 1],
                  ["created_at", "2018-12-07 18:24:46.868498"], 
		  ["updated_at", "2018-12-07 18:24:46.868498"]]
		   (6.6ms)  commit transaction
		 => 15..21 
		> user.followers.map(&:id)
		  User Load (0.4ms)  SELECT "users".* FROM "users" INNER JOIN "relationships" 
		  ON "users"."id" = "relationships"."follower_id" WHERE "relationships"."followed_id" = ?  
                  [["followed_id", 1]]
		=> [15, 16, 17, 18, 19, 20, 21]

>  2.Confirm that user.followers.count matches the number of followers you created in the previous exercise.

    > user.followers.count
    => 7 

## Sekcja 14.2.1

> 1.Using the console, confirm that User.first.followers.count matches the value expected from Listing 14.14.

    > User.first.followers.count
    => 38 

> 2.Confirm that User.first.following.count is correct as well.

    User.first.following.count
    => 49 
    # Poprawne

## Sekcja 14.2.3

![Follow](https://i.imgur.com/qFbzSX6.jpg)

## Sekcja 14.2.5

> 1.Unfollow and refollow /users/2 through the web. Did it work?

    # Działa prawidłowo

## Podsumowanie

![Finish](https://i.imgur.com/gTPBWbu.jpg)

