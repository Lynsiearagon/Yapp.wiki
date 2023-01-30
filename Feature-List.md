Yapp, a full stack clone of Yelp, is an application that allows for users, customers, and clients to rate, review, and publish their experiences of businesses and services they have received on business' profile pages.


### 1. Hosting on Render (02/03, 0.5 days)

### 2. User account and demo user account (02/04, 2 days) 
- User can create a new account, login and logout
     - Upon unsuccessful sign up or login, errors will be rendered 
- User can select "Login as Demo User" to use full functionality of site without creating their own account 
- User cannot rate, write reviews, or post photos unless logged in 
- User can search for businesses and read reviews without being logged in 
- Upon entering site, user will be met with Splash Page
     - Will allow a user the option to Sign Up or Login upon entering site
     - Will display Ad and Recent Activity 
     - Category buttons will be displayed for quick searching by business type 
- Debug
- Style

### 3. Review and Ratings CRUD (02/06, 2 days)
- Logged in user can create, read, update, and delete a review/rating on a business' page 
- Logged out user can read other users' reviews left on business' pages 
- Debug  
- Style 

### 4. Maps and APIs (02/08, 3 days)
- Research Google Maps API and implement 
- Create seed data for businesses 
     - Seed data will be rendered on Google Map API element 
- User will have ability to interact with API to pull a business' show page
     - Zoom in and out feature on map will be available 
- User will not be required to login or sign up before using Map feature 
- User can view their Bookmarked businesses rendered on Map element
- Debug 
- Style 

### 5. Search and Filter (02/11, 2 days)
- User can search for a specific business by typing in business' name in search bar
     - Ex: "The Metropolitan Museum of Art", "Pete's Tavern", "Equinox"
- User can search for basic business categories and receive a list of businesses that pertain to that category 
     - Ex: "Pizza", "Restaurant", "Electrician", "Taxes", "Bar", etc.
- Category buttons are rendered on Splash Page as suggested business categories/types to user 
     - Ex: "Restaurants", "Home Services", "Beaty and Spa", etc.
          - Category buttons will take user to list of businesses that pertain to that business type 
- Upon receiving list of businesses, user can filter through list to reduce list 
     - Filter selections include: Price, Suggested, Category, Features, Neighborhood, Distance 

### 6. Business Pages/Index (02/13, 3 day)
- Create seed data for businesses
     - Seed data includes: Business name, Number of reviews (updates accordingly), Business hours, Location, About paragraph, user Reviews, Photos
- Create business' profiles implementing seed data
     - User will interact with business profile 
- Render business' location on Google Map 
     - User will interact with this data 
- Debug 
- Style 

### 7. Production README (02/16, 0.5 days)

### BONUS: Logged In User Profile Page
- User will have a personal profile page that displays Recent Activity 
     - Recent Activity includes user's activity and activity of other users they follow 
- User will have the ability to update their profile, upload photos, see their reviews, view their saved/bookmarked businesses, and more
- Debug
- Style 

