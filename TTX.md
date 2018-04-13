## Elevator Action Death Parade
This game is meant to run on a dual screen setup, with both of them set as 1280x720 portrait mode.

So for obvious reasons, DemulShooter will only support the windowed-single-display mode you can obtain by using the Jconfig utility in the package :

1. Unpack the game and run the JconfigEA.exe

2. Go to “Settings” and make sure “Mouse Active” is unchecked.  
This does not prevent DemulShooter to work but if the mouse is active it will stay captured in the window and it may be disturbing later if some kind of wrapping/full-screen program is created.  
This is my preference but it’s optionnal...

3. You can change the game’s language/audio by choosing the region

4. Back to JconfigEA main screen, check Direct3D9 Wrapper and DX Window Mode

5. Set the needed keys (Start, Coin, Exit, etc….) :  
    Both player’s TRIGGER, OFFSCREEN and GUN BUTTON are not needed  
    SELECT key is needed to close doors in game and skip cinematics

6. Run DemulShooter for this game:  
`DemulShooter.exe -target=ttx -rom=eadp`
    
7. Play the game, no need for calibration

### Misc. Notes:

* For now there’s no fullscreen hack or anything like that. Just play it like a beta release.
* Screen is black during cinematics: that’s normal ! On the arcade machine, elevator doors are closed and cinematics are playing in another monitor which is not shown here on the single-windowed-mode
* You can map keyboard keys in Jconfig then use AHK to bind your devices/buttons afterward, or if it’s beeing recognized by Jconfig as a gamepad, you can directly bind your gamepad’s button.  
You can set  TRIGGER, OFFSCREEN and GUN BUTTON but they will no longer work with DemulShooter.

### Controls

<table>
  <tr>
    <td colspan="4" align="center"><b>Elevator Action: Death Parade Controls</b>
  </tr>  
  <tr>
    <td><b>Mouse Buttons</b></td>
    <td align="center">Left</td>
    <td align="center">Middle</td>
    <td align="center">Right</td>
  </tr>  
<tr>
     <td><b>Action</b></td>
    <td align="center"><i>Trigger</i></td>
    <td align="center"><i>Gun Button</i></td>
    <td align="center"><i>Reload</i></td>
  </tr>  
</table>

CONTROLS
ROM
LEFT CLICK
MIDDLE CLICK
RIGHT CLICK
eapd
Trigger
Gun Button
Reload
