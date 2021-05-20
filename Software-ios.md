In this phase I worked with Swift to build iOS apps, and used Core Data to store the data. 

I worked on the home page where a user can see a list of the tasks he needs to do organized into two categories (today and upcoming) along with their priority.
I also helped Ranim with the audio listing of tasks which was quite interesting.

It was difficult to create two swipe buttons to delete and mark task as done as there was no way in Swift to do it therefore it had to be custom, I tired many examples until one of them worked.

Other than that, changing colours was tricky as it was not possible to provide a hex value, so we created extensions to facilitate that. After that we discovered a better way to do it  by adding our colours to assets, by doing that we can use them easily like system colours and it will automatically handle dark and light screen.

I also tried to create drag and drop to move tasks between the categories, but unfortunately it did not work as they were in two different sections. I was able to move them in the same section though.

I found iOS development to be somewhat easier than Android and you can accomplish a lot using a few lines of code. I also liked the fact that you can extract and reuse components as well as design.

Here is the link of our app:
https://git.fhict.nl/I344446/cotask

I mainly worked on the following:
- ContentView (https://git.fhict.nl/I344446/cotask/-/blob/master/CoTask/Views/ContentView.swift)
- TaskItemView (https://git.fhict.nl/I344446/cotask/-/blob/master/CoTask/Views/TaskItemView.swift)
- TaskDetailsView: Moving tasks between Today and Upcoming (https://git.fhict.nl/I344446/cotask/-/blob/master/CoTask/Views/TaskDetailsView.swift)
- (https://git.fhict.nl/I344446/cotask/-/blob/master/CoTask/Models/Period.swift)
- (https://git.fhict.nl/I344446/cotask/-/blob/master/CoTask/Resources/Shapes/HorizontalLineShape.swift)
- (https://git.fhict.nl/I344446/cotask/-/blob/master/CoTask/Utilities/ViewModifiers/PrimaryButton.swift)
- (https://git.fhict.nl/I344446/cotask/-/blob/master/CoTask/Utilities/Extensions/ColorExtension.swift)


and a short video to demonstrate it:
https://www.youtube.com/watch?v=OElayAr8rMg