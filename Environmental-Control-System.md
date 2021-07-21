The TECTTL C++ class handles communicating with the TEC controller using TTL. The class is written in C++ and stores the file descriptor, the PID coefficients, the max and min temperatures. The class handles combining all the TEC parameters into a character array that is then sent to the TEC controller, and handles requesting readouts from the controller and parsing the character array into its component values.


