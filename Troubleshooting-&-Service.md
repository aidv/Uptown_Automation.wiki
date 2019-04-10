There's a lack of documentation available about how to service and fix Uptown fader systems.

Below is an ever growing list of what might be wrong and how to potentially fix the problem.

### Q: A fader is not moving but the light's work
### A: Incorrect fader parameters.
Ref: Page 12 in "SYSTEST system test utility" manual

**_Read Fader Parameter_**
> ... If set incorrectly, the faders may not position properly, may overshoot or oscillate, or not move at all.

**Unconfirmed theory:**

Possibly a defect in the EEPROM data.
It's not known what the EEPROM's store but believed to store fader specific but non-critical data such as fader address and fader parameters.

If the data in an EEPROM of a fader is corrupted it will, as stated before, cause the fader to behave in unexpected ways.

Try replacing the EEPROM of the fader board with a known working EEPROM. The EEPROM is located on the right hand side and has a white label saying
```
2X3.C Copyright ©1993
Uptown Automation Sys
All Rights Reserver
```

The EEPROM is a Xicor 88C64 chip and it's [datasheet can be found here](http://pdf.datasheetcatalog.com/datasheet/Xicor/mXyyzxsu.pdf) or in the GitHub repository.