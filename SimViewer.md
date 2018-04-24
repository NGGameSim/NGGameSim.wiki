The SimViewer executable and solution contains, for all intents and purposes, the client(s) for the entire project. This executable and source code handles the following tasks:
* Interpreting and intercepting the packets sent from SimManager from the IPC.
* Rendering entity positions from those intercepted packets. Showing real-time positions of tanks, missiles, and UAVs.
* Providing camera controls to manipulate the rendered simulation instance(s).
* Providing real-time feedback from the SimManager. An example is displaying which team a tank has been hit with a missile.