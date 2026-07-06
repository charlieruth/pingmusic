# Ping Music 

### a Max MSP patch designed to produce sound from ping requests. 

The 7.5.2026 version functions as a data parser without the ability, yet, to produce sound. 

Using the shell external, the patch sends commands to shell then queries the .txt file for new output. 

Output is printed to the codebox object for monitoring, and a series of regexp objects parse integer data from the ping responses. 

Future versions will parse ping errors, handle command options, and of course, enable sonification. 
