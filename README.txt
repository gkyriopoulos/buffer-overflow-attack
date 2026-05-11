(Ubuntu 11.3.0-1ubuntu1~22.04) 11.3.0

The process goes as follows:

*I want to execute a custom shell code. To do this I have to redirect the flow of execution of the program using the overflow vulnerability. The main problem I encountered was that the stack's address is constantly changing each time I was executing the program on the other hand big_boy_buffer's address is constant thus I can use it to execute my shellcode.

*I observed that I needed 120 bytes in order to reach the stack.

*I used a custom shell code that needs 49 bytes (Linux/x86-64 - setuid(0) + execve (/bin/sh) 49 bytes by evil. xi4oyu)

*I used 72 bytes of gibberish ("A" * 71) 

*I used the address of big_boy_buffer

The final text that's entered as input has the following form:

shell_code + gibberish + address of big_boy_buffer

When the program reaches the end of the vuln() function it redirects the flow of execution to the begining of big_boy_buffer which contains the custom shell code since the contents of buffer are copied into big_boy_buffer.

*Important*
In order to execute the the following instructions: 
-make
-(python2 script.py ; cat) | ./bof

If everything went correctly you will have a very primitive shell. To test it use the command:
whoami

*Extra*
I also attached screenshots as proof that my program works.