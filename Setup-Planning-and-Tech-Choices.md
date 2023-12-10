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

Potential Issues:
 - Keeping templates consistent for multi-item containers (like search results and/or tiled child elements) could introduce anti-DRY patterns if I'm not careful about rendering React components on page-load. I need to ensure that the displays for elements are kept in the same hierarchies, or I'll have duplications and maintenance headaches/poor architecture. 
 - API actions should theoretically live in their own controllers. This means that I might need to add load paths and ensure that the routes.rb file actually points to the correct controller. Will probably require a different set of non-default access control in the API controller (can't remember exactly how to set this up for GET routes... may be a moot point for those anyway, POST is simple and default)
 - Need to set up a helper to pull the CSRF from the layout in React. Don't do this in every component - pass it as props in the right spot and don't have the DOM query for it every time a request is made (best to do, and I don't think putting it in state is the right spot for it either due to it not needing/having the ability to be persisted between pages).

## Dependencies and Initial Setup:
Install Rails 7.1.2 ✅

Install Shakapacker and React Deps ✅

Install ActiveAdmin, Devise, Pry, and awesome_print ✅

Install Rspec ✅

Set Up Postgres and Create Databases ✅ 

Generate Devise User/Schema

Generate Devise Views

Set Up ActiveAdmin (Generate the styles, run setup, check that the User model registers)
