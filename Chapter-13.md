# Rozdział 13 - Mikroposty Użytkowników

## Sekcja 13.1.1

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

    > micropost.errors.full_messages
    => ["User must exist", "User can't be blank", "Content can't be blank"] 

> 2.At the console, instantiate a second micropost with no user id and content that’s too long. Is it valid? What are the full error messages?

    > second_micropost=Micropost.new({:content=> "Litwo Ojczyzno moja tys jak zdrowie 
    ilesss cie trzeba cenic ten tylko sie dowie kto ci trail dziss piekno w calej 
    twojej ozdobie widze i tessknie po tobie, pnnao ktoraj jesnej bronisz czetsochowy 
    ty co grud zamkowy ocharaniassz cudem przed ich niewiernym ludem i ty co zess oczka 
    me otworzyla gdy padlem po twe kolona niczym mewa zakochana za te widoki piekne i 
    krasne doliny co zem za mlidy widywal i niczym Papkin z ognia i miecza pisal balady, 
    teraz programistom zemm zostal i testuje znaki"})
    => #<Micropost id: nil, content: "Litwo Ojczyzno moja tys jak zdrowie ilesss cie trz...", 
    user_id: nil, created_at: nil, updated_at: nil> 
    2.4.1 :011 > second_micropost.valid?
     => false 
    2.4.1 :012 > second_micropost.errors.full_messages
     => ["User must exist", "User can't be blank", "Content is too long (maximum is 140 characters)"] 

## Sekcja 13.1.3

> 1.Ustaw userna pierwszego użytkownika w bazie danych.Co się stanie, gdy wykonasz polecenie micropost = user.microposts.create(content: "Lorem ipsum")?

    > micropost = user.microposts.create(content: "Lorem ipssum")          
      (0.1ms)  begin transaction
      SQL (4.8ms)  INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") 
      VALUES (?, ?, ?, ?)  [["content", "Lorem ipssum"], ["user_id", 1],
      ["created_at", "2018-11-29 19:03:31.144676"], 
      ["updated_at", "2018-11-29 19:03:31.144676"]] (7.7ms)  commit transaction
     => #<Micropost id: 2, content: "Lorem ipssum", user_id: 1, 
      created_at: "2018-11-29 19:03:31", updated_at: "2018-11-29 19:03:31"> 

> 2.Poprzednie ćwiczenie powinno utworzyć mikropost w bazie danych.Potwierdź to, uruchamiając user.microposts.find(micropost.id).Co jeśli piszesz micropost zamiast micropost.id?

    > user.microposts.find(micropost.id)
     Micropost Load (0.2ms)  SELECT  "microposts".* FROM "microposts" 
     WHERE "microposts"."user_id" = ? AND "microposts"."id" = ? LIMIT ?  
     [["user_id", 1], ["id", 2], ["LIMIT", 1]]
    => #<Micropost id: 2, content: "Lorem ipssum", user_id: 1, created_at: "2018-11-29 19:03:31", 
     updated_at: "2018-11-29 19:03:31"> 

    # Gdy nie dodamy id, to konsola wypluje błąd:

     > user.microposts.find(micropost)
     ArgumentError: You are passing an instance of ActiveRecord::Base to `find`. 
     Please pass the id of the object by calling `.id`.
     from (irb):7

> 3.Jaka jest wartość user == micropost.user?A może user.microposts.first == micropost?

     > user == micropost.user
     => true 
     > ser.microposts.first == micropost
       NameError: undefined local variable or method `ser' for main:Object
       Did you mean?  user
       from (irb):9
