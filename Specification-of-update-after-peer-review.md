## Update by peer review from Mathias Lundberg

Fixed string dependency in view.

Fixed bug when game crashes when pressing stand before you started the game.

Change code in DealerWinsStrategy and PlayerWinsStrategy. Even tho they didn’t contain the same code I found another bug. 

Update class diagram to reflect the changes.

The lack of reference of “PlayGame class in the class diagram has an association to the Game class. PlayGame class should be dependent to Game.” Made me choose not to implement it because I think the way I did it is right. “The client is not allowed to call the injector code” – English Wikipedia about Dependency Injection.

“Menu choices are part of controller. InputEvents enum should be a part of the controller, not
in the IView (I did this misstake myself).” Makes the view dependent on the controller. 


##Update by peer review from Adam Österlund, Jonas Tornfors, Kevin Amilund

Fixed compiling bug.

Fixed PlayerWinStrategy so the player wins if dealer and player have the same hand.

