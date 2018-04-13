## Art Is Dead
### Usage :
#### To play Solo mode without crosshair:    
1. Run DemulShooter as needed:  
`DemulShooter.exe -target=windows -rom=artdead`

2. Run the game and go to "Options" and set "Lightgun" to be used.

#### To play Solo mode with crosshair:  
1. Do not run DemulShooter and run the game with "Mouse" to be used (default parameter).

#### To play 2P game with two Aimtraks:  
1. Run DemulShooter as needed:  
`DemulShooter.exe -target=windows -rom=artdead`

2. Run the game, select 2P mode and set both player to "LightGun".  
LightGun separation is effective only "in-stage", both player can control the cursors in menu screens with or without DemulShooter enabled.

### Controls :

<table>
  <tr>
    <td colspan="4" align="center"><b>Art Is Dead Controls</b>
  </tr>  
  <tr>
    <td><b>Mouse Buttons</b></td>
    <td align="center"><b>Left</b></td>
    <td align="center"><b>Middle</b></td>
    <td align="center"><b>Right</b></td>
  </tr>  
<tr>
     <td><b>Action</b></td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">/</td>
  </tr>  
</table>

### Misc. Notes :

* You will **NEED** a keyboard as the game asks for player names before you can start a game.  
* Don't bother with LightGun Calibration "Options" menu, it won't work as the game is waiting for old ActLabs CRT guns.

<br/><br/>

## Heavy Fire Afghanistan
This game is working well with a mouse but is natively not working with Aimtraks.  
Players 2,3 and 4 can only be played via a Gamepad, but If any Gamepad is detected by the game, this player **HAS TO** play (meaning you can’t play solo if you have a Gamepad plugged).   
Unfortunately, Aimtrak is detected as Gamepad as well, so 2 Aimtraks plugged would mean 4 players.  
To solve this, use the DemulShooter’s GUI to install the `dinput8.dll` that will block the game from discovering additional Gamepads. (see [Configuration wiki page](./configuration))
This will also install the needed `xinput1_3.dll` in the game’s folder in order to be able to simulate a Gamepad for Player2.  

For all the reasons above, there are 2 commands available to run the game with DemulShooter : one for single player and another one for 2 players mode.  
As there are 2 releases of this game available so far (SKIDROW and Steam), this makes a total of 4 different commands in DemulShooter just for this game.  

Obviously, DemulShooter will not work for this game with any Xinput device (TouchMote, etc…..)

### Usage :

1. Unplug every Gamepad you might have on your computer (except Aimtraks)

2. Use DemulShoter GUI to set the game’s folder and install needed dlls (see [Configuration wiki page](./configuration))

3. By using the GUI you can also know the version of your release and the command line to use

4. Run DemulShooter **FIRST** ! This is very important as a file has to be modified for 1P/2P before the game starts  
   * For a single player mode :   
   `DemulShooter.exe -target=windows -rom=hfa`  
   `DemulShooter.exe -target=windows -rom=hfa_s`

   * For dual player mode :  
   `DemulShooter.exe -target=windows -rom=hfa2p`  
   `DemulShooter.exe -target=windows -rom=hfa2p_s`

5. Then run the game

6. At the profile selection screen, you can use Up/Down arrows from the Keyboard to select P2 profile

### Controls : 
They are very specific for this game, which was meant to be played with Mouse+Keyboard :

Trigger = Aimtrak Left Click  
Reload = Aimtrak Right Click  
P1 Grenade/Cannon = Keyboard Key [G]  
P2 Grenade/Cannon = Keyboard Key [Y]  
To use Left/Bottom/Right cover : Aim to the left/bottom/right side of the screen and press Aimtrak Middle Click  
You have to be aiming at the border BEFORE pressing the button. You can still shoot, rlease button to uncover.  
[A], [S], [D] QTE buttons are the same as Left/Bottom/Right cover but only P1 can do it  
[W] QTE button = Aim to the top side of the screen and press Aimtrak Middle Click (only P1)  
[SPACE] QTE button = Aim to center of the screen and press Aimtrak Middle Click (only P1)  

### Misc. Notes :
* Local coop mode is available (up to 4 players), but only 2 players will work with DemulShooter.  
* You can enlarge or shrink the valid border-screen-zone in which you have to aim to cover in the GUI  
This is the “Cover Mode Sensibility” : the more you put it to the right, the larger the zone will be

<br/><br/>

## Heavy Fire Shattered Spear
This game is working well with a mouse but is natively not working with Aimtraks.  
Players 2,3 and 4 can only be played via a Gamepad, but If any Gamepad is detected by the game, this player **HAS TO** play (meaning you can’t play solo if you have a Gamepad plugged).   
Unfortunately, Aimtrak is detected as Gamepad as well, so 2 Aimtraks plugged would mean 4 players.  
To solve this, use the DemulShooter’s GUI to install the `dinput8.dll` that will block the game from discovering additional Gamepads. (see [Configuration wiki page](./configuration))
This will also install the needed `xinput1_3.dll` in the game’s folder in order to be able to simulate a Gamepad for Player2.

For all the reasons above, there are 2 commands available to run the game with DemulShooter : one for single player and another one for 2 players mode.  
As there are 2 releases of this game available so far (SKIDROW and Steam), this makes a total of 4 different commands in DemulShooter just for this game.  

Obviously, DemulShooter will not work for this game with any Xinput device (TouchMote, etc…..)

### Usage :

1. Unplug every Gamepad you might have on your computer (except Aimtraks)

2. Use DemulShoter GUI to set the game’s folder and install needed dlls (see [Configuration wiki page](./configuration))

3. By using the GUI you can also know the version of your release and the command line to use

4. DemulShooter **FIRST** ! This is very important as a file has to be modified for 1P/2P before the game starts
   * For a single player mode :  
   `DemulShooter.exe -target=windows -rom=hfss`  
   `DemulShooter.exe -target=windows -rom=hfss_s`  

   * For dual player mode :  
   `DemulShooter.exe -target=windows -rom=hfss2p`  
   `DemulShooter.exe -target=windows -rom=hfss2p_s`  

5. Then run the game

6. At the profile selection screen, you can use Up/Down arrows from the Keyboard to select P2 profile

### Controls : 
They are very specific for this game, which was meant to be played with Mouse+Keyboard :

Trigger = Aimtrak Left Click  
Reload = Aimtrak Right Click  
P1 Grenade/Cannon = Keyboard Key [G]  
P2 Grenade/Cannon = Keyboard Key [Y]  
To use Left/Bottom/Right cover : Aim to the left/bottom/right side of the screen and press Aimtrak Middle Click  
You have to be aiming at the border BEFORE pressing the button. You can still shoot, rlease button to uncover.  
[A], [S], [D] QTE buttons are the same as Left/Bottom/Right cover but only P1 can do it  
[W] QTE button = Aim to the top side of the screen and press Aimtrak Middle Click (only P1)  
[SPACE] QTE button = Aim to center of the screen and press Aimtrak Middle Click (only P1)  

### Misc. Notes:

* Local coop mode is available (up to 4 players), but only 2 players will work with DemulShooter.  
* You can enlarge or shrink the valid border-screen-zone in which you have to aim to cover in the GUI  
This is the “Cover Mode Sensibility” : the more you put it to the right, the larger the zone will be
