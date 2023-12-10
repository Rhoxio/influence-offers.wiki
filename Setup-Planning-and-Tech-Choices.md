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

Database Schema & Terminology Wrangling

I had the initial idea that the app itself should/could lend itself to having multiple "Players" available, as some people have multiple accounts to claim referral rewards if they are more hardcore about metagaming the rewards systems. There may be a way to have them enter multiple emails and grab oAuth tokens for the connected account on something like the Google Play Store and link up their accounts together in the platform for easier tracking and delegation. It doesn't feel like the default mode of use however, and would complicate the UI and database tables significantly. I also don't know about the ToS for individual games or the Stores/rewards systems, so it's best to shelf this unless I find real use-cases for it down the line.

As for having a standardized User model be labeled as Player in the system is making my developer senses tingle... so why? 

 - Maybe it's because I'm seeing the User model as the true baseline. Could do a one-to-one dependent relationship and keep auth/recovery/creds etc in the User table while Player-specific data linkages go to the Player table.
 - I don't like having baseline auth on a model other than User, as it feels like a lazy abstraction past that. While I recognize that the scope of the app is small, I don't want to leave out considerations that would make it more future-proof without widespread schema changes and data migrations into other tables. Those are always tricky and come with edge-casing and integration issues - not to mention the inflexibility of the abstraction when unit and integration testing. 
 - What if we want to have multiple Players on a single account? You'd essentially have to rebase the auth and change all of that DSL in the app. 
 - What if the User has to make a new Google account for some reason? The Player would hold the data associated with the Google account - but Auth would still need to be the same. 
 - Makes me think that User -> Player -> Profile is actually the basic hierarchy of tables. Player and Profile are separate and Player is about actions and data relevant to interacting with the site. Profile would be established so they could set up their information and would provide clearer separation of concerns when it comes to associating data and querying, as Offers will be found based on Profile data more than anything. 
 - So what does the Player model actually need to do then? How is it different from a User?
   - It would hold data not pertaining to Auth or personal information.
 - Actually I think the data I was thinking would go into a Profile is fine on the Player model. The scope has to be limited, and we arent including things like profile photos or a plethora of other information necessarily. This seems like it would be reasonable to abstract later if the app turned into a sharable referral link platform or required more of a social media type of implementation. That solves the abstraction issue between User and Player as well. 



If the two main criteria for baseline functionality are `age` and `gender` data, setting up acceptable filters using a scoped query with args is probably the way to go. 

## Dependencies and Initial Setup:
Install Rails 7.1.2 ✅

Install Shakapacker and React Deps ✅

Install ActiveAdmin, Devise, Pry, and awesome_print ✅

Install Rspec ✅

Set Up Postgres and Create Databases ✅ 

Generate Devise User/Schema

Generate Devise Views

Set Up ActiveAdmin (Generate the styles, run setup, check that the User model registers)
