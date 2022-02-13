To play a sound pass the activity you're in, the sound you wish to play and if sound has been muted by the player.

Whether the sound is muted or not should be set globally but can also be passed manually.

Create multiple instances of SoundPlayer for different categories of sounds that won't overlap much.

Example: An instance called gatherSound, and an instance called levelUpSound.

Play(Activity activity, int sound, boolean isMuted)

***

Ex:
*   SoundPlayer sm = new SoundPlayer();
*   sm.Play(this, R.raw.level_up_sound, isMuted);

Ex:
* SoundPlayer levelUpSound = new SoundPlayer();
*  levelUpSound.Play(this, R.raw.level_up_sound, false);