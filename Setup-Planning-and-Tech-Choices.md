## Tech Choices
### Strict React Rendering vs ERB Templates w/ AJAX & Mixed React

**I decided to build this with ERB template rendering** versus strictly setting up an API and heavily leveraging React because: 
 - This is a relatively simple project that won't have too many AJAX requests. Pages are more static than dynamic in general.
 - The pages that are to be rendered will more than likely have most of the data they need
   - AJAX would include: Search, Modals (maybe?), and button events.
 - Will set up namespaced API routes with JSON rendering using jbuilder - just makes sense as this may need to be ported later anyway as apps like this age up.
 - Simplifies the data transmission layer and helps me keep scope in check.
 - Allows for me to use CSRF instead of having to deal with oAuth2 sessions/tokens with password_grant or something similar. Just easier overall and will save me time and effort instead of having to tinker with the Doorkeeper gem.
 - Makes implementing oAuth logins for Google and Apple much more straightforward. 
 - Requires a different approach for unit testing API routes, but integration testing should be very similar if not exactly the same
 - AJAX requests don't have edge-casing as far as I can tell - context should stay in scope as long as I correctly abstract the React components


## Dependencies and Initial Setup:
Install Rails 7.1.2 ✅

Install Shakapacker and React Deps ✅

Install ActiveAdmin, Devise, Pry, and awesome_print ✅

Install Rspec ✅

Set Up Postgres and Create Databases ✅ 

Generate Devise User/Schema

Generate Devise Views

Set Up ActiveAdmin (Generate the styles, run setup, check that the User model registers)
