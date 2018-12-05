# Rozdział 13 - Mikroposty Użytkowników

## Sekcja 13.1.1

> 1.Using Micropost.new in the console, instantiate a new Micropost object called micropost with content “Lorem ipsum” and user id equal to the id of the first user in the database. What are the values of the magic columns created_at and updated_at?

    > micropost = Micropost.new({:user_id => User.first.id, :content => "Lorem ipsum"})                                                                    
        ...
     => #<Micropost id: nil, content: "Lorem ipsum", user_id: 1, created_at: nil, updated_at: nil> 
 
> 2.What is micropost.user for the micropost in the previous exercise? What about micropost.user.name?

    > micropost.user.name
      ...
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

> 1.Ustaw user=User.first.Co się stanie, gdy wykonasz polecenie 
micropost = user.microposts.create(content: "Lorem ipsum")?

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

## Sekcja 13.1.4

> 1.How does the value of Micropost.first.created_at compare to Micropost.last.created_at?

     > Micropost.first.created_at == Micropost.last.created_at
       Micropost Load (0.9ms)  SELECT  "microposts".* FROM "microposts" 
       ORDER BY "microposts"."created_at" DESC LIMIT ?  [["LIMIT", 1]]
       Micropost Load (0.1ms)  SELECT  "microposts".* FROM "microposts" 
       ORDER BY "microposts"."created_at" ASC LIMIT ?  [["LIMIT", 1]]
     => false

       # Jak widać zwraca na FAUSZ co oznacza że wartości te nie są takie same.

> 2.What are the SQL queries for Micropost.first and Micropost.last? Hint: They are printed out by the console.

> 2.Jakie są zapytania SQL dla Micropost.first i Micropost.last? Wskazówka: Są drukowane przez konsolę.

     Pierwsze to `DESC`, drugie to `ASC`

> 3.Let user be the first user in the database. What is the id of its first micropost? Destroy the first user in the database using the destroy method, then confirm using Micropost.find that the user’s first micropost was also destroyed.

    > user.microposts
     Micropost Load (0.2ms)  SELECT  "microposts".* FROM "microposts" 
     WHERE "microposts"."user_id" = ? ORDER BY "microposts"."created_at" 
     DESC LIMIT ?  [["user_id", 1], ["LIMIT", 11]]
    => #<ActiveRecord::Associations::CollectionProxy [#<Micropost id: 2, 
     content: "Lorem ipssum", user_id: 1, created_at: "2018-11-29 19:03:31", 
     updated_at: "2018-11-29 19:03:31">, #<Micropost id: 1, 
     content: "Lorem ipsum", user_id: 1, created_at: "2018-11-29 15:03:53", 
     updated_at: "2018-11-29 15:03:53">]> 
    > user.destroy
     (0.1ms)  begin transaction
     Micropost Load (0.2ms)  SELECT "microposts".* FROM "microposts" 
     WHERE "microposts"."user_id" = ? ORDER BY "microposts"."created_at" 
     DESC  [["user_id", 1]]
     SQL (2.8ms)  DELETE FROM "microposts" WHERE "microposts"."id" = ?  [["id", 2]]
     SQL (0.1ms)  DELETE FROM "microposts" WHERE "microposts"."id" = ?  [["id", 1]]
     SQL (0.1ms)  DELETE FROM "users" WHERE "users"."id" = ?  [["id", 1]]
     (9.5ms)  commit transaction
    => #<User id: 1, name: "Example User", email: "example@railstutorial.org", 
     created_at: "2018-11-20 16:33:09", updated_at: "2018-11-20 16:33:09", 
     password_digest: "$2a$10$bXV6K1ARk7E4GNskwcci1uIvIaRCHkRMP/RLoJ5nOFR...", 
     remember_digest: nil, admin: true, 
     activation_digest: "$2a$10$KXESKSDaXVlPTmg0lrUDT.
     6p0cY4mPeRCXl/Ux5AeJJ...", activated: true, 
     activated_at: "2018-11-20 16:33:09", 
     reset_digest: nil, reset_sent_at: nil> 
    > User.first.microposts.find(1)
     User Load (0.1ms)  SELECT  "users".* FROM "users" 
     ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
     Micropost Load (0.1ms)  SELECT  "microposts".* FROM "microposts" 
     WHERE "microposts"."user_id" = ? AND "microposts"."id" = ? 
     ORDER BY "microposts"."created_at" DESC LIMIT ?  
     [["user_id", 2], ["id", 1], ["LIMIT", 1]]
    ActiveRecord::RecordNotFound: Couldn't find Micropost with 'id'=1 
     [WHERE "microposts"."user_id" = ?]

## Sekcja 13.2.1 - Renderowanie mikropostów

> 1.As mentioned briefly in Section 7.3.3, helper methods like time_ago_in_words are available in the Rails console via the helper object. Using helper, apply time_ago_in_words to 3.weeks.ago and 6.months.ago.


    > helper.time_ago_in_words(3.weeks.ago)
    => "21 days

    > helper.time_ago_in_words(6.months.ago)
    => "6 months"

> 2.What is the result of helper.time_ago_in_words(1.year.ago)?

    > helper.time_ago_in_words(1.year.ago)
    => "about 1 year"

> 3.What is the Ruby class for a page of microposts? Hint: Use the code in Listing 13.23 as your model, and call the class method on paginate with the argument page: nil.

    >> @user = User.first
         . . .
    >> @microposts = @user.microposts.paginate(page: nil).class
    => Micropost::ActiveRecord_AssociationRelation
    
## Sekcja 13.2.2 - Proste Mikroposty

> 1.See if you can guess the result of running (1..10).to_a.take(6). Check at the console to see if your guess is right.

    > (1..10).to_a.take(6)
    => [1, 2, 3, 4, 5, 6]  

> 2.Is the to_a method in the previous exercise necessary?

    # Nie jest konieczne
    > (1..10).take(6)
    => [1, 2, 3, 4, 5, 6] 

> 3.Faker has a huge number of occasionally amusing applications. By consulting the Faker documentation, learn how to print out a fake university name, a fake phone number, a fake Hipster Ipsum sentence, and a fake Chuck Norris fact.

    # Faker do GEM do Ruby który umożliwia 
    # generowanie fejkowych fałszywych, ale realnych danych.
    # Po zajrzeniu do dokumentacji dowiedziałem się jak w konsoli railsowej 
    # wygenerować takie przykładowe dane.

    Faker::University.name #Generuje losowy uniwersytet
    => "Southern Washington Institute" 

    Faker::PhoneNumber.phone_number #Generuje losowy numer
    => "265-005-8652 x91019"

    Faker::Hipster.sentence(1) #Losowa sentencja Hipisera z USA
    => "Brooklyn intelligentsia asymmetrical diy deep v." 
    #Inteligencja Bruklińska jest asymetrycznie głęboka.

    Faker::ChuckNorris.fact
    => "Chuck Norris can compile syntax errors." #Chuck Norris może kompilować syntax erros. 

        
## Sekcja 13.2.3 - Testy mikropotów

> 1.Comment out the application code needed to change the two 'h1' lines in Listing 13.28 from green to red.
    
    # W sumie ciągle wychodzi Green

> 2.Update Listing 13.28 to test that will_paginate appears only once. Hint: Refer to Table 5.2.

    assert_select 'div.pagination', count:1

## Sekcja 13.3.1

> 1. Why is it a bad idea to leave a copy of logged_in_user in the Users controller?

    # Ponieważ kontroler jest używany w dwóch miejscach i dobrze jest gdy 
    # oba odnoszą się do wartości bazowej, w innym wypadku może dojść do rozjechania
    # Ta sama zmienna może mieć dwie różne wartości.

----------------------------------------------------

test/integration/site_layou_test
Blad w linijce `assert_select "a[href=?]", signup_path`

13.3.2 Nie wiem który plik trzeba zmienić.

----------------------------------------------------

## Sekcja 13.3.3

 > 1.Use the newly created micropost UI to create the first real micropost. What are the contents of the INSERT command in the server log?

    INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") VALUES (?, ?, ?, ?)  
    [["content", "Noce Kruka najlepsze!"], ["user_id", 101], ["created_at", "2018-12-05 16:16:33.735608"], 
    ["updated_at", "2018-12-05 16:16:33.735608"]]

 > 2.In the console, set user to the first user in the database. Confirm that the values of Micropost.where("user_id = ?", user.id), user.microposts, and user.feed are all the same. Hint: It’s probably easiest to compare directly using ==.

     > user=User.first
      User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
     => #<User id: 1, name: "Example User", email: "example@railstutorial.org", 
      created_at: "2018-11-30 18:26:24", updated_at: "2018-11-30 18:26:24", password_digest: 
      "$2a$10$ikAdwLfUcIp3DvBDj3yWHuj6JLLX1z1ZtXfcgqnYmsK...", remember_digest: nil, admin: true, 
      activation_digest: "$2a$10$6lQvAc.0EtyZ/hlNXo8Z6OnBQeDdg5v0PPi4yae0wkZ...", 
      activated: true, activated_at: "2018-11-30 18:26:24", reset_digest: nil, reset_sent_at: nil> 
    > Micropost.where("user_id = ?", user.id) == user.feed
    => true 
    > Micropost.where("user_id = ?", user.id) == user.microposts
      Micropost Load (0.4ms)  SELECT "microposts".* FROM "microposts" 
      WHERE "microposts"."user_id" = ? ORDER BY "microposts"."created_at" DESC
      [["user_id", 1]] 
      Micropost Load (0.3ms)  SELECT "microposts".* FROM "microposts" 
      WHERE (user_id = 1) ORDER BY "microposts"."created_at" DESC
    => true 
    > user.feed == user.microposts
      Micropost Load (0.4ms)  SELECT "microposts".* FROM "microposts" 
      WHERE (user_id = 1) ORDER BY "microposts"."created_at" DESC
    => true  
    

## Sekcja 13.3.4

> 1.Create a new micropost and then delete it. What are the contents of the DELETE command in the server log?

    SQL (2.8ms)  DELETE FROM "microposts" WHERE "microposts"."id" = ?  [["id", 303]]

> 2.Confirm directly in the browser that the line redirect_to request.referrer || root_url can be replaced with the line redirect_back(fallback_location: root_url). (This method was added in Rails 5.)

    # Tak post ładnie zostaje usunięty i dostajemy komunikat `Micropost deleted"

## Sekcja 13.4

> Add tests for the sidebar micropost count / Dodaj testy do paska bocznego.

`test/integration/microposts_interface_test.rb`

      test "micropost sidebar count" do
       log_in_as(@user)
       get root_path
       assert_match "#{@user.microposts.count} microposts", response.body
       # Użytkownik z 0 postami
       other_user = users(:malory)
       log_in_as(other_user)
       get root_path
       assert_match "0 microposts", response.body
       other_user.microposts.create!(content: "A micropost")
       get root_path
       assert_match "#{other_user.microposts.count} micropost", response.body
      end

## Sekcja 13.4.1

![Picture](https://i.imgur.com/jYZMut8.jpg)

> 2.Following the template in Listing 13.63, write a test of the image uploader in Section 13.4. As preparation, you should add an image to the fixtures directory (using, e.g, cp app/assets/images/rails.png test/fixtures/). The additional assertions in Listing 13.63 check both for a file upload field on the Home page and for a valid image attribute on the micropost resulting from valid submission. Note the use of the special fixture_file_upload method for uploading files as fixtures inside tests.18 Hint: To check for a valid picture attribute, use the assigns method mentioned in Section 11.3.3 to access the micropost in the create action after valid submission.

----------------------------------------------------------------------------