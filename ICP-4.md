# Lesson

the objective is to learn about the more of javaScript along with jQuery. Also, learn how to access APIs with jQuery.

# Requirements
1. When the user mouse hovers over an image, it should change the background of an empty frame with relevant images and text.

2. Create an app that makes the call to the GitHub API (https://api.github.com/) and displays the following user's account details when any user searched by user name.

# Project and source code

### Requirements 1 
###### [Hover images Code](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/tree/master/Web%20Programming/ICP4/Hover%20over)

For this requirement, the HTML and CSS file was provided and the only thing I had to do was write the JS file with the correct code to make the program work. For reference to the provided code  [click here.](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/tree/master/Web%20Programming/ICP4/Web_Lesson4/ICP/Hover)
The picture below is what the website looks like when first running the provided code![default website](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/Web%20Programming/ICP4/Images/Default%20Hover.png)
At first, the project was seemed easy before I started it and after writing the code it is very simple but there was a learning curve that I had to get through first. This was my first time using jQuery so it took me a while to get it set and how to use it between the different folders. Once I got comfortable using it by making simple buttons that hide and showed different headers I started to work on making the images show up when I moused over bottom pictures. creating the code to display the image with jQuery was easy as all I had to do was called the correct div and change the background-image to the new URL. However, that is where I got stuck for a while as I could not figure out how to get the passed image src. After some googling and testing I was able to figure it out that I could take the passed image and use getAttribute to get the src for the URL. Once I figured that out it was easy to finish up the project I saved the URL in a variable then I just used jQuery to change the background image URL to the variable. To change the text it was the same way to get the text attribute and use jQuery to call image and change text to the passed image text. Then the undo function was even simpler as I just hardcoded the background image to go back to a null URL and the text to change back to the default text. While it did take some time to finish the program it was simple once things started to click. below is an image of the code that I wrote everything else was provided to me. ![Website code](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/Web%20Programming/ICP4/Images/Hover%20code.png)

### Requirment 2
###### [GitHub User Finder Code](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/tree/master/Web%20Programming/ICP4/Git%20Hub%20User%20Finder)

For this requirement, I had to use an API to get data from users then display it on the page. Code Was provided to have a basic UI and some functions to fill in with code. Firstly when the document was loaded it would wait for the user to input a name into the search bar and once they hit enter it would go to the getGitHubUser function. From here is where I had to provide my own code. Below is a picture of my code. ![Code](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/Web%20Programming/ICP4/Images/XMLH%20code.png)

I did not follow the directions completely as I was supposed to connect to the GitHub API and then return the object. However, everything I tried to get it to return would not work. In the provided code it would cause errors around the status. So after a few hours, I just did what would work and that was having the XMLHttp variable get the GitHub user account. Once it did that I turned that into a JSON because then I could pass that through a function with the data. I had it check and if it did find the user it when to show user function and if it did not then it went to no user function. 
After figuring that out I just had to change the HTML and css elements of the page. The text elements were easy to change. The image was much more difficult for me as at first, I tried appending the image but then it would not take the image away when done. So I changed the HTML file to have an image with a blank src then in the javascript file I changed scr link so it would display the image. Making the link was the same way as I added a link in the Html file then had it change the scr based on the API. Finally, if no user is found it changes all elements to empty and leave changes the header to the new text. Below will be to picture of what the website looks like when it finds a user and when it does not. 
![Found user](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/Web%20Programming/ICP4/Images/GitHub%20user.png)
![No user](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/Web%20Programming/ICP4/Images/GitHub%20no%20user.png)

### Summary
###### [Video](https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=6d4ca576-3f6f-40e8-a1a1-ac33001543a4)

With my last ICP, I struggled a lot however with this one I struggled because I didn't know how to do the second part as instructed. This time I did watch lots of videos before working on the ICP and working on it before the lecture. It did help a lot and the lecture did help but I still struggle and I think the reason is that I am doing programming I am not used too. However, I am still learning a lot but it does require me to spend a lot of hours every week in this class alone. I am still learning and I now have a better understanding of jQuery and now know what an API is and how to access them. 
