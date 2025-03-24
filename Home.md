# Display and Store Marble Run Tracks
A small [video](https://www-zeuthen.desy.de/~friebel/gravitemp/run_lift_14_marbles.mp4) of a marble track using the lift extension demonstrates what can be done with GraviTrax®. New balls emerge from the lift in the lower left corner whenever the lift button is pressed. The build instruction for this track is among other files of run descriptions in the [wf_lift](https://github.com/wofr06/marblerun/tree/main/runs/wf_lift) file. These descriptions can be stored in a sqlite database and a human readable description can be generated using the program gravi contained in the perl package [Game-MarbleRun](https://github.com/wofr06/marblerun/archive/refs/tags/v1.18.tar.gz). The program can also produce simple graphics like for the lift example showing the complete animated track (stop after 9 marbles have been released) and the elements on the ground plane only.

![run_lift](https://github.com/user-attachments/assets/f8080348-58e2-4fae-b5e4-ae590aca578c)
![run_lift_0](https://github.com/user-attachments/assets/e2730cfa-22b0-493d-bbdb-10bf6505b8d0)

A detailed description in [german](https://github.com/wofr06/marblerun/tree/main/doc/gravi_de.pdf) and an [english](https://github.com/wofr06/marblerun/tree/main/doc/gravi_de.pdf) description of a compact notation for marble tracks is available. A quick reference card in [English](https://github.com/wofr06/marblerun/tree/main/doc/shortref.pdf) and in [German](https://github.com/wofr06/marblerun/tree/main/doc/kurzreferenz.pdf) is also included in the package. A list of [Changes](https://github.com/wofr06/marblerun/tree/main/ChangeLog) shows the development history of this package.

For Windows users that do not want to install perl on their computers a [precompiled binary](https://www.zeuthen.desy.de/~friebel/gravitemp/gravi.exe) is available. It does not respect the installed language.To output text in german you have to use the -l de switch. Please use the program at your own risk.

