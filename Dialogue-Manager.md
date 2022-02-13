 Dialogue Manager
--------------------------------------------------

 To show a level up dialog pass through:

 1. The current activity you are in, 

 2. The name of the skill with the first letter being in UPPERCASE (The name of the skill you pass in will be shown in the dialog box that's why it must 
    be uppercase)

 3. The picture you wish to be shown in the dialog box (This should be an R.drawable)

 4. The level of the skill,

 5. The desired position of the dialog box (Using GRAVITY)

    Show(Activity activity, String nameOfSkill, int skillPicture, int level, int position)


 Ex: 
 - DialogueManager dm = new DialogueManager();
 - dm.Show(this, "Woodcutting", R.drawable.wood_cutting_icon, player.getWoodCuttingLevel(), Gravity.BOTTOM);

 Ex:
 - DialogueManager dm = new DialogueManager();
 - dm.Show(this, "You", R.drawable.player, player.getPlayerLevel(), Gravity.CENTER);


***


**Special skill name :**  "You" = the name of the player level
