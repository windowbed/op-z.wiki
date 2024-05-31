# Step Component Navigation #
Key Points:
* You can access the step component menu by holding shift.
* Steps with step components are shown with solid green LEDs which cannot otherwise be distinguished from the red LEDs that indicate triggers.<br />
* Pressing a step will cause it to begin flashing, and keys will light up indicating which step components are applied to that step.
* Tapping a step component that’s applied to a step will remove it from the step, while holding a step component will show you the value of that step.
* You can select more than one step at a time, but the keys and values will only reflect the step components from the last selected step.

Nuances:
* You can record a note to a step with step components on it
* Deleting a trigger will delete step components with it (though you can keep step components and de-select the notes on the step individually)
* If the timing of a step is offset, it won’t always act the same way with step components: if you place a note on a step, offset its timing to -48, and add a Pulse 4, the note will only play once… but a Multiply 3 to that same step will trigger the note 3 times. I’d like to figure out the details eventually.

Limitations:
* If you’re editing a step component for multiple steps, that step component will apply to all of the selected steps, but it will only show you the value for the last step selected.
* There’s no known way to latch shift or toggle it remotely, so you must hold down shift the entire time you’re working with step components.
* There’s also no known way to copy only step components, though step components are copied with the rest of the step.

# Spark Components #
The 3 rightmost step components are the spark components. C2 is Parameter Spark, D2 is Component Spark, and E2 is Trigger Spark.
All 3 share the same values 1-0 and work in very similar ways.

## Values 1-9 ##
Spark component values work differently than other values, and you can cycle through multiple options for values 2-8 by pressing the same value multiple times.<br /><br />
Any flashing number indicates the step(s) on which the spark will be applied. For example, adding a Trigger Spark to a step and pressing 4 three times will cause values 1-3 to flash, and value 4 to remain solid. This indicates that the Trigger Spark will apply on passes 1-3, but not on pass 4 (in other words, it will play the notes on that step only 3 out of every 4 times).<br /><br />
Value 9 does not flash and will apply the spark randomly.
### Trigger Spark ###
Trigger spark determines whether the notes on a step are played and applies to notes sent to the internal engines as well as MIDI notes sent externally.<br /><br />
Nuances:
* If more than one note is on a step, a `Trigger Spark 9` will play a random combination of those notes.
* If there are overlapping notes from an adjacent step, they will not be affected by Trigger Spark. For example, if you have notes on step 2 at -48 timing, they will play while the sequencer is still on the first step. However, even if Trigger Spark skips the first step, you will still hear the notes from step 2 because they aren’t affected by Trigger Spark.
### Component Spark ###
Component sparks determine whether the step components on a step are applied or not. It does not affect other spark components (i.e., it can’t toggle Parameter or Trigger Sparks).
### Parameter Spark ###
Parameter sparks determine whether the parameter locks on a step are applied or not.<br /><br />
*Note: If a step has a parameter lock but no note, it will not apply that parameter lock and thus the Parameter Spark will have no effect.*

## Muting a Step with Component and Parameter Sparks ##
You can also mimic Trigger Spark using Component Spark or Parameter Spark. The only difference is that, while flashing Trigger Sparks indicate when a step will be **played**, flashing Component or Parameter Sparks in this case will indicate when a step will be **muted**.<br /> <br />
Combine a Component Spark with `Velocity 9`, and all notes on that step will be played with 0 velocity when the Component Spark is active.<br /><br />
Combine a Parameter Spark with a parameter lock on the volume and all notes on that step will be played with 0 volume when the Parameter Spark is active.<br /><br />*Note: If you’re controlling external gear you can likely use any filter/volume/amplitude parameter lock to accomplish this.*
## Value 0: Counter Reset ##
Note: counter resets are probably the trickiest step component value to use, and they have a lot of unexpected limitations and behaviors.<br /><br />
Key points:
* Counter resets will change the spark component’s internal “counter” back to 1, regardless of what pass it’s currently on.
* They act globally, so a Trigger Spark 0 will reset the Trigger Spark counter for all tracks.
* Only one Counter Reset can go on a step, otherwise none of them will work. In other words, `Parameter Spark 0`, `Component Spark 0`, and `Trigger Spark 0` on the same set will **not** reset any counters on any tracks.<br /><br />
Tip:
* You can only skip a counter reset using a combination of `Jump` and `Component Spark` on the preceding step (eventual link here)
