[Card]: As a player, I want a Clear button so I can play it again whenever I want.

[Conversation]: Usually, a computer game player has the right to play the game again and again, no matter how far the game goes. Programmers will give players a button which can be clicked to restart the game by refreshing the website.  

[Confirmation]: I will add a button jut bellow the table called "Start it again", and then add functions to refresh the website by clicking it.  


[Card]: As a programmer, I want a container for dealt cards so I can display them on the website or do operations about REMOVE CARD or MOVE CARD.

[Conversion]: By using this container, it should be easy for programmers to do operations, like dealing cards, removing cards and moving cards. Thus, the container should have following features: public access, linkable to the website and easy to identify which column it represents.

[Confirmation]: We discussed my request for several times. First, we wanted a big array with size 52. However, it had drawbacks: need more steps to do operations because we should define 4 columns in this big array. Finally, we decided to create 4 arrays with size 13 to represent 4 columns in the table.