# system_services_checker
This is a script that use for checking any services and packages that are install in a system.


🚀 How It Works

The script asks you to enter the name of a service/program (e.g., python, nginx, docker).

It uses the which command to check if the program exists in your system path.

If found:

It prints a confirmation message.

It runs the program with -v to display its version.

If not found:

It prints that the service is not available.
