# Rozdział 11 - Aktywacja konta

## Sekcja 11.1.1

> 1.Verify that the test suite is still green.

    # Potwierdzam test jest zielony.

> 2.Why does Table 11.2 list the _url form of the named route instead of the _path form? Hint: We’re going to use it in an email.
    
    # Prawdopodobnie ta zmiana nazwy wiąże się z tym że używać będziemy zasobów z poza domeny aplikacji.

 ## Sekcja 11.1.2

> 1.Verify that the test suite is still green after the changes made in this section.

    # Zgadza się

> 2.By instantiating a User object in the console, confirm that calling the create_activation_digest method raises a NoMethodError due to its being a private method. What is the value of the user’s activation digest?

    user=User.first
     User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
    => #<User id: 1, name: "Example User", email: "example@railstutorial.org", created_at: "2018-11-20 16:33:09", 
     updated_at: "2018-11-20 16:33:09", password_digest: "$2a$10$bXV6K1ARk7E4GNskwcci1uIvIaRCHkRMP/RLoJ5nOFR...", 
     remember_digest: nil, admin: true, activation_digest: "$2a$10$KXESKSDaXVlPTmg0lrUDT.6p0cY4mPeRCXl/Ux5AeJJ...", 
     activated: true, activated_at: "2018-11-20 16:33:09"> 
    user.create_activation_digest
     NoMethodError: private method `create_activation_digest' called for #<User:0x007f9aac4ff878>
     Did you mean?  restore_activation_digest!
     from (irb):2

> 3.In Listing 6.34, we saw that email downcasing can be written more simply as email.downcase! (without any assignment). Make this change to the downcase_email method in Listing 11.3 and verify by running the test suite that it works.

    # Obie wersje działają poprawnie.

## Sekcja 11.2.1

> 1.At the console, verify that the escape method in the CGI module escapes out the email address as shown in Listing 11.15. What is the escaped value of the string "Don’t panic!"?

    > CGI.escape('Don’t panic!')
    => "Don%E2%80%99t+panic%21" 

## Sekcja 11.2.2

> 1.Preview the email templates in your browser. What do the Date fields read for your previews?

    # powrócić
    ...rails/mailers/user_mailer/account_activation
    ArgumentError in Rails::Mailers#preview

## Sekcja 11.2.3

> 1.Verify that the full test suite is still green.

    # Test ok

> 2.Confirm that the test goes red if you remove the call to CGI.escape in Listing 11.20.

    # Test Green po usunięciu linji: 
        assert_match CGI.escape(user.email),  mail.body.encoded

## Sekcja 11.2.4

> 1.Sign up as a new user and verify that you’re properly redirected. What is the content of the generated email in the server log? What is the value of the activation token?

`Hi Kruk,`

`Welcome to the Sample App! Click on the link below to activate your account:`

`https://rails-tutorial2-mhartl.c9users.io/account_activations/G8E9izZhzR2TXgAVUVSKgg/edit?email=kruk%40abc.pl`

`----==_mimepart_5bf956d07ebfa_145b1e2032842847`
`Content-Type: text/html;`
 `charset=UTF-8`
`Content-Transfer-Encoding: 7bit`

`<!DOCTYPE html>`
`<html>`
  `<head>`
    `<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />`
    `<style>`
      `/* Email styles need to be inline */`
    `</style>`
  `</head>`

  `<body>`
    `<h1>Sample App</h1>`

`<p>Hi Kruk,</p>`

`<p>`
`Welcome to the Sample App! Click on the link below to activate your account:`
`</p>`

`<a href="https://rails-tutorial2-mhartl.c9users.io/account_activations/G8E9izZhzR2TXgAVUVSKgg/edit?email=kruk%40abc.pl">Activate</a>`
  `</body>`
`</html>`

`----==_mimepart_5bf956d07ebfa_145b1e2032842847--`

> 2.Verify at the console that the new user has been created but that it is not yet activated.

    > User.paginate(page: 4)
    ...
    #<User id: 102, name: "Kruk", email: "kruk@abc.pl", created_at: "2018-11-24 13:49:04", 
    updated_at: "2018-11-24 13:49:04", 
    password_digest: "$2a$10$zypFmlBLm6Vx0mL/l/2jXeXKRK1uvJKRz/V00g/9d5d...", 
    remember_digest: nil, admin: false, activation_digest: 
    "$2a$10$I52BxHFz1G7C2vAsVUuZqexAJYuWGgoWErspIawd7lw...", activated: false, activated_at: nil>]> 


    > User.where(activated: false)
    User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."activated" = ? LIMIT ?  
    [["activated", "f"], ["LIMIT", 11]]
    => #<ActiveRecord::Relation [#<User id: 101, name: "Jan Kowalski", email: "123@123.com",
     created_at: "2018-11-20 18:36:58", updated_at: "2018-11-20 18:36:58", 
     password_digest: "$2a$10$EnmRp6m4eh.aRS0RCwk7hOYNQQ7Wl.RXozioEQMjloI...", 
     remember_digest: nil, admin: false, activation_digest: "$2a$10$fbugcmm0vUdU0mNsC.c7.uUmv4Xh9KWyyNYcOmlfLCy...", 
     activated: false, activated_at: nil>, #<User id: 102, name: "Kruk", email: "kruk@abc.pl", created_at: "2018-11-24 
     13:49:04", updated_at: "2018-11-24 13:49:04", password_digest: 
     "$2a$10$zypFmlBLm6Vx0mL/l/2jXeXKRK1uvJKRz/V00g/9d5d...", 
     remember_digest: nil, admin: false, activation_digest: "$2a$10$I52BxHFz1G7C2vAsVUuZqexAJYuWGgoWErspIawd7lw...", 
     activated: false, activated_at: nil>]> 

## Sekcja 11.3.1

> 1.Create and remember new user at the console. What are the user’s remember and activation tokens? What are the corresponding digests?

> 2.Using the generalized authenticated? method from Listing 11.26, verify that the user is authenticated according to both the remember token and the activation token.

## Sekcja 11.3.2

> 1.Paste in the URL from the email generated in Section 11.2.4. What is the activation token?

    # Użytkownik aktywowany, token aktywacyjny to taki przełącznik zmieniający status aktywacji konta.

> 2.Verify at the console that the User is authenticated according to the activation token in the URL from the previous exercise. Is the user now activated?

    # TAK, status aktywowany

## Sekcja 11.3.3

> 1.In Listing 11.35, the activate method makes two calls to the update_attribute, each of which requires a separate database transaction. By filling in the template shown in Listing 11.39, replace the two update_attribute calls with a single call to update_columns, which hits the database only once. After making the changes, verify that the test suite is still green.

      # Activates an account.
       def activate
         update_columns(activated: true, activated_at: Time.zone.now)
       end

> 2.Right now all users are displayed on the user index page at /users and are visible via the URL /users/:id, but it makes sense to show users only if they are activated. Arrange for this behavior by filling in the template shown in Listing 11.40.9 (This uses the Active Record where method, which we’ll learn more about in Section 13.3.3.)


      def index
          @users = User.where(activated: true).paginate(page: params[:page])
      end 

      def show
          @user = User.find(params[:id])
          redirect_to root_url and return unless (@users.activated)
      end

## Sekcja 11.4.0

> 1.Sign up for a new account in production. Did you get the email?

> 2.Click on the link in the activation email to confirm that it works. What is the corresponding entry in the server log? Hint: Run heroku logs at the command line.