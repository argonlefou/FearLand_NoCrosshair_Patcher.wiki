## Aliens : Extermination (dongle protected release)
This game must be run in a WindowsXP Virtual Machine (I'll call it "VM" from now).  
A pre-pack VirtualBox image was released, and I modified it to add Aimtrak utility and DemulShooter in it.  
Please use this link to find it and for any support concerning installation of the game :
http://www.emuline.org/topic/778-aliens-extermination-working

The game itself  might work on a 32bits Windows7 too but I can’t confirm myself.  
What I can confirm though, is that the dongle emulation won’t work with 64bits Windows

1. Install the VM and set up the game.

2. To make Aimtraks work inside the VM, you have to activate USB bridging from host to the VM.  
    Boot the VM and run the Aimtrak utility to see if your Aimtraks are recognized under the VM

3. Within the VM, run DemulShooter GUI to set your devices

4. Run DemulShooter like this:  
`DemulShooter.exe -target=globalvr -rom=alienshasp`

5. Run abhrelease.exe to start the game

According to the VirtualBox image you got, you may have some pre-made scripts on the desktop to run the game directly

### Misc. Notes:

* All actions must be done in the VM, not with the DemulShooter on your hosting system
* Please use google for any help regarding VirtualBox configuration and USB bridging

### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Aliens: Extermination Controls</b>
  </tr>  
  <tr>
    <td><b>Mouse Buttons</b></td>
    <td align="center"><b>Left</b></td>
    <td align="center"><b>Middle</b></td>
    <td align="center"><b>Right</b></td>
  </tr>  
<tr>
     <td><b>Action</b></td>
    <td align="center">Shoot</td>
    <td align="center">Grenade</td>
    <td align="center">/</td>
  </tr>  
</table>
<br/><br/>