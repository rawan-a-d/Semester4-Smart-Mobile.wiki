In this phase I worked with Angular for the frontend and Java for the backend.

I worked on the home page and trips pages and the navbar and the SOS both button and voice activation.
SOS voice command was a bit tricky as I had to find a suitable library, I had to try many until I got one working.

I also deployed the backend and database to Heroku, and the frontend to FileZilla.
Working with Heroku was interesting but took some time as the documentation is confusing and the errors are not always clear but at the end I got it working.

## Links of our app: 
https://git.fhict.nl/I407847/wheretonow 

https://git.fhict.nl/I344446/wheretonow-server 


## I mainly worked on the following:
### Home:

Home page (https://git.fhict.nl/I407847/wheretonow/-/tree/master/src/app/home)

Search trip page (https://git.fhict.nl/I407847/wheretonow/-/tree/master/src/app/home/search-trip)

Trips page (https://git.fhict.nl/I407847/wheretonow/-/tree/master/src/app/home/trips)

SOS page (https://git.fhict.nl/I407847/wheretonow/-/tree/master/src/app/sos)

SOS confirmation page (https://git.fhict.nl/I407847/wheretonow/-/tree/master/src/app/sos/sos-confirmation)


### Trips:

Trip Controller (https://git.fhict.nl/I344446/wheretonow-server/-/blob/master/src/main/java/service/controller/TripController.java)

Trips page (https://git.fhict.nl/I407847/wheretonow/-/tree/master/src/app/home/trips)

Trip repository (https://git.fhict.nl/I344446/wheretonow-server/-/blob/master/src/main/java/service/repository/TripRepository.java)

Trip resources (https://git.fhict.nl/I344446/wheretonow-server/-/blob/master/src/main/java/service/resources/TripResources.java)

Trip class (https://git.fhict.nl/I344446/wheretonow-server/-/blob/master/src/main/java/service/model/Trip.java)

Trip class (https://git.fhict.nl/I407847/wheretonow/-/blob/master/src/app/classes/Trip.ts)

User Data Transfer Object class (https://git.fhict.nl/I407847/wheretonow/-/blob/master/src/app/classes/DTO/UserDTO.ts)


### Navbar:

Navbar (https://git.fhict.nl/I407847/wheretonow/-/tree/master/src/app/navbar)


### Not found:

This page will be shown if the user requested a url which is not available

Not found page (https://git.fhict.nl/I407847/wheretonow/-/tree/master/src/app/not-found)


### Services and Routing:

The services are responsible for contacting the server and getting the data back to the components

Data service (https://git.fhict.nl/I407847/wheretonow/-/tree/master/src/app/services/data)

Trip service (https://git.fhict.nl/I407847/wheretonow/-/tree/master/src/app/services/trip)

Voice recognition service (https://git.fhict.nl/I407847/wheretonow/-/tree/master/src/app/services/voice-recognition)

Routing module (https://git.fhict.nl/I407847/wheretonow/-/blob/master/src/app/app-routing.module.ts)


### Angular theme:

A theme file is a Sass file that calls Angular Material Sass mixins to output color and typography CSS styles.

(https://git.fhict.nl/I407847/wheretonow/-/blob/master/src/theme.scss)


### JDBC repository 

Database connection class

(https://git.fhict.nl/I344446/wheretonow-server/-/blob/master/src/main/java/service/repository/JDBCRepository.java)


### Database Exception 

(https://git.fhict.nl/I344446/wheretonow-server/-/blob/master/src/main/java/service/repository/WhereToNowDatabaseException.java)


### Deployed web app

(https://i407847.hera.fhict.nl/wheretonow/)


## A short video to demonstrate our app: 

https://www.youtube.com/watch?v=Z9SsqM6Zpjk