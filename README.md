Name: Jose Rodriguez
PID: 6492614
Section: COP 4610 U02
FIU Email: jrodr1621@fiu.edu

Homework: TCP Command Server with Process Management (HW4)

Implementation Description:
I implemented the required functions in submission_HW4.c:

- execute_command_in_child(int client_socket, const char *command):
  Executes commands using system(), determines success or failure, and sends an appropriate status message back to the client. It then closes the client socket and exits the child process.

- handle_client_request(int client_socket, struct sockaddr_in client_addr):
  Receives commands from the client, forks a new child process for each command, calls execute_command_in_child in the child, and uses waitpid() in the parent to wait for completion. It properly handles client disconnections and errors.

- run_tcp_server(void):
  Creates and configures the TCP socket, binds to port 8080, listens for a connection, accepts one client, and passes control to handle_client_request. It cleans up all resources before shutting down.

Error Handling:
- All socket operations (socket, setsockopt, bind, listen, accept) are checked for errors.
- fork() failures are reported with perror().
- recv() failures or client disconnections terminate the loop gracefully.
- system() results are checked and mapped to success/failure status messages.

Testing:
- Tested using provided input files (input1.txt, input2.txt, input3.txt).
- After normalizing PIDs, all outputs matched exactly with the expected files (output1.txt, output2.txt, output3.txt).
- Program compiles cleanly with the provided Makefile and passes both autograder and batchgrader tests.

Lecture Examples Adapted:
This implementation adapts concepts from Module 2 lecture slides:
- Socket Programming examples: Used socket(), bind(), listen(), and accept() patterns shown in class.
- Process Management examples: Applied fork() and waitpid() logic as shown in lecture to handle multiple commands.
- system() execution example: Adapted to execute shell commands in children and check return codes.

End of README

