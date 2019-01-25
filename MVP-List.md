# MVP List

StayWithMe is a clone of AirBnB, a ubiquitously recognized platform that allows hosts to rent out their homes and travelers to stay somewhere homey.

### 1. New account creation, login, and guest/demo login (01/22/2019, 1.75 days)
  + Users can: 
    + sign up, sign in, log out
    + use a demo login to try the site
  + Users can't:
    + access pages of the site that require account creation/log in

### 2. Hosting on Heroku (01/23/2019, .25 day)
  + Setup environment variables, link Github account to auto deploy to Heroku

### 3. User Profile and Dashboard (01/24/2019, 2 days)
  + Users can: 
    + edit their profile, password, etc.
    + access a dashboard that displays their information

### 4. Listings/Bookings (01/26/2019, 4 days)
  + Users can: 
    + reserve spots for selected dates depending on availability
    + see a list of their bookings and cancel them
  + Users can: 
    + create listings with photos, house details, location, price, and availability 
    + create multiple listings

### 5. Spots search (by location & availability) & Google Maps on search (01/30/2019, 2 days)
  + Users can:
    + see all searched listings on a map and accompanying list based on selected dates
    + click on either the map or listing to access the listing

### 6. Reviews (01/31/2019, 1 day)
  + Users can:
    + leave text and star ratings on the listings they've booked
    + average ratings appear on listings  
  + Users can't:
    + review the same listing more than once
    + make a review on listing they haven't previously booked

### 7. Production README (02/1/2019, 0.25 days)

### BONUS

### Messaging and email notifications
  + Users can:
    + send and receive messages that update in real time (ActionCable)
    + see when messages are read or unread  
    + opt to receive email notifications when they've received messages on the platform
    + receive email notifications that they're booking is confirmed or denied

### User Experience
    + Leverage cookies and localStorage to maintain login sessions for users (keep me signed in checkbox)  

### User Profiles
  + Users can:
    + save listings for later review
    + use ActionCable to instantly update and validate information when user edits profile (the way actual AirBnB does)

### Infinite Scrolling?
  + Just not entirely sure where yet. Pagination on the listings is more realistic (otherwise the map would be overwhelmed with location markers)

### Filtering
  + Allow for filtering of listings based on listing home type, price, etc