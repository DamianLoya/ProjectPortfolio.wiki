This was the final project for ECE 764: Antennas and Microwave Circuits. The radar operates in both Doppler and FMCW modes.


Hardware Repo: https://github.com/GenericRadarOrganization/hardware

Firmware Repo: https://github.com/GenericRadarOrganization/firmware


![Radar Integrated System](https://github.com/DamianLoya/ProjectPortfolio/blob/master/Images/RadarIntegrated.png)

View of the second revision Radar Board Integrated with the screen and Teensy


For this project I was hardware lead since I had the most experience designing and layout PCBs. The schematic and PCB layout were done in KiCad and the RF simulations were done in ADS. I created a link budget from the Voltage Controlled Oscillator to the Antenna to figure out how much gain harmonic suppression was needed. Using these values amplifiers were selected and micro strip filters were designed. The Radars operated at a center frequency of 5.8 GHz and due to an FMCW mode the Bandwidths of the filters needed to be sufficient to support that (~200MHz). We also were limited to 2 layer FR4 which meant that are 50 ohm transmission lines were large (~100mils wide) and there was a significant insertion loss. System level testing was split between me and the software lead (@tgiv014) where we tested our ability to control the radar and how it performed compared to our simulations in addition to seeing if toul work in the real world (Traffic Radar). 

The first revision of the board was sorta functional, met some specs but overall was significantly short on output of the power and the harmonic distortion parameter. Using these measurements were then able to modify the design to meet the these specs. I was also not entirely pleased with the layout, there were a ton of little things that could be changed both for functionality and aesthetics. Shown below are Rev 1 (top) and Rev 2 (bot). A PDF of the schematic can be vied here: [Radar Schematic&PCB](https://github.com/DamianLoya/ProjectPortfolio/blob/master/RadarSchPCB.pdf)

![Radar Rev 1](https://github.com/DamianLoya/ProjectPortfolio/blob/master/Images/RadarPCBrev1.png)  



![Radar PCB](https://github.com/DamianLoya/ProjectPortfolio/blob/master/Images/RadarPCB.png)

View of PCB in KiCad


Revision 3 Todos:

Implement a PLL for better precision/ less drift

Move Antennas off board and redesign for better selectivity
 
Move to 4 Layers to allow better power routing and shrinking of T lines and micro strip structures.
 
