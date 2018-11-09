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

## Sekcja 8.2.1

> 1. Log in with a valid user and inspect your browser’s cookies. What is the value of the session content? Hint: If you don’t know how to view your browser’s cookies, Google for it (Box 1.1).

    Zalogowanie przebiegło pomyślnie
    Ciasteczka:
![cookie](https://i.imgur.com/lYVop2U.jpg)

> 2. What is the value of the Expires attribute from the previous exercise?

    TXdQTDdlLzlmTmtPbzJ3Rm5JUVNWeFBWMXN4WnBPVFdCQWF1aTAwYytPS0NLT0ZMUk5ockJEd0xyOUVKdDNLMkJLUmZOeVJZbHhFOXNsYldBdkdaUm51REtzTG8vL09hRWRWeDZ4aEtVSFN1enRuNVVoeEk5aW90Z3ZtcmxzNEROcWkxcDZNaU8ydUMvbVZ6aDVMNUl0Yyt4VkRTdUhMU2lZYmZQSEI5ZXFJPS0tRWtJU05XTk5lNnBLTTE5NWRPSjdwdz09--e152fd5a3043d08fa05c88a79d30a239b7fe74e3


    