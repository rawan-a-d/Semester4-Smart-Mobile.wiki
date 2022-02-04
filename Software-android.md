In this phase I worked with Kotlin to build Android apps, and used Firebase Firestore NoSQL Cloud Database to store the data. 

I worked on the login where I used Firebase Authentication and Shared Preferences to save details about the user and selected profile.

I also worked on choosing profile where a user can select his own profile or his kids' profile.
On top of that, I worked on the home page where a user can have a day view of medicines he is taking, the time and the dose. He can also switch between days.

This was the most difficult task because it requires data from different tables and to get the medicine I need to query based on the start date and end date, I discovered that Firebase only allows the usage of range filters on different fields that meant I had to query using one field and do the other using the code. 
Other than that, figuring out how to compare timestamps in Firebase and which type to use in the code was tricky.

Working with a NoSQL database was new to me, I needed to figure out how to set it up and think of what kind of data I need to retrieve from the start.

Here is a link of our app:
https://github.com/rawan-a-d/MedTracker

and a short video to demonstrate it:
https://www.youtube.com/watch?v=ZgScD4_8uI8