The controller is best played in presentation mode where all necessary parameters can be accessed and relevant player information is displayed.

The main display has all functions overlaid and the buttons light as they are pressed giving a real-time representation of the device working.  This display also acts as a user guide to functionality. The decals are colour coded to show which controls are linked. Yellow text relates to the pitched controls, green text relates to the relative note controls and blue to the theremin type sound controlled by the right joystick. The sound generators are turned on using the start button.

![button display](https://cloud.githubusercontent.com/assets/11963116/7700929/6fec4514-fe1a-11e4-8f9e-d61998fc6bef.png)

The information display to the right of the main display shows the current octave shift in green, the key signature in blue and the currently selected scale type in red.  The number in the yellow box is the MIDI note number of the note being played using the left joystick, while the number in the blue box is the MIDI note number of the last played note using the relative pitch buttons. The yellow box with a red circle and the number box below are used for receiving external timing data and are not implemented in this version of the instrument. (although it is possible to self-generate timing signals for test purposes) 

![information display](https://cloud.githubusercontent.com/assets/11963116/7700795/3fcc57ee-fe19-11e4-9107-6928b6258a21.png)

The note length slider is also related to use in ensemble playing and this control allows for three modes of random note on/off and note length to be chosen. Again, this is not usable in the solo instrument version.  

![note length](https://cloud.githubusercontent.com/assets/11963116/7700793/3fc9d53c-fe19-11e4-8a50-aad36fd2be6b.png)

The organ stops affect the sound of the pitched instrument in a similar manner to a drawbar organ type instrument.  The sliders may be changed to alter the frequency of the four oscillators achieving different levels of amplitude modulation.

![organ stops](https://cloud.githubusercontent.com/assets/11963116/7700794/3fcbac7c-fe19-11e4-8a6d-0c614300dfea.png)

The presets store the condition of all user accessible parameters and may be recalled by either clicking in the cells, or using the triangle button to select the cells incrementally. (note: the triangle button is labelled 'mute' but this relates to the ensemble instrument only). Presets are stored by shift-clicking in any of the cells.

![presets](https://cloud.githubusercontent.com/assets/11963116/7700798/3fd327f4-fe19-11e4-950c-faee00997e75.png)

Volume levels of the three instrument types may be adjusted individually as can the _'beap'_ reverb module settings. The volume levels may be stored within a preset but the reverb settings cannot.

![level and reverb](https://cloud.githubusercontent.com/assets/11963116/7700796/3fce2c68-fe19-11e4-8cbd-62982e37fd4a.png)

The FM synth module has user adjustable envelopes for modulation and amplitude parameters. The graphical representation of these settings may be altered and saved within a preset. Harmony and Note Length are also user adjustable.

![fm synth](https://cloud.githubusercontent.com/assets/11963116/7700800/3fdcaa36-fe19-11e4-89e7-b8ffe8c65f62.png)

Finally, the controller may be used to trigger external devices.  All devices available to the system will be found in the green drop-down menu. The user may select relative or pitched output or both together, selecting both offers the most control but takes some practice to use effectively. The MIDI output is independent of the internal sound generators, so it is possible to have all three sound generators running while sending MIDI notes to an external synth. However, in practice it is probably best to turn off the internal sounds (start button) when controlling external devices.

![midi out](https://cloud.githubusercontent.com/assets/11963116/7700799/3fda9552-fe19-11e4-9bb6-83d458dfdbe9.png)
