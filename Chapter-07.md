Właściwie uznałem że warto robić notatki za niektórych zagadnień z tutortiala, <br />
bo później mogą się przydać, a Wiki do repozytorium to świetne miejsce
 aby coś takiego przechowywać. 

Zatem: 
<b> #hello world! </b>

------------------------------------------
# Rozdział 7

## Sekcja 7.1.1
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

 ## Sekcja 7.1.2

> 1.Using embedded Ruby, add the created_at and updated_at “magic column” attributes to the user show page from Listing 7.4.<

    <%= @user.name %> <br />
    <%= @user.email %> <br />
    Created at: <%= @user.created_at %> <br />
    Updated at: <%= @user.updated_at %>

![Dziala !](https://i.imgur.com/f8Uf3oe.jpg)

> 2.Using embedded Ruby, add Time.now to the user show page. What happens when you refresh the browser?<
    
    Time now: <%= Time.now %>
    Czas się odświeża wraz z odświeżeniem strony.

## Sekcja 7.1.3

> 1.With the debugger in the show action as in Listing 7.6, hit /users/1. Use puts to display the value of the YAML form of the params hash. Hint: Refer to the relevant exercise in Section 7.1.1.1. How does it compare to the debug information shown by the debug method in the site template? <

    Nie ma różnicy <?

> 2.Put the debugger in the User new action and hit /users/new. What is the value of @user?<
  
    Strona /users/new przekierowuje do do sekcji Sign up.
    Wartość @user to prawdopodobnie nil. 

## Sekcja 7.1.4

> 1.Associate a Gravatar with your primary email address if you haven’t already. 
What is the MD5 hash associated with the image? <

    Tworzy nam się kodzik typu: // "f9879d71855b5ff21e4963273a886bfc"
    Tylko nie wiem gdzie można użyć komendy echo żeby to wygenerować (wg. dokumentacji)
    http://en.gravatar.com/site/implement/hash/

> 2.Verify that the code in Listing 7.12 allows the gravatar_for helper defined in Section 7.1.4 to take an optional size parameter, allowing code like gravatar_for user, size: 50 in the view. (We’ll put this improved helper to use in Section 10.3.1.)<

    zweryfikowane

> 3.The options hash used in the previous exercise is still commonly used, but as of Ruby 2.0 we can use keyword arguments instead. Confirm that the code in Listing 7.13 can be used in place of Listing 7.12. What are the diffs between the two?<

    Oba kody są poprawne, ten z 7.13 jest uproszczony, kolejne wersje Ruby dążą do minimalizacji liczby kodu. 

## Sekcja 7.2.1

> 1.In Listing 7.15, replace :name with :nome. What error message do you get as a result?
 
    ActionView::Template::Error (undefined method `nome' for #<User:0x007f5b10986a80>
    Did you mean?  name):
    
> 2.Confirm by replacing all occurrences of f with foobar that the name of the block variable is irrelevant as far as the result is concerned. Why might foobar nevertheless be a bad choice?

>2. Potwierdź, zastępując wszystkie wystąpienia f foobar, że nazwa zmiennej bloku jest nieistotna w odniesieniu do wyniku. Dlaczego foobar może być złym wyborem?

    Działa poprawnie, stosowanie słówka foobar zamiast f mija się z celem z dwóch powodów:
    - po co stosować nazwę dłuższą, jak można zastąpić ja krótsza, niweluje to ilość błędów.
    - słówka foobar nie pasuje do kontekstu wykonywanej funkcji.

## Sekcja 7.3.3

> 1.Confirm by changing the minimum length of passwords to 5 that the error message updates automatically as well.

    # Trzeba edytować plik *user.rb*
    # Po zapisaniu i odświeżeniu działa zgodnie z oczekiwaniami:
    > Password confirmation doesn't match Password
    > Password is too short (minimum is 5 characters)

> 2.How does the URL on the unsubmitted signup form (Figure 7.12) compare to the URL for a submitted signup form (Figure 7.18)? Why don’t they match?

> 2.W jaki sposób adres URL w niepodpisanym formularzu rejestracyjnym (rysunek 7.12) jest porównywany z adresem URL przesłanego formularza rejestracji (rysunek 7.18)? Dlaczego nie pasują?

    Początkowo adres z końcówką /users jest nie dostępny (nie ma przypisanej odpowiedniej akcji)
    Dopiero po wypełnieniu formularza w /signup strona przekierowuje nas do strony /users

## Sekcja 7.3.4

   Testy

## Sekcja 7.4.1

> 1.Using the Rails console, verify that a user is in fact created when submitting valid information.

     # Po wypełnieniu formularza i sprawdzeniu uztkownikow liczba zwieksszyla sie o +1
     User.count
     >> 2

> 2.Confirm by updating Listing 7.28 and submitting a valid user that redirect_to user_url(@user) has the same effect as redirect_to @user.

     Po stworzeniu nowego użytkownika przekierowuje do profilu, jest ok

## Sekcja 7.4.2

    # "#{:success}" zwraca success

## Sekcja 7.4.3

    Nowy użytkownik istnieje, awatar działa poprawnie. 

## Sekcja 7.4.4

> 1. Write a test for the flash implemented in Section 7.4.2. How detailed you want to make your tests is up to you; a suggested ultra-minimalist template appears in Listing 7.34, which you should complete by replacing FILL_IN with the appropriate code. (Even testing for the right key, much less the text, is likely to be brittle, so I prefer to test only that the flash isn’t empty.)

> 2. As noted above, the flash HTML in Listing 7.31 is ugly. Verify by running the test suite that the cleaner code in Listing 7.35, which uses the Rails content_tag helper, also works.

> 3. Verify that the test fails if you comment out the redirect line in Listing 7.28.

> 4. Suppose we changed @user.save to false in Listing 7.28. How does this change verify that the assert_difference block is testing the right thing?

-----------------------------

