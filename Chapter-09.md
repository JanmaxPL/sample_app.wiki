# Rozdział 9 - Zaawansowane logowanie

## Sekcja 9.1.1

> 1. In the console, assign user to the first user in the database, and verify by calling it directly that the remember method works. How do remember_token and remember_digest compare?

> 1. W konsoli przypisz user do User.first i zweryfikuj że metoda remember działa.
Jak porównać remember_token i remember_digest? 

    2.4.1 :001 > user = User.first user.remember
    NoMethodError: undefined method `remember' for nil:NilClass
        from (irb):1
    2.4.1 :002 > user = User.first
    User Load (0.1ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
    => #<User id: 1, name: "Rails Tutorial", email: "example@railstutorial.org", created_at: "2018-11-05 21:20:43", 
    updated_at: "2018-11-05 21:20:43", password_digest: "$2a$10$5gH79XNkI9Jy8cODCpsT9uqphObKQnMItuUd5Vcr80i...", 
    remember_digest: nil> 
    2.4.1 :003 > user.remember
    (0.1ms)  begin transaction
    SQL (2.4ms)  UPDATE "users" SET "updated_at" = ?, "remember_digest" = ? WHERE "users"."id" = ?  [["updated_at", "2018- 
    11-14 19:00:14.039760"], ["remember_digest", "$2a$10$VcEfBGHR7l9Zky4uc3NbC.KuSNzTubodspnYO8fQJbqBiyPZ7wdn2"], ["id", 
    1]]
    #notes_token i remember_digest są potraktowane szyfrem jednostronnym i wtedy możliwe jest porównanie.

> 2. In Listing 9.3, we defined the new token and digest class methods by explicitly prefixing them with User. This works fine and, because they are actually called using User.new_token and User.digest, it is probably the clearest way to define them. But there are two perhaps more idiomatically correct ways to define class methods, one slightly confusing and one extremely confusing. By running the test suite, verify that the implementations in Listing 9.4 (slightly confusing) and Listing 9.5 (extremely confusing) are correct. (Note that, in the context of Listing 9.4 and Listing 9.5, self is the User class, whereas the other uses of self in the User model refer to a user object instance. This is part of what makes them confusing.)

    #Testy działają poprawnie


## Sekcja 9.1.2

> 1.By finding the cookie in your local browser, verify that a remember token and encrypted user id are present after logging in.

    user_id:
    Mw%3D%3D--34d2a96509cd46b9dd450bd14e3d5b4ad6d96c77

> 2.At the console, verify directly that the authenticated? method defined in Listing 9.6 works correctly.

    ???

## Sekcja 9.1.3

> 1.After logging out, verify that the corresponding cookies have been removed from your browser.

    Tak, pliki cookie zniknęły

## Sekcja 9.1.4

> 1.Comment out the fix in Listing 9.16 and then verify that the first subtle bug is present by opening two logged-in tabs, logging out in one, and then clicking “Log out” link in the other.

    #Użytkownik w drugim oknie nadal jest zalogowany.

> 2.Comment out the fix in Listing 9.19 and verify that the second subtle bug is present by logging out in one browser and closing and opening the second browser.

    #Użytkownik po ponownym otwarciu przeglądarki nadal zalogowany, bug aktywny.

> 3.Uncomment the fixes and confirm that the test suite goes from red to green.

    #Testy green :D 

## Sekcja 9.2.0

> 1.By inspecting your browser’s cookies directly, verify that the “remember me” checkbox is having its intended effect.

    #cookie user_id tworzy się jedynie po zaznaczeniu pola, efekt działa zgodnie z zamierzeniem. 

> 2.At the console, invent examples showing both possible behaviors of the ternary operator (Box 9.2)

    2.4.1 :001 > abc=1
    => 1 
    2.4.1 :002 > abc==1 ? true : false                                                    
    => true 
    2.4.1 :003 > abc==2 ? true : false                                                    
    => false 

## Sekcja 9.3.2

> 1. Verify by removing the authenticated? expression in Listing 9.33 that the second test in Listing 9.31 fails, thereby confirming that it tests the right thing.

    #Wszystko się zgadza, testy nie powiodły się po skomentowaniu.     
