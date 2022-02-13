 Dialogue Manger
--------------------------------------------------

 To show a level up dialog pass through:

 1. The current activity you are in, 

 2. The level of the skill,

 3. The name of the skill in UPPERCASE (The name of the skill you pass in will be shown in the dialog box that's why it must be uppercase)

 4. The desired position of the dialog box In UPPERCASE

    Show(Activity activity, int level, String nameOfSkill, String pos)


 Ex: 
 - DialogueManager dm = new DialogueManager();
 - dm.Show(this, player.getWoodCuttingLevel(), "Woodcutting", "Bottom")

 Ex:
 - DialogueManager dm = new DialogueManager();
 - dm.Show(this, 2, "You", "Center")


***


**Special skill name :**  "You" = the name of the player level
