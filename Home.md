# Display and Store Marble Run Tracks using a compact notation

A small [video](https://www-zeuthen.desy.de/~friebel/gravitemp/run_lift_14_marbles.mp4) of a marble track using the lift extension demonstrates what can be done with GraviTrax®. New balls emerge from the lift in the lower left corner whenever the lift button is pressed.

A compact notation that can be written down, stored in a text file and saved in a (sqlite) database has been designed to reproduce built marble runs at a later time (among other things). A detailed description in [German](https://github.com/wofr06/marblerun/tree/main/doc/gravi_de.pdf) and an [English](https://github.com/wofr06/marblerun/tree/main/doc/gravi_de.pdf) description of this notation for marble tracks is available.

From the notation saved in the database a human readable description can be generated using the program gravi contained in the perl package [Game-MarbleRun](https://github.com/wofr06/marblerun/archive/refs/tags/v1.18.tar.gz) (release 1.18 as of March 2025). The program can also produce simple graphics like for the lift example showing the complete animated track (stop after 9 marbles have been released) and in the second picture only the elements on the ground plane have been drawn (see pictures below).

![run_lift](https://github.com/user-attachments/assets/f8080348-58e2-4fae-b5e4-ae590aca578c)
![run_lift_0](https://github.com/user-attachments/assets/e2730cfa-22b0-493d-bbdb-10bf6505b8d0)

As an example the file [wf_lift](https://github.com/wofr06/marblerun/tree/main/runs/wf_lift) can be inspected to get an idea of how the notation of a marble track looks like. Using this file (and a slightly modified program) the pictures above were generated.

A quick reference card in [English](https://github.com/wofr06/marblerun/tree/main/doc/shortref.pdf) and in [German](https://github.com/wofr06/marblerun/tree/main/doc/kurzreferenz.pdf) completes the documentation. A list of [Changes](https://github.com/wofr06/marblerun/tree/main/ChangeLog) shows the development history of this package.

For Windows users that do not want to install perl on their computers a [precompiled binary](https://www.zeuthen.desy.de/~friebel/gravitemp/gravi.exe) is available. It does not respect the installed language. To output text in german you have to use the -l de switch. Please use the program at your own risk.

