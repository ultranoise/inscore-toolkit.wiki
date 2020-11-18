Download the Max and Pd examples from https://github.com/ultranoise/inscore-toolkit for better following this mini tutorial.

All messages are written for OSC messaging format within Max or Pd patches.

If the messages are used inside a .ins file (text file with messages), it is necessary to add a semicolon (;) as a separator after each message.
Creating and Showing/Hiding Objects

    Create (set) a text: /ITL/scene/myText set txt Hello world!
    Delete (del) an existing object (e.g. a text): /ITL/scene/myText del

    Show an object: /ITL/scene/myText show 1
    Hide an object: /ITL/scene/myText show 0

Positioning

    Object Absolute Position (y): /ITL/scene/myText y 0.9
    Object Absolute Position (z): /ITL/scene/myText z 1.2
    Object Absolute Position (scale): /ITL/scene/myText scale 2.0
    Object Absolute Position (angle 0-360): /ITL/scene/myText angle 45.0

    Object Relative Position (dx, dy, dz, dangle, dscale): /ITL/scene/myText dx 0.1

Color

    Color (RGBA 0-255): /ITL/scene/myText color 255 34 123 244
    Alpha (0-255): /ITL/scene/myText alpha 123

Shapes

    Create (set) a Shape (rect, ellipse) with parameters (width, height): /ITL/scene/rect set rect 0.5 0.5
    Create a curve (duplets of points [x,y]): /ITL/scene/curve set curve 0.5 0.5 0.6 0.6 0.4 0.4
    Load SVG vectorial graphics defined by a file: /ITL/scene/mySVG set svgf “file.svg”
    Other available shapes: lines, curves, polygons, graphs, etc

Effect

Set an Effect on an object (none, blur, colorize, shadow)

    Blur: /ITL/scene/myText effect blur 8;

    Colorize (Strength, RGB): /ITL/scene/myText effect colorize 0.5 200 0 0;

Images and Video

    Load image from file: /ITL/scene/myImage set img “myImage.png”
    Load video from file (navigation done with “date”): /ITL/scene/myVideo set video “myVideo.mov”
    Video rate: /ITL/scene/video rate 0.5
    Play/Stop Video: /ITL/scene/video play 1
    Set video frame (position in miliseconds): /ITL/scene/video vdate 13450

Creating a static score

Link to Guido Rules to create Scores: https://wiki.ccarh.org/wiki/Guido_Music_Notation

    Create a score using Guido Language: /ITL/scene/myScore set gmn “[ a b g ]”
    Another example: /ITL/scene/score set gmn “[ a1*1/2 b a/4. g/8 f#/4 g a/2 b a/4. g/8 f#/4 g a/2 a b c#2/4 d c#/2 b1 a/1 ]”
    Another example (meter selection): /ITL/scene/score set gmn “[ \\meter<\”4/4\“> \\clef<\”f4\“> a-1*1/2 b _/4. g/8 f#/4 g a/2 b a/4. g/8 f#/4 g _/2 a b c#0/4 d c#/1 \\clef<\”g2\“> \\meter<\”3/4\“> b/2. a/2. ]”
    Another example (clefs and key signature): /ITL/scene/score set gmn “[ \\meter<\”4/4\“> \\clef<\”f4\“> \\key←2> a-1*1/2 b _/4. g/8 f#/4 g a/2 b a/4. g/8 f#/4 g _/2 a b c#0/4 d c#/1 \\clef<\”g2\“> \\meter<\”3/4\“> b/2. a/2. ]”
    Another example (slurs and ties): /ITL/scene/score set gmn “[ \\meter<\”4/4\“> \\clef<\”f4\“> \\key←2> a-1*1/2 b _/4. g/8 f#/4 g \\slur(a/2 b a/4. g/8 f#/4 g) _/2 a b c#0/4 d c#/1 \\clef<\”g2\“> \\meter<\”3/4\“> \\tie(a/2. a/2.) ]”
    Another example (chords): /ITL/scene/score set gmn “[ \\meter<\”4/4\“> \\clef<\”f4\“> \\key←2> {a-1/2, c#0/2, e0/2} b _/4. g/8 f#/4 g \\slur(a/2 b a/4. g/8 f#/4 g) _/2 a b c#0/4 d c#/1 \\clef<\”g2\“> \\meter<\”3/4\“> \\tie(a/2. a/2.) ]”

    Create a piano roll using Guido Language: /ITL/scene/myObject set pianoroll “[ a b g ]”;

Creating a dynamic (stream) score

Link to Guido Rules to create Scores: https://wiki.ccarh.org/wiki/Guido_Music_Notation

    Static original score /ITL/scene/myScore set gmn “[ a b g ]”

Creating the same music score as a stream:
    
    /ITL/scene/stream set gmnstream "[ \\meter<\"4/4\"> a  "
    
    /ITL/scene/stream write "b "

    /ITL/scene/stream write g  (also seems to work without " ")
    

Creating the same stream as piano roll:

    /ITL/scene/myRoll set pianorollstream "[ a "

    /ITL/scene/myRoll write "b "
    
    /ITL/scene/myRoll write g   (also seems to work without " ")

Loading a Score

* GUIDO and MusicXML format scores can be loaded in INSCORE with “gmnf + gmnFilePath” and “musicxmlf + xmlFilePath”

* GUIDO and MIDI scores can be loaded in a piano rool with “pianorollf”: a piano roll defined by a guido file (with “.gmn” extension) or by a midi file (with “.mid” extension).
Create a Cursor Synced to a Score

Adding a synced cursor to a score

* Create a short score: /ITL/scene/score set gmn “[a a a a a a]”

* Create a cursor with an ellipse: /ITL/scene/cursor set ellipse 0.1 0.1

* Synchronize the cursor to the score: /ITL/scene/sync cursor score

* Set the tempo and play: /ITL/scene/cursor tempo 80

* Controlling cursor position (to be continued…)

