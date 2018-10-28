Właściwie uznałem że warto robić notatki za niektórych zagadnień z tutortiala, <br />
bo później mogą się przydać, a Wiki do repozytorium to świetne miejsce
 aby coś takiego przechowywać. 

Zatem: 
<b> #hello world! </b>

------------------------------------------
# [Chapter 7](<https://github.com/>)

## [7.1.1](<https://github.com/>)
> 1. Visit /about in your browser and use the debug information to determine the controller and action of the params hash.

    _--- !ruby/object:ActionController::Parameters 
      parameters: !ruby/hash:ActiveSupport::HashWithIndifferentAccess
      controller: static_pages
      action: about
    permitted: false_

> 2. In the Rails console, pull the first user out of the database and assign it to the variable user. What is the output of puts user.attributes.to_yaml? Compare this to using the y method via y user.attributes.

> 2. W konsoli Rails wyciągnij pierwszego użytkownika z bazy danych i przypisz go do zmiennej użytkownika. Jaki jest wynik działania puts user.attributes.to_yaml? Porównaj to z użyciem metody y za pośrednictwem y user.attributes.

    >User.first
    User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
     => #<User id: 1, name: "Michael Duda", email: "du@da.com", created_at: "2018-10-26 15:25:46", updated_at: "2018-10-26 
    15:25:46", password_digest: "$2a$10$RIOrSrdYjid0LQ73k5mLcOCczVKY4CcNzvxOBW55Vrc..."> 
    >user=User.first
    ...
    >puts user.attributes.to_yaml
    #TEN SAM WYNIK TYLKO W ODDZIELNYCH LINIJKACH
    >puts user.attributes
    #TEN SAM WYNIK ZBITY

 ## [7.1.2]

> 1.Using embedded Ruby, add the created_at and updated_at “magic column” attributes to the user show page from Listing 7.4.<

    <%= @user.name %> <br />
    <%= @user.email %> <br />
    Created at: <%= @user.created_at %> <br />
    Updated at: <%= @user.updated_at %>

![Dziala !](https://i.imgur.com/f8Uf3oe.jpg)

> 2.Using embedded Ruby, add Time.now to the user show page. What happens when you refresh the browser?<
    
    Time now: <%= Time.now %>
    Czas się odświeża wraz z odświeżeniem strony.




