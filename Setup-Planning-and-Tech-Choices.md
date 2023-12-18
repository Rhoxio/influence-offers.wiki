### This doc was my initial thoughts and concerns. I used it more to keep track of progress than anything once I started building. 

## Approach
KISS. Build the functionality asked for in the requirements doc and add reasonable feature sets to support what is there. Only being able to view a single offer at a time is just too simple and doesn't lend itself to the spirit of what the application appears to be trying to do. 

I will create a system that allows for flexibility in results and reacts to previous interactions using aggregated data. I think this plus the support systems with spec, ActiveAdmin, and the addition of search functionality will be more than enough to show domain knowledge and expertise.

Ultimately, I aim to both follow the directions and add my own twist to it through reasonably scoped additions to the user stories provided.

## Dependencies and Initial Setup:
Install Rails 7.1.2 ✅

Install Shakapacker and React Deps ✅

Install ActiveAdmin, Devise, Pry, Faker, FactoryBot and awesome_print ✅

Install Rspec ✅

Set Up Postgres and Create Databases ✅ 

Generate Devise Player/Schema ✅ 

Generate Devise Views ✅ 

Set Up ActiveAdmin (Generate the styles, run setup, check that the Player model registers) ✅ 

Write Initial readme (remove defaults, add links to gems and this document) ✅ 

## TODOs
Test as you build things. Audit the tests after each major milestone and consider edge-casing and error handling.

I might set up a Trello board for this and get more granular, but I wanted to get the basics written out first:
*** 
#### Initial Modeling/Schema
 - Finish Lib/Gem Setup ✅ 
 - Build out Player modeling/schema ✅ 
 - Validations & Tests for Player ✅ 
 - Build out Offer modeling/schema ✅ 
 - Validations & Tests for Offer ✅ 
 - Build out Tag modeling/schema ✅ 
   - Set up mock data using Faker and FactoryBot ✅  
   - Audit tests for three models in their baseline, set system expectations ✅ 
 - Validations & Tests for Tag ✅ 
 - Set up relationship linkages ✅ 
   - claimed_offers ✅ 
   - offer_tags ✅ 
 - Stop and audit tests. ✅ 
   - Tests were pretty comprehensive on my initial pass. Adding any more relationship tests would breach into duplicating checks between Unit and Integration tests in the relationship modeling. This isn't bad in some cases, but could produce maintenance issues later. I don't see a good reason to do it right now as the behavior is very default. ✅ 
   - Will add tests for upper and lower bounds expectations with `#assign_default_max_and_min` functionality really quick. Just want to make sure that those edges are covered in case the bounds move up or down eventually. ✅ 
 - Set up `seeds.rb` with reasonable Dev env variance and expectations. ✅ 
 - Test actual scope of Suggestion feature. Rescope if necessary, move on if rabbit-holing. (Can do this close to last if I need to, just requires context switch) ✅
   - Set it up as a Service. Consider code design concerns, as it needs to work for static views and AJAX  ✅ 
   - Test generalized results  ✅
 - Review Pull Request for `modeling` branch and merge ✅
***
#### UI/UX and React 
 - Create Mobile Breakpoints (SCSS) ✅
 - Choose a Font ✅
 - Draft baseline design, consider UI/UX ✅
   - Mobile-first (makes sense) ✅
 - Choose Colors w/ [Colormind](http://colormind.io/) ✅
 - Create Layout, Nav, Buttons ✅
   - Thinking I can just omit a CSS framework/lib. Much of it will be grids and flex elements. Lots of reuse due to React components, so atomicity isn't as much of a concern overall since the scope is relatively narrow. ✅
 - Create Front Page ✅
 - Create Login/Session screen ✅
   - Devise views ✅
 - Set up Devise parameter acceptance  ✅
 - Set up Devise Redirects ✅
 - Create View Claimed Offers screen ✅
 - Create Discover Screen ✅
   - Scope UX for screen, might delineate with tabs or add call to action like "Discover!" button and "Search" button in close proximity. ✅ 
 - Create Components needed for Offers, Tags, etc.  ✅
   - Ran into a big issue but resolved it: [Pull Request Here](https://github.com/Rhoxio/influence-offers/pull/3) ✅
   - Ended up using [react_on_rails](https://www.shakacode.com/react-on-rails/docs/guides/tutorial/) instead.
   - Set up Context and State  ✅
   - Set up Offers controller with baseline data and structure expectations  ✅ 
 - Get basic display of Offers working. ✅
 - Set up Tag filtering for Offers  ✅
 - Style Pages  ✅
   - Mobile Styling  ✅
   - Desktop Styling ✅
 - Set up Claimed Offers view ✅
 - Write Feature tests for Auth  ✅
 - Write Feature tests for Front Page ✅

***

#### API
 - Set up API controller with route for `POST /offer/1/claim` ✅
 - Ensure that access control is gated appropriately. ✅
 - Set up API-specific error handling responses ✅

#### API Actions & React State
 - Set up buttons to send POST to API for Offer Claims ✅
 - React state management for POST and ~~GET data~~ ✅
 - ~~Set up AJAX Search results baseline~~ 
   - ~~Start with term search~~
 - Tag filter ✅

***

#### Build Suggestion System  ✅


My initial idea is to aggregate results and assign `weight` based on these factors:
 - Matching Tags from previous Claimed Offers
   - Multiplicative modifier if more than one tag is matching, 1.2x or something
   - Medium weight if single match
 - Popularity of Offer
   - Medium score, additive, if offer is popular
   - Popularity scored by number of Claims made on Offer
 - Matching Gender
   - 0 weight if `declined` or `nonbinary`
   - Must be a gender match if `male` or `female`
 - Matching Ages
   - High weight if exactly on `target_age`
   - Scaling weight based on distance from `target_age`, `(base / distance).round` or something
   - Must be in range between `max_age` and `min_age` to appear in Suggestions at all

In order for scaling weights to work, I will probably use a scale that uses integers ( no floats), meaning the min and max scaling factor will be `>= 0 .. 100` or so. This should provide enough granularity to give back actionable ordered results.

 - Need more scope to add more here - need to see how the queries play together with the data and plan from there. This is something that I know will have scope changes, so I'm not digging super deep into it at the moment.  ✅
 - **It seems to me like this needs to have some type of weighting system behind it. (YES IT DID)** Query for all results that match and scope them based on closeness to `target_age`, number of matching tags, and heavy weight on a gender match. Exact scoring isn't clear yet, but this does make the most sense overall. I would normally use Opensearch for something like this, but I want to keep the technology dependencies low. Scoring a set of results won't be slow, because the dataset is small. Should work out fine. **DETAILS ABOVE OUTLINE THOUGHTS**  ✅


## Tech Choices
### Strict React Rendering vs ERB Templates w/ AJAX & Mixed React

**I decided to build this with ERB template rendering** versus strictly setting up an API and heavily leveraging React because: 
 - This is a relatively simple project that won't have too many AJAX requests. Pages are more static than dynamic in general.
 - The pages that are to be rendered will more than likely have most of the data they need
   - AJAX would include: Search, Modals (maybe?), and button events.
 - Will set up namespaced API routes with JSON rendering using jbuilder - just makes sense as this may need to be ported later anyway as apps like this age up.
 - Simplifies the data transmission layer and helps me keep scope in check.
 - Allows for me to use CSRF instead of having to deal with oAuth2 sessions/tokens with password_grant or something similar. Just easier overall and will save me time and effort instead of having to tinker with the [Doorkeeper](https://github.com/doorkeeper-gem/doorkeeper) gem.
 - Makes implementing oAuth logins for Google and Apple much more straightforward. (Out-of-scope due to private ENV keys, but would be ideal for a more complete app.)
 - Requires a different approach for unit testing API routes, but integration testing should be very similar if not exactly the same
 - AJAX requests don't have much edge-casing as far as I can tell - context should stay in scope as long as I correctly abstract the React components.

### Potential Issues:
 - Keeping templates consistent for multi-item containers (like search results and/or tiled child elements) could introduce anti-DRY patterns if I'm not careful about rendering React components on page-load. I need to ensure that the displays for elements are kept in the same hierarchies, or I'll have duplications and maintenance headaches/poor architecture. 
 - API actions should theoretically live in their own namespaced controllers. This means that I might need to add load paths and ensure that the routes.rb file actually points to the correct controller. Will probably require a different set of non-default access control in the API controller (can't remember exactly how to set this up for GET routes... may be a moot point for those anyway depending on search implementation, POST is simple and defaults are widely present and accounted for)
 - Need to set up a helper to pull the CSRF from the layout in React. Don't do this in every component - pass it as props in the right spot and don't have the DOM query for it every time a request is made (best to do, and I don't think putting it in state is the right spot for it either due to it not needing/having the ability to be persisted between pages).
 - Could end up having the suggestion system pull data that's not ordered correctly or is not hierarchically relevant. Ideally, I would like to use scoped queries for most of this, but ordering the queries correctly while keeping them chainable and ultimately encapsulated may be important considerations. Testing these against reasonable mocked data is probably the best way to go. Probably sandbox results in tests to check actual consistency as Taggings and Offer acceptance grows.

***

## Scope

#### Directions Consideration
I think I'll just follow the directions explicitly and keep the Player model as the baseline. Abstractions are good for larger apps, but I think that it will quickly fall out-of-scope if I create too many. This exercise is meant to show that I understand how to use the tools correctly, and overextending is actually "overengineering". I definitely don't want to do that, and while I think the plan I had going (see below under Larger Concerns) makes sense for an app that would live in the wild or require more delineation later. There is a clear distinction to be made between creativity that is reasonable and that which is flighty. I am leaning toward reasonable and realistic in this project.

I'll leave the notes in (see below under Larger Concerns), but I do think the simpler Player model as the auth source is more what they are asking for and they may have reasons that weren't explicitly stated. This is a situation where I feel like trusting the process and what the architects provided me is a better exercise than using my time to expand scope past what could be considered reasonable. 

I think the suggestion engine based on claimed Offers and their tags is scope enough to show that I can create something that uses data as an aggregate reference. It feels like a natural extension of the app. 

Adding in flexible age ranges would provide much better results overall. 

### User Stories

 - As a player I need to be able to sign in / register with my unique user name and password.  ✅
   - Nav Header in Layout with Dynamic Buttons
   - Front page with call to action based on session status
     - Redirect to Offers screen if session
     - Redirect to Front **if NO** session
   - Set up Devise for the Player model.
   - Set up Login functionality
      - Screen for Login/Logout/Signup as Static pages - doesn't need a React component necessarily
      - Links/Buttons to session actions/views and relevant delegation
      - Routes
      - Error handling 

 - Once authorized, Players are taken to the Offers page with a list of Offers descriptions that are targeted for them (based on their age and gender).  ✅
   - Suggestion/Search screen
   - Suggestion architecture
     - Dependent on Login/Session
     - Dependent on Player age and gender data
     - Dependent on Offer modeling and Tag linkages
   - Routes
   - Error Handling

 - As a Player I can chose to claim an offer.  ✅
   - API Route for `POST /offer/1/claim`
   - Button for action
   - React components for live updating
   - Dependent on Offer and Player through `claimed_offers`
   - Error Handling, correct HTTP responses on API calls. 

 - As a Player I should be able to view the list of the Offers I already claimed, or chose a new one.  ✅
   - Screen to view Claimed Offers
   - Button/Link 'back' for navigation to Suggested/Offers
   - Other relevant info? (Not sure - need to build the page and see if other data becomes relevant)

#### Additional Stories

 - As a Player, I should be able to search for offers based on tags  ✅
   - Suggestion/Search screen
   - Suggestion architecture
     - Dependent on Login/Session
     - Dependent on Player age and gender data
     - Dependent on Offer modeling and Tag linkages
   - React UI for Offer elements
     - Components for Offer, OfferList, OfferSearch, TagList, etc.
     - CSRF Helper for POST requests

 - As a Player, I should receive suggestions based on previous Offers I have accepted ✅
   - Suggestion/Search screen
   - Suggestion architecture
     - Dependent on Login/Session
     - Dependent on Player age and gender data
     - Dependent on Offer modeling and Tag linkages
   - React UI for Offer elements
     - Components for Offer, OfferList, OfferSearch, TagList, etc.
     - CSRF Helper for POST requests

 - As an Admin, I should be able to CRUD Offers ✅
   - ActiveAdmin page for Offers
   - Offer architecture setup

 - As an Admin, I should be able CRUD Tags ✅
   - ActiveAdmin page for Tags
   - Tag modeling set up

 - As an Admin, I should be able to add Tags to Offers ✅
   - Multi-select or Checkboxes to assign Tags in ActiveAdmin
   - Tags architecture, modeling
   - Relationship to Offers through `offer.tags`

***

### Search and Suggestion Concerns
If the two main criteria for baseline functionality are `age` and `gender` data, setting up acceptable filters using a scoped query with args is probably the way to go. 

**I am still in the process of deciding wether or not to add a upper and lower threshold or use the static `age_max` and `age_min` attributes.  Leaning toward static attributes to reduce edge-casing and provide better control.** 

Acceptable criteria for a suggestion would go as follows:
 - +-~3 as it pertains to Age by default with ability to edit custom range. `scope :in_age_range, (player_age) -> {where(:age => (player_age - age_flexibility)...(player_age + age_flexibility))}` or something similar.
 - Might just want to include an `max_age` and `min_age`. Can use something like: `where("min <= :target AND max >= :target", target: player.age)`
 - Matching gender, if non-binary or declined to answer incorporate both. 
 - Relevancy by `total_offers_claimed` & same `tags` as previously claimed offers.
   - Hierarchically, Age > Gender > Tags Aggregate (?), this is subjective and would require actionable metrics but seems to make sense to me overall. 
   - If claimed Offers, include aggregated relevant tags as first-class results.
   - If no previously claimed offers, default.
   
Offers will need their own `target_age`, as delineation between offers would more than likely have an age component to them and is a more actionable metric for the system as a whole when compared against a range. It would be rare to find offers that are meant for someone who is exactly 35 for example, and an acceptable range seems to be a more effective way to suggest Offers. This may also play into the Tagging system as well, as people claiming 'play time' tagged Offers more often than 'currency' tagged Offers would be quite relevant, or seeing people taking Offers on 'earn cash' tags or something would be relevant as well. It can work both ways and appears to be in-line with what Daniel and I discussed during our meeting.

If I had more time and domain knowledge about the target users, I might add in wild-cards or create more efficacious combinatory suggestions. Keeping scope contained is important, but it was a thought I had that might have been able to help diversify picks once they have used the site for a while or could be part of an email campaign or something of that nature. 

## Data Modeling  ✅

#### Players
```ruby
has_many :claimed_offers [OFFER]

email STRING
age INT
gender STRING[male, female, nonbinary, declined]
[devise_attrs] *
```

#### Offers 
```ruby
has_many: :tags [TAG]

title STRING

target_age INT
target_gender STRING
max_age INT -> UPPER bound
min_age INT -> LOWER bound

description TEXT
total_claimed INT
```

#### Claimed Offers
```ruby
player_id INT
offer_id INT
```

#### Tags 
```ruby
name STRING
slug STRING
```

#### Offer Tags
```ruby
tag_id INT
offer_id INT
```

***


## Larger Concerns (Out of Scope)

#### If I was building this from scratch and had more domain knowledge/time...

I had the initial idea that the app itself should/could lend itself to having multiple "Players" available, as some people have multiple accounts to claim referral rewards if they are more hardcore about metagaming the rewards systems. There may be a way to have them enter multiple emails and grab oAuth tokens for the connected account on something like the Google Play Store and link up their accounts together in the platform for easier tracking and delegation. It doesn't feel like the default mode of use however, and would complicate the UI and database tables significantly. I also don't know about the ToS for individual games or the Stores/rewards systems, so it's best to shelf this unless I find real use-cases for it down the line.

As for having a standardized User model be labeled as Player in the system is making my developer senses tingle... so why? 

 - Maybe it's because I'm seeing the User model as the true baseline. Could do a one-to-one dependent relationship and keep auth/recovery/creds etc in the User table while Player-specific data linkages go to the Player table.
 - I don't like having baseline auth on a model other than User, as it feels like a lazy abstraction past that. While I recognize that the scope of the app is small, I don't want to leave out considerations that would make it more future-proof without widespread schema changes and data migrations into other tables. Those are always tricky and come with edge-casing and integration issues - not to mention the inflexibility of the abstraction when unit and integration testing. 
 - What if we want to have multiple Players on a single account? You'd essentially have to rebase the auth and change all of that DSL in the app. 
   - Can better future-proof this by having a service object that handles the interfacing instead of using chained dot notation directly on relationships. Array vs single object may still be an issue, but it'll reduce coupling and make the tests flare up more prominently when changes are made if I do it this way. Might be out of scope, but is a consideration. 
 - What if the User has to make a new Google account for some reason? The Player would hold the data associated with the Google account - but Auth would still need to be the same. 
 - ~~Makes me think that User -> Player -> Profile is actually the basic hierarchy of tables.~~ Player and Profile are separate and Player is about actions and data relevant to interacting with the site. Profile would be established so they could set up their information and would provide clearer separation of concerns when it comes to associating data and querying, as Offers ~~will be found based on Profile data more than anything~~. 
 - So what does the Player model actually need to do then? How is it different from a User?
   - It would hold data not pertaining to Auth or personal information.
 - **Actually I think the data I was thinking would go into a Profile is fine on the Player model.** The scope has to be limited, and we arent including things like profile photos or a plethora of other information necessarily. This seems like it would be reasonable to abstract later if the app turned into a sharable referral link platform or required more of a social media type of implementation. That solves the abstraction issue between User and Player as well. 
