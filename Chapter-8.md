#Rozdział 8 - Podstawowe logowanie.

## Sekcja 8.1.1

> 1.What is the difference between GET login_path and POST login_path?

    GET pobiera dane POST dane wysyła.

> 2.By piping the results of rails routes to grep, list all the routes associated with the Users resource. Do the same for Sessions. How many routes does each resource have? Hint: Refer to the section on grep in Learn Enough Command Line to Be Dangerous.

    #komenda grep, powrócić 

## Sekcja 8.1.2

> 1. Submissions from the form defined in Listing 8.4 will be routed to the Session controller’s create action. How does Rails know to do this? Hint: Refer to Table 8.1 and the first line of Listing 8.5.

     <form accept-charset="UTF-8" action="/login" method="post">
     Rails widząc że mają do czynienia z metodą POST i akcją /login sprawdzają co mówi plik routes.rb

## Sekcja 8.1.3

> 1. Using the Rails console, confirm each of the values in Table 8.2. Start with user = nil, and then use user = User.first. Hint: To coerce the result to a boolean value, use the bang-bang trick from Section 4.2.3, as in !!(user && user.authenticate('foobar')).
 
    Wiecznie false


    