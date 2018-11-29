#Rozdział 13 - Mikroposty Użytkowników

##Sekcja 13.1.1

> 1.Using Micropost.new in the console, instantiate a new Micropost object called micropost with content “Lorem ipsum” and user id equal to the id of the first user in the database. What are the values of the magic columns created_at and updated_at?

    > micropost = Micropost.new({:user_id => User.first.id, :content => "Lorem ipsum"})                                                                    
     User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
     => #<Micropost id: nil, content: "Lorem ipsum", user_id: 1, created_at: nil, updated_at: nil> 
 
> 2.What is micropost.user for the micropost in the previous exercise? What about micropost.user.name?

    > micropost.user.name
    User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  
    [["id", 1], ["LIMIT", 1]]
    => "Example User"

> 3.Save the micropost to the database. What are the values of the magic columns now?

    micropost.save
    (0.1ms)  begin transaction
    SQL (2.6ms)  INSERT INTO "microposts" ("content", "user_id", "created_at", 
    "updated_at") VALUES (?, ?, ?, ?)  [["content", "Lorem ipsum"], ["user_id", 1],
    ["created_at", "2018-11-29 15:03:53.273050"], ["updated_at", "2018-11-29 15:03:53.273050"]]
    (7.7ms)  commit transaction
    => true 

## Sekcja 13.1.2

> 1.At the console, instantiate a micropost with no user id and blank content. Is it valid? What are the full error messages?

> 2.The previous exercise should have created a micropost in the database. Confirm this by running user.microposts.find(micropost.id). What if you write micropost instead of micropost.id?

> 3.What is the value of user == micropost.user? How about user.microposts.first == micropost?