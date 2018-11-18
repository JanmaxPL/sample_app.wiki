# Chapter 10 - Aktualizowanie, pokazywanie i usuwanie użytkowników

## Sekcja 10.1.1

> 1.As noted above, there’s a minor security issue associated with using target="_blank" to open URLs, which is that the target site gains control of what’s known as the “window object” associated with the HTML document. The result is that the target site could potentially introduce malicious content, such as a phishing page. This is extremely unlikely to happen when linking to a reputable site like Gravatar, but it turns out that we can eliminate the risk entirely by setting the rel attribute (“relationship”) to "noopener" in the origin link. Add this attribute to the Gravatar edit link in Listing 10.2.

    <a href="http://gravatar.com/emails" rel="noopener"  target="_blank">change</a> 

> 2.Remove the duplicated form code by refactoring the new.html.erb and edit.html.erb views to use the partial in Listing 10.5, as shown in Listing 10.6 and Listing 10.7. Note the use of the provide method, which we used before in Section 3.4.3 to eliminate duplication in the layout.3 (If you solved the exercise corresponding to Listing 7.27, this exercise won’t work exactly as written, and you’ll have to apply your technical sophistication to resolve the discrepancy. My suggestion is to use the variable-passing technique shown in Listing 10.5 to pass the needed URL from Listing 10.6 and Listing 10.7 to the form in Listing 10.5.)

    #Wykonane

## Sekcja 10.1.2

> 1.Confirm by submitting various invalid combinations of username, email, and password that the edit form won’t accept invalid submissions.

    #Potwierdzam, różne kombinacje nieprawidłowo wypełnionego formularza zwracają różne błędy.

## Sekcja 10.1.3

> 1.Add a line in Listing 10.9 to test for the correct number of error messages. Hint: Use an assert_select (Table 5.2) that tests for a div with class alert containing the text “The form contains 4 errors.”

    test "unsuccessful edit" do
      get edit_user_path(@user)
      assert_template 'users/edit'
      patch user_path(@user), params: { user: { name:  "",
                                              email: "foo@invalid",
                                              password:              "foo",
                                              password_confirmation: "bar" } }

      assert_template 'users/edit'
      assert_select "div.alert", text: "The form contains 4 errors."
    end

## Sekcja 10.1.4

> 1.Double-check that you can now make edits by making a few changes on the development version of the application.

    #Tak wprowadzanie zmian, działa poprawnie.

> 2.What happens when you change the email address to one without an associated Gravatar?
 
    #Zostanie ukazany domyślny avatar.

## Sekcja 10.2.1

> 1.As noted above, by default before filters apply to every action in a controller, which in our cases is an error (requiring, e.g., that users log in to hit the signup page, which is absurd). By commenting out the only: hash in Listing 10.15, confirm that the test suite catches this error.

    #Skomentowanie sekcji :only powoduje następujące błędy:
    FAIL["test_valid_signup_information"
    ...
    Finished in 0.62695s
    30 tests, 76 assertions, 3 failures, 0 errors, 0 skips

## Sekcja 10.2.2

> 1.Why is it important to protect both the edit and update actions?

    # Ponieważ chcemy zminimalizować ilość nie autoryzowanych akcji 
    # oraz konfliktów z błędnie działającej akcji.

> 2.Which action could you more easily test in a browser?

    # Właściwie to użytkownik zmieniając dane, korzysta z akcji update 
    # i chyba ją łatwiej przetestować w przeglądarce.

## Sekcja 10.2.3

> 1.Write a test to make sure that friendly forwarding only forwards to the given URL the first time. On subsequent login attempts, the forwarding URL should revert to the default (i.e., the profile page). Hint: Add to the test in Listing 10.29 by checking for the right value of session[:forwarding_url].

    #session[:forwarding_url] odwołuje się w assert_redirected
     test "Test na spersonalizowane przekazywanie" do
     get edit_user_path(@user)
     log_in_as(@user)
     assert_redirected_to edit_user_url(@user)
     name  = "Foo Bar"
     email = "foo@bar.com"
     patch user_path(@user), params: { user: { name:  name,
                                              email: email,
                                              password:              "",
                                              password_confirmation: "" } }
     assert_not flash.empty?
     assert_redirected_to @user
     @user.reload
     assert_equal name,  @user.name
     assert_equal email, @user.email
     log_in_as(@user)
     assert_redirected_to user_url(@user)
    end

> 2.Put a debugger (Section 7.1.3) in the Sessions controller’s new action, then log out and try to visit /users/1/edit. Confirm in the debugger that the value of session[:forwarding_url] is correct. What is the value of request.get? for the new action? (Sometimes the terminal can freeze up or act strangely when you’re using the debugger; use your technical sophistication (Box 1.1) to resolve any issues.)

    # serverek nie wyrabia i nie przetwarza w zadanym czasie wszystkich danych
    (byebug) [7585] ! Terminating timed out worker: 7684
    [7585] - Worker 0 (pid: 7834) booted, phase: 0

## Sekcja 10.3.1

> 1.We’ve now filled in all the links in the site layout. Write an integration test for all the layout links, including the proper behavior for logged-in and non-logged-in users. Hint: Use the log_in_as helper and add to the steps shown in Listing 5.32 .

    test "layout links" do
     get root_path
     assert_template 'static_pages/home'
     assert_select "a[href=?]", root_path
     assert_select "a[href=?]", help_path
     assert_select "a[href=?]", about_path
     assert_select "a[href=?]", contact_path
    
     get contact_path
     assert_select "title", full_title("Contact")
    
     @user = users(:archer)
     log_in_as(@user)
     get root_path
     assert_template 'static_pages/home'
     assert_select "a[href=?]", root_path, count: 2
     assert_select "a[href=?]", help_path
     assert_select "a[href=?]", users_path
     assert_select "a[href=?]", user_path(@user)
     assert_select "a[href=?]", logout_path
     assert_select "a[href=?]", about_path
     assert_select "a[href=?]", contact_path
     assert_select "a[href=?]", signup_path   
     get users_path
     assert_select "title", full_title("All users")
     end
    end

## Sekcja 10.3.2

> 1.Verify that trying to visit the edit page of another user results in a redirect as required by Section 10.2.2.

    # Wszystko działa poprawnie, próba edycji innego użytkownika niż stan zalogowania powoduje 
    # przekierowanie do strony głównej.

## Sekcja 10.3.3

> 1.Confirm at the console that setting the page to nil pulls out the first page of users.

    #Potwierdzam
      >User.paginate(page: nil)
       User Load (0.2ms)  SELECT  "users".* FROM "users" LIMIT ? OFFSET ?  [["LIMIT", 11], ["OFFSET", 0]]
       (0.2ms)  SELECT COUNT(*) FROM "users"
       => #<ActiveRecord::Relation [#<User id: 1, name: "Example User", 
       email: "example@railstutorial.org", created_at: "2018-11-17 22:04:39", 
       updated_at: "2018-11-17 22:04
       ...

> 2.What is the Ruby class of the pagination object? How does it compare to the class of User.all?

    # Klasy odnoszą się do tej samej relacji:
    >> User.paginate(page: nil).class
    => User::ActiveRecord_Relation
    >> User.all.class
    => User::ActiveRecord_Relation

## Sekcja 10.3.4

> 1.By commenting out the pagination links in Listing 10.45, confirm that the test in Listing 10.48 goes red.

    # Skomentowany <%= will_paginate %> działa! i testy są nadal GREEN,
    # dopiero usuniecie tych dwóch linijek powoduje zmianę testu na RED

> 2.Confirm that commenting out only one of the calls to will_paginate leaves the tests green. How would you test for the presence of both sets of will_paginate links? Hint: Use a count from Table 5.2.

    

## Sekcja 10.3.5

> 1.Comment out the render line in Listing 10.52 and confirm that the resulting tests are red.

    # Finished in 1.07905s
    # 33 tests, 106 assertions, 1 failures, 0 errors, 0 skips

## Sekcja 10.4.1

> 1.By issuing a PATCH request directly to the user path as shown in Listing 10.56, verify that the admin attribute isn’t editable through the web. To be sure your test is covering the right thing, your first step should be to add admin to the list of permitted parameters in user_params so that the initial test is red.

    # Test Red, potwierdzam

## Sekcja 10.4.2

> 1.As the admin user, destroy a few sample users through the web interface. What are the corresponding entries in the server log?

## Sekcja 10.4.3

> 1.By commenting out the admin user before filter in Listing 10.59, confirm that the tests go red.

    # potwierdzam
