# Overview
Punch-in FX are temporary effects that you can apply to a track or a group of tracks by holding shift and pressing a key on that track. The first octave of keys affects only the active track, while the second octave affects all tracks in the active track's group (drum or synth).

When recording is enabled, Punch-in FX are recorded to Track 13, also known as the Performance Track. The step length and step count of the Performance Track will determine how often the recorded Punch-in FX will repeat.

When the Performance track is currently active, the keys will activate group Punch-in FX (no need to hold shift). The first octave affects all tracks in the drum group while the second octave affects the synth group.

# What the effects do
Performance tracks generally change parameters or repeat a short sub-section of notes. In general, white keys change which notes are played while black keys change the track's parameters.

White keys:
<table>
<tr><td>Note</td><td>Effect Name</td><td>Description</td></tr>
<tr><td>F</td><td>Duck</td><td>Mutes notes on the OP-Z's engine by changing parameter 16's value to 0</td></tr>
<tr><td>G</td><td>Loop</td><td>Plays 16th notes with the last key touched on the track (not the last note played by the sequencer)</td></tr>
<tr><td>A</td><td>Loop</td><td>Plays 32nd notes with the last key touched on the track (not the last note played by the sequencer)</td></tr>
<tr><td>B</td><td>Follow</td><td>Causes other tracks in the group to only play when the active track is playing (I think)</td></tr>
<tr><td>C</td><td>Ramp Up</td><td>Gradually increases the pitch of the notes on the active track. Changes P1 on drum tracks and changes the note on synth tracks </td></tr>
<tr><td>D</td><td>Ramp Down</td><td>Gradually decreases the pitch of the notes on the active track. Chagnes P1 on drum tracks and changes the note on synth tracks</td></tr>
<tr><td>E</td><td>Randomize</td><td>Randomly changes the pitch of the notes on the active track using P1 for drum tracks and different notes for synth tracks</td></tr>
</table>

<table>
<tr><td>Note</td><td>Effect Name</td><td>Description</td></tr>
<tr><td>F#</td><td>Filter Sweep</td><td>Sweeps parameter 3</td></tr>
<tr><td>G#</td><td>Stereo</td><td>Modulates parameter 15 (pan)</td></tr>
<tr><td>A#</td><td>Pitch</td><td></td></tr>
<tr><td>C#</td><td>Short</td><td></td></tr>
<tr><td>D#</td><td>Long</td><td></td></tr>
</table>