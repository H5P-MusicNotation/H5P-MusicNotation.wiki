Here you will find informations about how to create and configure tasks within this module. 

For Information on how to work with the VIBE Editor for interactive music notation, please visit the [VIBE User Manual](https://github.com/mnowakow/VIBE/wiki/User-Manual).

# General Information
The module only creates one task per assignment. To create multiple tasks in one assignment, please use the [H5P Music Notation Question Set]().

# After Opening H5P Music Notation

![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/75c87eab-1652-49c0-a02e-8f26345f0d46)

## Title
Enter the title of your task.

## Paragraphs
Paragraphs can be created to provide additional information for the task as a text, as a notation or as different kinds of media (Image, Video (import or Youtube-Link), Audio(import or Source-URL) <br/>

![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/27022822-d713-45cc-a5ee-293928a1e0e3)

### Notations
You can create multiple notations within each paragraph. When clicking on "Add Notation" a VIBE Editor will open:<br/>

![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/740b54c1-28aa-4238-8e42-fe3e39b59789)

All notations created in a paragraph will be displayed as static SVG in the task handling.

### Media
You can crate multiple instances of media in each paragraph. This can be:
- Images (Only import)
- Video (Import and YouTube-Link)
- Audio (Import and Source-URL)

You can select from the different media types in the media area as shown: <br/>

![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/bab2301c-ff85-449d-ba57-5d8d8ee17baf)

## Interactive Notation
You can select from the dropdown menu whether or not to use interactive notation in the task handling. <br/>

![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/3c4414a5-7faf-4004-bd0a-b0d7e1030fb6)<br/>

When choosing **Use Interactive Notation** students will have the opportunity to use the interactive notation editor to complete the task. This option reveals the following view:<br/>

![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/5b6b9d12-f51f-4281-acda-5e32ebed79fa)


### Task Configurations
Select all options for which the notation is to be checked

* Pitch Class: Check for the correct pitch class of the notes (single, chord, or polyphonic). The sequence of notes and pauses is relevant here, but trailing pauses will be ignored.
    * Octave Position (This option will be visible when "Check Pitch Class" is selectd): Check for the correct octave position of each note.
* Duration: Check for the correct position and contents of harmony labels.
* Harmony Labels: Check for the correct position and contents of harmony labels.
* Text boxes: Check for the right contents of any annotation box within the editor.

 <br/>

* Enable Grading (Default: True): When checked, points are awarded based on the percentage of correct answers. Otherwise, students can review and repeat the task as many times as they wish.
* Enable Solution Button: When checked, students will have access to the provided solution. When 'Enable Grading' is checked as well, the solution button will be visible after submitting the task.
* Enable Retry Button: When checked, students will are able to redo the task. When 'Enable Grading' is checked as well, the retry button will be visible after submitting the task.

 <br/>

* Pass Percentage: Enter the percentage required to pass the task.

### Sound Alignment
Import your sound file and alignment json file to align the cursor with the the interactive notation during task handling.
When playing the sound file from the player, the current measure in the interactive notation will be highlighted red.

You can create alignments within any instance of the VIBE Editor, but recommend it to do it on a separate page: [VIBE Demo](https://mnowakow.github.io/)
**It is esential that you import the same sound file and the same MusicXML or MEI you used to create the alignment! The MusicXML/ MEI should be imported in the Student view.** <br/>

![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/3048764b-6037-4c54-82c6-93317e7d2a75)

#### How To Create A Sound Alignment?
You will find all relevant buttons for this on the left side of the top toolbar. After importing an audio file ("Import Audiofile"). A player appears, as well as a Rec-Button (already selected by default) and "Export Alignment"-Button as seen in this picture: <br/>

![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/86f9febd-0399-4e9c-913e-c18b7b85b04f)

The procedure is as follows:
1. Import an audio file (mp3 or wav).
2. Import a MusicXML or MEI file. This will override all of the current notation.
3. Be sure that the Rec-Button left of the player is selected (black background).
4. After starting the player you hear beeps and see a countdown on the button from 5 to 1 (last beep will be significantly longer).
5. After the last beep the actual music starts. By tapping the space bar you mark the start of each new measure. The marked measure will be highlighted immediately. 
    * You can correct your alignment by dragging the scrollbar of the player (the measure assigned to the timecode will be highlighted respectively). For best results start the sound file one measure earlier than the mistake. From this point on the rest of the sound file has to be aligned again.
6. Export the alignment json ("Export Alignment"-Button left of Rec)


 
