# Intro & Template #
This article assumes you understand how to add, edit, and remove step components but aren't sure what to do next. This gives you examples of ways I (James/windowbed) most often use step components. If you need help with adding/editing step components or are looking for a reference guide, read the [main step components article](https://github.com/windowbed/op-z/wiki/Step-Components#step-component-navigation).

Examples will use this template, where the top row indicates the step, the middle row indicates the notes I'm using in my example, and the bottom row is a list of step components to add:

<table>
<tr align="center"><td><b>Step</b></td><td><u>1</u></td><td>2</td><td>3</td><td>4</td><td><u>5</u></td><td>6</td><td>7</td><td>8</td><td><u>9</u></td><td>10</td><td>11</td><td>12</td><td><u>13</u></td><td>14</td><td>15</td><td>16</td></tr>
<tr align="center">
<td>Note(s)</td>
<td>C</td><!-- Step 1 -->
<td></td>
<td></td>
<td></td>
<td><b></b></td><!-- Step 5 -->
<td></td>
<td></td>
<td></td>
<td><b></b></td><!-- Step 9  -->
<td></td>
<td></td>
<td></td>
<td><b></b></td><!-- Step 13 -->
<td></td>
<td></td>
<td></td>
<tr><td><b>Step Components</b></td>
<td><b>Pulse 4 <br />
Pulse Hold 2<br />
Component Spark 4 4</b></td><!-- Step 1 -->
<td>Jump 9</td>
<td></td>
<td></td>
<td><b></b></td><!-- Step 5 -->
<td></td>
<td></td>
<td></td>
<td><b></b></td><!-- Step 9  -->
<td></td>
<td></td>
<td></td>
<td><b></b></td><!-- Step 13 -->
<td></td>
<td></td>
<td></td>
</tr></table></center>

Step components will be indicated by their names in the guide, as described in the [glossary](https://github.com/windowbed/op-z/wiki/Glossary#Step-components), followed by the numeral indicating their value. Multiple key presses are indicated by multiple values.

# Example 1: Snare fill every fourth measure #

This is one I use most often, and is a simple way of adding a slight variation every 4th measure.

I usually keep my snare track at Step Length 1, so each step lasts 1 1/16th note. Here's a snare pattern where the snare comes two steps early every 4th measure:

<table>
<tr align="center"><td><b>Step</b></td><td><u>1</u></td><td>2</td><td>3</td><td>4</td><td><u>5</u></td><td>6</td><td>7</td><td>8</td><td><u>9</u></td><td>10</td><td>11</td><td>12</td><td><u>13</u></td><td>14</td><td>15</td><td>16</td></tr>
<tr align="center">
<td>Note(s)</td>
<td></td><!-- Step 1 -->
<td></td>
<td></td>
<td></td>
<td><b>C</b></td><!-- Step 5 -->
<td></td>
<td></td>
<td></td>
<td><b></b></td><!-- Step 9  -->
<td></td>
<td>C</td>
<td></td>
<td><b>C</b></td><!-- Step 13 -->
<td></td>
<td></td>
<td></td>
<tr><td><b>Step Components</b></td>
<td></td><!-- Step 1 -->
<td></td>
<td></td>
<td></td>
<td><b></b></td><!-- Step 5 -->
<td></td>
<td></td>
<td></td>
<td><b></b></td><!-- Step 9  -->
<td></td>
<td>Trigger Spark 4</td>
<td></td>
<td><b>Trigger Spark 4 4 4</b></td><!-- Step 13 -->
<td></td>
<td></td>
<td></td>
</tr></table></center>

I often combine spark components with opposing/complementary values (e.g., 4 plays only every 4th pass while 4 4 4 plays all but every 4th pass). And that's what happens here: the notes on steps 5 and 13 play on beats 2 and 4, but every 4th pass the `Trigger Spark 4 4 4` doesn't play the trigger on that step. Meanwhile, on step 11 `Trigger Spark 4` only plays the trigger every 4th pass.

# Example 2: Stacking mutes #

There are three ways to mute a note. Combining these gives you options beyond what `Trigger Spark` alone offers.

Here's how I might set up the same snare pattern as above so the early hit plays on passes 2 and 3 of every 4:

<table>
<tr align="center"><td><b>Step</b></td><td><u>1</u></td><td>2</td><td>3</td><td>4</td><td><u>5</u></td><td>6</td><td>7</td><td>8</td><td><u>9</u></td><td>10</td><td>11</td><td>12</td><td><u>13</u></td><td>14</td><td>15</td><td>16</td></tr>
<tr align="center">
<td>Note(s)</td>
<td></td><!-- Step 1 -->
<td></td>
<td></td>
<td></td>
<td><b>C</b></td><!-- Step 5 -->
<td></td>
<td></td>
<td></td>
<td><b></b></td><!-- Step 9  -->
<td></td>
<td>C</td>
<td></td>
<td><b>C</b></td><!-- Step 13 -->
<td></td>
<td></td>
<td></td>
<tr><td><b>Step Components</b></td>
<td></td><!-- Step 1 -->
<td></td>
<td></td>
<td></td>
<td><b></b></td><!-- Step 5 -->
<td></td>
<td></td>
<td></td>
<td><b></b></td><!-- Step 9  -->
<td></td>
<td>Trigger Spark 4 4 4<br />
Velocity 9<br />
Component Spark 4 4</td>
<td></td>
<td></td><!-- Step 13 -->
<td></td>
<td></td>
<td></td>
</tr></table></center>

The early snare hit has a `Trigger Spark 4 4 4`, which means it will play on passes 2, 3, and 4 out of every 4. However, it also has a `Velocity 9`, which changes the velocity of the notes on that step to 0, effectively muting them. The `Velocity 9` is paired with a `Component Spark 4 4`, meaning the velocity mute only applies the first of every 4 passes.
<br /><br />
With these three step components, the step is muted on pass 1 of 4, plays on passes 2 and 3, then the trigger is ignored on pass 4.