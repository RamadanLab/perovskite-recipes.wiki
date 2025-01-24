# **Link to Risk Assessment:**
[C6 Angstrom Thermal Evaporator Risk Assessment (January 2025)](https://docs.google.com/document/d/18kW43vQ8_LB-qfRxYcgYJWK9kFfYGm1b/edit)

# **Helpful Links:**
* [Lesker Material-Source compatibility](https://www.lesker.com/newweb/deposition_materials/materialdepositionchart.cfm?pgid=0)
* [Luxel RADAK® Crucible Selection Guide](https://luxel.com/wp-content/uploads/2022/05/Crucible-Selection-Guide-Rev.04-2022.pdf) 

# **Routine Maintenance tasks:**

* Replacing the sensors (when sensor lifetime is below 95%, usually every time for Ag)
* Topping up pump oil
* Removal of debris (hoovering / sanding walls)
* Tooling in ([Angstrom video guide](https://www.youtube.com/watch?v=THhUQRNc6uQ))

***

# **User Guide:**

## Basic Info:

The control software controls the evaporator, and the deposition software controls the deposition rate via the sensors. Both can be found on the desktop of the PC. 

<img src="https://github.com/user-attachments/assets/825ba5a0-2479-4d5c-9bc3-d3aece715e4e" width="500" />


After opening the control software, you will see a screen like this: 

<img src="https://github.com/user-attachments/assets/04eaf6d8-136e-4cb3-93a8-336959872f08" width="500" />

Click ‘Setup’ to view information about the sources and sensors in the evaporator. (‘Baseplate’ on the top panel) **Sources** can be Radak crucible sources or resistive boat sources. **Sensors** (also called quartz crystal monitors / QCMs) sit above the sources and measure the amount of material deposited. This information is used to control the deposition rate. The crystal sensor vibrates, and the vibration frequency changes as a film is deposited onto the crystal, enabling the change of vibration and therefore the thickness to be calculated in situ. When the desired thickness is reached, we stop the flow of electrons, the heating of the source stops and deposition stops. The sensors have a lifetime - at a certain point the crystal is coated so the vibration frequency is no longer correlated to layer thickness, and the sensor must be replaced (see [How to change a sensor:](https://docs.google.com/document/d/1wTqS5V3rOLnyG8ligaEPYYJBdXwDpSIYqIfkZACdZjk/edit?tab=t.0#heading=h.jaqabosrk0uc)). The sources & sensors are labelled with a number in the software corresponding to their location in the evaporator. They are also labelled with what material is currently loaded. Sensor 3 corresponds to both sources 3 & 4.

<img src="https://github.com/user-attachments/assets/75dd0067-c4a0-447d-a807-b2872a90ce4f" width="500" />

Clicking on ‘Radak Control’ on the top panel shows more detailed information about the Radak Sources. This is useful to keep an eye on whilst you are depositing material from these sources.

<img src="https://github.com/user-attachments/assets/589f532c-5191-434a-bde8-4c8c793771d6" width="500" />

## How to load the evaporator:

* Vent the chamber.

 * Once vented, open the chamber door by turning the wheel and sliding to the right. Load your samples into the correct mask face down. Place the mask in the holder at the top of the evaporator, making sure not to dislodge any samples. Once in place, double check that the samples are all visibly flat in the holder. 

* Using the information on the Baseplate, locate the correct source(s) for the material(s) you are going to evaporate. Check that there is enough material in the source - this will change depending on the material and the thickness you will be depositing. In general: for ~100 nm Ag 3-4 pellets is sufficient. For ~20 nm C60 1-2 mini spatula scoops is sufficient. For <10 nm BCP, as long as there is some material in the crucible (whitish-yellow powder), this should be fine as it is a small amount.

* If you need to top up a source:
* > Crucibles (eg C60, BCP): Move the shutter out of the way by gently pushing it. Twist & lift the metal casing off the source. You will then be able to carefully lift the small cylindrical crucible out of the holder, and you can then add the material. Place the crucible, casing, and shutter back into place afterwards.
* > Metal boats (eg Ag): Move the shutter out of the way by gently pushing it. Place the material into the resistive boat (silver pellets can be found in a bottle in the glovebox to the left of the evaporator. Use tweezers to place a pellet into the boat). Replace the shutter.

* Check the sensor health before doing any deposition. Do this by opening the deposition software. On the top panel, click view -> Sensor Readings. The screen looks something like this. The labels Logical X1-X4 correspond to the sensors 1-4. If the ‘life’ column reads a % below ~95%, then this sensor should be replaced with a fresh one (see How to change a sensor).

<img src="https://github.com/user-attachments/assets/d47f8451-08fa-49fd-925b-46a818436ee4" width="500" />

## How to change a sensor:
* Using the baseplate, locate the sensor that needs changing. 

<img src="https://github.com/user-attachments/assets/0d3d88f6-4219-4612-8358-3afb7ccea694" width="500" />

* Gently pull down on the metal lip to release the metal holder containing the sensor. You should see a gold disk inside the holder - this is the used sensor. Gently remove this using tweezers and dispose of in a waste bag.

* Get a new sensor - they are kept in a round plastic box that should be next to the evaporator. Bring another box into the glovebox if you use the last one! Gently lift it out of the box using tweezers and place into the holder, ensuring it is firmly clicked into place. Avoid touching the tweezers on the middle of the sensor as this can damage it. 

* Place the holder with the fresh sensor back into place in the evaporator - make sure it has firmly clicked into place. 

* Check the lifetime again - it should now be around 98% - 99%.

## How to run an evaporation:
* Load the evaporator with your samples + the material(s) you want to evaporate. Pump the chamber down (this can take around 30 minutes). **Make sure that nothing (e.g. a waste bag) is caught in the evaporator door, as this will break the seal and could result in the whole glovebox being evacuated - check that as you begin to pump down the glovebox gloves don’t move into the glovebox.**

* Once the chamber has pumped down, open the deposition software. Go to File -> Process and select the process you want to use. If you are using someone else’s recipe, be sure to check with them first, as if you adjust anything it will overwrite the original recipe. Consider making your own recipe.

<img src="https://github.com/user-attachments/assets/b1b99a1d-18d0-44b3-b998-39893a9cf695" width="500" />

* Check that ‘PLC Enabled’ and ‘TCP Connected’ on the bottom panel are lit up in green. If not, there may be an error - see [Tim’s guide](https://drive.google.com/file/d/1vQ7MTOMrai1oJQ79hM96nLGu9NsUbVCo/view?usp=drive_link) in the google drive for more info.

<img src="https://github.com/user-attachments/assets/620e6861-1df7-4192-b5fd-1154c1e86ccd" width="500" />

* Click ‘Start Process’. **If you are doing an automatic process (e.g, Ag) then all you need to do now is wait for the software to do the deposition automatically, just making sure to keep an eye on the deposition to check for errors etc. Go to step 9! For a manual process (e.g, BCP/C60), follow the steps below. **

* The deposition cycle will now begin, starting with preconditioning, where the source is heated to begin to evaporate the material. In this phase the software (/you if you are controlling the software manually) will try to smoothly increase the deposition rate to reach the target value. The shutter is closed so no material is being deposited on the samples yet. Open the control software and navigate to ‘Radak control’ to monitor the temperature of the active source - as it reaches the evaporation temperature of the material, the rate should begin to increase. To control the process manually, once you are happy that a steady rate has been achieved during the preconditioning phase, click ‘Auto >> Manual’. This will immediately **open the shutter**, so move to step 7.

<img src="https://github.com/user-attachments/assets/b8b897d7-61f8-4cb3-aba2-343e6f44e7fd" width="500" />

* Once the target rate has been reached, the shutter hold phase begins. The software will check that the rate holds steady for a period of time (the ‘shutter hold’ time) to ensure that the rate is not changing beyond a specified % (defined by the ‘Shutter Acc.’). The total amount of time that the software will attempt this is the ‘Shutter Wait’ time. During this phase the shutter is **Closed** but the software’s PID control is in action - you no longer have control over the deposition power.

<img src="https://github.com/user-attachments/assets/13399153-bf9b-4432-addd-4cbd9020600b" width="500" />

* The shutter can now open! The next phase is the deposition phase - material is being deposited on the substrate at a steady rate. If you are controlling the deposition manually, you must now **immediately disable PLC Rate control** (it will turn on automatically). Do this by opening the control software and navigating to ‘Radak control’. The active source should be lit up in green, and on this panel click to disable PLC Rate control. 

<img src="https://github.com/user-attachments/assets/7688f864-5109-41f9-8725-9dbd2bc630cf" width="500" /> <img src="https://github.com/user-attachments/assets/b1d170ec-8b42-421f-a957-09c1b2113571" width="500" />

* As the deposition happens, keep an eye on the rate to make sure it is holding steady. You can manually change the power if it appears to be deviating - make sure to do this slowly and allow the material some time to respond. Setting a maximum power setpoint means that if you mistype in the manual power the system won’t try to overheat the source (e.g. if you type 99% instead of 9.9%). Set this to just 1-2% above your standard power. 
**Side note - if you are using AnyDesk to remote control the PC, don’t leave the cursor over the power input box. If someone in the lab scrolls on the mouse on the PC, it will change your power. **

* Once the final thickness has been achieved, the software will enter feed / idle mode. The shutter will close automatically, and the source will stop being heated. The rate will then return to zero. This is the same process for both manual and PID-controlled depositions. 

*  Once the recipe has stopped, the evaporation is complete! You can either continue with a second deposition, or remove your samples. To remove Your samples, use the control software to vent the chamber (click to enable active cooling when prompted). Once vented, remove the substrate holder from the evaporator and carefully collect your samples. Close the evaporator door (leaving the mask outside of the evaporator) and pump down the chamber (unless someone is using it right after you!). 

*  _**FILL IN THE LOGBOOK!**_ [(link here)](https://docs.google.com/spreadsheets/d/1guOs4oZYbdVKaVAe6VK3GoRM7eIYAKvs_0bVW2V3xfQ/edit?gid=0#gid=0)

## How to create a new recipe:
To make a new recipe, you need to create both a new **process** and a new **film**. 

* Open the deposition software and go to edit -> film  -> new to create a new film.
* Create a new process, loading the new film into the process.
* Close & reopen the software (this is the only way to save the changes). 

## Common errors:
Make sure to check the control software for alarms **before** doing a deposition. After you find & solve the cause of the problem, **make sure to reset the faults in the alarms tab.**

* **Inficon not responding  / TCP Disconnected error** 
This means that the control software and deposition software are not communicating properly. See [Tim’s document](https://drive.google.com/file/d/1vQ7MTOMrai1oJQ79hM96nLGu9NsUbVCo/view?usp=drive_link) for a guide on what to do!
Also note: if you don’t spot / ignore this error, you will still be able to do the evaporation, but the shutter will never open, so when you take your samples out you won’t have deposited anything (sad). So be aware!

* **Deposition software won’t open**
This happens when a ‘Setup.xml’ file for the deposition software is corrupted. There is a backup setup file [here](https://drive.google.com/drive/u/0/folders/1PXFl5wdIy9t_l8wCVtHWlsaXYzsg-hTf) that you can copy over to replace the corrupted file (make sure to make a copy, not alter this file so that it remains uncorrupted!). You will need to replace the corrupted file which is in the folder C:\ProgramData\INFICON\IQS-233 Codeposition
See [Elena’s note](https://docs.google.com/document/d/1kcvXpmCTpU1uRlrNfm3NbweZPkeyjeygbqgCgK1g6dA/edit?tab=t.0) for more information - as a note this happens when the C:\ drive on the PC is full, so it’s probably a sign that the hard drive needs a clear out!

* **Low air pressure fault / chamber won’t pump down or vent**
Usually this happens when the compressed air (which serves the valves in the evaporator) is turned off / isn’t working. Fixing this should allow the fault to be reset.












