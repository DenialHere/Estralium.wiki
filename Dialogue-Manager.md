 To show a level up dialog pass through the 
 the current activity you are in, 
 the level of the skill,
 the name of the skill in UPPERCASE (The name of the skill you pass in will be shown in the dialog box that's why it must be uppercase)
 and the desired position of the dialog box In UPPERCASE

 *SPECIAL nameOfSkill
 - "You" is the name of the player level

 ex: 
   DialogueManager dm = new DialogueManager();
   dm.Show(this, player.getWoodCuttingLevel(), "Woodcutting", "Bottom")

 ex:
   DialogueManager dm = new DialogueManager();
   dm.Show(this, 2, "You", "Center")
