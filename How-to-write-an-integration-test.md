An integration test is a test that runs against the whole rails application. You can think of the test as a simulated web browser. We use capybara to implement this.

You can tell the web browser to do things like `visit /`, `click_button id: foo_button` and so on.

A short example of how to sign in to the app:

```
visit '/logga_in'
fill_in 'user#user_username', with: 'MyUsername'
fill_in 'user#user_password', with: 'MyPassword'
click_button 'Logga in'
page.should have_css('div.alert.alert-info') # Verify we get an alert
find('div.alert.alert-info').text.should eq(' Loggade in. ') # Verify that the alert states we are signed in
```

You can use CSS ids as identifiers (usually the best), names or link texts. Above I used CSS id for the input fields and the name for the submit button.

See `spec/features/home_spec.rb` for the basic skeleton. It visits the home page and verifies F-sektionen is written on it.