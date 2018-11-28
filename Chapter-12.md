# Rozdział 12 - Reset hasła

> 1. Submit a valid email address to the form shown in Figure 12.6. What error message do you get?

    Email address not found

> Wygląd mela aktywacyjnego:

    .../rails/mailers/user_mailer/account_activation.html


![account acctivate email](https://i.imgur.com/f9sEBbd.jpg)

## Sekcja 12.2.1

> 1.Preview the email templates in your browser. What do the Date fields read for your previews?

    Date:
    Wed, 28 Nov 2018 17:33:49 +0000

> 2.Submit a valid email address to the new password reset form. What is the content of the generated email in the server log?

> Started GET "/rails/mailers/user_mailer/password_reset" for 217.172.242.176 at 2018-11-28 17:33:49 +0000
Cannot render console from 217.172.242.176! Allowed networks: 127.0.0.1, ::1, 127.0.0.0/127.255.255.255
Processing by Rails::MailersController#preview as HTML
  Parameters: {"path"=>"user_mailer/password_reset"}
  User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
  Rendering user_mailer/password_reset.html.erb within layouts/mailer
  Rendered user_mailer/password_reset.html.erb within layouts/mailer (1.1ms)
  Rendering user_mailer/password_reset.text.erb within layouts/mailer
  Rendered user_mailer/password_reset.text.erb within layouts/mailer (0.4ms)
UserMailer#password_reset: processed outbound mail in 9.9ms
  Rendering /usr/local/rvm/gems/ruby-2.4.1/gems/railties-5.1.6/lib/rails/templates/rails/mailers/email.html.erb
  Rendered /usr/local/rvm/gems/ruby-2.4.1/gems/railties-5.1.6/lib/rails/templates/rails/mailers/email.html.erb (2.5ms)
Completed 200 OK in 17ms (Views: 4.0ms | ActiveRecord: 0.2ms)
Started GET "/rails/mailers/user_mailer/password_reset?part=text%2Fhtml" for 217.172.242.176 at 2018-11-28 17:33:49 +0000
Cannot render console from 217.172.242.176! Allowed networks: 127.0.0.1, ::1, 127.0.0.0/127.255.255.255
Processing by Rails::MailersController#preview as HTML
  Parameters: {"part"=>"text/html", "path"=>"user_mailer/password_reset"}
  User Load (0.2ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]
  Rendering user_mailer/password_reset.html.erb within layouts/mailer
  Rendered user_mailer/password_reset.html.erb within layouts/mailer (1.2ms)
  Rendering user_mailer/password_reset.text.erb within layouts/mailer
  Rendered user_mailer/password_reset.text.erb within layouts/mailer (0.4ms)
UserMailer#password_reset: processed outbound mail in 10.1ms
  Rendering text template
  Rendered text template (0.0ms)
Completed 200 OK in 15ms (Views: 0.7ms | ActiveRecord: 0.2ms)

## Sekcja 12.3.1

> 1.Follow the link in the email from the server log in Section 12.2.1.1. Does it properly render the form as shown in Figure 12.11?

    Kod wygląda bardzo podobnie, zachowanie w przeglądarce jest podobne.

> 2.What happens if you submit the form from the previous exercise?

     Akcja 'update' nie została odnaleziona dla PasswordResetsController

