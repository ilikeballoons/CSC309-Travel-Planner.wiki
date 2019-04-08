# Project Proposal

## Overall Purpose:

Travelling to a new location can be exciting, but it can also be very demanding. Must-see tourist
destinations, exotic restaurants, and awe-inspiring views can be a lot to manage for the traveller
that wants to do it all. Our app provides a stress-free drag-and-drop itinerary planning
experience for travellers, tourists, and backpackers, with all trip details in one spot. It
recommends locations to visit based on location and popularity and lets users choose what they
want to see and do.

## Feature Specification Requirements:

### User Profiling:
* Admin
  * Change passwords of any users
  * Add, update, and delete users and their information
  * Enable/disable features viewable to users
  * Send a notification/announcement to all users ​(additional feature)
* User
  * Be able to delete, add to the schedule by drag and drop
  * Provide a city name, start and end time for each day, our app will
generate a list of recommendations for that location
  * Allow users to select tags for places they are interested in (e.g.
restaurants, nature hikes, shops) ​(optional feature)
  * Share trips/parts of trips with other users ​(additional feature)
  * Export trip itinerary to external calendar application e.g. Google Calendar
(additional feature)
  * Currency conversion ​(additional feature)
  * Choose to make their plan private or share with the public ​(additional
feature)
  * Add other users to the itinerary ​(additional feature)
  * Notifications for upcoming trips/itinerary events ​(additional feature)

### User Authentication and Authorization:
* Admin
  * Can freely change ​ all ​ info/passwords
  * Can create and delete user accounts
* User
  * Create and delete their own account
  * Can change their own personal info/password

### Data:
* All profile information:
  * Email
  * Username
  * Profile Photo
  * Password
  * Profile picture
  * Selected tags ​(optional feature)
* Event information: pull from Yelp, TripAdvisor, Foursquare, Meetup, Eventbrite
APIs
* Transportation information: pull from Google Maps(local), Kayak (distance),
Public Transit API
* Accommodation information: pull from Airbnb, Booking.com, Priceline,
Couchsurfing​, ​Global Freeloaders​ and ​Hospitality Club
* Meals information: pull from Yelp, OpenTable
* Weather information: pull from ​https://darksky.net/dev​, AccuWeather, Dark Sky,
OpenweatherMap
* Currency information: pull from ​https://currency-api.appspot.com/​, ​Fixer
* Language information: Google, IBM or Azure language translation API

## User Interactions:
* For users
  * Log in, log out, create an account and request password reset
* Without logging in
  * Build a travel schedule (pulling in data from an outside source) but cannot
save it
* After logging in
  * Log out
  * View saved schedules (pulling in data from the database)
  * Create a new travel schedule and save it
  * Update account Info (including but not limited to)
  * Email (doubles as username)
  * Display name
  * Password
  * Profile picture
  * Select tags ​(optional feature)
* For admin
  * Log in
  * Log out
  * Add, delete and update all users’ information



