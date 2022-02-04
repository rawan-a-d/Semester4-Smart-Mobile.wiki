In the implementation phase, I started working with Ranim on the current emotion page.
I firstly worked on displaying the emotions using stickman while Ranim was looking into resources to build the categories wheel.
I gathered all the emotions along with their categories and displayed and designed them, even though the design (border, color, image...) is different, I found a way to unite them to avoid repeating the code over and over again.

After I finished, I offered Ranim help as she was not able to find a way to create the categories wheel, however she created a vertical dragscroll to change the categories.

I started researching, and at first it was difficult to find anything as I did not know how it is called, so I tried many terms such as wheel nav, wheel manu, wheel options, I found a few options but they were not quite right for our purpose so I kept going and  I found new terms radial menu and circular menu
and using those I found more suitable options.
I had to try a lot of them, some of them worked, most of them did not

I ended up trying a wheel with four options which rotates entirely, I adjusted the code for it to have five options and had to rearrange the options/circles at different angles and that took some time and I had to look into CSS positions which was a concept I was not completely comfortable with and it finally worked.

I also had to figure out how to display just half of the wheel on the top of the screen and how to prevent it from creating a scrollbar and only focus on the middle part even though its width is bigger than the width of the screen size.

Afterwards, I worked on making the page responsive, a wheel does not make sense on a desktop so I went with another design for big screens using Ranim's dragscroll and redesigning it and adding buttons to move between categories.

I also added a wave on top which I created using a really interesting online tool which introduced me to SVG's.

Then I worked on the confirm button to move to the desired feeling page and selecting emotions which highlights them and creates a small circle on the bottom of the selected category.

I created an angular theme so I can change the colors more easily and mock service for the emotions so it does not get repeated in all pages.

I also created an animation for the wheel when the user opens the page to indicate that it is a rotatable wheel and a fade in/out animation for the emotions.

## Link of our app: 
https://github.com/rawan-a-d/Sounding-Bodies



## I worked on the following:

### Current feeling page where a user can:

* On mobile screen:

When the user opens the page, the wheel rotates to indicate that it is a rotatable wheel.

Choose a category using the wheel, then choose one or more sub emotions.

When an emotion is selected, it's highlighted by adding a shadow and adding a small circle of the category at the bottom of the screen so the user can keep track of what he/she selected.

When the user is done with the selection, he/she can move to the next page (desired feeling) by pressing the confirm button.

<img src="uploads/5fcaf4140c8e5104b90522677938fdc1/mobile.png" width="360px">

* On Desktop and large screen

Choose a category using the vertical dragscroll, a user can move between categories either by dragging or clicking the previous, next buttons.

Choose one or more sub emotions.

When an emotion is selected, it's highlighted by adding a shadow and adding a small circle of the category at the bottom of the screen so the user can keep track of what he/she selected.

When the user is done with the selection, he/she can move to the next page (desired feeling) by pressing the confirm button.

<img src="uploads/84a7ce89326fcd9de966ef63b1307e3d/desktop.png" width="700px">


### links of what I worked on

* Angular theme:

A theme file is a Sass file that calls Angular Material Sass mixins to output color and typography CSS styles.

https://github.com/rawan-a-d/Sounding-Bodies/blob/main/src/theme.scss

* Current feeling page which includes categories wheel, dragscroll and emotions:

https://github.com/rawan-a-d/Sounding-Bodies/tree/main/src/app/current-feeling

https://github.com/rawan-a-d/Sounding-Bodies/tree/main/src/app/current-feeling/categories

https://github.com/rawan-a-d/Sounding-Bodies/tree/main/src/app/current-feeling/dragscroll

https://github.com/rawan-a-d/Sounding-Bodies/tree/main/src/app/current-feeling/emotions

* Classes to represent Emotion and EmotionCategory:

https://github.com/rawan-a-d/Sounding-Bodies/tree/main/src/app/models



## A short video of the page I worked on (current feeling page): 
![https://user-images.githubusercontent.com/27498593/152590534-035c96cf-4b6d-485f-b8f9-ee19751d8ac5.mp4](https://user-images.githubusercontent.com/27498593/152590534-035c96cf-4b6d-485f-b8f9-ee19751d8ac5.mp4)


## A short video to demonstrate our app: 
https://www.youtube.com/watch?v=EX2ZjZFWpF8