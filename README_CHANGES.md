# Changes in can4vscp-frdm-bm

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Documentation: replaced dead links
- Corrected spelling in documentation, MDF and comments, the CAN4VSCP bus name and mailto links.
- Changed license to MIT (93edeab)
- update readme #2 (91cbc3d)
- update readme (4e16431)
- Cleanups, testing receive function (9580646)
- Update README.md (080a013)
- Update README.md (8478b63)
- add hard fault handlers (e6a412a)
- Added check for pending transmission (429d5cd)
- added ifdefs around prints, added measurement clock, debugging a default isr crash (4fdbda2)
- doWork - implemented alarms, doApplicationOneSecondWork everything is now in the right place, report interval is checked (b91e71c)
- init_app_ram/eeprom, vscp_read/writeAppReg (89da6ac)
- Cleaned up SPI interface, implemented guid init (2e85419)
- deleted extra project (a25c8b5)
- moved pit config as global variable (b95e54c)
- rename folder Flash_Driver -> Flash (f9c2556)
- Adding adc files (1e944f6)
- Organized all files other than main into folders, added ADC +  pit channel for temp (7bd46b6)
- cleaning up (67f8e77)
- doWork now reports accel angle, minor reorg (7d7667a)
- Added accelerometer for a sample event, enabled high performance printf, enabled OSA, replaced lptmr in application with PIT (da803f4)
- almost done porting functions (a25dbd2)
- Added 2 test files, cleaned up spi and is now compatible with vscp_getGUID() wrapper (9e2c1a8)
- fixed issue with repeated reads to eeprom and also removed gpio as chip select (a26333a)
- Test file and minor changes to main/flexcan (3fe8c5b)
- getCANFrame  & sendCANFrame now working (5e85694)
- adding readme (4962835)
- new folder structure (775f094)

No release has been tagged yet.
