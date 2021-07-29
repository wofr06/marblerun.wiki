# Display and Store Marble Run Tracks
A small [video](https://www-zeuthen.desy.de/~friebel/gravitemp/run_lift_14_marbles.mp4) of a marble track using the lift extension demonstrates what can be done with GraviTrax®. New balls emerge from the lift in the lower left corner whenever the lift button is pressed. The build instruction for this track is among other files of run descriptions in the [wf_lift](https://github.com/wofr06/marblerun/tree/main/runs/wf_lift) file. These descriptions can be stored in a sqlite database and a human readable description can be generated using the program gravi contained in the perl package [Game-MarbleRun](https://github.com/wofr06/marblerun/archive/refs/tags/v0.99.tar.gz). The program can also produce simple graphics like for the lift example showing the complete track and the elements on the ground plane only.

![lift marble run](https://www-zeuthen.desy.de/~friebel/gravitemp/run_lift.svg)
![lift marble run (ground plane only)](https://www-zeuthen.desy.de/~friebel/gravitemp/run_lift_0.svg)

A detailed description in [german](https://github.com/wofr06/marblerun/tree/main/doc/gravi_de.pdf) and a less detailed [english](https://github.com/wofr06/marblerun/tree/main/doc/gravi_de.pdf) description of a compact notation for marble tracks is available. A quick reference card in [English](https://github.com/wofr06/marblerun/tree/main/doc/shortref.pdf) and in [German](https://github.com/wofr06/marblerun/tree/main/doc/kurzreferenz.pdf) is also included in the package. A list of [Changes](https://github.com/wofr06/marblerun/tree/main/Changes) shows the development history of this package.

<video src="run_lift_14_marbles.mp4" controls
       width="426" height="240">