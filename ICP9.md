# Lesson

the objective is to learn about how to use layouts, views, and intents in Android Studio. This includes learning the basics of Android Studio and learning some java.

# Requirements
1. Create a pizza ordering app that has two activities using two different intents. It should look similar to the provided examples. 

# Project and source code

### Requirements 1 
###### [Pizza Ordering Code](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/tree/master/App%20Programming/ICP9)

For this requirement, we should have an app that allows the user to select toppings for a pizza and change how many pizzas they want. The user then has two options where they can view a summary or order it. The summary takes them to a new activity displaying the info they entered in. The order button brings the user to their default email and prewrites the email with their info. Below is an example of a coffee app that the app could look like. ![example](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/App%20Programming/ICP9/Images/Example.png)

With making the app I did run into a little trouble but I was able to figure it out. First making the app using the XML was not difficult and it actually was easier this time because using different layouts it made creating elements easier. being able to put the checkbox in a vertical layout lets everything be the same size without having to line everything up. I also used a horizontal list for my quantity of pizza with buttons. Below is a picture of my activities. If you want to see them in use go down to the summary and watch the video. For the design, I used my favorite pizza places Imo's.

![main activities](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/App%20Programming/ICP9/Images/Main%20activity.png)
![summary activity](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/App%20Programming/ICP9/Images/summary%20activity.png)

for the code of it most was straight forward as we worked with text boxes and buttons in the last ICP. Adding the checked boxes was simple and we had an example code on how to verify if they were checked or not. When clicking the summary button it had to store all the info as extras for an explicit intent then when we switched activities it just had to change the correct text boxes. The part that I had the biggest trouble with was creating the messages however once I learned about using the string resource page it made sense what the example code was trying to do. I then did and go and change the code in some of the text boxes using the string resource so I was no longer hardcoding text into them. 

The next biggest challenge was making an implicit intent where it would switch to the default email program of the user and create the email with the correct information. After struggling for a bit I looked at the documentation for sending an email and it made sense and showed how to change the fields of the email. So then I had to get all the information from the user then sent the intent. Below is the code of the implicit intent. 

![code](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/App%20Programming/ICP9/Images/implicit%20intent.png)

Something I forgot to mention in the video is I did learn how to change the app icon so I changed it to an image of the picture in the summary activity. below is a picture of the app with the icon.

![icon](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/App%20Programming/ICP9/Images/Icon.png) 


### Summary
###### [Video](https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=088b05c7-face-4309-b489-ac68004bf730)

This ICP had its challenges but after meeting with the teacher I was able to make sense of stuff that was not completely obvious to me. Messing with the layouts was not too difficult as they made things easier the only thing is knowing what each layout does so we can use the best layout. Also, I was confused about getString(r.string.stuff) then when I met with the teacher I learned about the string resource page then the example code made sense and I was able to finish up my ICP. Doing the intents was easy as I worked with them last time and reading the documentation made sense on how to use them. 