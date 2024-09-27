Currently based entirely on my own gear. Constantly changing.
# TX-6
<table>
<tr><b><td>OP-Z Parameter</td><td>TX-6 CC</td><td>TX-6 Parameter Name</td></b></tr>
<tr><td>1 (P1)</td><td>3</td><td>Synth waveform</td></tr>
<tr><td>2 (P2)</td><td>89</td><td>Synth frequency</td></tr>
<tr><td>3 (Filter)</td><td>74</td><td>Filter frequency</td></tr>
<tr><td>4 (Resonance)</td><td>93</td><td>Compressor amount</td></tr>
<tr><td>5 (Attack) </td><td>87</td><td>EQ Low</td></tr>
<tr><td>6 (Decay)</td><td>86</td><td>EQ Mid</td></tr>
<tr><td>7 (Sustain)</td><td>85</td><td>EQ High</td></tr>
<tr><td>8 (Release)</td><td>90</td><td>Synth length</td></tr>
<tr><td>9 (LFO Amount) </td><td>(unassigned)</td></tr>
<tr><td>10 (LFO Rate)</td><td>(unassigned)</td></tr>
<tr><td>11 (LFO Target)</td><td>(unassigned)</td></tr>
<tr><td>12 (LFO Shape)</td><td>(unassigned)</td></tr>
<tr><td>13 (FX1 Send)</td><td>91</td><td>FX1 Send</td></tr>
<tr><td>14 (FX2 Send)</td><td>95</td><td>Synth Detune</td></tr>
<tr><td>15 (Pan)</td><td>8</td><td>Panning / Balance</td></tr>
<tr><td>16 (Volume)</td><td>7</td><td>Synth waveform</td></tr>
</table>

## midi.json Copy & Paste
Intended to be pasted directly into midi.json<br />
*Note: be sure to remove the comma if you want track 16 to control TX-6*

`		[ 3, 89, 74, 93, 87, 86, 85, 90, 127, 127, 127, 127, 91, 95, 8, 7 ],`

## Unused TX-6 Parameters
* Gain (CC 9)
* Seq pattern (CC 14)
* Mute / solo (CC 120)
* Aux Send (92)
* Cue Send (94)

# SimplexFM

<table>
<tr><b><td>OP-Z Parameter</td><td>SimplexFM CC</td><td>SimplexFM Parameter Name</td></b></tr>
<tr><td>1 (P1)</td><td>10</td><td>Middle</td></tr>
<tr><td>2 (P2)</td><td>11</td><td>Fold</td></tr>
<tr><td>3 (Filter)</td><td>7</td><td>Drive</td></tr>
<tr><td>4 (Resonance)</td><td>15</td><td>Glide (portamento)</td></tr>
<tr><td>5 (Attack) </td><td>8</td><td>Period</td></tr>
<tr><td>6 (Decay)</td><td>9</td><td>Shape</td></tr>
<tr><td>7 (Sustain)</td><td>19</td><td>Sustain</td></tr>
<tr><td>8 (Release)</td><td>35</td><td>Release</td></tr>
<tr><td>9 (LFO Amount) </td><td>49</td>Modulation Destination</td></tr>
<tr><td>10 (LFO Rate)</td><td>48</td><td>Modulation Amount</td></tr>
<tr><td>11 (LFO Target)</td><td>13</td><td>Comb Filter Delay Feedback</td></tr>
<tr><td>12 (LFO Shape)</td><td>32</td><td>Comb Filter Delay Length</td></tr>
<tr><td>13 (FX1 Send)</td><td>14</td><td>FM Source</td></tr>
<tr><td>14 (FX2 Send)</td><td>34</td><td>FM Volume</td></tr>
<tr><td>15 (Pan)</td><td>23</td><td>Transpose</td></tr>
<tr><td>16 (Volume)</td><td>16</td><td>Volume</td></tr>
</table>

## midi.json Copy & Paste
Intended to be pasted directly into midi.json<br />
*Note: be sure to remove the comma if you want track 16 to control SimplexFM*

`		[ 10, 11, 7, 15, 8, 9, 19, 35, 49, 48, 13, 32, 14, 34, 23, 16 ],`

## Unused SimplexFM Parameters

* Cycle (CC 22--can be toggled with buttons on SimplexFM)
* Keytrack (CC 56--can be toggled with CC 32 @ 0)