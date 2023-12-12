Here you will find informations about how to create and configure tasks within this module. Working with the task has two phases:
1. Task Creation: Defining and configuring the task. This is only for users with teacher or admin rights.
2. Task Handling: Solving the task. The student will see the task description and an interactive VIBE Editor.

For Information on how to work with the VIBE Editor for interactive music notation, please visit the [VIBE User Manual](https://github.com/mnowakow/VIBE/wiki/User-Manual).

# General Information
The module only creates one task per assignment. To create multiple tasks in one assignment, please use the [H5P Music Notation Question Set](https://github.com/H5P-MusicNotation/H5P-MusicNotation-QuestionSet).

# Creating a H5P Music Notation Task

![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/75c87eab-1652-49c0-a02e-8f26345f0d46)
<img src="https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/75c87eab-1652-49c0-a02e-8f26345f0d46/>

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
    * Octave Position (This option will be visible when "Check Pitch Class" is selected): Check for the correct octave position of each note.
* Duration: Check for the correct duration of each note (single, chord or polyphonic). Suited for rhythm tasks. It does not relevant whether the duration is a note, a chord or a rest.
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
2. Import a MusicXML or MEI file (Import Score). This will override all of the current notation.
3. Be sure that the Rec-Button left of the player is selected (black background).
4. After starting the player you hear beeps and see a countdown on the button from 5 to 1 (last beep will be significantly longer).
5. After the last beep the actual music starts. By tapping the space bar you mark the start of each new measure. The marked measure will be highlighted immediately. 
    * You can correct your alignment by dragging the scrollbar of the player (the measure assigned to the timecode will be highlighted respectively). For best results start the sound file one measure earlier than the mistake. From this point on the rest of the sound file has to be aligned again.
6. Export the alignment json ("Export Alignment"-Button left of Rec)


### Solution Template and Student View
In this section you can create an interactive task to be solved. In the upper container (Solution) just input all the notations and annotations (text boxes, sticky text and harmony labels) relevant to the task <br/>

![Bildschirm­foto 2023-12-08 um 14 40 40](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/d1858cf3-3635-4963-a9c7-07643b131bb1)

#### Solution Template
This will be used as a reference for the automatic evaluation based on the task configurations.

#### Button: Copy Solution to Student View
Copy the contents of the solution to the student view. It overrides the current contents of the student view.

#### Student View
This is the score visible during the task handling. Here you can e.g. delete notes, annotation texts and harmony labels to be filled in later.

<br/>

Since sequences of notes, chords and rests can be entered without any references, it is important that empty annotations and harmony labels are already present and refer to a specific element in the solution template. This ensures, that the corresponding texts are correctly evaluated. **Each harmony or text box added during task handling cannot be evaluated!**
Be sure to follow the following steps:
* If you check for texts: delete the contents and leave the text box empty
* If you check for harmony labels: delete the harmony label. When the task configuration "Check Harmony Labels" is selected, the empty harmony will be replaced by a "?".
    * If checking for labels is the only configuration: the toolbars will be invisible during task handling. Interacting with harmony labels alone can be done by double clicking the label. Then a modification box will appear.


## Task Handling/ Solving the Task
![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/e6811cce-eb02-4438-b4bc-8057905cea57)

<br/>

While solving an interactive task the users have the following interaction options:
* Always: Saving the progress
* If any "Check" option was selected: Check the the results of the task.
* If "Enable Grading" was selected: The "Check" button is replaced with a "Submit" button. After this, the task is no longer editable by the student (unless "Enable Retry Button" was selected).
* If "Enable Solution Button" was selected: The solution Button will be shown after clicking "Check" or "Submit". <br/>
![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/6624773a-7258-472d-bc5e-cba2e7fc4291)
* if "Enable Retry Button": The retry Button will be shown after clicking "Check" or "Submit". <br/>
![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/eb0bac76-0d41-4f6f-9781-40ec0e11ea98)


### Example
In this example a C Major Scale has to be written. No checking for octave position and no checking for durations. The initial view is as shown above.

After clicking on "Submit" the correct (green) and wrong (red) notes are highlighted by color. On the bottom a percentage scale is shown, of how much of the task was answered correctly. The star on the scale only will be yellow if the pass percentage is reached.
<br/>

![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/f604196d-8917-4679-82b0-983b5b46bcd0)

<br/>
When showing the solution (clicking on the "eye" button). The toolbars are disabled and the solution from the solution template is shown in the lower container. Here we can see, that the last note was only evaluated by pitch class and not by octave position: <br/>

![image](https://github.com/H5P-MusicNotation/H5P-MusicNotation/assets/23347162/17c77d43-1727-4c24-a46e-8ecf45689299)



## View the Report
