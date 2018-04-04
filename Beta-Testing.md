# Use Cases:

1. **Kill a Monster**:  
  As a person who plays video games I will start a new game by clicking on the button in the main menu which says "new game"  
  I will then click on the signpost in the bottom left corner of the screen.   
  Once I have clicked on the signpost I will see my character in a two dimensional view, from the side.  
  I can then move my character to the right by pressing "d" or the right arrow key and to the left by pressing "a" or the left arrow key. I can also make my character jump by pressing the space key.  
  After moving my character to the right I will see a monster which will begin moving towards me. 
  I will then repeatedly press the left mouse button, or the left control key to attack the monster. My character will attack in the direction that my character is currently facing so I will also make sure my character is facing the monster I am trying to kill. I will press the attack button until the monster disappears.  
  If I die (meaning my characters HP is decreased to zero) I will restart this procedure and try again.

2. **Pick up a coin**:  
  As a person who plays video games I will start a new game (following the procedure in the previous use case until the signpost is clicked) then I will press the right arrow key or "d" button to move to the right until I find a coin on the ground. If I run into any monsters I will kill them (following the previous procedure)  
  Once I find a coin (either on the ground or a coin that a monster dropped when it died) I will walk into the coin, causing it to disappear. Picking up the coin will increase the number at the top of the screen.  
   If I die (meaning my characters HP is decreased to zero) I will restart the procedure and try again.
  
  
3. **Complete a quest**:  
  As a person who plays video games I will start a new game by clicking on the button in the main menu which says "new game"
  I will then click on the door on the right of the screen labeled "quests"  
  I will then press accept to accept the quest.  
  I will then click on the door to the right to exit the building, and then click on the signpost.  
  After I have clicked on the signpost I will follow the procedure from the first use case to kill 5 of the bat monsters.  
   If I die (meaning my characters HP is decreased to zero) I will restart the procedure and try again.

4. **Explore the area**:  
  As a person who plays video games I will start a new game (following the procedure in the first use case until the signpost is clicked)  
  I will then walk to the right by pressing the "d" or right arrow key.  
  If I run into any monsters I will follow the first use case to kill them, or I will press space to jump over them and continue walking to try to avoid them.  
  I will continue walking to the right until I enter a portal or a door and appear in a new area.

# Test Cases: 

1. **Kill a monster**:  
_Target_: The goal is to test whether or not monsters can be killed.  
_Testing Procedure_: I will press the left mouse button or the left control key to make sure my player can attack. Then I will press either of the attack buttons while facing the monster and the monster is in range of my attack to see if it deals damage, and if the monster eventually dies.  
_Expected Outcome_: I expect that my character will play an attack animation in the direction I am facing when I press either of the attack buttons. When I am facing the monster and it is in range, I expect a visual cue indicating I am dealing damage, and after enough hits, I expect the monster to die which is represented by the monster disappearing from the screen.


2. **Pick up a coin**:  
_Target_: The target is to obtain a coin and have it show that your coin count has increased on the
top middle part of the screen.  
_Testing Procedure_: In the game, use the movement keys (A,S,D,W) and space to move around the map to find a coin. Walk over the coin and it will disappear. A coin can also be obtained by killing a monster from the first use case.
After killing the monster, walk over the coin that appears on the ground.  
_Expected Outcome_: After following the testing procedure, the coin on the ground should disappear and the coin count
in the top middle of the screen will increase by one.