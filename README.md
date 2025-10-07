# Isolated USB2 Framework Laptop Expansion Card

A expansion card with an isolated USB2 (type A) port.
Both (upstream and downstream) ports are ESD protected.
$V_{bus}$ is isolated with a 1 watt DC-DC isolator.  
Since the components use about 0.1 watt of power even if nothing is connected to the downstream port i added a DIP switch to disable the module.
<p float="left" style="display: flex; flex-wrap: wrap; align-items: center;">
  <img src="doc/FW-EC-isolatedusb-inserted.jpg" width="49%" />&nbsp;
  <img src="doc/FW-EC-isolatedusb-uninserted.jpg" width="49%" />
</p>

This is based on an ADuM3160 USB isolator IC I desoldered from a ready made module like this:
![Isolated USB A to A](doc/isolatedusb-original.png)

The dimensions of the B0505S/D-1W isolated DC-DC (with unusual orientation) does perfectly fit the EC slot (one reason this project came to be lol). 

## PCB

<p float="left" style="display: flex; flex-wrap: wrap; align-items: center;">
  <img src="doc/FW-EC-isolatedusb-pcb.png" width="49%" />&nbsp;
  <img src="doc/FW-EC-isolatedusb-cad.png" width="49%" />
</p>

## TODOs

### USB-C port to long
The PCB manufacturer I used is aisler. [They recommend to not use the Molex connector](https://aisler.social/@aislerhq/115033533224165770) but a 
[Amphenol 12401981E412A](https://mou.sr/47fBrqv). I somehow messed up the positioning of the new connector. It is to long so the module does not fully fit in the slot, this needs fixing in the next revision.

## Thanks

Thanks to LeoDJ for open sourceing his [FW-EC-DongleHiderPlus](https://github.com/LeoDJ/FW-EC-DongleHiderPlus) which this is based upon.
