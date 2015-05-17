![max patcher overview](https://cloud.githubusercontent.com/assets/11963116/7666603/818e8004-fbe3-11e4-9e76-9a0c2c75c523.png)

In edit mode, the relationship between different elements of the patch may be seen.  The top left block interrogates the system for all human interface devices and populates a drop-down menu. The metro polls the controller every 20ms.  The route object below splits out the button and gyro data.

There are a number of sub-patchers which may be explored by opening the patch in Max7. Very broadly, the yellow objects generate sounds, the magenta objects generate note data, the green objects send and receive internal data, while the cyan objects send and receive MIDI data for external use. There are a number of objects that relate to the controller's use as an ensemble instrument.  These are mainly to do with routing pitching and timing data over Open Sound Control (OSC). There are also some sub-patchers that are only used for testing purposes and these have no function in the solo instrument.

All sub-patchers have been commented to provide information that is not immediately obvious. 