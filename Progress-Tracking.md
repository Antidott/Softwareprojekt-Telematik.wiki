# Tracking of progress

## Week 08.05.-14.05.

Elena:
- Add (untested) support for X300 target analogous to FE310: https://github.com/Antidott/Softwareprojekt-Telematik/issues/4#issuecomment-1575650941
- Test & add instructions for building multizone-fpga bitstream on Arch: [d857e79b0c54fcc08f0677b499a1d2bb87dd3b12](https://github.com/Antidott/Softwareprojekt-Telematik/commit/d857e79b0c54fcc08f0677b499a1d2bb87dd3b12)

Christian:
- Test & add instructions for building mutizone-fpgs bitstream on Win. Not finish, because of the issue with WSL.

Justin:
- Research about MultiZone. 
- Test & add instructions for building mutizone-fpgs bitstream on Windows with MSYS and MinGW.

## Week 15.05.-21.05.

Elena: 
- Test & add instructions for building multizone-sdk bitstream on Arch: [5e0304a32d33476f8c452bc79e4b5485251a7bb8](https://github.com/Antidott/Softwareprojekt-Telematik/commit/5e0304a32d33476f8c452bc79e4b5485251a7bb8)

Christian:
- Finish Test & add instructions for building mutizone-fpgs bitstream on Win, by change to a VM: [678ccfd770488997cded5df1c5aea5c73ccaf7f2](https://github.com/Antidott/Softwareprojekt-Telematik/commit/678ccfd770488997cded5df1c5aea5c73ccaf7f2)

Justin:
- Test & add instructions for building mutizone-fpgs bitstream on Windows with WSL and VirtualBox. 

## Week 22.05.-28.05.

Elena:
- Try to flash multizone-sdk firmware to hardware
  - Research setup with Olimex JTAG debugger
  - Not successful yet due to some issues with my setup: https://github.com/Antidott/Softwareprojekt-Telematik/issues/2#issuecomment-1575652710

Christian:
- Try to flash multizone-sdk firmware to hardware
  - Not successful yet due to some issues with JTAG- connectivity: https://github.com/Antidott/Softwareprojekt-Telematik/issues/3#issuecomment-1576677285

Justin:
- Research on Sancus, especially their key management
- Read into BA thesis concepts and code base

## Week 29.05.-04.06.

Elena:
- Implement `attest_nonce`: https://github.com/Antidott/Softwareprojekt-Telematik/issues/6#issuecomment-1575690773

Christian:
- Try to implement a „get“-function for the SP, that calculate the key of the SP and return/print it. 

Justin:
- Work on [Issue 5](https://github.com/Antidott/Softwareprojekt-Telematik/issues/5)
  - added new code for message handlers and general update procedure

## Week 05.06.-11.06.

Elena:
- Midterm presentation, some more trying to debug why flashing the multizone-sdk does not work in our setup.

Christian:
- Implement `get_sp_key`: https://github.com/Antidott/Softwareprojekt-Telematik/issues/7

Justin:
- work on presentation

## Week 12.06.-18.06.

Elena:
- Look into merging the fpga bitstream and sdk firmware into one .msc file: https://github.com/Antidott/Softwareprojekt-Telematik/issues/8#issue-1752242697
  - Unfortunately not successful

Christian:
- Implement and fixing Secure Software Updates with Justin 

Justin:
- working on update functionality
-- change current update process in a way that uses MultiZone message interface
--- added new message handlers in Z1 and Z4 for this

## Week 19.06.-25.06.

Elena:
- Figured out why flashing with the debugger didn't work. Turns out we had the pinouts wrong, see https://github.com/Antidott/Softwareprojekt-Telematik/issues/8#issuecomment-1597381736.
- WIP Running and updating a whole application binary in Zone 4, based on the work from Justin
  - Move message handling to irq ( -> `msi_handler`)
  - New command `run` that set PC to beginning of shared buffer, where the user application resides
  - Updating now overwrites the shared buffer and then runs an `idle` function  
  -> Update flow now would be `update` -> `attest` -> `run`

Christian:
- Implement `cmd-handler` for `get_sp_key` and `attest_nonce`: https://github.com/Antidott/Softwareprojekt-Telematik/issues/7
- Building Multizone-sdk with our changes. 
  - Errors occurred by building, because of `get_sp_key`.

Justin:
- learning about interrupts within the MultiZone framework and start building update procedure around it

## Week 26.06.-02.07.

Elena: 
- Briefly tried out simulating a supported board with Renode because I had issues with the actual hardware. Not successful (and eventually the hardware worked in my setup; the microusb cable that I was using was broken), but the idea and WIP description was documented in [7918ca35cbd74c60e56af5d76b25df3c590f6027](https://github.com/Antidott/Softwareprojekt-Telematik/commit/7918ca35cbd74c60e56af5d76b25df3c590f6027).

Christian:
- Fixed errors that occured with building the Multizone-sdk with our changes: https://github.com/Antidott/Softwareprojekt-Telematik/issues/7
- Flashing successfuly Multizone-sdk with our changes and without the changes on the board.
- Testing of the commands occured in an error for Multizone-sdk with and without our changes, because of the memory configuration 
  - Error fixed by adjusting the `linker.Ids` with the memory confuguration for every Zone: https://github.com/Antidott/Softwareprojekt-Telematik/issues/4

Justin:
- Also fixing memory layout for our zones
- initializing and flashing new hardware
- test implementation of update procedure on hardware

## Week 03.07.-09.07.

Elena:
- https://github.com/Antidott/Softwareprojekt-Telematik/issues/9
- Try fixing `attest_nonce` command

Christian:
- Testing of the commands occured in an error, which displaying the `sp_key` wrong when running the `get_sp_key` command, for Multizone-sdk with our changes 
  - Try fixing `get_sp_key` command, because the displaying of the key is changing by second run.
    - Unfortunately not successful

Justin:
- trying to fix update procedure
- trying to flash a binary via minicom (minimal setup based on Anton's latest work, which was ported for our board)[worked]
- fixed [Issue 10](https://github.com/Antidott/Softwareprojekt-Telematik/issues/10)