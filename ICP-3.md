# Lesson

the objective is to learn about the basics of Bootstrap, especially the Grid Layout in Bootstrap, the fundamentals of RWD (Responsive Web Design), and some JavaScript

# Requirements
1. Build the game of rock paper scissors using JavaScript that has a basic UI.

2. Responsive Web Design, create a page that looks like the below mockup, make the page responsive and check its responsiveness as the screen size increases or decreases. 

![Mockup](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/Web%20Programming/ICP3/Web_Lesson3/InClassProgramming/RWD%20Task/BootStrapMockup.JPG)

# Project and source code

### Requirements 1 
###### [Rock Paper Scissor Code](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/tree/master/Web%20Programming/ICP3/RockPaperScissors)

At first, doing this rock paper scissor game seemed hard and easy. The logic behind it is easy as I probably could make it a simple console version in c++ very easy. However, the challenge was how to create an HTML, CSS, and JS file to all work together to make something that worked. Making an HTML file and programming it seems easy as there is only so much I can do with it. CSS still confuses me a bit but the more I work at the more it makes sense it just all so new. After watching the lectures and youtube videos I was able to start to piece it together. When I was looking up how to generate random numbers I found this [site](https://www.w3schools.com/JSREF/jsref_random.asp) and things started to click for me on how to make an HTML page that I could have a clickable button and how it would display all my info. I will post a picture of my webpage below however it does not look the best but since I got it working I was happy where it was. I learned how to make and use a button and have it control the content on my page. I also had fun learning how to make stuff appear that wasn't there before. 
![RPS website](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/Web%20Programming/ICP3/RockPaperScissors/Images/Website.png)

My HTML page is pretty simple and I tried to use an RWD however it is not perfect and I learned a lot playing around with it. In requirement 2 I will go over more of using RWD. It contains an unordered list with clickable links. It has no info on it that you should click on the pictures or what it does but it is a very simple UI. The CSS file is just creating the background for the columns so the info is contained in a central spot. The JS is very simple to me as it is a lot of if statements. It takes in what the user clicks and compares what the computer picks. The reason I mixed a switch and if statements are that a switch statement is more efficient since it does not have to check every condition. from there it only has 3 if statement based on what the user picked and then some simple statement to display the content. As with the past ICPs, I struggle for a while but then things slowly make sense and I am able to make some headway.

### Requirment 2
###### [My Mockup Code](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/tree/master/Web%20Programming/ICP3/Web_Lesson3/InClassProgramming/RWD%20Task)

For requirement 2 I found it easier than requirement 1 that could be that I had a good night's sleep after studying bootstrap or that it was not as open-ended and it was easier to follow along with. Since there was already a layout made and I just had to recreate the mockup there was much I had to do leading up too it. If you download my code from above make sure if you run the program in the CSS file that it has sample images in the directory behind it. As you can see in my code to access some pictures I used /.. to go back a directory. Since I linked the code I will not be taking pictures of it since it would make this wiki long but in the end, I will post a picture of my webpage. First with my header it has all the necessary links to use bootstrap, a CSS file, and the google font. From there I get to my first container which I like to call my header as it contains an image of my picture, my name, and my job. I made my picture in one column as it is a small picture. I then made space between the picture and text using 6 columns. Next, I used 4 columns to fit my text but, I used my CSS file to give them the right font or one that looked close enough to me and changed the color of the font. 

The next container is very small as I put the picture in it and the simple text for featured work. Getting the image to scale with bootstrap took me a bit to figure out even looking at the bootstrap documentation page. I was finally able to use style to make the width change while keeping its height the same. I know I have a CSS so my style should go in it. But I didn't do it because I am not 100 percent sure and it works as it is. I know that is not a good attitude but this style is what I saw when I was looking up help. 

The next container was also simple as it contained three pictures with some text and a link below them. This is where I think bootstrap is really nice as I was able to put each picture and text in their own column and since I had three pictures each got 4 columns. So applying what I did to the first picture above then adding some text with CSS styling it was simple and just needed to repeat the process 2 more times for the other two pictures. The CSS file is really simple and used mainly to change the font color at different sections of the website. After all that I had a website that looked very similar to the mockup. Here is a picture of my mockup below.
![My MockUp](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/Web%20Programming/ICP3/Web_Lesson3/InClassProgramming/RWD%20Task/SampleImages/Website.png)

### Summary
###### [Video](https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=6d4ca576-3f6f-40e8-a1a1-ac33001543a4)

With my last ICP, I struggled a lot however with this one I struggled less. The biggest challenged I faced was creating something from scratch as with the rock paper scissor game I had to create everything and at first, I was very confused but I slowly made sense of everything. The javascript was not the hard part as I like programming and have experience with C++ so only the syntax was different. However, the challenge was getting HTML, CSS, and JS 
code to all work together to make something useful. Once I was able to connect everything together it made sense and I feel like I could do a better job now. I also learned a lot about bootstrap and I say I like it the idea of dividing websites into columns and rows that can exist in a container makes sense to me. I feel like I am to make a website that looks somewhat good. While I still have a lot to learn I think I will enjoy using bootstrap. One final thing is after doing theses three ICPs I now realize that I probably do not want to be a front-end developer. I am not very artsy or creative but I do like logic so I think if I had to choose back-end sounds like something I rather do. However, I am still interested in learning more about websites and still very eager to learn about app development. 
