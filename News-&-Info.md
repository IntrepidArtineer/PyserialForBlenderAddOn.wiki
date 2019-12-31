Current Info:
1. Still needing an actual programmer/dev with experience to work on this.

Design Criteria:
1. Keep it simple
2. What can't be kept simple should be well documented and well explained
3. Everything else should be well documented and well explained too, since it's extremely likely that users will need to modify parts of the add-on to suit their needs, no matter how well this add-on is written.
4. Most of the code is actually basic Blender add-on 101 stuff, or basic serial communication 101 stuff.
5. Don't forget that it's possible for arduino code to do some processing of the data too.
6. As this is a general purpose pyserial add-on for Blender (despite it's initial demonstration involving only receiving data from potentiometers), the add-on should not specialize excessively.
7. Users will be able to send and receive serial data while using Blender. This means they could control robots or receive pose information from sensors. Later designs will allow for both at once.
8. Later versions of this add-on will allow the usage of multiple serial ports while using only one copy of the add-on. Until then, it might be advisable to simply create multiple, slightly different copies of the add-on if they need multiple serial ports.

News:
12/18/19 - Added this page. Still hoping to find a real dev with actual experience.
12/30/19 - Got the python code to accept an arbitrary number of sensor values (sparated by spaces) sent over serial from an arduino. Except it only scans once and stores the values into properties that the user can access. Will work on Using Modal Operators to enable continuous Reading of values that were sent by serial port.