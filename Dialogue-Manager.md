 
 To show a dialog pass through:

 1. The current activity you are in, 

 2. The name of the skill/Item with the first letter being in UPPERCASE (The name you pass in will be shown in the dialog box that's why it must 
    be uppercase)

 3. The picture you wish to be shown in the dialog box (This should be an R.drawable)

 4. The level of the skill/ Quantity of the item,

 5. The desired position of the dialog box (Using GRAVITY)
 
 6. The type of dialog you wish to show
    1 = Level up dialog
    2 = Item obtained dialog





    Show(Activity activity, String nameOfSkill, int skillPicture, int level, int position, int dialogType)


 Ex: 
 - DialogueManager dm = new DialogueManager();
 - dm.Show(this, "Woodcutting", R.drawable.wood_cutting_icon, player.getWoodCuttingLevel(), Gravity.BOTTOM , 1);

 Ex:
 - DialogueManager dm = new DialogueManager();
 - dm.Show(this, "You", R.drawable.player, player.getPlayerLevel(), Gravity.CENTER, 1);

  Ex:
 - DialogueManager dm = new DialogueManager();
 - dm.Show(activity, "Magic seed", R.drawable.magic_seed, 1, Gravity.TOP, 2);

***


**Special skill name :**  "You" = the name of the player level
