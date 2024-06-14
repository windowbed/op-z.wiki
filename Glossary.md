In general I try my best to use the same terms as the official guide, but I'm not always consistent and those terms aren't often intuitive.

This page will serve as a reference for terms used throughout this Wiki, thus the terms will be defined but their functions won't be described in much detail.

## The Index Buttons ##

### The Project Page ###
* Holding the leftmost button at the top of the OP-Z, labeled with a P, opens what I'll call the Project page
* Projects are numbered by the 10 value keys, and the current project is indicated by the lit value key
* Projects consist of 16 patterns represented by the track/step buttons, and the current project is indicated by a solid white LED

### The Mixer Page ###
* Holding the second button left-to-right on top of the OP-Z will open the Mixer page. There are several key functions accessible only through the Mixer page
  * Mute - when a track on the mixer has no LED activated
  * Audio mute - when a track on the mixer has a solid red LED (shift + track button)
  * Mute group - a collection of track mutes and audio mutes, represented by the value keys

### The Metronome/Tempo Page ###
* Holding the third button left-to-right on top of the OP-Z will open the page I'll refer to as either the Metronome or Tempo page
* Screen button - the rightmost button on top of the OP-Z will be referred to as the Screen Button
* MIDI menu - the MIDI menu accessed by holding the Metronome and Screen buttons

## Tracks, Plugs, and Presets ##
### Track Names ###
Tracks will be referred to either by number or by its name in the following table:
<table align="center">
<tr align="center"><td><u>1</u></td><td>2</td><td>3</td><td>4</td><td><u>5</u></td><td>6</td><td>7</td><td>8</td></tr>
<tr><td>Kick</td><td>Snare</td><td>Hi-hat</td><td>Sample</td><td>Bass</td><td>Lead</td><td>Arp</td><td>Chords</td></tr>
<tr align="center"><td><u>9</u></td><td>10</td><td>11</td><td>12</td><td><u>13</u></td><td>14</td><td>15</td><td>16</td></tr>
<tr><td>FX1</td><td>FX2</td><td>Tape</td><td>Master</td><td>Performance</td><td>I/O</td><td>Lighting</td><td>Motion</td></tr>
</table>

### Track Engines ###

* Plugs - for some reason this is what TE decided to call the sound slots for each track, numbered on the value keys 1-0. I will usually call them plugs because I have an immature sense of humor.
* Engines - I'll use these to refer to the actual synth/sampler engine stored in a plug on a track
* Presets - store parameter values for plugs, and are represented by the white keys.
* Sample mode - for empty plugs or non-engine plugs, sample mode can be accessed by holding stop and pressing record

### Track Settings ###

* Track settings can be accessed by holding Shift and Track
* Step length - values 1-0 that determine how long each step takes to play
* Step count - step buttons 1-16 that determine how many steps out of 16 are included in the current pattern

## Parameters ##

### Parameter Pages ###
* Parameter pages will be referred to by the numeral 1-4 that appears when that page is active
* I will sometimes refer to them by the names I use to think of them:
  * Page 1 is the Engine page
  * Page 2 is the Envelope page
  * Page 3 is the LFO page
  * Page 4 is the Output page

### Parameter Locks ###
* Parameter locks refer to parameter values saved or recorded to a step

### Parameter Names ###
* Parameters will often be referred to by their order 1-4 from left to right on the active page (e.g., Page 4, Parameter 2)
* Parameters will also be referred to by their names in certain contexts, usually accompanied by a reference to their page and number.

I will typically use the names in this table:
<table align="center">
<tr align="center"><td>1</td><td>2</td><td>3</td><td>4</td></tr>
<tr><td>P1</td><td>P2</td><td>Filter</td><td>Resonance</td></tr>
<tr align="center"><td>5</td><td>6</td><td>7</td><td>8</td></tr>
<tr><td>Start/<br />Attack</td><td>Decay/<br />Attack</td><td>Hold/<br />Sustain</td><td>Release/<br />Decay</td></tr>
<tr align="center"><td>9</td><td>10</td><td>11</td><td>12</td></tr>
<tr><td>LFO Amount</td><td>LFO Speed</td><td>LFO Target/Destination</td><td>LFO Shape</td></tr>
<tr align="center"><td>13</td><td>14</td><td>15</td><td>16</td></tr>
<tr><td>FX1 Send</td><td>FX2 Send</td><td>Panning</td><td>Volume</td></tr>
</table>

### Track menu/parameter page 5 ###
* I don't know if this has a formal name, but holding Track allows you to access a few more track parameters that aren't available elsewhere
* Default note length - how long a trigger is held by default, adjusted by the first encoder
* Note type - engine polyphony settings (e.g., mono/poly/legato for synth engines)
* Quantization - moves recorded notes closer to the grid; controlled by the third knob
* Portamento - changes the extent to which the engine "slides" between notes; controlled by the fourth knob

## Steps, Triggers, and Keys ##

### Steps ###
* The steps refer to the same 16 buttons as the track buttons
* Each step will be referred to as 1-16 in order from left to right

### Triggers ###
* Triggers refer to any notes placed on a step
* Timing refers to how far offset the trigger is
* Trigger duration refers to how long the notes on a step last

### Keys ###
* Referred to by note letter and whether they’re in the first octave or second octave on the keyboard. I.e., the keyboard’s range is F1-E2
* When not in a musical context, I’ll refer to the black keys as sharps (i.e., value key 1 is F#1 and not Gb1)
* Octaves will be referred to by the value key that flashes after you press + or -

## Step Components ##

### Step Component Names ###
Step Components will be referred to by the following names, most of which match the TE guide:

<table align="center">
<tr align="center"><td>F1</td><td>G1</td><td>A1</td><td>B1</td><td>C1</td><td>D1</td><td>E1</td></tr>
<tr><td>Pulse</td><td>Pulse Hold</td><td>Multiply</td><td>Velocity</td><td>Ramp Up</td><td>Ramp Down</td><td>Randomize</td></tr>
<tr align="center"><td>F2</td><td>G2</td><td>A2</td><td>B2</td><td>C2</td><td>D2</td><td>E2</td></tr>
<tr><td>Portamento</td><td>Sweep</td><td>Tonality</td><td>Jump</td><td>Parameter Spark</td><td>Component Spark </td><td>Trigger Spark</td></tr>
</table>

### Step Component Values ###

* Step component values will be referred to by the numeral on the key. F#1 will be called 1 and D#2 will be called 0.

### Step Components in Text ###
* In text, step components will be referred to in `code`, for example `Multiply 0`
* For the three spark components, multiple presses of a value will be indicated by one numeral per press. For example, `Trigger Spark 888` indicates adding a Trigger Spark and pressing 8, or A#2, three times.