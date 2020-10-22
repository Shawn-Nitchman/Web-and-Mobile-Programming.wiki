# Lesson

the objective is to learn about how to create, build, run, and debug a program in Android Studio. This includes learning the basics of Android Studio and connecting an Android phone through Vysor.

# Requirements
1. Create a basic login application using text views and buttons that switch between two activities one being the login screen and the second being a welcome screen. By clicking a button a user should be able to switch between them.

# Project and source code

### Requirements 1 
###### [Basic Login Code](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/tree/master/App%20Programming/ICP8)

For this requirement, we should have an app that allows the user to enter their username and password and click on a login button that then takes them to the welcome page. Below is an example of what our app could look like with the basic elements. ![example](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/App%20Programming/ICP8/Images/Login%20reference.png)

Creating the app was not difficult after I was able to get a handle of how Android Studio works. The XML files are where the app elements are created and allow to be done easily with drag and drop. The XML file can switch between the design and code allowing me to change every aspect of the text and button that I dragged and dropped in. I also went and made a gradient in the drawable folder that I made the background of my app. Below is a picture of my login screen on the left and welcome page on the right. 

![both activities](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/App%20Programming/ICP8/Images/Both%20Screens.png)

The next step after making text inputs and buttons was to program what each field did. For the inputs, it takes in what the user types and compares them to a hardcoded correct username and password. Using a boolean flag and if statements if the field is correct when the user clicks on the login button it will switch activities to the welcome page passing along the name that the user entered in. Now on the welcome page, it displays the user name with a simple image and a logout button. When the user clicks on the logout button it goes back to the login screen activity. Below is a picture of the login screen code that handles the button push to determine if the typed in username and password are correct that then calls a function that switches the activity. ![code](https://github.com/Shawn-Nitchman/Web-and-Mobile-Programming/blob/master/App%20Programming/ICP8/Images/Login%20code.png)


### Summary
###### [Video](https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=b7da0e8f-b4b5-4643-8cb4-ac5c014643aa)

Learning how to make a basic app was not too difficult however there was a lot of setting up and learning the file system of Andriod Studio. Being able to drag and drop object make programming it very easy. From the design window, it is easy to change the attributes of a field or access the code and type in a specific attribute if needed. When programming the logic of the program it felt familiar since I have programmed with JavaFx and C++. The only difference is learning how to access information that could be provided from the fields such as text or how to switch the activities. I already like programming with apps using Andriod Studio more than creating websites. 
