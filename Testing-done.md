This page will display information regarding how I have tested my application. 
In order to ensure the application works correctly I had to test each feature thouroughly. 

The first thing I created and tested was the options menu for the application. The options menu presents the user with multiple choices. I had to ensure that the user was able to see the options menu once the program is ran.

In order to test it, I ran the program while debugging in order to see if the options menu would display, and if not I would fix any missing/misused code. 

The following is the desired output:

![image](https://user-images.githubusercontent.com/114756188/203066277-909cade5-6f7f-4570-83a0-3796161ab464.png)

And when I mistyped my code, I was met with a complimation error such as this:

![image](https://user-images.githubusercontent.com/114756188/203066639-1392ad9a-2d3d-4b7c-abff-c906301bf1e6.png)

 I created my Arraylist which would display the songs alongside their respective plays. When the user selected option 1, they will be met with the list and the elements within it:

![image](https://user-images.githubusercontent.com/114756188/203652224-d95425fb-05e1-491c-8509-6f57b458fbf7.png)


In order to test this, I ran the program and entered the option number. And was met with the desired output. One of the most common errors I faced was a complimation error, this was mainly due to me using classes, methods etc in the wrong context and/or mistyping.

The next thing I needed to test was the add song feature. The desired result was for the user to be presented with a output asking them which song they would like to add to the list, along with the artist name and amount of plays. To test this, I ran the program and was met with the following output:

![image](https://user-images.githubusercontent.com/114756188/203652353-dbb94352-1757-4b10-8699-cfe791cd4cb4.png)

I was able to enter my chosen song along with its details and then was met with a message saying "Your chosen song has been added to the list. Please enter the number 1 to view it in the songlist":

![image](https://user-images.githubusercontent.com/114756188/203653405-20354549-277a-4d41-826d-5d5653879004.png)

I then entered the number 1 to see if it would appear in the Arraylist:

![image](https://user-images.githubusercontent.com/114756188/203654344-beaf5bdc-1927-459d-bcbd-9f87d9a94144.png)

 I was met with my chosen song being added to the list of songs as number 11.


The third option presented is remove song. The idea of this option is that the user is able to enter a song from the list they wish to remove.
The desired output would ask the user which song number they would like to remove from the list:

![image](https://user-images.githubusercontent.com/114756188/203654777-af0bf286-2b91-465f-b2c8-4f891b1e9b23.png)


Upon entering a song they wish to remove, the user is presented with an output saying "Removed the "
For example, I entered Thriller by Micheal Jackson as seen below:

![image](https://user-images.githubusercontent.com/114756188/203071469-e40a8c2b-961e-4920-b370-6634c327339e.png)

And lastly, the fourth option had to be tested. The fourth option is the option to filter the songs in the list based on their popularity/number of plays. In order to achieve this, I had to create a new arraylist and sort the songs by most amount of plays to least. The user will be presented with the following output if they select the fourt option:

![image](https://user-images.githubusercontent.com/114756188/203071971-36cb6718-9c78-4c43-a511-7953a51c5fd7.png)

As you can see, testing was an extremely straightforward yet important factor in the development of my application. I emphasise on the importantace because without testing, my application would likely not run well or at all. 







