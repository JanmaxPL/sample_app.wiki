#Rozdział 8 - Podstawowe logowanie.

## Sekcja 8.1.1

> 1.What is the difference between GET login_path and POST login_path?

    GET pobiera dane POST dane wysyła.

> 2.By piping the results of rails routes to grep, list all the routes associated with the Users resource. Do the same for Sessions. How many routes does each resource have? Hint: Refer to the section on grep in Learn Enough Command Line to Be Dangerous.

    $ rails routes | grep users
      signup GET    /signup(.:format)         users#new
       users GET    /users(.:format)          users#index
             POST   /users(.:format)          users#create
    new_user GET    /users/new(.:format)      users#new
    edit_user GET    /users/:id/edit(.:format) users#edit
        user GET    /users/:id(.:format)      users#show
             PATCH  /users/:id(.:format)      users#update
             PUT    /users/:id(.:format)      users#update
             DELETE /users/:id(.:format)      users#destroy

## Sekcja 8.1.2

> 1. Submissions from the form defined in Listing 8.4 will be routed to the Session controller’s create action. How does Rails know to do this? Hint: Refer to Table 8.1 and the first line of Listing 8.5.

     <form accept-charset="UTF-8" action="/login" method="post">
     Rails widząc że mają do czynienia z metodą POST i akcją /login sprawdzają co mówi plik routes.rb

## Sekcja 8.1.3

> 1. Using the Rails console, confirm each of the values in Table 8.2. Start with user = nil, and then use user = User.first. Hint: To coerce the result to a boolean value, use the bang-bang trick from Section 4.2.3, as in !!(user && user.authenticate('foobar')).
 
    user=nil
    => nil 
    user=User.third
    => #<User id: 3, name: "Tomek", email: "123@123.com", created_at: "2018-11-09 08:46:29", updated_at: "2018-11-09 
    08:46:29", password_digest: "$2a$10$potYL5qdkCJWHH.H.hGiOegsjvAN1R.zUnhe0vMe8QC..."> 
    !!(user && user.authenticate('foobar'))
    => true 

    #DZIAŁA !!!

## Sekcja 8.2.1

> 1. Log in with a valid user and inspect your browser’s cookies. What is the value of the session content? Hint: If you don’t know how to view your browser’s cookies, Google for it (Box 1.1).

    Zalogowanie przebiegło pomyślnie
    Ciasteczka:
![cookie](https://i.imgur.com/lYVop2U.jpg)

> 2. What is the value of the Expires attribute from the previous exercise?

    TXdQTDdlLzlmTmtPbzJ3Rm5JUVNWeFBWMXN4WnBPVFdCQWF1aTAwYytPS0NLT0ZMUk5ockJEd0xyOUVKdDNLMkJLUmZOeVJZbHhFOXNsYldBdkdaUm51REtzTG8vL09hRWRWeDZ4aEtVSFN1enRuNVVoeEk5aW90Z3ZtcmxzNEROcWkxcDZNaU8ydUMvbVZ6aDVMNUl0Yyt4VkRTdUhMU2lZYmZQSEI5ZXFJPS0tRWtJU05XTk5lNnBLTTE5NWRPSjdwdz09--e152fd5a3043d08fa05c88a79d30a239b7fe74e3

## Sekcja 8.2.2

> 1.Confirm at the console that User.find_by(id: ...) returns nil when the corresponding user doesn’t exist.


    User.find_by(id:1)
    User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
    => #<User id: 1, name: "Rails Tutorial", email: "example@railstutorial.org", created_at: "2018-11-05 21:20:43", 
    updated_at: "2018-11-05 21:20:43", password_digest: "$2a$10$5gH79XNkI9Jy8cODCpsT9uqphObKQnMItuUd5Vcr80i..."> 
	
    User.find_by(id:5)
    User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
    => nil 
	
> 2.In a Rails console, create a session hash with key :user_id. By following the steps in Listing 8.17, confirm that the ||= operator works as required.	

    2.4.1 :001 > User.find_by(id: 1410)
    User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1410], ["LIMIT", 1]]
    => nil 
    2.4.1 :002 > session={}
    => {} 
    2.4.1 :003 > session[:user_id]=nil
    => nil 
    2.4.1 :004 > @curent_user ||= User.find_by(id: session[:user_id])
    User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" IS NULL LIMIT ?  [["LIMIT", 1]]
    => nil 
    2.4.1 :005 > session[:user_id]=User.first.id
    User Load (0.1ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
    => 1 
    2.4.1 :006 > @current_user ||= User.find_by(id: session[:user_id])                    
    User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
    => #<User id: 1, name: "Rails Tutorial", email: "example@railstutorial.org", created_at: "2018-11-05 21:20:43", 
    updated_at: "2018-11-05 21:20:43", password_digest: "$2a$10$5gH79XNkI9Jy8cODCpsT9uqphObKQnMItuUd5Vcr80i..."> 

   
## Sekcja 8.2.3

> 1.Using the cookie inspector in your browser (Section 8.2.1.1), remove the session cookie and confirm that the layout 
links revert to the non-logged-in state.

    POTWIERDZONE


> 2.Log in again, confirming that the layout links change correctly. Then quit your browser and start it again to confirm that the layout links revert to the non-logged-in state. (If your browser has a “remember where I left off” feature that automatically restores the session, be sure to disable it in this step (Box 1.1).)

    POTWIERDZONE

## Sekcja 8.2.4-8.2.5

   Usunięcie "!" powoduje że test jest RED
   Testy działają prawidłowo, tak zmiana testu powoduje zmianę wyniku.
    